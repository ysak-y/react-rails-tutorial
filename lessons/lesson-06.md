# Lesson 6: エンタープライズ認証

## このレッスンで学ぶこと

- JWT RS256 による非対称暗号化認証
- リフレッシュトークンによるセッション管理
- トークンローテーションとリボケーション
- OAuth 2.0 / OpenID Connect の概念
- セキュアなパスワードポリシー

## エンタープライズ認証の要件

- **セキュリティ**: トークン漏洩時の影響を最小化
- **スケーラビリティ**: ステートレスな認証
- **ユーザビリティ**: シームレスなセッション継続
- **監査可能性**: ログイン履歴の追跡

## 前提条件

- Lesson 5 が完了していること

---

## Step 1: RSA 鍵ペアの生成

JWT の署名に RS256（RSA + SHA-256）を使用します。

```bash
cd ~/projects/taskflow/taskflow-api

# 秘密鍵の生成
openssl genrsa -out config/jwt/private.pem 2048

# 公開鍵の抽出
openssl rsa -in config/jwt/private.pem -pubout -out config/jwt/public.pem

# ディレクトリ作成
mkdir -p config/jwt
```

**.gitignore に追加:**
```
config/jwt/private.pem
```

---

## Step 2: User モデルの拡張

```bash
rails generate migration AddAuthFieldsToUsers \
  role:integer \
  password_changed_at:datetime \
  failed_login_attempts:integer \
  locked_at:datetime \
  last_login_at:datetime \
  last_login_ip:string
```

**db/migrate/xxxx_add_auth_fields_to_users.rb:**
```ruby
# frozen_string_literal: true

class AddAuthFieldsToUsers < ActiveRecord::Migration[7.2]
  def change
    add_column :users, :role, :integer, default: 0, null: false
    add_column :users, :password_changed_at, :datetime
    add_column :users, :failed_login_attempts, :integer, default: 0, null: false
    add_column :users, :locked_at, :datetime
    add_column :users, :last_login_at, :datetime
    add_column :users, :last_login_ip, :string

    add_index :users, :role
  end
end
```

**app/models/user.rb:**
```ruby
# frozen_string_literal: true

class User < ApplicationRecord
  has_secure_password

  has_many :refresh_tokens, dependent: :destroy
  has_many :projects, dependent: :destroy

  enum :role, { member: 0, admin: 1, super_admin: 2 }, prefix: true

  validates :email, presence: true,
                    uniqueness: { case_sensitive: false },
                    format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :name, presence: true, length: { minimum: 2, maximum: 50 }
  validates :password, length: { minimum: 8 },
                       format: {
                         with: /\A(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/,
                         message: "must include uppercase, lowercase, and number"
                       },
                       if: -> { new_record? || password.present? }

  before_save :downcase_email
  before_create :set_password_changed_at

  # アカウントロック
  LOCK_AFTER_ATTEMPTS = 5
  LOCK_DURATION = 30.minutes

  def locked?
    locked_at.present? && locked_at > LOCK_DURATION.ago
  end

  def lock!
    update!(locked_at: Time.current)
  end

  def unlock!
    update!(locked_at: nil, failed_login_attempts: 0)
  end

  def increment_failed_attempts!
    increment!(:failed_login_attempts)
    lock! if failed_login_attempts >= LOCK_AFTER_ATTEMPTS
  end

  def reset_failed_attempts!
    update!(failed_login_attempts: 0, last_login_at: Time.current)
  end

  def password_expired?
    password_changed_at.present? && password_changed_at < 90.days.ago
  end

  private

  def downcase_email
    self.email = email.downcase
  end

  def set_password_changed_at
    self.password_changed_at = Time.current
  end
end
```

---

## Step 3: RefreshToken モデル

```bash
rails generate model RefreshToken \
  user:references \
  token:string:uniq \
  expires_at:datetime \
  revoked_at:datetime \
  user_agent:string \
  ip_address:string
```

**app/models/refresh_token.rb:**
```ruby
# frozen_string_literal: true

class RefreshToken < ApplicationRecord
  belongs_to :user

  validates :token, presence: true, uniqueness: true
  validates :expires_at, presence: true

  before_validation :generate_token, on: :create

  scope :active, -> { where(revoked_at: nil).where("expires_at > ?", Time.current) }
  scope :expired, -> { where("expires_at <= ?", Time.current) }

  EXPIRATION_PERIOD = 30.days

  def active?
    revoked_at.nil? && expires_at > Time.current
  end

  def revoke!
    update!(revoked_at: Time.current)
  end

  def self.cleanup_expired
    expired.delete_all
  end

  private

  def generate_token
    self.token = SecureRandom.urlsafe_base64(32)
    self.expires_at = EXPIRATION_PERIOD.from_now
  end
end
```

---

## Step 4: JWT サービス（RS256）

**app/services/jwt_service.rb:**
```ruby
# frozen_string_literal: true

class JwtService
  ALGORITHM = "RS256"
  ACCESS_TOKEN_EXPIRY = 15.minutes
  ISSUER = "taskflow-api"
  AUDIENCE = "taskflow-frontend"

  class << self
    def encode(payload)
      payload = payload.merge(
        iss: ISSUER,
        aud: AUDIENCE,
        iat: Time.current.to_i,
        exp: ACCESS_TOKEN_EXPIRY.from_now.to_i,
        jti: SecureRandom.uuid
      )

      JWT.encode(payload, private_key, ALGORITHM)
    end

    def decode(token)
      decoded = JWT.decode(
        token,
        public_key,
        true,
        {
          algorithm: ALGORITHM,
          iss: ISSUER,
          aud: AUDIENCE,
          verify_iss: true,
          verify_aud: true
        }
      )

      HashWithIndifferentAccess.new(decoded.first)
    rescue JWT::ExpiredSignature
      raise Errors::UnauthorizedError.new("Token has expired")
    rescue JWT::InvalidIssuerError, JWT::InvalidAudError
      raise Errors::UnauthorizedError.new("Invalid token")
    rescue JWT::DecodeError => e
      Rails.logger.warn("JWT decode error: #{e.message}")
      raise Errors::UnauthorizedError.new("Invalid token")
    end

    def verify_without_expiry(token)
      decoded = JWT.decode(
        token,
        public_key,
        true,
        {
          algorithm: ALGORITHM,
          verify_exp: false
        }
      )

      HashWithIndifferentAccess.new(decoded.first)
    rescue JWT::DecodeError
      nil
    end

    private

    def private_key
      @private_key ||= begin
        key_content = ENV.fetch("JWT_PRIVATE_KEY") do
          File.read(Rails.root.join("config/jwt/private.pem"))
        end
        OpenSSL::PKey::RSA.new(key_content)
      end
    end

    def public_key
      @public_key ||= begin
        key_content = ENV.fetch("JWT_PUBLIC_KEY") do
          File.read(Rails.root.join("config/jwt/public.pem"))
        end
        OpenSSL::PKey::RSA.new(key_content)
      end
    end
  end
end
```

---

## Step 5: 認証サービス

**app/services/auth/login_service.rb:**
```ruby
# frozen_string_literal: true

module Auth
  class LoginService < BaseService
    def initialize(email:, password:, ip_address:, user_agent:)
      @email = email.to_s.downcase
      @password = password
      @ip_address = ip_address
      @user_agent = user_agent
    end

    def call
      user = find_user
      validate_user!(user)
      authenticate_user!(user)

      tokens = generate_tokens(user)
      record_login(user)

      success(
        user: user,
        access_token: tokens[:access_token],
        refresh_token: tokens[:refresh_token]
      )
    rescue Errors::ApplicationError => e
      failure(e)
    end

    private

    def find_user
      User.find_by(email: @email)
    end

    def validate_user!(user)
      raise Errors::UnauthorizedError.new("Invalid credentials") unless user
      raise Errors::UnauthorizedError.new("Account is locked") if user.locked?
    end

    def authenticate_user!(user)
      unless user.authenticate(@password)
        user.increment_failed_attempts!
        raise Errors::UnauthorizedError.new("Invalid credentials")
      end
    end

    def generate_tokens(user)
      access_token = JwtService.encode(
        user_id: user.id,
        role: user.role
      )

      refresh_token = user.refresh_tokens.create!(
        ip_address: @ip_address,
        user_agent: @user_agent
      )

      {
        access_token: access_token,
        refresh_token: refresh_token.token
      }
    end

    def record_login(user)
      user.reset_failed_attempts!
      user.update!(last_login_ip: @ip_address)
    end
  end
end
```

**app/services/auth/refresh_token_service.rb:**
```ruby
# frozen_string_literal: true

module Auth
  class RefreshTokenService < BaseService
    def initialize(refresh_token:, ip_address:, user_agent:)
      @refresh_token = refresh_token
      @ip_address = ip_address
      @user_agent = user_agent
    end

    def call
      token = find_token
      validate_token!(token)

      # トークンローテーション（古いトークンを無効化し、新しいトークンを発行）
      new_tokens = rotate_tokens(token)

      success(
        access_token: new_tokens[:access_token],
        refresh_token: new_tokens[:refresh_token]
      )
    rescue Errors::ApplicationError => e
      failure(e)
    end

    private

    def find_token
      RefreshToken.includes(:user).find_by(token: @refresh_token)
    end

    def validate_token!(token)
      raise Errors::UnauthorizedError.new("Invalid refresh token") unless token
      raise Errors::UnauthorizedError.new("Refresh token expired") unless token.active?
    end

    def rotate_tokens(old_token)
      user = old_token.user

      transaction do
        # 古いトークンを無効化
        old_token.revoke!

        # 新しいアクセストークンを生成
        access_token = JwtService.encode(
          user_id: user.id,
          role: user.role
        )

        # 新しいリフレッシュトークンを生成
        new_refresh_token = user.refresh_tokens.create!(
          ip_address: @ip_address,
          user_agent: @user_agent
        )

        {
          access_token: access_token,
          refresh_token: new_refresh_token.token
        }
      end
    end
  end
end
```

**app/services/auth/logout_service.rb:**
```ruby
# frozen_string_literal: true

module Auth
  class LogoutService < BaseService
    def initialize(user:, refresh_token: nil, all_sessions: false)
      @user = user
      @refresh_token = refresh_token
      @all_sessions = all_sessions
    end

    def call
      if @all_sessions
        revoke_all_tokens
      else
        revoke_current_token
      end

      success
    rescue Errors::ApplicationError => e
      failure(e)
    end

    private

    def revoke_all_tokens
      @user.refresh_tokens.active.update_all(revoked_at: Time.current)
    end

    def revoke_current_token
      return unless @refresh_token

      token = @user.refresh_tokens.find_by(token: @refresh_token)
      token&.revoke!
    end
  end
end
```

---

## Step 6: 認証コントローラー

**app/controllers/api/v1/auth/sessions_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    module Auth
      class SessionsController < BaseController
        def create
          result = ::Auth::LoginService.call(
            email: params[:email],
            password: params[:password],
            ip_address: request.remote_ip,
            user_agent: request.user_agent
          )

          if result.success?
            render json: {
              data: {
                user: UserSerializer.render_as_hash(result.data[:user]),
                access_token: result.data[:access_token],
                refresh_token: result.data[:refresh_token],
                expires_in: JwtService::ACCESS_TOKEN_EXPIRY.to_i
              }
            }
          else
            raise result.error
          end
        end

        def refresh
          result = ::Auth::RefreshTokenService.call(
            refresh_token: params[:refresh_token],
            ip_address: request.remote_ip,
            user_agent: request.user_agent
          )

          if result.success?
            render json: {
              data: {
                access_token: result.data[:access_token],
                refresh_token: result.data[:refresh_token],
                expires_in: JwtService::ACCESS_TOKEN_EXPIRY.to_i
              }
            }
          else
            raise result.error
          end
        end

        def destroy
          authenticate!

          ::Auth::LogoutService.call(
            user: current_user,
            refresh_token: params[:refresh_token],
            all_sessions: params[:all_sessions] == "true"
          )

          render_no_content
        end
      end
    end
  end
end
```

**app/controllers/api/v1/auth/registrations_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    module Auth
      class RegistrationsController < BaseController
        def create
          result = ::Auth::SignupService.call(
            params: signup_params,
            ip_address: request.remote_ip,
            user_agent: request.user_agent
          )

          if result.success?
            render json: {
              data: {
                user: UserSerializer.render_as_hash(result.data[:user]),
                access_token: result.data[:access_token],
                refresh_token: result.data[:refresh_token],
                expires_in: JwtService::ACCESS_TOKEN_EXPIRY.to_i
              }
            }, status: :created
          else
            raise result.error
          end
        end

        private

        def signup_params
          params.require(:user).permit(:email, :password, :password_confirmation, :name)
        end
      end
    end
  end
end
```

---

## Step 7: 認証 Concern

**app/controllers/concerns/authentication.rb:**
```ruby
# frozen_string_literal: true

module Authentication
  extend ActiveSupport::Concern

  included do
    attr_reader :current_user
  end

  def authenticate!
    token = extract_token
    raise Errors::UnauthorizedError.new("Missing token") unless token

    payload = JwtService.decode(token)
    @current_user = User.find(payload[:user_id])

    check_password_change_required!
  rescue ActiveRecord::RecordNotFound
    raise Errors::UnauthorizedError.new("User not found")
  end

  def authenticate_if_present
    token = extract_token
    return unless token

    begin
      payload = JwtService.decode(token)
      @current_user = User.find_by(id: payload[:user_id])
    rescue Errors::UnauthorizedError
      # トークンが無効でも続行
      nil
    end
  end

  private

  def extract_token
    header = request.headers["Authorization"]
    return nil unless header

    scheme, token = header.split
    return nil unless scheme&.downcase == "bearer"

    token
  end

  def check_password_change_required!
    return unless current_user.password_expired?

    raise Errors::ForbiddenError.new("Password change required")
  end
end
```

---

## Step 8: OAuth 2.0 概念（参考）

エンタープライズでは OAuth 2.0 / OIDC も検討します：

```
┌──────────────────────────────────────────────────────────────┐
│                     OAuth 2.0 フロー                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Authorization Code Grant（推奨）                          │
│     - Webアプリケーション向け                                  │
│     - コードを交換してトークンを取得                           │
│                                                              │
│  2. PKCE（Proof Key for Code Exchange）                      │
│     - SPA/モバイル向け                                        │
│     - Code Verifier/Challengeを使用                          │
│                                                              │
│  3. Client Credentials Grant                                  │
│     - サーバー間通信向け                                       │
│     - ユーザーなしでAPIアクセス                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Step 9: テスト

**spec/services/auth/login_service_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe Auth::LoginService do
  let(:user) { create(:user, password: "Password123") }
  let(:ip_address) { "127.0.0.1" }
  let(:user_agent) { "TestAgent" }

  describe "#call" do
    context "正しい認証情報の場合" do
      it "成功し、トークンを返す" do
        result = described_class.call(
          email: user.email,
          password: "Password123",
          ip_address: ip_address,
          user_agent: user_agent
        )

        expect(result).to be_success
        expect(result.data[:access_token]).to be_present
        expect(result.data[:refresh_token]).to be_present
        expect(result.data[:user]).to eq(user)
      end
    end

    context "間違ったパスワードの場合" do
      it "失敗を返す" do
        result = described_class.call(
          email: user.email,
          password: "wrong",
          ip_address: ip_address,
          user_agent: user_agent
        )

        expect(result).to be_failure
        expect(result.error).to be_a(Errors::UnauthorizedError)
      end

      it "失敗回数をインクリメントする" do
        expect {
          described_class.call(
            email: user.email,
            password: "wrong",
            ip_address: ip_address,
            user_agent: user_agent
          )
        }.to change { user.reload.failed_login_attempts }.by(1)
      end
    end

    context "アカウントがロックされている場合" do
      before { user.lock! }

      it "失敗を返す" do
        result = described_class.call(
          email: user.email,
          password: "Password123",
          ip_address: ip_address,
          user_agent: user_agent
        )

        expect(result).to be_failure
        expect(result.error.message).to include("locked")
      end
    end
  end
end
```

---

## まとめ

このレッスンでは以下を実装しました：

- **RS256 JWT**: 非対称暗号化による安全なトークン
- **リフレッシュトークン**: セッション継続とローテーション
- **アカウントロック**: ブルートフォース攻撃対策
- **パスワードポリシー**: 強力なパスワード要件
- **監査ログ**: ログイン履歴の記録

---

## チャレンジ課題

1. **2要素認証**: TOTP（Google Authenticator）を実装してください

2. **パスワードリセット**: メールによるパスワードリセット機能を追加してください

3. **セッション管理UI**: ユーザーがアクティブなセッション一覧を確認・無効化できる機能を作成してください

---

## 次のレッスン

[Lesson 7: 認可システム（RBAC）](./lesson-07.md)

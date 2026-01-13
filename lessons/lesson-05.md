# Lesson 5: Userモデルとバックエンド認証

## このレッスンで学ぶこと

- Userモデルの作成
- bcryptによるパスワードのハッシュ化
- JWT（JSON Web Token）の仕組みと実装
- 認証用コントローラーの作成
- 認証が必要なエンドポイントの保護

## 前提条件

- Lesson 4が完了していること
- Rails APIプロジェクトが正常に動作していること

---

## Step 1: 認証の仕組み

このチュートリアルでは**JWT（JSON Web Token）**を使った認証を実装します。

### JWTの流れ

```
1. ユーザーがログイン（email + password）
   ↓
2. サーバーが認証情報を確認
   ↓
3. 正しければJWTトークンを発行
   ↓
4. クライアントがトークンを保存
   ↓
5. 以降のリクエストでトークンを送信
   ↓
6. サーバーがトークンを検証してユーザーを特定
```

### JWTの構造

JWTは3つの部分から構成されます：

```
xxxxx.yyyyy.zzzzz
  ↓     ↓     ↓
Header.Payload.Signature
```

- **Header**: トークンのタイプと使用されているアルゴリズム
- **Payload**: ユーザー情報（ID、有効期限など）
- **Signature**: トークンが改ざんされていないことを保証する署名

---

## Step 2: 必要なgemのインストール

**taskflow-api/Gemfile** に以下を追加：

```ruby
# パスワードのハッシュ化
gem "bcrypt", "~> 3.1.7"

# JWT
gem "jwt"
```

インストール：

```bash
cd ~/taskflow/taskflow-api
bundle install
```

---

## Step 3: Userモデルの作成

ユーザーモデルを作成します：

```bash
rails generate model User email:string password_digest:string name:string
```

マイグレーションファイルを編集してインデックスと制約を追加：

**db/migrate/xxxx_create_users.rb**
```ruby
class CreateUsers < ActiveRecord::Migration[7.1]
  def change
    create_table :users do |t|
      t.string :email, null: false
      t.string :password_digest, null: false
      t.string :name, null: false

      t.timestamps
    end

    add_index :users, :email, unique: true
  end
end
```

マイグレーション実行：

```bash
rails db:migrate
```

---

## Step 4: Userモデルの設定

**app/models/user.rb** を編集：

```ruby
class User < ApplicationRecord
  has_secure_password

  validates :email, presence: true,
                    uniqueness: { case_sensitive: false },
                    format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :name, presence: true, length: { minimum: 2, maximum: 50 }
  validates :password, length: { minimum: 6 }, if: -> { new_record? || !password.nil? }

  # emailを小文字に正規化
  before_save :downcase_email

  private

  def downcase_email
    self.email = email.downcase
  end
end
```

### has_secure_passwordの説明

`has_secure_password`は以下を提供します：

- `password`と`password_confirmation`属性
- パスワードの自動ハッシュ化（bcrypt使用）
- `authenticate`メソッド（パスワード検証用）

---

## Step 5: JWTサービスの作成

JWTのエンコード・デコードを行うサービスクラスを作成します。

**app/services/jwt_service.rb** (新規作成)
```ruby
class JwtService
  SECRET_KEY = Rails.application.credentials.secret_key_base

  def self.encode(payload, exp = 24.hours.from_now)
    payload[:exp] = exp.to_i
    JWT.encode(payload, SECRET_KEY)
  end

  def self.decode(token)
    decoded = JWT.decode(token, SECRET_KEY)[0]
    HashWithIndifferentAccess.new(decoded)
  rescue JWT::DecodeError, JWT::ExpiredSignature
    nil
  end
end
```

ディレクトリを作成：

```bash
mkdir app/services
```

---

## Step 6: 認証コントローラーの作成

### 登録（Signup）コントローラー

```bash
rails generate controller Api::V1::Auth::Registrations
```

**app/controllers/api/v1/auth/registrations_controller.rb**
```ruby
module Api
  module V1
    module Auth
      class RegistrationsController < ApplicationController
        def create
          user = User.new(user_params)

          if user.save
            token = JwtService.encode(user_id: user.id)
            render json: {
              message: 'ユーザー登録が完了しました',
              user: user_response(user),
              token: token
            }, status: :created
          else
            render json: {
              errors: user.errors.full_messages
            }, status: :unprocessable_entity
          end
        end

        private

        def user_params
          params.require(:user).permit(:email, :password, :password_confirmation, :name)
        end

        def user_response(user)
          {
            id: user.id,
            email: user.email,
            name: user.name
          }
        end
      end
    end
  end
end
```

### ログイン（Session）コントローラー

```bash
rails generate controller Api::V1::Auth::Sessions
```

**app/controllers/api/v1/auth/sessions_controller.rb**
```ruby
module Api
  module V1
    module Auth
      class SessionsController < ApplicationController
        def create
          user = User.find_by(email: params[:email]&.downcase)

          if user&.authenticate(params[:password])
            token = JwtService.encode(user_id: user.id)
            render json: {
              message: 'ログインしました',
              user: user_response(user),
              token: token
            }
          else
            render json: {
              error: 'メールアドレスまたはパスワードが正しくありません'
            }, status: :unauthorized
          end
        end

        private

        def user_response(user)
          {
            id: user.id,
            email: user.email,
            name: user.name
          }
        end
      end
    end
  end
end
```

---

## Step 7: 現在のユーザー取得

トークンから現在のユーザー情報を取得するエンドポイントを作成します。

```bash
rails generate controller Api::V1::Auth::Me
```

**app/controllers/api/v1/auth/me_controller.rb**
```ruby
module Api
  module V1
    module Auth
      class MeController < ApplicationController
        before_action :authenticate_user!

        def show
          render json: {
            user: {
              id: current_user.id,
              email: current_user.email,
              name: current_user.name
            }
          }
        end
      end
    end
  end
end
```

---

## Step 8: 認証ヘルパーの実装

ApplicationControllerに認証用のメソッドを追加します。

**app/controllers/application_controller.rb**
```ruby
class ApplicationController < ActionController::API
  def authenticate_user!
    render json: { error: '認証が必要です' }, status: :unauthorized unless current_user
  end

  def current_user
    return @current_user if defined?(@current_user)

    header = request.headers['Authorization']
    return nil unless header

    token = header.split(' ').last
    decoded = JwtService.decode(token)
    return nil unless decoded

    @current_user = User.find_by(id: decoded[:user_id])
  end

  # 例外ハンドリング
  rescue_from StandardError do |e|
    Rails.logger.error(e.message)
    Rails.logger.error(e.backtrace.join("\n"))
    render json: { error: 'サーバーエラーが発生しました' }, status: :internal_server_error
  end

  rescue_from ActiveRecord::RecordNotFound do |e|
    render json: { error: 'リソースが見つかりません' }, status: :not_found
  end
end
```

---

## Step 9: ルーティングの設定

**config/routes.rb** を更新：

```ruby
Rails.application.routes.draw do
  namespace :api do
    namespace :v1 do
      get 'health', to: 'health#index'

      namespace :auth do
        post 'signup', to: 'registrations#create'
        post 'login', to: 'sessions#create'
        get 'me', to: 'me#show'
      end
    end
  end
end
```

ルーティングを確認：

```bash
rails routes | grep auth
```

出力：
```
api_v1_auth_signup POST /api/v1/auth/signup(.:format) api/v1/auth/registrations#create
api_v1_auth_login  POST /api/v1/auth/login(.:format)  api/v1/auth/sessions#create
api_v1_auth_me     GET  /api/v1/auth/me(.:format)     api/v1/auth/me#show
```

---

## Step 10: 動作確認

Railsサーバーを起動：

```bash
rails s
```

### 1. ユーザー登録のテスト

```bash
curl -X POST http://localhost:3000/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "email": "test@example.com",
      "password": "password123",
      "password_confirmation": "password123",
      "name": "テストユーザー"
    }
  }'
```

期待されるレスポンス：
```json
{
  "message": "ユーザー登録が完了しました",
  "user": {
    "id": 1,
    "email": "test@example.com",
    "name": "テストユーザー"
  },
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### 2. ログインのテスト

```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

### 3. 現在のユーザー取得のテスト

トークンを使ってユーザー情報を取得：

```bash
curl http://localhost:3000/api/v1/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

トークンなしでアクセスすると401エラー：
```bash
curl http://localhost:3000/api/v1/auth/me
# => {"error":"認証が必要です"}
```

---

## Step 11: Railsコンソールでの確認

```bash
rails console
```

```ruby
# ユーザーの確認
User.all

# パスワードの検証
user = User.first
user.authenticate('password123')  # => ユーザーオブジェクト
user.authenticate('wrong')        # => false

# JWTの生成と検証
token = JwtService.encode(user_id: 1)
JwtService.decode(token)  # => {"user_id"=>1, "exp"=>...}
```

---

## Step 12: Gitにコミット

```bash
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add user authentication with JWT"
```

---

## セキュリティ上の注意点

### 本番環境での考慮事項

1. **SECRET_KEYの管理**
   - `Rails.application.credentials`を使用
   - 環境変数での管理も可

2. **トークンの有効期限**
   - 短すぎると使いにくい、長すぎるとセキュリティリスク
   - 24時間程度が一般的

3. **パスワードの要件**
   - 最低6文字以上を推奨
   - より厳格なルールも検討

4. **レート制限**
   - ログイン試行回数の制限
   - rack-attackなどのgemを使用

---

## まとめ

このレッスンでは以下を学びました：

- Userモデルの作成とバリデーション
- bcryptによるパスワードのハッシュ化
- JWTの仕組みと実装
- 認証コントローラー（signup/login/me）の作成
- 認証が必要なエンドポイントの保護

次のレッスンでは、Reactでログイン・サインアップUIを作成します。

---

## チャレンジ課題

1. パスワードリセット機能を追加してみましょう（パスワードリセットトークンの発行と検証）

2. ログアウト機能を追加してみましょう（トークンのブラックリスト管理）

3. ユーザープロフィール更新のエンドポイントを追加してみましょう

---

## 次のレッスン

[Lesson 6: フロントエンド認証UI](./lesson-06.md)

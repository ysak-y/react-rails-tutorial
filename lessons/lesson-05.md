# Lesson 5: セキュリティ基盤

## このレッスンで学ぶこと

- CORS（Cross-Origin Resource Sharing）の設定
- セキュリティヘッダーの実装
- Rate Limiting によるブルートフォース攻撃対策
- OWASP Top 10 への対応
- 入力サニタイズとバリデーション

## なぜセキュリティが重要なのか

エンタープライズアプリケーションでは、セキュリティは最優先事項です：

- **データ保護**: 顧客データの漏洩は致命的
- **コンプライアンス**: GDPR、個人情報保護法への準拠
- **ブランド価値**: セキュリティインシデントは信頼を失う

## 前提条件

- Lesson 4 が完了していること

---

## Step 1: rack-cors の設定

**config/initializers/cors.rb:**
```ruby
# frozen_string_literal: true

Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    # 開発環境
    if Rails.env.development?
      origins "http://localhost:5173", "http://127.0.0.1:5173"
    else
      # 本番環境では環境変数から取得
      origins ENV.fetch("ALLOWED_ORIGINS", "").split(",")
    end

    resource "/api/*",
             headers: :any,
             methods: %i[get post put patch delete options head],
             credentials: true,
             max_age: 86400 # preflight キャッシュ: 24時間

    # ヘルスチェックは誰でもアクセス可能
    resource "/api/v1/health",
             headers: :any,
             methods: [:get],
             credentials: false
  end
end
```

---

## Step 2: セキュリティヘッダー

**config/initializers/security_headers.rb:**
```ruby
# frozen_string_literal: true

Rails.application.config.middleware.insert_before 0, Rack::Headers do |headers|
  # XSS 保護
  headers["X-XSS-Protection"] = "1; mode=block"

  # MIME スニッフィング防止
  headers["X-Content-Type-Options"] = "nosniff"

  # クリックジャッキング防止
  headers["X-Frame-Options"] = "DENY"

  # HTTPS 強制（本番環境）
  if Rails.env.production?
    headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
  end

  # コンテンツセキュリティポリシー
  headers["Content-Security-Policy"] = "default-src 'self'; frame-ancestors 'none'"

  # リファラーポリシー
  headers["Referrer-Policy"] = "strict-origin-when-cross-origin"

  # パーミッションポリシー
  headers["Permissions-Policy"] = "geolocation=(), microphone=(), camera=()"
end
```

代替として、ミドルウェアを作成する方法：

**app/middleware/security_headers_middleware.rb:**
```ruby
# frozen_string_literal: true

class SecurityHeadersMiddleware
  SECURITY_HEADERS = {
    "X-XSS-Protection" => "1; mode=block",
    "X-Content-Type-Options" => "nosniff",
    "X-Frame-Options" => "DENY",
    "Referrer-Policy" => "strict-origin-when-cross-origin",
    "Permissions-Policy" => "geolocation=(), microphone=(), camera=()"
  }.freeze

  def initialize(app)
    @app = app
  end

  def call(env)
    status, headers, response = @app.call(env)

    SECURITY_HEADERS.each do |key, value|
      headers[key] = value
    end

    if Rails.env.production?
      headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    end

    [status, headers, response]
  end
end
```

**config/application.rb に追加:**
```ruby
config.middleware.use SecurityHeadersMiddleware
```

---

## Step 3: Rate Limiting（rack-attack）

**config/initializers/rack_attack.rb:**
```ruby
# frozen_string_literal: true

class Rack::Attack
  ### ブロックリスト ###

  # IP アドレスによるブロック
  blocklist("block bad IPs") do |req|
    bad_ips = ENV.fetch("BLOCKED_IPS", "").split(",")
    bad_ips.include?(req.ip)
  end

  ### スロットリング ###

  # 一般的なリクエスト制限: 100 req/min per IP
  throttle("req/ip", limit: 100, period: 1.minute) do |req|
    req.ip unless req.path.start_with?("/api/v1/health")
  end

  # 認証エンドポイント: 5 req/min per IP
  throttle("auth/ip", limit: 5, period: 1.minute) do |req|
    if req.path.start_with?("/api/v1/auth/login", "/api/v1/auth/signup")
      req.ip
    end
  end

  # ログイン試行: 5 attempts/20min per email
  throttle("login/email", limit: 5, period: 20.minutes) do |req|
    if req.path == "/api/v1/auth/login" && req.post?
      # POST ボディから email を取得
      begin
        body = JSON.parse(req.body.read)
        req.body.rewind
        body["email"]&.downcase
      rescue JSON::ParserError
        nil
      end
    end
  end

  # パスワードリセット: 3 req/hour per email
  throttle("password_reset/email", limit: 3, period: 1.hour) do |req|
    if req.path == "/api/v1/auth/password_reset" && req.post?
      begin
        body = JSON.parse(req.body.read)
        req.body.rewind
        body["email"]&.downcase
      rescue JSON::ParserError
        nil
      end
    end
  end

  ### カスタムレスポンス ###

  self.throttled_responder = lambda do |request|
    retry_after = (request.env["rack.attack.match_data"] || {})[:period]

    [
      429,
      {
        "Content-Type" => "application/json",
        "Retry-After" => retry_after.to_s
      },
      [{
        error: {
          code: "rate_limit_exceeded",
          message: "Too many requests. Please try again later.",
          details: { retry_after: retry_after }
        }
      }.to_json]
    ]
  end

  self.blocklisted_responder = lambda do |_request|
    [
      403,
      { "Content-Type" => "application/json" },
      [{
        error: {
          code: "forbidden",
          message: "Access denied"
        }
      }.to_json]
    ]
  end
end

# Redisをキャッシュストアとして使用（本番環境推奨）
if Rails.env.production?
  Rack::Attack.cache.store = ActiveSupport::Cache::RedisCacheStore.new(
    url: ENV.fetch("REDIS_URL", nil)
  )
end
```

---

## Step 4: 入力バリデーションとサニタイズ

**app/validators/base_validator.rb:**
```ruby
# frozen_string_literal: true

class BaseValidator
  include Dry::Validation

  class Result
    attr_reader :errors

    def initialize(success:, errors: {})
      @success = success
      @errors = errors
    end

    def success?
      @success
    end

    def failure?
      !success?
    end
  end

  def self.call(params)
    result = new.call(params)

    if result.success?
      Result.new(success: true)
    else
      Result.new(success: false, errors: format_errors(result.errors))
    end
  end

  def self.format_errors(errors)
    errors.to_h.transform_values { |v| v.map(&:to_s) }
  end
end
```

**app/validators/user_validator.rb:**
```ruby
# frozen_string_literal: true

class UserValidator < Dry::Validation::Contract
  params do
    required(:email).filled(:string)
    required(:password).filled(:string)
    required(:name).filled(:string)
    optional(:password_confirmation).filled(:string)
  end

  rule(:email) do
    unless /\A[^@\s]+@[^@\s]+\z/.match?(value)
      key.failure("must be a valid email address")
    end
  end

  rule(:password) do
    if value.length < 8
      key.failure("must be at least 8 characters")
    end

    unless value.match?(/[A-Z]/)
      key.failure("must contain at least one uppercase letter")
    end

    unless value.match?(/[a-z]/)
      key.failure("must contain at least one lowercase letter")
    end

    unless value.match?(/[0-9]/)
      key.failure("must contain at least one number")
    end
  end

  rule(:password, :password_confirmation) do
    if values[:password_confirmation] && values[:password] != values[:password_confirmation]
      key(:password_confirmation).failure("must match password")
    end
  end

  rule(:name) do
    if value.length < 2
      key.failure("must be at least 2 characters")
    end

    if value.length > 50
      key.failure("must be at most 50 characters")
    end

    # HTML/スクリプトタグの禁止
    if value.match?(/<[^>]*>/)
      key.failure("must not contain HTML tags")
    end
  end
end
```

---

## Step 5: SQL インジェクション対策

Rails は ActiveRecord を使用する限り基本的に安全ですが、以下に注意：

**安全なクエリの書き方:**
```ruby
# Good - プレースホルダーを使用
User.where("email = ?", params[:email])
User.where(email: params[:email])

# Bad - 文字列補間を使用（脆弱）
User.where("email = '#{params[:email]}'")
```

**app/controllers/concerns/query_sanitizer.rb:**
```ruby
# frozen_string_literal: true

module QuerySanitizer
  extend ActiveSupport::Concern

  def sanitize_search_query(query)
    return nil if query.blank?

    # 特殊文字をエスケープ
    query.gsub(/[%_\\]/) { |char| "\\#{char}" }
  end

  def sanitize_order_param(param, allowed_columns)
    return nil if param.blank?

    column, direction = param.to_s.split(":")
    direction = direction&.upcase == "DESC" ? "DESC" : "ASC"

    if allowed_columns.include?(column)
      "#{column} #{direction}"
    else
      nil
    end
  end
end
```

---

## Step 6: XSS 対策

**app/serializers/concerns/html_sanitizer.rb:**
```ruby
# frozen_string_literal: true

module HtmlSanitizer
  extend ActiveSupport::Concern

  def sanitize_html(text)
    return nil if text.nil?

    ActionController::Base.helpers.sanitize(
      text,
      tags: %w[p br strong em ul ol li],
      attributes: []
    )
  end

  def escape_html(text)
    return nil if text.nil?

    CGI.escapeHTML(text)
  end
end
```

---

## Step 7: ログのセキュリティ

**config/initializers/filter_parameter_logging.rb:**
```ruby
# frozen_string_literal: true

# ログから機密情報をフィルタリング
Rails.application.config.filter_parameters += [
  :password,
  :password_confirmation,
  :token,
  :secret,
  :api_key,
  :credit_card,
  :ssn,
  :authorization,
  :bearer,
  :access_token,
  :refresh_token
]
```

**config/initializers/lograge.rb:**
```ruby
# frozen_string_literal: true

Rails.application.configure do
  config.lograge.enabled = true
  config.lograge.formatter = Lograge::Formatters::Json.new

  config.lograge.custom_options = lambda do |event|
    {
      request_id: event.payload[:request_id],
      user_id: event.payload[:user_id],
      ip: event.payload[:ip],
      user_agent: event.payload[:user_agent],
      time: Time.current.iso8601
    }
  end

  config.lograge.custom_payload do |controller|
    {
      request_id: controller.request.request_id,
      user_id: controller.current_user&.id,
      ip: controller.request.remote_ip,
      user_agent: controller.request.user_agent
    }
  end
end
```

---

## Step 8: セキュリティテスト

**spec/requests/security_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe "Security", type: :request do
  describe "Security Headers" do
    before { get "/api/v1/health" }

    it "includes X-Content-Type-Options" do
      expect(response.headers["X-Content-Type-Options"]).to eq("nosniff")
    end

    it "includes X-Frame-Options" do
      expect(response.headers["X-Frame-Options"]).to eq("DENY")
    end

    it "includes X-XSS-Protection" do
      expect(response.headers["X-XSS-Protection"]).to eq("1; mode=block")
    end
  end

  describe "Rate Limiting" do
    it "blocks excessive login attempts" do
      6.times do
        post "/api/v1/auth/login",
             params: { email: "test@example.com", password: "wrong" }
      end

      expect(response).to have_http_status(:too_many_requests)
    end
  end

  describe "SQL Injection Protection" do
    let(:user) { create(:user) }
    let(:headers) { auth_headers(user) }

    it "safely handles malicious input" do
      get "/api/v1/projects",
          params: { q: "'; DROP TABLE users; --" },
          headers: headers

      expect(response).to have_http_status(:ok)
      expect(User.count).to be > 0
    end
  end

  describe "XSS Protection" do
    let(:user) { create(:user) }
    let(:headers) { auth_headers(user) }

    it "escapes HTML in responses" do
      create(:project, user: user, name: "<script>alert('xss')</script>")

      get "/api/v1/projects", headers: headers

      expect(response.body).not_to include("<script>")
    end
  end
end
```

---

## Step 9: Brakeman によるセキュリティ監査

```bash
# Brakeman を実行
bundle exec brakeman

# レポートをファイルに出力
bundle exec brakeman -o brakeman-report.html

# CI で使用（警告があれば失敗）
bundle exec brakeman --no-exit-on-warn --no-exit-on-error -q
```

---

## OWASP Top 10 チェックリスト

| 脆弱性 | 対策 |
|--------|------|
| A01: Broken Access Control | Pundit による認可 |
| A02: Cryptographic Failures | bcrypt, HTTPS 強制 |
| A03: Injection | ActiveRecord, パラメータバインディング |
| A04: Insecure Design | コードレビュー, セキュリティテスト |
| A05: Security Misconfiguration | セキュリティヘッダー |
| A06: Vulnerable Components | bundle audit |
| A07: Authentication Failures | Rate Limiting, 強力なパスワード |
| A08: Data Integrity Failures | JWT 署名検証 |
| A09: Security Logging | Lograge, 監査ログ |
| A10: SSRF | URL 検証 |

---

## まとめ

このレッスンでは以下を実装しました：

- **CORS 設定**: 適切なオリジン制限
- **セキュリティヘッダー**: XSS, MIME, クリックジャッキング対策
- **Rate Limiting**: ブルートフォース攻撃防止
- **入力バリデーション**: dry-validation による堅牢なバリデーション
- **ログのセキュリティ**: 機密情報のフィルタリング

---

## チャレンジ課題

1. **IP ホワイトリスト**: 管理画面へのアクセスを特定 IP に制限してください

2. **監査ログ**: ユーザーの操作履歴を記録するシステムを作成してください

3. **2要素認証の準備**: TOTP 用のシークレット生成機能を追加してください

---

## 次のレッスン

[Lesson 6: エンタープライズ認証](./lesson-06.md)

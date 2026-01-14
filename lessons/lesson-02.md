# Lesson 2: Rails API アーキテクチャ

## このレッスンで学ぶこと

- クリーンアーキテクチャの概念と Rails への適用
- サービスレイヤーパターンによるビジネスロジックの分離
- リポジトリパターンによるデータアクセスの抽象化
- シリアライザーによる API レスポンスの構築
- エラーハンドリングの統一設計

## なぜアーキテクチャが重要なのか

エンタープライズアプリケーションでは、以下の理由からアーキテクチャ設計が重要です：

- **保守性**: コードベースが大きくなっても変更が容易
- **テスタビリティ**: ビジネスロジックを独立してテスト可能
- **チーム開発**: 責務の分離により並行開発が可能
- **拡張性**: 新機能追加時の影響範囲を限定

## 前提条件

- Lesson 1 が完了していること
- Docker / Docker Compose が動作していること

---

## Step 1: Rails API プロジェクトの作成

```bash
cd ~/projects/taskflow

# Rails API プロジェクトを作成
rails new taskflow-api \
  --api \
  --database=postgresql \
  --skip-test \
  --skip-system-test

cd taskflow-api
```

### オプションの説明

| オプション | 説明 |
|-----------|------|
| `--api` | API モードで作成（View関連を除外） |
| `--database=postgresql` | PostgreSQL を使用 |
| `--skip-test` | Minitest を除外（RSpec を使用） |
| `--skip-system-test` | システムテストを除外 |

---

## Step 2: Gemfile の設定

**Gemfile:**
```ruby
source "https://rubygems.org"

ruby "3.3.0"

gem "rails", "~> 7.2.0"
gem "pg", "~> 1.5"
gem "puma", "~> 6.0"

# 認証・認可
gem "jwt"
gem "bcrypt", "~> 3.1.7"
gem "pundit"

# シリアライゼーション
gem "blueprinter"
gem "oj"

# バックグラウンドジョブ
gem "sidekiq", "~> 7.0"

# キャッシング
gem "redis", "~> 5.0"
gem "hiredis-client"

# API ドキュメント
gem "rswag-api"
gem "rswag-ui"

# パフォーマンス・監視
gem "lograge"
gem "rack-attack"

# ページネーション
gem "pagy", "~> 6.0"

# バリデーション
gem "dry-validation"

# CORS
gem "rack-cors"

# 環境変数
gem "dotenv-rails", groups: [:development, :test]

group :development, :test do
  gem "rspec-rails", "~> 6.0"
  gem "rswag-specs"
  gem "factory_bot_rails"
  gem "faker"
  gem "pry-byebug"
  gem "rubocop", require: false
  gem "rubocop-rails", require: false
  gem "rubocop-rspec", require: false
  gem "rubocop-performance", require: false
  gem "brakeman", require: false
end

group :development do
  gem "annotate"
  gem "bullet"
end

group :test do
  gem "shoulda-matchers"
  gem "simplecov", require: false
  gem "database_cleaner-active_record"
  gem "webmock"
  gem "timecop"
end
```

依存関係をインストール：

```bash
bundle install
```

---

## Step 3: ディレクトリ構成の設計

クリーンアーキテクチャに基づいたディレクトリ構成を作成します：

```bash
mkdir -p app/{services,repositories,serializers,policies,validators,errors}
mkdir -p app/controllers/concerns
mkdir -p lib/tasks
```

### アーキテクチャ概要

```
┌─────────────────────────────────────────────────────────┐
│                     Controllers                          │
│         (HTTPリクエスト/レスポンスの処理)                  │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                      Services                            │
│              (ビジネスロジック・ユースケース)               │
└────────────────────────┬────────────────────────────────┘
                         │
           ┌─────────────┴─────────────┐
           ▼                           ▼
┌──────────────────────┐   ┌──────────────────────────────┐
│    Repositories      │   │        Validators            │
│   (データアクセス)     │   │    (入力バリデーション)        │
└──────────┬───────────┘   └──────────────────────────────┘
           │
           ▼
┌──────────────────────┐
│       Models         │
│   (ActiveRecord)     │
└──────────────────────┘
```

---

## Step 4: 基盤クラスの作成

### ApplicationError（統一エラークラス）

**app/errors/application_error.rb:**
```ruby
# frozen_string_literal: true

module Errors
  class ApplicationError < StandardError
    attr_reader :code, :status, :details

    def initialize(message = nil, code: nil, status: :internal_server_error, details: {})
      @code = code || self.class.name.demodulize.underscore
      @status = status
      @details = details
      super(message || default_message)
    end

    def to_h
      {
        error: {
          code: code,
          message: message,
          details: details
        }
      }
    end

    private

    def default_message
      "An error occurred"
    end
  end

  class NotFoundError < ApplicationError
    def initialize(resource = "Resource", id = nil)
      details = id ? { id: id } : {}
      super("#{resource} not found", code: "not_found", status: :not_found, details: details)
    end
  end

  class UnauthorizedError < ApplicationError
    def initialize(message = "Authentication required")
      super(message, code: "unauthorized", status: :unauthorized)
    end
  end

  class ForbiddenError < ApplicationError
    def initialize(message = "Access denied")
      super(message, code: "forbidden", status: :forbidden)
    end
  end

  class ValidationError < ApplicationError
    def initialize(errors)
      super("Validation failed", code: "validation_error", status: :unprocessable_entity, details: errors)
    end
  end

  class ConflictError < ApplicationError
    def initialize(message = "Resource already exists")
      super(message, code: "conflict", status: :conflict)
    end
  end

  class RateLimitError < ApplicationError
    def initialize(retry_after = nil)
      details = retry_after ? { retry_after: retry_after } : {}
      super("Rate limit exceeded", code: "rate_limit_exceeded", status: :too_many_requests, details: details)
    end
  end
end
```

### BaseService（サービス基盤クラス）

**app/services/base_service.rb:**
```ruby
# frozen_string_literal: true

class BaseService
  include ActiveModel::Model

  class Result
    attr_reader :data, :error

    def initialize(success:, data: nil, error: nil)
      @success = success
      @data = data
      @error = error
    end

    def success?
      @success
    end

    def failure?
      !success?
    end

    def self.success(data = nil)
      new(success: true, data: data)
    end

    def self.failure(error)
      new(success: false, error: error)
    end
  end

  def self.call(...)
    new(...).call
  end

  def call
    raise NotImplementedError, "#{self.class} must implement #call"
  end

  private

  def success(data = nil)
    Result.success(data)
  end

  def failure(error)
    Result.failure(error)
  end

  def transaction(&block)
    ActiveRecord::Base.transaction(&block)
  end
end
```

### BaseRepository（リポジトリ基盤クラス）

**app/repositories/base_repository.rb:**
```ruby
# frozen_string_literal: true

class BaseRepository
  class << self
    def model_class
      raise NotImplementedError, "#{self} must define model_class"
    end

    def find(id)
      model_class.find(id)
    rescue ActiveRecord::RecordNotFound
      raise Errors::NotFoundError.new(model_class.name, id)
    end

    def find_by(attributes)
      model_class.find_by(attributes)
    end

    def find_by!(attributes)
      model_class.find_by!(attributes)
    rescue ActiveRecord::RecordNotFound
      raise Errors::NotFoundError.new(model_class.name)
    end

    def all
      model_class.all
    end

    def where(conditions)
      model_class.where(conditions)
    end

    def create(attributes)
      model_class.create!(attributes)
    rescue ActiveRecord::RecordInvalid => e
      raise Errors::ValidationError.new(e.record.errors.to_hash)
    end

    def update(record, attributes)
      record.update!(attributes)
      record
    rescue ActiveRecord::RecordInvalid => e
      raise Errors::ValidationError.new(e.record.errors.to_hash)
    end

    def destroy(record)
      record.destroy!
    rescue ActiveRecord::RecordNotDestroyed => e
      raise Errors::ApplicationError.new("Failed to delete record")
    end

    def exists?(conditions)
      model_class.exists?(conditions)
    end

    def count(conditions = nil)
      conditions ? model_class.where(conditions).count : model_class.count
    end

    # ページネーション対応
    def paginate(scope, page:, per_page: 25)
      scope.limit(per_page).offset((page - 1) * per_page)
    end
  end
end
```

### BaseSerializer（シリアライザー設定）

**app/serializers/base_serializer.rb:**
```ruby
# frozen_string_literal: true

class BaseSerializer < Blueprinter::Base
  # 共通設定
  identifier :id

  # タイムスタンプのフォーマット
  transform Blueprinter::Transformer::Camelize

  # ISO 8601 形式でタイムスタンプを出力
  field :created_at do |object|
    object.created_at&.iso8601
  end

  field :updated_at do |object|
    object.updated_at&.iso8601
  end
end
```

---

## Step 5: ApplicationController の設定

**app/controllers/application_controller.rb:**
```ruby
# frozen_string_literal: true

class ApplicationController < ActionController::API
  include Pundit::Authorization
  include ActionController::MimeResponds
  include Pagy::Backend

  # エラーハンドリング
  rescue_from StandardError, with: :handle_standard_error
  rescue_from Errors::ApplicationError, with: :handle_application_error
  rescue_from ActiveRecord::RecordNotFound, with: :handle_not_found
  rescue_from ActiveRecord::RecordInvalid, with: :handle_record_invalid
  rescue_from Pundit::NotAuthorizedError, with: :handle_forbidden
  rescue_from ActionController::ParameterMissing, with: :handle_parameter_missing

  protected

  # 認証チェック（後のレッスンで実装）
  def authenticate!
    raise Errors::UnauthorizedError unless current_user
  end

  def current_user
    @current_user
  end

  # ページネーションヘルパー
  def pagination_meta(pagy)
    {
      current_page: pagy.page,
      total_pages: pagy.pages,
      total_count: pagy.count,
      per_page: pagy.limit
    }
  end

  # レスポンスヘルパー
  def render_success(data, status: :ok, meta: nil)
    response = { data: data }
    response[:meta] = meta if meta
    render json: response, status: status
  end

  def render_created(data)
    render_success(data, status: :created)
  end

  def render_no_content
    head :no_content
  end

  private

  def handle_application_error(error)
    log_error(error)
    render json: error.to_h, status: error.status
  end

  def handle_standard_error(error)
    log_error(error)

    if Rails.env.production?
      render json: {
        error: {
          code: "internal_server_error",
          message: "An unexpected error occurred"
        }
      }, status: :internal_server_error
    else
      render json: {
        error: {
          code: "internal_server_error",
          message: error.message,
          backtrace: error.backtrace&.first(10)
        }
      }, status: :internal_server_error
    end
  end

  def handle_not_found(error)
    render json: {
      error: {
        code: "not_found",
        message: error.message
      }
    }, status: :not_found
  end

  def handle_record_invalid(error)
    render json: {
      error: {
        code: "validation_error",
        message: "Validation failed",
        details: error.record.errors.to_hash
      }
    }, status: :unprocessable_entity
  end

  def handle_forbidden(_error)
    render json: {
      error: {
        code: "forbidden",
        message: "Access denied"
      }
    }, status: :forbidden
  end

  def handle_parameter_missing(error)
    render json: {
      error: {
        code: "bad_request",
        message: error.message
      }
    }, status: :bad_request
  end

  def log_error(error)
    Rails.logger.error({
      error_class: error.class.name,
      error_message: error.message,
      backtrace: error.backtrace&.first(5)
    }.to_json)
  end
end
```

---

## Step 6: API バージョニング

### 名前空間付きベースコントローラー

**app/controllers/api/base_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  class BaseController < ApplicationController
    before_action :set_default_format

    private

    def set_default_format
      request.format = :json
    end
  end
end
```

**app/controllers/api/v1/base_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class BaseController < Api::BaseController
      # V1 固有の設定があればここに追加
    end
  end
end
```

### ヘルスチェックエンドポイント

**app/controllers/api/v1/health_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class HealthController < BaseController
      def index
        health_status = check_health

        status = health_status[:status] == "healthy" ? :ok : :service_unavailable

        render json: health_status, status: status
      end

      private

      def check_health
        checks = {
          database: check_database,
          redis: check_redis
        }

        overall_status = checks.values.all? { |v| v[:status] == "up" } ? "healthy" : "unhealthy"

        {
          status: overall_status,
          timestamp: Time.current.iso8601,
          version: Rails.application.config.app_version || "1.0.0",
          checks: checks
        }
      end

      def check_database
        ActiveRecord::Base.connection.execute("SELECT 1")
        { status: "up" }
      rescue StandardError => e
        { status: "down", error: e.message }
      end

      def check_redis
        Redis.new(url: ENV.fetch("REDIS_URL", nil)).ping
        { status: "up" }
      rescue StandardError => e
        { status: "down", error: e.message }
      end
    end
  end
end
```

---

## Step 7: ルーティング設定

**config/routes.rb:**
```ruby
# frozen_string_literal: true

Rails.application.routes.draw do
  # API ドキュメント（Swagger UI）
  mount Rswag::Ui::Engine => "/api-docs"
  mount Rswag::Api::Engine => "/api-docs"

  namespace :api do
    namespace :v1 do
      # ヘルスチェック
      get "health", to: "health#index"

      # 認証（Lesson 6で実装）
      namespace :auth do
        post "signup", to: "registrations#create"
        post "login", to: "sessions#create"
        post "refresh", to: "sessions#refresh"
        delete "logout", to: "sessions#destroy"
        get "me", to: "users#show"
      end

      # リソース（後のレッスンで実装）
      # resources :organizations
      # resources :projects
      # resources :tasks
    end
  end

  # 404 fallback
  match "*path", to: "application#handle_not_found", via: :all
end
```

---

## Step 8: 設定ファイル

### データベース設定

**config/database.yml:**
```yaml
default: &default
  adapter: postgresql
  encoding: unicode
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  timeout: 5000

development:
  <<: *default
  url: <%= ENV.fetch("DATABASE_URL", "postgres://taskflow:taskflow_dev@localhost:5432/taskflow_development") %>

test:
  <<: *default
  url: <%= ENV.fetch("DATABASE_URL", "postgres://taskflow:taskflow_dev@localhost:5432/taskflow_test") %>

production:
  <<: *default
  url: <%= ENV["DATABASE_URL"] %>
```

### Puma 設定

**config/puma.rb:**
```ruby
# frozen_string_literal: true

max_threads_count = ENV.fetch("RAILS_MAX_THREADS", 5)
min_threads_count = ENV.fetch("RAILS_MIN_THREADS") { max_threads_count }
threads min_threads_count, max_threads_count

worker_timeout 3600 if ENV.fetch("RAILS_ENV", "development") == "development"

port ENV.fetch("PORT", 3000)

environment ENV.fetch("RAILS_ENV", "development")

pidfile ENV.fetch("PIDFILE", "tmp/pids/server.pid")

workers ENV.fetch("WEB_CONCURRENCY", 2)

preload_app!

on_worker_boot do
  ActiveRecord::Base.establish_connection if defined?(ActiveRecord)
end

plugin :tmp_restart
```

### 環境設定

**config/environments/development.rb:**
```ruby
# frozen_string_literal: true

Rails.application.configure do
  config.enable_reloading = true
  config.eager_load = false
  config.consider_all_requests_local = true

  # キャッシュ設定
  if Rails.root.join("tmp/caching-dev.txt").exist?
    config.action_controller.perform_caching = true
    config.cache_store = :redis_cache_store, { url: ENV.fetch("REDIS_URL", "redis://localhost:6379/0") }
  else
    config.action_controller.perform_caching = false
    config.cache_store = :null_store
  end

  # メール設定（MailHog）
  config.action_mailer.delivery_method = :smtp
  config.action_mailer.smtp_settings = { address: "localhost", port: 1025 }

  # Bullet 設定（N+1 検知）
  config.after_initialize do
    Bullet.enable = true
    Bullet.rails_logger = true
    Bullet.add_footer = true
  end

  config.active_support.deprecation = :log
  config.active_record.migration_error = :page_load
  config.active_record.verbose_query_logs = true
end
```

---

## Step 9: RuboCop 設定

**.rubocop.yml:**
```yaml
require:
  - rubocop-rails
  - rubocop-rspec
  - rubocop-performance

AllCops:
  NewCops: enable
  TargetRubyVersion: 3.3
  Exclude:
    - "bin/**/*"
    - "db/schema.rb"
    - "node_modules/**/*"
    - "vendor/**/*"
    - "tmp/**/*"

Style/Documentation:
  Enabled: false

Style/FrozenStringLiteralComment:
  Enabled: true

Style/StringLiterals:
  EnforcedStyle: double_quotes

Metrics/BlockLength:
  Exclude:
    - "spec/**/*"
    - "config/routes.rb"
    - "config/environments/**/*"

Metrics/MethodLength:
  Max: 20

Layout/LineLength:
  Max: 120

Rails/FilePath:
  Enabled: false

RSpec/ExampleLength:
  Max: 20

RSpec/MultipleMemoizedHelpers:
  Max: 10

RSpec/NestedGroups:
  Max: 4
```

---

## Step 10: RSpec 設定

```bash
rails generate rspec:install
```

**spec/rails_helper.rb:**
```ruby
# frozen_string_literal: true

require "spec_helper"
require "simplecov"
SimpleCov.start "rails" do
  add_filter "/spec/"
  add_filter "/config/"
  minimum_coverage 80
end

ENV["RAILS_ENV"] ||= "test"
require_relative "../config/environment"

abort("The Rails environment is running in production mode!") if Rails.env.production?

require "rspec/rails"
require "pundit/rspec"
require "webmock/rspec"

Dir[Rails.root.join("spec/support/**/*.rb")].each { |f| require f }

begin
  ActiveRecord::Migration.maintain_test_schema!
rescue ActiveRecord::PendingMigrationError => e
  abort e.to_s.strip
end

RSpec.configure do |config|
  config.fixture_paths = [Rails.root.join("spec/fixtures")]
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!

  config.include FactoryBot::Syntax::Methods
  config.include RequestSpecHelper, type: :request

  config.before(:suite) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.clean_with(:truncation)
  end

  config.around do |example|
    DatabaseCleaner.cleaning do
      example.run
    end
  end
end

Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end

WebMock.disable_net_connect!(allow_localhost: true)
```

**spec/support/request_spec_helper.rb:**
```ruby
# frozen_string_literal: true

module RequestSpecHelper
  def json_response
    JSON.parse(response.body, symbolize_names: true)
  end

  def auth_headers(user)
    token = JwtService.encode(user_id: user.id)
    { "Authorization" => "Bearer #{token}" }
  end
end
```

---

## Step 11: 初期化と動作確認

### データベースの作成

```bash
rails db:create
```

### サーバーの起動

```bash
rails server
```

### 動作確認

```bash
# ヘルスチェック
curl http://localhost:3000/api/v1/health | jq

# 期待されるレスポンス
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "version": "1.0.0",
  "checks": {
    "database": { "status": "up" },
    "redis": { "status": "up" }
  }
}
```

---

## Step 12: Git コミット

```bash
cd ~/projects/taskflow/taskflow-api
git add .
git commit -m "feat: initial Rails API setup with clean architecture"
```

---

## アーキテクチャ解説

### サービスレイヤーの役割

サービスレイヤーは以下の責務を持ちます：

1. **ユースケースの実装**: 「ユーザーを登録する」「タスクを作成する」などのビジネスロジック
2. **トランザクション管理**: 複数の操作をアトミックに実行
3. **ドメインルールの適用**: ビジネスルールのバリデーション
4. **外部サービス連携**: メール送信、通知など

```ruby
# サービスの使用例
class CreateTaskService < BaseService
  def initialize(project:, params:, user:)
    @project = project
    @params = params
    @user = user
  end

  def call
    validate_permissions!
    validate_params!

    task = transaction do
      task = TaskRepository.create(build_task_params)
      NotificationService.notify_assignee(task) if task.assignee
      task
    end

    success(task)
  rescue Errors::ApplicationError => e
    failure(e)
  end

  private

  def validate_permissions!
    raise Errors::ForbiddenError unless @user.can_manage?(@project)
  end

  def validate_params!
    result = TaskValidator.call(@params)
    raise Errors::ValidationError.new(result.errors) if result.failure?
  end

  def build_task_params
    @params.merge(project: @project, created_by: @user)
  end
end
```

### リポジトリパターンの利点

- データアクセスロジックをモデルから分離
- テスト時にモックしやすい
- クエリの再利用性向上

---

## まとめ

このレッスンでは以下を実装しました：

- **クリーンアーキテクチャ**: 責務の分離とレイヤー構造
- **サービスレイヤー**: ビジネスロジックの集約
- **リポジトリパターン**: データアクセスの抽象化
- **統一エラーハンドリング**: 一貫したエラーレスポンス
- **API バージョニング**: `/api/v1` 形式の名前空間

---

## チャレンジ課題

1. **Info エンドポイント**: アプリケーション情報を返す `/api/v1/info` エンドポイントを作成してください

2. **カスタムバリデーター**: `dry-validation` を使用した入力バリデーターを作成してください

3. **ロギング拡張**: リクエスト/レスポンスの構造化ログを出力するミドルウェアを作成してください

---

## 次のレッスン

[Lesson 3: React TypeScript プロジェクト](./lesson-03.md) - TypeScript を使用したモダンな React プロジェクトを構築します。

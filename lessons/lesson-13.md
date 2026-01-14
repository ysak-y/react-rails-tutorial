# Lesson 13: ログと監視（Observability）

## このレッスンで学ぶこと

- 構造化ログ（Structured Logging）の実装
- Application Performance Monitoring (APM)
- 分散トレーシングの導入
- メトリクス収集と可視化
- アラート設定のベストプラクティス

## なぜ Observability が重要なのか

エンタープライズシステムでは、問題の早期発見と迅速な対応が不可欠です：

- **MTTR 短縮**: Mean Time To Recovery の改善
- **プロアクティブな監視**: 障害を未然に防ぐ
- **パフォーマンス最適化**: ボトルネックの特定

## 前提条件

- Lesson 12 までが完了していること

---

## Step 1: 構造化ログの設定

**Gemfile に追加:**
```ruby
gem "lograge"
gem "logstash-event"
gem "semantic_logger"
```

**config/initializers/semantic_logger.rb:**
```ruby
# frozen_string_literal: true

require "semantic_logger"

SemanticLogger.default_level = Rails.env.production? ? :info : :debug

# JSON フォーマッタ（本番環境）
if Rails.env.production?
  SemanticLogger.add_appender(
    io: $stdout,
    formatter: :json
  )
else
  # カラフルな出力（開発環境）
  SemanticLogger.add_appender(
    io: $stdout,
    formatter: :color
  )
end

# Rails のロガーを置換
Rails.application.configure do
  config.rails_semantic_logger.semantic = true
  config.rails_semantic_logger.started = true
  config.rails_semantic_logger.processing = true
  config.rails_semantic_logger.rendered = true
end
```

**config/initializers/lograge.rb:**
```ruby
# frozen_string_literal: true

Rails.application.configure do
  config.lograge.enabled = true
  config.lograge.base_controller_class = ["ActionController::API"]

  # JSON フォーマット
  config.lograge.formatter = Lograge::Formatters::Json.new

  # カスタムフィールド
  config.lograge.custom_options = lambda do |event|
    {
      request_id: event.payload[:request_id],
      user_id: event.payload[:user_id],
      organization_id: event.payload[:organization_id],
      remote_ip: event.payload[:remote_ip],
      user_agent: event.payload[:user_agent],
      params: event.payload[:params]&.except(
        "controller", "action", "password", "password_confirmation"
      ),
      exception: event.payload[:exception],
      exception_object: event.payload[:exception_object]&.message
    }.compact
  end

  config.lograge.custom_payload do |controller|
    {
      request_id: controller.request.request_id,
      user_id: controller.try(:current_user)&.id,
      organization_id: controller.try(:current_organization)&.id,
      remote_ip: controller.request.remote_ip,
      user_agent: controller.request.user_agent,
      params: controller.request.filtered_parameters
    }
  end
end
```

---

## Step 2: アプリケーションログサービス

**app/services/logging/application_logger.rb:**
```ruby
# frozen_string_literal: true

module Logging
  class ApplicationLogger
    include SemanticLogger::Loggable

    class << self
      def info(message, payload = {})
        new.info(message, payload)
      end

      def warn(message, payload = {})
        new.warn(message, payload)
      end

      def error(message, payload = {})
        new.error(message, payload)
      end

      def audit(action:, user:, resource:, details: {})
        new.audit(action: action, user: user, resource: resource, details: details)
      end
    end

    def info(message, payload = {})
      logger.info(message, format_payload(payload))
    end

    def warn(message, payload = {})
      logger.warn(message, format_payload(payload))
    end

    def error(message, payload = {})
      logger.error(message, format_payload(payload))
    end

    def audit(action:, user:, resource:, details: {})
      logger.info("AUDIT: #{action}", {
        audit: true,
        action: action,
        user_id: user&.id,
        user_email: user&.email,
        resource_type: resource.class.name,
        resource_id: resource.try(:id),
        details: details,
        timestamp: Time.current.iso8601
      })

      # 永続化（オプション）
      AuditLog.create!(
        action: action,
        user: user,
        auditable: resource,
        details: details,
        ip_address: Current.ip_address,
        user_agent: Current.user_agent
      )
    end

    private

    def format_payload(payload)
      payload.merge(
        environment: Rails.env,
        service: "taskflow-api",
        version: ENV.fetch("APP_VERSION", "unknown")
      )
    end
  end
end
```

**app/models/audit_log.rb:**
```ruby
# frozen_string_literal: true

class AuditLog < ApplicationRecord
  belongs_to :user, optional: true
  belongs_to :auditable, polymorphic: true, optional: true
  belongs_to :organization

  validates :action, presence: true

  scope :recent, -> { order(created_at: :desc) }
  scope :for_user, ->(user) { where(user: user) }
  scope :for_resource, ->(resource) { where(auditable: resource) }
  scope :by_action, ->(action) { where(action: action) }

  # パーティショニング用（大量データ対応）
  def self.partition_key
    :created_at
  end
end
```

**db/migrate/XXXXXX_create_audit_logs.rb:**
```ruby
# frozen_string_literal: true

class CreateAuditLogs < ActiveRecord::Migration[7.1]
  def change
    create_table :audit_logs do |t|
      t.references :user, foreign_key: true
      t.references :organization, null: false, foreign_key: true
      t.references :auditable, polymorphic: true
      t.string :action, null: false
      t.jsonb :details, default: {}
      t.inet :ip_address
      t.string :user_agent

      t.timestamps
    end

    add_index :audit_logs, :action
    add_index :audit_logs, :created_at
    add_index :audit_logs, [:organization_id, :created_at]
  end
end
```

---

## Step 3: Current Attributes でリクエストコンテキスト管理

**app/models/current.rb:**
```ruby
# frozen_string_literal: true

class Current < ActiveSupport::CurrentAttributes
  attribute :user
  attribute :organization
  attribute :request_id
  attribute :ip_address
  attribute :user_agent

  resets { Time.zone = nil }

  def user=(user)
    super
    Time.zone = user&.time_zone
  end
end
```

**app/controllers/concerns/request_context.rb:**
```ruby
# frozen_string_literal: true

module RequestContext
  extend ActiveSupport::Concern

  included do
    before_action :set_request_context
  end

  private

  def set_request_context
    Current.request_id = request.request_id
    Current.ip_address = request.remote_ip
    Current.user_agent = request.user_agent
  end
end
```

---

## Step 4: メトリクス収集（Prometheus）

**Gemfile に追加:**
```ruby
gem "yabeda-rails"
gem "yabeda-prometheus"
gem "yabeda-sidekiq"  # Sidekiq を使う場合
gem "yabeda-puma-plugin"
```

**config/initializers/yabeda.rb:**
```ruby
# frozen_string_literal: true

require "yabeda/prometheus"

Yabeda.configure do
  # カスタムメトリクス
  group :business do
    counter :users_created_total,
            comment: "Total number of users created",
            tags: [:organization_id]

    counter :projects_created_total,
            comment: "Total number of projects created",
            tags: [:organization_id]

    counter :tasks_completed_total,
            comment: "Total number of tasks completed",
            tags: [:organization_id, :project_id]

    histogram :task_completion_duration_seconds,
              comment: "Time to complete a task",
              unit: :seconds,
              tags: [:organization_id],
              buckets: [60, 300, 900, 3600, 86400, 604800]
  end

  group :api do
    counter :requests_total,
            comment: "Total API requests",
            tags: [:method, :path, :status]

    histogram :request_duration_seconds,
              comment: "API request duration",
              unit: :seconds,
              tags: [:method, :path],
              buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
  end

  group :external_services do
    counter :calls_total,
            comment: "External service calls",
            tags: [:service, :success]

    histogram :call_duration_seconds,
              comment: "External service call duration",
              unit: :seconds,
              tags: [:service],
              buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
  end
end

# Rails 標準メトリクス
Yabeda::Rails.install!

# Prometheus エンドポイント
Rails.application.config.after_initialize do
  Yabeda::Prometheus::Exporter.start_metrics_server!
end if Rails.env.production?
```

**app/controllers/concerns/metrics_tracking.rb:**
```ruby
# frozen_string_literal: true

module MetricsTracking
  extend ActiveSupport::Concern

  included do
    around_action :track_request_metrics
  end

  private

  def track_request_metrics
    start_time = Process.clock_gettime(Process::CLOCK_MONOTONIC)

    yield

    duration = Process.clock_gettime(Process::CLOCK_MONOTONIC) - start_time

    Yabeda.api.requests_total.increment(
      { method: request.method, path: controller_path, status: response.status },
      by: 1
    )

    Yabeda.api.request_duration_seconds.measure(
      { method: request.method, path: controller_path },
      duration
    )
  rescue StandardError => e
    Yabeda.api.requests_total.increment(
      { method: request.method, path: controller_path, status: 500 },
      by: 1
    )
    raise e
  end
end
```

---

## Step 5: 分散トレーシング（OpenTelemetry）

**Gemfile に追加:**
```ruby
gem "opentelemetry-sdk"
gem "opentelemetry-exporter-otlp"
gem "opentelemetry-instrumentation-all"
```

**config/initializers/opentelemetry.rb:**
```ruby
# frozen_string_literal: true

require "opentelemetry/sdk"
require "opentelemetry/exporter/otlp"
require "opentelemetry/instrumentation/all"

OpenTelemetry::SDK.configure do |c|
  c.service_name = "taskflow-api"
  c.service_version = ENV.fetch("APP_VERSION", "1.0.0")

  # OTLP エクスポーター（Jaeger, Zipkin, etc.）
  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
      OpenTelemetry::Exporter::OTLP::Exporter.new(
        endpoint: ENV.fetch("OTEL_EXPORTER_OTLP_ENDPOINT", "http://localhost:4318/v1/traces")
      )
    )
  )

  # 自動計装
  c.use_all({
    "OpenTelemetry::Instrumentation::Rails" => { enable_recognize_route: true },
    "OpenTelemetry::Instrumentation::ActiveRecord" => { db_statement: :include },
    "OpenTelemetry::Instrumentation::Redis" => {},
    "OpenTelemetry::Instrumentation::Sidekiq" => {},
    "OpenTelemetry::Instrumentation::Net::HTTP" => {}
  })
end
```

**app/services/concerns/traceable.rb:**
```ruby
# frozen_string_literal: true

module Traceable
  extend ActiveSupport::Concern

  included do
    class << self
      def call(...)
        tracer.in_span("#{name}.call") do |span|
          span.set_attribute("service.name", name)

          result = super

          span.set_attribute("service.success", result.success?)
          span.set_attribute("service.error", result.error.message) if result.failure?

          result
        end
      end

      private

      def tracer
        OpenTelemetry.tracer_provider.tracer(name, "1.0.0")
      end
    end
  end
end
```

---

## Step 6: ヘルスチェックエンドポイント拡張

**app/controllers/api/v1/health_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class HealthController < ApplicationController
      skip_before_action :authenticate!, only: [:show, :ready, :live]

      # /api/v1/health - 詳細ヘルスチェック
      def show
        health_status = HealthCheckService.call

        status = health_status.all_healthy? ? :ok : :service_unavailable

        render json: {
          status: health_status.status,
          timestamp: Time.current.iso8601,
          version: ENV.fetch("APP_VERSION", "unknown"),
          commit: ENV.fetch("GIT_COMMIT", "unknown"),
          checks: health_status.checks
        }, status: status
      end

      # /api/v1/health/ready - Kubernetes readiness probe
      def ready
        if HealthCheckService.ready?
          render json: { status: "ready" }, status: :ok
        else
          render json: { status: "not ready" }, status: :service_unavailable
        end
      end

      # /api/v1/health/live - Kubernetes liveness probe
      def live
        render json: { status: "alive" }, status: :ok
      end
    end
  end
end
```

**app/services/health_check_service.rb:**
```ruby
# frozen_string_literal: true

class HealthCheckService
  HealthStatus = Struct.new(:status, :checks, keyword_init: true) do
    def all_healthy?
      checks.values.all? { |check| check[:status] == "healthy" }
    end
  end

  class << self
    def call
      checks = {
        database: check_database,
        redis: check_redis,
        sidekiq: check_sidekiq,
        disk: check_disk_space,
        memory: check_memory
      }

      status = checks.values.all? { |c| c[:status] == "healthy" } ? "healthy" : "unhealthy"

      HealthStatus.new(status: status, checks: checks)
    end

    def ready?
      check_database[:status] == "healthy" && check_redis[:status] == "healthy"
    end

    private

    def check_database
      start_time = Process.clock_gettime(Process::CLOCK_MONOTONIC)
      ActiveRecord::Base.connection.execute("SELECT 1")
      latency = ((Process.clock_gettime(Process::CLOCK_MONOTONIC) - start_time) * 1000).round(2)

      {
        status: "healthy",
        latency_ms: latency,
        pool: {
          size: ActiveRecord::Base.connection_pool.size,
          connections: ActiveRecord::Base.connection_pool.connections.size,
          busy: ActiveRecord::Base.connection_pool.connections.count(&:in_use?)
        }
      }
    rescue StandardError => e
      { status: "unhealthy", error: e.message }
    end

    def check_redis
      start_time = Process.clock_gettime(Process::CLOCK_MONOTONIC)
      Redis.current.ping
      latency = ((Process.clock_gettime(Process::CLOCK_MONOTONIC) - start_time) * 1000).round(2)

      { status: "healthy", latency_ms: latency }
    rescue StandardError => e
      { status: "unhealthy", error: e.message }
    end

    def check_sidekiq
      stats = Sidekiq::Stats.new

      {
        status: "healthy",
        processed: stats.processed,
        failed: stats.failed,
        enqueued: stats.enqueued,
        scheduled: stats.scheduled_size,
        retries: stats.retry_size,
        dead: stats.dead_size,
        processes: stats.processes_size,
        workers: stats.workers_size
      }
    rescue StandardError => e
      { status: "unhealthy", error: e.message }
    end

    def check_disk_space
      stat = Sys::Filesystem.stat("/")
      available_percent = (stat.bytes_available.to_f / stat.bytes_total * 100).round(2)

      {
        status: available_percent > 10 ? "healthy" : "warning",
        available_percent: available_percent,
        available_gb: (stat.bytes_available / 1024**3).round(2)
      }
    rescue StandardError => e
      { status: "unknown", error: e.message }
    end

    def check_memory
      if File.exist?("/proc/meminfo")
        meminfo = File.read("/proc/meminfo")
        total = meminfo.match(/MemTotal:\s+(\d+)/)[1].to_i * 1024
        available = meminfo.match(/MemAvailable:\s+(\d+)/)[1].to_i * 1024
        used_percent = ((total - available).to_f / total * 100).round(2)

        {
          status: used_percent < 90 ? "healthy" : "warning",
          used_percent: used_percent,
          available_mb: (available / 1024**2).round(2)
        }
      else
        { status: "unknown", error: "Memory info not available" }
      end
    rescue StandardError => e
      { status: "unknown", error: e.message }
    end
  end
end
```

---

## Step 7: エラートラッキング（Sentry）

**Gemfile に追加:**
```ruby
gem "sentry-ruby"
gem "sentry-rails"
gem "sentry-sidekiq"
```

**config/initializers/sentry.rb:**
```ruby
# frozen_string_literal: true

Sentry.init do |config|
  config.dsn = ENV.fetch("SENTRY_DSN", nil)
  config.breadcrumbs_logger = [:active_support_logger, :http_logger]
  config.traces_sample_rate = ENV.fetch("SENTRY_TRACES_SAMPLE_RATE", 0.1).to_f
  config.profiles_sample_rate = ENV.fetch("SENTRY_PROFILES_SAMPLE_RATE", 0.1).to_f

  config.enabled_environments = %w[production staging]

  # PII 除外
  config.before_send = lambda do |event, hint|
    # パスワードなどの機密情報を除外
    event.extra&.delete(:password)
    event.extra&.delete(:authorization)

    # 特定のエラーを無視
    exception = hint[:exception]
    if exception.is_a?(ActiveRecord::RecordNotFound)
      return nil
    end

    event
  end

  # ユーザーコンテキスト
  config.set_user do
    if Current.user
      {
        id: Current.user.id,
        email: Current.user.email,
        organization_id: Current.organization&.id
      }
    end
  end

  # タグ
  config.set_tags(
    environment: Rails.env,
    service: "taskflow-api",
    version: ENV.fetch("APP_VERSION", "unknown")
  )
end
```

---

## Step 8: ダッシュボードとアラート

**Grafana ダッシュボード設定例:**
```json
{
  "dashboard": {
    "title": "TaskFlow API Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(rails_requests_total[5m])) by (status)",
            "legendFormat": "{{status}}"
          }
        ]
      },
      {
        "title": "Response Time (p95)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(rails_request_duration_seconds_bucket[5m])) by (le))",
            "legendFormat": "p95"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(rate(rails_requests_total{status=~\"5..\"}[5m])) / sum(rate(rails_requests_total[5m])) * 100",
            "legendFormat": "Error %"
          }
        ]
      },
      {
        "title": "Database Connection Pool",
        "type": "graph",
        "targets": [
          {
            "expr": "rails_db_pool_connections",
            "legendFormat": "{{state}}"
          }
        ]
      }
    ]
  }
}
```

**Prometheus アラートルール:**
```yaml
# prometheus/alerts/taskflow.yml
groups:
  - name: taskflow-api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(rails_requests_total{status=~"5.."}[5m]))
          / sum(rate(rails_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes"

      - alert: SlowResponseTime
        expr: |
          histogram_quantile(0.95,
            sum(rate(rails_request_duration_seconds_bucket[5m])) by (le)
          ) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Slow response time detected"
          description: "95th percentile response time is {{ $value | humanizeDuration }}"

      - alert: HighMemoryUsage
        expr: |
          (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 0.9
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage"
          description: "Memory usage is above 90%"

      - alert: DatabaseConnectionPoolExhausted
        expr: |
          rails_db_pool_connections{state="busy"} / rails_db_pool_connections{state="size"} > 0.8
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Database connection pool nearly exhausted"
          description: "{{ $value | humanizePercentage }} of connections are in use"

      - alert: SidekiqQueueBacklog
        expr: |
          sidekiq_enqueued_jobs > 10000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Sidekiq queue backlog"
          description: "{{ $value }} jobs are waiting in the queue"
```

---

## Step 9: フロントエンドログ/エラートラッキング

**src/lib/logger.ts:**
```typescript
import * as Sentry from "@sentry/react";

type LogLevel = "debug" | "info" | "warn" | "error";

interface LogEntry {
  level: LogLevel;
  message: string;
  context?: Record<string, unknown>;
  timestamp: string;
}

class FrontendLogger {
  private isDevelopment = import.meta.env.DEV;

  constructor() {
    this.initSentry();
  }

  private initSentry(): void {
    if (!this.isDevelopment) {
      Sentry.init({
        dsn: import.meta.env.VITE_SENTRY_DSN,
        environment: import.meta.env.VITE_APP_ENV || "production",
        tracesSampleRate: 0.1,
        replaysSessionSampleRate: 0.1,
        replaysOnErrorSampleRate: 1.0,
        integrations: [
          Sentry.browserTracingIntegration(),
          Sentry.replayIntegration(),
        ],
      });
    }
  }

  debug(message: string, context?: Record<string, unknown>): void {
    if (this.isDevelopment) {
      console.debug(this.formatLog("debug", message, context));
    }
  }

  info(message: string, context?: Record<string, unknown>): void {
    console.info(this.formatLog("info", message, context));
    Sentry.addBreadcrumb({
      category: "info",
      message,
      data: context,
      level: "info",
    });
  }

  warn(message: string, context?: Record<string, unknown>): void {
    console.warn(this.formatLog("warn", message, context));
    Sentry.addBreadcrumb({
      category: "warning",
      message,
      data: context,
      level: "warning",
    });
  }

  error(message: string, error?: Error, context?: Record<string, unknown>): void {
    console.error(this.formatLog("error", message, context), error);

    if (error) {
      Sentry.captureException(error, {
        extra: { message, ...context },
      });
    } else {
      Sentry.captureMessage(message, {
        level: "error",
        extra: context,
      });
    }
  }

  setUser(user: { id: string; email: string } | null): void {
    if (user) {
      Sentry.setUser({ id: user.id, email: user.email });
    } else {
      Sentry.setUser(null);
    }
  }

  private formatLog(
    level: LogLevel,
    message: string,
    context?: Record<string, unknown>
  ): LogEntry {
    return {
      level,
      message,
      context,
      timestamp: new Date().toISOString(),
    };
  }
}

export const logger = new FrontendLogger();
```

**src/components/ErrorBoundary.tsx:**
```tsx
import * as Sentry from "@sentry/react";
import { Component, type ReactNode } from "react";
import { logger } from "@/lib/logger";

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  eventId?: string;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo): void {
    logger.error("React Error Boundary caught an error", error, {
      componentStack: errorInfo.componentStack,
    });

    const eventId = Sentry.captureException(error, {
      extra: { componentStack: errorInfo.componentStack },
    });

    this.setState({ eventId });
  }

  handleReportClick = (): void => {
    if (this.state.eventId) {
      Sentry.showReportDialog({ eventId: this.state.eventId });
    }
  };

  render(): ReactNode {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="flex min-h-screen items-center justify-center">
            <div className="text-center">
              <h1 className="mb-4 text-2xl font-bold">
                申し訳ありません。エラーが発生しました。
              </h1>
              <p className="mb-4 text-gray-600">
                この問題は自動的に報告されました。
              </p>
              <div className="space-x-4">
                <button
                  onClick={() => window.location.reload()}
                  className="rounded bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
                >
                  ページを再読み込み
                </button>
                <button
                  onClick={this.handleReportClick}
                  className="rounded border border-gray-300 px-4 py-2 hover:bg-gray-50"
                >
                  詳細を報告
                </button>
              </div>
            </div>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

---

## まとめ

このレッスンでは以下を実装しました：

- **構造化ログ**: JSON フォーマットで検索・分析が容易
- **監査ログ**: コンプライアンス対応の操作履歴記録
- **メトリクス**: Prometheus によるパフォーマンス可視化
- **分散トレーシング**: OpenTelemetry によるリクエスト追跡
- **エラートラッキング**: Sentry による問題の早期発見
- **アラート**: 異常検知と通知設定

---

## チャレンジ課題

1. **カスタムメトリクス**: ビジネス KPI をメトリクスとして収集してください

2. **ログ集約**: Elasticsearch + Kibana でログ検索システムを構築してください

3. **SLO ダッシュボード**: 可用性・レイテンシの SLO 監視画面を作成してください

---

## 次のレッスン

[Lesson 14: キャッシング戦略](./lesson-14.md)

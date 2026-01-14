# Lesson 15: パフォーマンス最適化

## このレッスンで学ぶこと

- N+1 クエリの検出と解決
- データベースインデックス戦略
- バックグラウンドジョブの活用
- フロントエンドパフォーマンス最適化
- バンドルサイズの最適化
- Core Web Vitals の改善

## なぜパフォーマンス最適化が重要なのか

パフォーマンスはユーザー体験とビジネス成果に直結します：

- **コンバージョン率**: 読み込み時間1秒の遅延で7%低下
- **SEO**: Core Web Vitals は検索ランキング要因
- **リソースコスト**: 効率的なシステムは運用コスト削減

## 前提条件

- Lesson 14 が完了していること

---

## Step 1: N+1 クエリの検出

**Gemfile に追加:**
```ruby
group :development, :test do
  gem "bullet"
  gem "prosopite"
end
```

**config/environments/development.rb:**
```ruby
# frozen_string_literal: true

Rails.application.configure do
  # Bullet の設定
  config.after_initialize do
    Bullet.enable = true
    Bullet.alert = true
    Bullet.bullet_logger = true
    Bullet.console = true
    Bullet.rails_logger = true
    Bullet.add_footer = true

    # Slack 通知（オプション）
    # Bullet.slack = {
    #   webhook_url: ENV["BULLET_SLACK_WEBHOOK"],
    #   channel: "#alerts",
    #   username: "Bullet"
    # }
  end

  # Prosopite（より詳細な N+1 検出）
  config.after_initialize do
    Prosopite.rails_logger = true
    Prosopite.raise = Rails.env.test?
  end
end
```

**spec/support/prosopite.rb:**
```ruby
# frozen_string_literal: true

RSpec.configure do |config|
  config.before(:each) do
    Prosopite.scan
  end

  config.after(:each) do
    Prosopite.finish
  end
end
```

---

## Step 2: クエリ最適化

**app/repositories/concerns/query_optimization.rb:**
```ruby
# frozen_string_literal: true

module QueryOptimization
  extend ActiveSupport::Concern

  class_methods do
    # 適切なイージーローディング
    def with_associations(*associations)
      includes(*associations)
    end

    # 必要なカラムのみ選択
    def select_essential(*columns)
      select(columns.flatten)
    end

    # バッチ処理
    def find_each_optimized(batch_size: 1000, &block)
      find_each(batch_size: batch_size, &block)
    end

    # カウントクエリの最適化
    def size
      if loaded?
        length
      else
        count
      end
    end
  end

  included do
    scope :recent, ->(limit = 10) { order(created_at: :desc).limit(limit) }
    scope :with_counts, -> {
      select("#{table_name}.*")
        .left_joins(:tasks)
        .group("#{table_name}.id")
        .select("COUNT(tasks.id) as tasks_count")
    }
  end
end
```

**app/repositories/project_repository.rb:**
```ruby
# frozen_string_literal: true

class ProjectRepository
  class << self
    # 最適化されたリスト取得
    def list_optimized(organization:, page: 1, per_page: 25, **filters)
      scope = Project
              .where(organization: organization)
              .includes(:owner, :memberships)
              .with_attached_cover_image
              .select_essential_columns

      scope = apply_filters(scope, filters)
      scope = apply_sorting(scope, filters[:sort])

      paginate(scope, page: page, per_page: per_page)
    end

    # サブクエリを使った効率的なカウント
    def with_task_counts(scope)
      task_counts = Task.where(project_id: scope.select(:id))
                       .group(:project_id)
                       .count

      scope.map do |project|
        project.define_singleton_method(:tasks_count) do
          task_counts[id] || 0
        end
        project
      end
    end

    private

    def select_essential_columns
      Project.select(:id, :name, :description, :status, :owner_id,
                     :organization_id, :created_at, :updated_at)
    end

    def apply_filters(scope, filters)
      scope = scope.where(status: filters[:status]) if filters[:status].present?
      scope = scope.search(filters[:q]) if filters[:q].present?
      scope = scope.where("created_at >= ?", filters[:from]) if filters[:from].present?
      scope
    end

    def apply_sorting(scope, sort)
      case sort
      when "name"
        scope.order(:name)
      when "-name"
        scope.order(name: :desc)
      when "created_at"
        scope.order(:created_at)
      else
        scope.order(updated_at: :desc)
      end
    end
  end
end
```

---

## Step 3: データベースインデックス戦略

**db/migrate/XXXXXX_add_performance_indexes.rb:**
```ruby
# frozen_string_literal: true

class AddPerformanceIndexes < ActiveRecord::Migration[7.1]
  disable_ddl_transaction!

  def change
    # 複合インデックス（組織内のプロジェクト検索）
    add_index :projects, [:organization_id, :status, :created_at],
              algorithm: :concurrently,
              name: "idx_projects_org_status_created"

    # 部分インデックス（アクティブなプロジェクトのみ）
    add_index :projects, :organization_id,
              where: "status = 'active'",
              algorithm: :concurrently,
              name: "idx_projects_active_by_org"

    # タスクの複合インデックス
    add_index :tasks, [:project_id, :status, :due_date],
              algorithm: :concurrently,
              name: "idx_tasks_project_status_due"

    # 期限切れタスク用インデックス
    add_index :tasks, :due_date,
              where: "status != 'completed' AND due_date IS NOT NULL",
              algorithm: :concurrently,
              name: "idx_tasks_overdue"

    # 全文検索用 GIN インデックス
    add_index :projects, :name,
              using: :gin,
              opclass: :gin_trgm_ops,
              algorithm: :concurrently,
              name: "idx_projects_name_trgm"

    add_index :tasks, :title,
              using: :gin,
              opclass: :gin_trgm_ops,
              algorithm: :concurrently,
              name: "idx_tasks_title_trgm"

    # カバリングインデックス（特定クエリの完全なインデックスカバー）
    add_index :users, [:email, :id, :name, :role],
              algorithm: :concurrently,
              name: "idx_users_covering_auth"
  end
end
```

**config/initializers/database_analyzer.rb:**
```ruby
# frozen_string_literal: true

# 遅いクエリの記録（開発環境）
if Rails.env.development?
  ActiveSupport::Notifications.subscribe("sql.active_record") do |*args|
    event = ActiveSupport::Notifications::Event.new(*args)

    if event.duration > 100 # 100ms 以上
      Rails.logger.warn(
        "Slow Query (#{event.duration.round(2)}ms): #{event.payload[:sql]}"
      )
    end
  end
end
```

---

## Step 4: バックグラウンドジョブ

**Gemfile に追加:**
```ruby
gem "sidekiq"
gem "sidekiq-scheduler"
gem "sidekiq-unique-jobs"
```

**config/sidekiq.yml:**
```yaml
:concurrency: <%= ENV.fetch("SIDEKIQ_CONCURRENCY", 10) %>
:timeout: 25
:poll_interval: 2

:queues:
  - [critical, 6]
  - [high, 4]
  - [default, 3]
  - [low, 1]
  - [mailers, 2]

:scheduler:
  :schedule:
    cleanup_expired_sessions:
      cron: "0 */6 * * *"
      class: CleanupExpiredSessionsJob
      queue: low

    send_task_reminders:
      cron: "0 9 * * *"
      class: SendTaskRemindersJob
      queue: default

    generate_reports:
      cron: "0 1 * * *"
      class: GenerateReportsJob
      queue: low

    cache_warmup:
      cron: "*/30 * * * *"
      class: CacheWarmupJob
      queue: low
```

**app/jobs/application_job.rb:**
```ruby
# frozen_string_literal: true

class ApplicationJob < ActiveJob::Base
  include Sidekiq::Job

  # 自動リトライ設定
  retry_on StandardError, wait: :polynomially_longer, attempts: 5

  # 特定のエラーはリトライしない
  discard_on ActiveRecord::RecordNotFound
  discard_on ActionController::RoutingError

  # ジョブ実行のタイムアウト
  sidekiq_options timeout: 5.minutes

  around_perform :with_context

  private

  def with_context
    Current.user = nil
    yield
  ensure
    Current.reset
  end
end
```

**app/jobs/heavy_computation_job.rb:**
```ruby
# frozen_string_literal: true

class HeavyComputationJob < ApplicationJob
  queue_as :low
  sidekiq_options unique: :until_executed, lock_ttl: 1.hour

  def perform(organization_id, report_type)
    organization = Organization.find(organization_id)

    result = case report_type
             when "monthly_summary"
               generate_monthly_summary(organization)
             when "user_activity"
               generate_user_activity_report(organization)
             when "task_analytics"
               generate_task_analytics(organization)
             end

    # 結果を保存
    Report.create!(
      organization: organization,
      report_type: report_type,
      data: result,
      generated_at: Time.current
    )

    # Webhook 通知
    notify_completion(organization, report_type)
  end

  private

  def generate_monthly_summary(organization)
    {
      projects_created: organization.projects.where(
        "created_at >= ?", 1.month.ago
      ).count,
      tasks_completed: organization.tasks.where(
        status: "completed",
        completed_at: 1.month.ago..Time.current
      ).count,
      active_users: organization.users.where(
        "last_activity_at >= ?", 1.month.ago
      ).count
    }
  end

  def notify_completion(organization, report_type)
    WebhookService.notify(
      organization: organization,
      event: "report.generated",
      payload: { report_type: report_type }
    )
  end
end
```

---

## Step 5: 重い処理の非同期化

**app/services/async_operation.rb:**
```ruby
# frozen_string_literal: true

class AsyncOperation
  include Sidekiq::Job

  class << self
    def perform_async(operation_name, *args)
      job_id = super
      OperationStatus.create!(
        job_id: job_id,
        operation: operation_name,
        status: "pending",
        args: args
      )
      job_id
    end

    def status(job_id)
      OperationStatus.find_by(job_id: job_id)
    end
  end

  def perform(operation_name, *args)
    status = OperationStatus.find_by!(job_id: jid)
    status.update!(status: "processing", started_at: Time.current)

    result = execute_operation(operation_name, args)

    status.update!(
      status: "completed",
      result: result,
      completed_at: Time.current
    )
  rescue StandardError => e
    status&.update!(
      status: "failed",
      error: e.message,
      completed_at: Time.current
    )
    raise
  end

  private

  def execute_operation(name, args)
    case name
    when "bulk_import"
      BulkImportService.call(*args)
    when "export_data"
      ExportDataService.call(*args)
    when "send_notifications"
      BulkNotificationService.call(*args)
    else
      raise ArgumentError, "Unknown operation: #{name}"
    end
  end
end
```

---

## Step 6: フロントエンドパフォーマンス最適化

**vite.config.ts:**
```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";
import { compression } from "vite-plugin-compression2";

export default defineConfig({
  plugins: [
    react(),
    // Gzip/Brotli 圧縮
    compression({
      algorithm: "gzip",
      include: /\.(js|css|html|svg|json)$/,
    }),
    compression({
      algorithm: "brotliCompress",
      include: /\.(js|css|html|svg|json)$/,
    }),
    // バンドル分析（開発時のみ）
    process.env.ANALYZE &&
      visualizer({
        open: true,
        gzipSize: true,
        brotliSize: true,
      }),
  ].filter(Boolean),

  build: {
    // ターゲット
    target: "es2020",

    // ソースマップ（本番では無効）
    sourcemap: process.env.NODE_ENV !== "production",

    // チャンク分割
    rollupOptions: {
      output: {
        manualChunks: {
          // React 関連
          react: ["react", "react-dom", "react-router-dom"],
          // 状態管理
          state: ["@tanstack/react-query", "zustand"],
          // UI ライブラリ
          ui: ["@radix-ui/react-dialog", "@radix-ui/react-dropdown-menu"],
          // ユーティリティ
          utils: ["date-fns", "lodash-es", "zod"],
          // エディタ（重いので分離）
          editor: ["@tiptap/react", "@tiptap/starter-kit"],
        },
      },
    },

    // チャンクサイズ警告
    chunkSizeWarningLimit: 500,
  },

  // 依存関係の事前バンドル
  optimizeDeps: {
    include: ["react", "react-dom", "react-router-dom", "@tanstack/react-query"],
  },
});
```

---

## Step 7: コード分割とレイジーローディング

**src/routes/index.tsx:**
```tsx
import { lazy, Suspense } from "react";
import { Routes, Route } from "react-router-dom";
import { LoadingSpinner } from "@/components/ui/LoadingSpinner";
import { ProtectedRoute } from "@/components/auth/ProtectedRoute";

// レイジーローディング
const Dashboard = lazy(() => import("@/pages/Dashboard"));
const ProjectList = lazy(() => import("@/pages/projects/ProjectList"));
const ProjectDetail = lazy(() => import("@/pages/projects/ProjectDetail"));
const TaskBoard = lazy(() => import("@/pages/tasks/TaskBoard"));
const Settings = lazy(() => import("@/pages/settings/Settings"));
const Reports = lazy(() => import("@/pages/reports/Reports"));

// プリロード用
export const preloadRoutes = {
  dashboard: () => import("@/pages/Dashboard"),
  projects: () => import("@/pages/projects/ProjectList"),
  projectDetail: () => import("@/pages/projects/ProjectDetail"),
};

export function AppRoutes() {
  return (
    <Suspense
      fallback={
        <div className="flex h-screen items-center justify-center">
          <LoadingSpinner size="lg" />
        </div>
      }
    >
      <Routes>
        <Route element={<ProtectedRoute />}>
          <Route path="/" element={<Dashboard />} />
          <Route path="/projects" element={<ProjectList />} />
          <Route path="/projects/:id" element={<ProjectDetail />} />
          <Route path="/projects/:id/board" element={<TaskBoard />} />
          <Route path="/settings/*" element={<Settings />} />
          <Route path="/reports" element={<Reports />} />
        </Route>
      </Routes>
    </Suspense>
  );
}
```

**src/components/ProjectCard.tsx:**
```tsx
import { Link } from "react-router-dom";
import { memo, useCallback } from "react";
import { preloadRoutes } from "@/routes";
import type { Project } from "@/types";

interface ProjectCardProps {
  project: Project;
}

// メモ化でリレンダリング防止
export const ProjectCard = memo(function ProjectCard({
  project,
}: ProjectCardProps) {
  // ホバー時にプリロード
  const handleMouseEnter = useCallback(() => {
    preloadRoutes.projectDetail();
  }, []);

  return (
    <Link
      to={`/projects/${project.id}`}
      onMouseEnter={handleMouseEnter}
      className="block rounded-lg border p-4 transition hover:shadow-md"
    >
      <h3 className="font-medium">{project.name}</h3>
      <p className="mt-1 text-sm text-gray-500">{project.description}</p>
      <div className="mt-2 flex items-center gap-2">
        <span className="text-xs text-gray-400">
          {project.tasksCount} tasks
        </span>
        <span className="text-xs text-gray-400">{project.progress}%</span>
      </div>
    </Link>
  );
});
```

---

## Step 8: 画像最適化

**src/components/OptimizedImage.tsx:**
```tsx
import { useState, useEffect, useRef } from "react";

interface OptimizedImageProps {
  src: string;
  alt: string;
  width: number;
  height: number;
  className?: string;
  priority?: boolean;
}

export function OptimizedImage({
  src,
  alt,
  width,
  height,
  className,
  priority = false,
}: OptimizedImageProps) {
  const [isLoaded, setIsLoaded] = useState(false);
  const [isInView, setIsInView] = useState(priority);
  const imgRef = useRef<HTMLImageElement>(null);

  // Intersection Observer でレイジーロード
  useEffect(() => {
    if (priority) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsInView(true);
          observer.disconnect();
        }
      },
      { rootMargin: "50px" }
    );

    if (imgRef.current) {
      observer.observe(imgRef.current);
    }

    return () => observer.disconnect();
  }, [priority]);

  // srcset の生成（複数サイズ）
  const srcSet = [1, 2, 3]
    .map((dpr) => {
      const w = width * dpr;
      return `${src}?w=${w}&q=80 ${dpr}x`;
    })
    .join(", ");

  return (
    <div
      ref={imgRef}
      className={`relative overflow-hidden ${className}`}
      style={{ aspectRatio: `${width}/${height}` }}
    >
      {/* プレースホルダー */}
      {!isLoaded && (
        <div className="absolute inset-0 animate-pulse bg-gray-200" />
      )}

      {isInView && (
        <img
          src={`${src}?w=${width}&q=80`}
          srcSet={srcSet}
          alt={alt}
          width={width}
          height={height}
          loading={priority ? "eager" : "lazy"}
          decoding="async"
          onLoad={() => setIsLoaded(true)}
          className={`h-full w-full object-cover transition-opacity duration-300 ${
            isLoaded ? "opacity-100" : "opacity-0"
          }`}
        />
      )}
    </div>
  );
}
```

---

## Step 9: Core Web Vitals の最適化

**src/lib/webVitals.ts:**
```typescript
import { onCLS, onFCP, onFID, onLCP, onTTFB, Metric } from "web-vitals";

type ReportHandler = (metric: Metric) => void;

export function reportWebVitals(onReport: ReportHandler): void {
  onCLS(onReport);
  onFCP(onReport);
  onFID(onReport);
  onLCP(onReport);
  onTTFB(onReport);
}

// 分析サービスへの送信
export function sendToAnalytics(metric: Metric): void {
  const body = {
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    delta: metric.delta,
    id: metric.id,
    navigationType: metric.navigationType,
    url: window.location.href,
    userAgent: navigator.userAgent,
  };

  // Beacon API で送信（ページ離脱時も確実に送信）
  if (navigator.sendBeacon) {
    navigator.sendBeacon("/api/analytics/vitals", JSON.stringify(body));
  } else {
    fetch("/api/analytics/vitals", {
      method: "POST",
      body: JSON.stringify(body),
      headers: { "Content-Type": "application/json" },
      keepalive: true,
    });
  }
}

// 使用例
// reportWebVitals(sendToAnalytics);
```

**src/main.tsx:**
```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { reportWebVitals, sendToAnalytics } from "@/lib/webVitals";
import App from "./App";
import "./index.css";

const container = document.getElementById("root")!;
const root = createRoot(container);

root.render(
  <StrictMode>
    <App />
  </StrictMode>
);

// Web Vitals のレポート
if (import.meta.env.PROD) {
  reportWebVitals(sendToAnalytics);
}
```

---

## Step 10: パフォーマンスモニタリング

**app/controllers/api/v1/analytics_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class AnalyticsController < ApplicationController
      skip_before_action :authenticate!, only: [:vitals]

      def vitals
        # Web Vitals データを記録
        WebVitalsJob.perform_later(
          name: params[:name],
          value: params[:value],
          rating: params[:rating],
          url: params[:url],
          user_agent: request.user_agent,
          ip: request.remote_ip
        )

        head :no_content
      end
    end
  end
end
```

---

## まとめ

このレッスンでは以下を実装しました：

- **N+1 クエリ検出**: Bullet と Prosopite による自動検出
- **クエリ最適化**: イージーローディング、インデックス戦略
- **バックグラウンドジョブ**: Sidekiq による非同期処理
- **フロントエンド最適化**: コード分割、レイジーロード
- **画像最適化**: レスポンシブ画像、遅延読み込み
- **Core Web Vitals**: LCP、FID、CLS の最適化

---

## チャレンジ課題

1. **クエリ分析ダッシュボード**: 遅いクエリを可視化するダッシュボードを作成してください

2. **プログレッシブ画像読み込み**: ぼかしプレースホルダーから高解像度への段階的読み込みを実装してください

3. **パフォーマンスバジェット**: CI でバンドルサイズを監視するシステムを構築してください

---

## 次のレッスン

[Lesson 16: Docker コンテナ化](./lesson-16.md)

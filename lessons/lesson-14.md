# Lesson 14: キャッシング戦略

## このレッスンで学ぶこと

- Redis キャッシュの設計と実装
- ActiveRecord クエリキャッシュ
- Fragment キャッシュとロシアンドールキャッシュ
- HTTP キャッシュヘッダー
- CDN キャッシュの活用
- キャッシュ無効化戦略

## なぜキャッシングが重要なのか

適切なキャッシング戦略は、アプリケーションのパフォーマンスとスケーラビリティに直接影響します：

- **レスポンス時間の短縮**: データベースアクセスの削減
- **スケーラビリティ**: バックエンドの負荷軽減
- **コスト最適化**: インフラリソースの効率的な利用

## 前提条件

- Lesson 13 が完了していること
- Redis がインストールされていること

---

## Step 1: Redis キャッシュの設定

**config/environments/production.rb:**
```ruby
# frozen_string_literal: true

Rails.application.configure do
  # Redis キャッシュストア
  config.cache_store = :redis_cache_store, {
    url: ENV.fetch("REDIS_URL", "redis://localhost:6379/0"),
    namespace: "taskflow:cache",
    expires_in: 1.hour,
    race_condition_ttl: 10.seconds,
    error_handler: lambda { |method:, returning:, exception:|
      Rails.logger.error(
        "Redis cache error: #{exception.message}",
        method: method,
        returning: returning
      )
      Sentry.capture_exception(exception) if defined?(Sentry)
    },
    pool: {
      size: ENV.fetch("RAILS_MAX_THREADS", 5).to_i,
      timeout: 5
    }
  }

  # セッションストア
  config.session_store :redis_store,
                       servers: [ENV.fetch("REDIS_URL", "redis://localhost:6379/1")],
                       expire_after: 1.day,
                       key: "_taskflow_session",
                       threadsafe: true
end
```

**config/initializers/redis.rb:**
```ruby
# frozen_string_literal: true

require "connection_pool"

REDIS_POOL = ConnectionPool.new(size: ENV.fetch("REDIS_POOL_SIZE", 10).to_i, timeout: 5) do
  Redis.new(
    url: ENV.fetch("REDIS_URL", "redis://localhost:6379/0"),
    reconnect_attempts: 3,
    reconnect_delay: 0.5,
    reconnect_delay_max: 5.0
  )
end

# Helper method
module RedisHelper
  def with_redis(&block)
    REDIS_POOL.with(&block)
  end
end
```

---

## Step 2: キャッシュサービスの実装

**app/services/cache_service.rb:**
```ruby
# frozen_string_literal: true

class CacheService
  include RedisHelper

  # キャッシュキープレフィックス
  PREFIX = "taskflow"

  class << self
    # シンプルなキャッシュ読み書き
    def fetch(key, expires_in: 1.hour, &block)
      Rails.cache.fetch(build_key(key), expires_in: expires_in, &block)
    end

    # 存在チェック
    def exist?(key)
      Rails.cache.exist?(build_key(key))
    end

    # 削除
    def delete(key)
      Rails.cache.delete(build_key(key))
    end

    # パターンマッチで一括削除
    def delete_matched(pattern)
      Rails.cache.delete_matched("#{PREFIX}:#{pattern}")
    end

    # 複数キー一括取得
    def fetch_multi(*keys, expires_in: 1.hour, &block)
      built_keys = keys.map { |k| build_key(k) }
      Rails.cache.fetch_multi(*built_keys, expires_in: expires_in, &block)
    end

    # カウンター
    def increment(key, amount = 1, expires_in: nil)
      new.with_redis do |redis|
        full_key = build_key(key)
        result = redis.incrby(full_key, amount)
        redis.expire(full_key, expires_in.to_i) if expires_in
        result
      end
    end

    def decrement(key, amount = 1)
      new.with_redis do |redis|
        redis.decrby(build_key(key), amount)
      end
    end

    private

    def build_key(key)
      "#{PREFIX}:#{key}"
    end
  end
end
```

---

## Step 3: モデルレベルのキャッシュ

**app/models/concerns/cacheable.rb:**
```ruby
# frozen_string_literal: true

module Cacheable
  extend ActiveSupport::Concern

  included do
    after_commit :invalidate_cache
  end

  class_methods do
    def cache_key_for_collection(scope = all)
      count = scope.count
      max_updated_at = scope.maximum(:updated_at)&.utc&.to_fs(:usec)
      "#{model_name.cache_key}/collection/#{count}-#{max_updated_at}"
    end

    def cached_find(id, expires_in: 1.hour)
      CacheService.fetch("#{model_name.cache_key}/#{id}", expires_in: expires_in) do
        find_by(id: id)
      end
    end

    def cached_count(scope_name = :all, expires_in: 5.minutes)
      CacheService.fetch("#{model_name.cache_key}/count/#{scope_name}", expires_in: expires_in) do
        public_send(scope_name).count
      end
    end
  end

  def cache_key_with_version
    "#{model_name.cache_key}/#{id}-#{updated_at.utc.to_fs(:usec)}"
  end

  private

  def invalidate_cache
    CacheService.delete("#{model_name.cache_key}/#{id}")
    invalidate_related_caches
  end

  def invalidate_related_caches
    # サブクラスでオーバーライド
  end
end
```

**app/models/project.rb:**
```ruby
# frozen_string_literal: true

class Project < ApplicationRecord
  include Cacheable

  belongs_to :organization
  belongs_to :owner, class_name: "User"
  has_many :tasks, dependent: :destroy
  has_many :memberships, as: :memberable

  # キャッシュされたタスク数
  def cached_tasks_count
    CacheService.fetch("projects/#{id}/tasks_count", expires_in: 10.minutes) do
      tasks.count
    end
  end

  # キャッシュされた完了タスク数
  def cached_completed_tasks_count
    CacheService.fetch("projects/#{id}/completed_tasks_count", expires_in: 10.minutes) do
      tasks.completed.count
    end
  end

  # 進捗率（キャッシュ）
  def cached_progress
    total = cached_tasks_count
    return 0 if total.zero?

    ((cached_completed_tasks_count.to_f / total) * 100).round(1)
  end

  private

  def invalidate_related_caches
    CacheService.delete("organizations/#{organization_id}/projects_count")
    CacheService.delete_matched("projects/#{id}/*")
  end
end
```

---

## Step 4: クエリキャッシュとイージーローディング

**app/repositories/project_repository.rb:**
```ruby
# frozen_string_literal: true

class ProjectRepository
  class << self
    # リスト取得（キャッシュ対応）
    def list_for_organization(organization, page: 1, per_page: 25, status: nil)
      cache_key = [
        "orgs/#{organization.id}/projects",
        "page:#{page}",
        "per:#{per_page}",
        "status:#{status || 'all'}",
        "v:#{organization.projects.maximum(:updated_at)&.to_i}"
      ].join("/")

      CacheService.fetch(cache_key, expires_in: 5.minutes) do
        scope = organization.projects
                           .includes(:owner, :memberships)
                           .with_attached_cover_image

        scope = scope.where(status: status) if status.present?

        Pagy.new(scope.count, page: page, limit: per_page).then do |pagy|
          {
            projects: scope.order(updated_at: :desc)
                          .offset(pagy.offset)
                          .limit(pagy.limit)
                          .to_a,
            pagination: {
              current_page: pagy.page,
              total_pages: pagy.pages,
              total_count: pagy.count
            }
          }
        end
      end
    end

    # 詳細取得（キャッシュ対応）
    def find_with_details(id)
      CacheService.fetch("projects/#{id}/details", expires_in: 10.minutes) do
        Project.includes(
          :owner,
          :organization,
          tasks: [:assignee],
          memberships: [:user]
        ).find_by(id: id)
      end
    end

    # 統計情報（キャッシュ対応）
    def statistics(project)
      CacheService.fetch("projects/#{project.id}/stats", expires_in: 5.minutes) do
        {
          total_tasks: project.tasks.count,
          completed_tasks: project.tasks.completed.count,
          overdue_tasks: project.tasks.overdue.count,
          tasks_by_priority: project.tasks.group(:priority).count,
          tasks_by_status: project.tasks.group(:status).count,
          recent_activity: project.tasks.order(updated_at: :desc).limit(10)
        }
      end
    end
  end
end
```

---

## Step 5: HTTP キャッシュヘッダー

**app/controllers/concerns/http_caching.rb:**
```ruby
# frozen_string_literal: true

module HttpCaching
  extend ActiveSupport::Concern

  included do
    before_action :set_cache_headers
  end

  private

  def set_cache_headers
    # デフォルトはキャッシュ無効
    response.headers["Cache-Control"] = "no-store, no-cache, must-revalidate"
    response.headers["Pragma"] = "no-cache"
    response.headers["Expires"] = "0"
  end

  # 公開キャッシュ可能なレスポンス
  def cache_public(max_age: 5.minutes)
    expires_in max_age, public: true, stale_while_revalidate: 1.minute
  end

  # プライベートキャッシュ
  def cache_private(max_age: 1.minute)
    expires_in max_age, private: true
  end

  # ETag ベースの条件付きリクエスト
  def fresh_when_resource(resource, **options)
    fresh_when(
      resource,
      last_modified: resource.updated_at,
      etag: resource_etag(resource),
      **options
    )
  end

  # コレクションの条件付きリクエスト
  def fresh_when_collection(collection, **options)
    return if collection.empty?

    max_updated = collection.map(&:updated_at).max
    etag = Digest::MD5.hexdigest(collection.map(&:cache_key_with_version).join)

    fresh_when(
      etag: etag,
      last_modified: max_updated,
      **options
    )
  end

  def resource_etag(resource)
    Digest::MD5.hexdigest([
      resource.cache_key_with_version,
      current_user&.id,
      I18n.locale
    ].compact.join("/"))
  end
end
```

**app/controllers/api/v1/projects_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class ProjectsController < BaseController
      include HttpCaching

      def index
        projects = ProjectRepository.list_for_organization(
          current_organization,
          page: params[:page],
          per_page: params[:per_page],
          status: params[:status]
        )

        # ETag でキャッシュ検証
        if stale?(etag: collection_etag(projects[:projects]))
          cache_private(max_age: 1.minute)
          render_success(
            ProjectSerializer.render_as_hash(projects[:projects], view: :list),
            meta: projects[:pagination]
          )
        end
      end

      def show
        project = ProjectRepository.find_with_details(params[:id])
        authorize project

        # 条件付きリクエスト
        if stale?(project, last_modified: project.updated_at)
          cache_private(max_age: 5.minutes)
          render_success(ProjectSerializer.render_as_hash(project, view: :detail))
        end
      end

      private

      def collection_etag(projects)
        Digest::MD5.hexdigest(
          projects.map(&:cache_key_with_version).join + current_user.id.to_s
        )
      end
    end
  end
end
```

---

## Step 6: Fragment キャッシュ（シリアライザ）

**app/serializers/project_serializer.rb:**
```ruby
# frozen_string_literal: true

class ProjectSerializer < BaseSerializer
  identifier :id
  fields :name, :description, :status, :created_at, :updated_at

  association :owner, blueprint: UserSerializer

  field :tasks_count do |project|
    project.cached_tasks_count
  end

  field :progress do |project|
    project.cached_progress
  end

  # キャッシュされたシリアライズ
  def self.cached_render(project, view: :default)
    cache_key = "serializers/project/#{project.cache_key_with_version}/#{view}"

    CacheService.fetch(cache_key, expires_in: 10.minutes) do
      render_as_hash(project, view: view)
    end
  end

  def self.cached_render_collection(projects, view: :list)
    return [] if projects.empty?

    cache_key = "serializers/projects/#{Project.cache_key_for_collection(projects)}/#{view}"

    CacheService.fetch(cache_key, expires_in: 5.minutes) do
      render_as_hash(projects, view: view)
    end
  end
end
```

---

## Step 7: キャッシュウォーミング

**app/jobs/cache_warmup_job.rb:**
```ruby
# frozen_string_literal: true

class CacheWarmupJob < ApplicationJob
  queue_as :low_priority

  def perform(resource_type, resource_id = nil)
    case resource_type
    when "organization"
      warm_organization_cache(resource_id)
    when "project"
      warm_project_cache(resource_id)
    when "dashboard"
      warm_dashboard_caches
    end
  end

  private

  def warm_organization_cache(org_id)
    org = Organization.find(org_id)

    # プロジェクト一覧
    ProjectRepository.list_for_organization(org)

    # 統計情報
    OrganizationStatsService.call(org)

    # 最近のアクティビティ
    ActivityFeedService.recent_for_organization(org)
  end

  def warm_project_cache(project_id)
    project = Project.find(project_id)

    # 詳細情報
    ProjectRepository.find_with_details(project_id)

    # 統計情報
    ProjectRepository.statistics(project)

    # タスク一覧
    TaskRepository.list_for_project(project)
  end

  def warm_dashboard_caches
    Organization.active.find_each do |org|
      CacheWarmupJob.perform_later("organization", org.id)
    end
  end
end
```

**app/models/concerns/cache_warmable.rb:**
```ruby
# frozen_string_literal: true

module CacheWarmable
  extend ActiveSupport::Concern

  included do
    after_commit :schedule_cache_warmup, on: [:create, :update]
  end

  private

  def schedule_cache_warmup
    CacheWarmupJob.perform_later(
      self.class.name.underscore,
      id
    )
  end
end
```

---

## Step 8: フロントエンドキャッシュ（TanStack Query）

**src/lib/queryClient.ts:**
```typescript
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // データの鮮度（この時間内は再フェッチしない）
      staleTime: 1000 * 60 * 5, // 5分

      // キャッシュ保持時間
      gcTime: 1000 * 60 * 30, // 30分

      // 再試行設定
      retry: (failureCount, error: any) => {
        // 認証エラーは再試行しない
        if (error?.response?.status === 401) return false;
        // 404 は再試行しない
        if (error?.response?.status === 404) return false;
        // 3回まで再試行
        return failureCount < 3;
      },

      // ウィンドウフォーカス時の再フェッチ
      refetchOnWindowFocus: true,

      // ネットワーク再接続時の再フェッチ
      refetchOnReconnect: true,
    },
    mutations: {
      retry: false,
    },
  },
});
```

**src/features/projects/hooks/useProjects.ts:**
```typescript
import { useQuery, useQueryClient, useMutation } from "@tanstack/react-query";
import { projectApi, type Project, type ProjectsResponse } from "@/api/projects";

// Query Keys Factory
export const projectKeys = {
  all: ["projects"] as const,
  lists: () => [...projectKeys.all, "list"] as const,
  list: (filters: Record<string, unknown>) =>
    [...projectKeys.lists(), filters] as const,
  details: () => [...projectKeys.all, "detail"] as const,
  detail: (id: number) => [...projectKeys.details(), id] as const,
  stats: (id: number) => [...projectKeys.detail(id), "stats"] as const,
};

interface UseProjectsOptions {
  page?: number;
  perPage?: number;
  status?: string;
  enabled?: boolean;
}

export function useProjects(options: UseProjectsOptions = {}) {
  const { page = 1, perPage = 25, status, enabled = true } = options;

  return useQuery({
    queryKey: projectKeys.list({ page, perPage, status }),
    queryFn: () => projectApi.list({ page, perPage, status }),
    enabled,
    // リスト表示では短めの staleTime
    staleTime: 1000 * 60 * 2, // 2分
    // プレースホルダーデータ（ローディング中に前のデータを表示）
    placeholderData: (previousData) => previousData,
  });
}

export function useProject(id: number, options: { enabled?: boolean } = {}) {
  const queryClient = useQueryClient();

  return useQuery({
    queryKey: projectKeys.detail(id),
    queryFn: () => projectApi.get(id),
    enabled: options.enabled !== false && !!id,
    // 詳細ページでは長めの staleTime
    staleTime: 1000 * 60 * 10, // 10分
    // 初期データとしてリストのキャッシュから取得
    initialData: () => {
      const cachedLists = queryClient.getQueriesData<ProjectsResponse>({
        queryKey: projectKeys.lists(),
      });

      for (const [, data] of cachedLists) {
        const project = data?.data.find((p) => p.id === id);
        if (project) return { data: project };
      }
      return undefined;
    },
  });
}

// プリフェッチ
export function usePrefetchProject() {
  const queryClient = useQueryClient();

  return (id: number) => {
    queryClient.prefetchQuery({
      queryKey: projectKeys.detail(id),
      queryFn: () => projectApi.get(id),
      staleTime: 1000 * 60 * 5,
    });
  };
}

// 楽観的更新
export function useUpdateProject() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({
      id,
      data,
    }: {
      id: number;
      data: Partial<Project>;
    }) => projectApi.update(id, data),

    onMutate: async ({ id, data }) => {
      // 実行中のクエリをキャンセル
      await queryClient.cancelQueries({ queryKey: projectKeys.detail(id) });

      // 現在のデータをスナップショット
      const previousProject = queryClient.getQueryData<{ data: Project }>(
        projectKeys.detail(id)
      );

      // 楽観的に更新
      if (previousProject) {
        queryClient.setQueryData(projectKeys.detail(id), {
          data: { ...previousProject.data, ...data },
        });
      }

      return { previousProject };
    },

    onError: (err, { id }, context) => {
      // エラー時はロールバック
      if (context?.previousProject) {
        queryClient.setQueryData(projectKeys.detail(id), context.previousProject);
      }
    },

    onSettled: (_, __, { id }) => {
      // 完了後にキャッシュを無効化
      queryClient.invalidateQueries({ queryKey: projectKeys.detail(id) });
      queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
    },
  });
}
```

---

## Step 9: Service Worker キャッシュ

**public/sw.js:**
```javascript
const CACHE_NAME = "taskflow-v1";
const STATIC_ASSETS = [
  "/",
  "/index.html",
  "/assets/main.css",
  "/assets/main.js",
];

// インストール時に静的アセットをキャッシュ
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(STATIC_ASSETS))
  );
});

// アクティベート時に古いキャッシュを削除
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
});

// フェッチ時のキャッシュ戦略
self.addEventListener("fetch", (event) => {
  const { request } = event;
  const url = new URL(request.url);

  // API リクエストは Network First
  if (url.pathname.startsWith("/api/")) {
    event.respondWith(networkFirst(request));
    return;
  }

  // 静的アセットは Cache First
  if (
    request.destination === "script" ||
    request.destination === "style" ||
    request.destination === "image"
  ) {
    event.respondWith(cacheFirst(request));
    return;
  }

  // その他は Stale While Revalidate
  event.respondWith(staleWhileRevalidate(request));
});

// Network First 戦略
async function networkFirst(request) {
  try {
    const response = await fetch(request);
    if (response.ok) {
      const cache = await caches.open(CACHE_NAME);
      cache.put(request, response.clone());
    }
    return response;
  } catch {
    const cached = await caches.match(request);
    return cached || new Response("Network error", { status: 503 });
  }
}

// Cache First 戦略
async function cacheFirst(request) {
  const cached = await caches.match(request);
  if (cached) return cached;

  const response = await fetch(request);
  if (response.ok) {
    const cache = await caches.open(CACHE_NAME);
    cache.put(request, response.clone());
  }
  return response;
}

// Stale While Revalidate 戦略
async function staleWhileRevalidate(request) {
  const cached = await caches.match(request);

  const fetchPromise = fetch(request).then((response) => {
    if (response.ok) {
      caches.open(CACHE_NAME).then((cache) => {
        cache.put(request, response.clone());
      });
    }
    return response;
  });

  return cached || fetchPromise;
}
```

---

## キャッシュ無効化のベストプラクティス

```ruby
# イベントベースの無効化
class Project < ApplicationRecord
  after_commit :broadcast_cache_invalidation, on: [:create, :update, :destroy]

  private

  def broadcast_cache_invalidation
    CacheInvalidationJob.perform_later(
      resource_type: "project",
      resource_id: id,
      action: previous_changes.key?("id") ? "create" : destroyed? ? "destroy" : "update"
    )
  end
end

class CacheInvalidationJob < ApplicationJob
  def perform(resource_type:, resource_id:, action:)
    case resource_type
    when "project"
      invalidate_project_caches(resource_id, action)
    end
  end

  private

  def invalidate_project_caches(project_id, action)
    # プロジェクト関連のキャッシュを削除
    CacheService.delete("projects/#{project_id}/details")
    CacheService.delete("projects/#{project_id}/stats")
    CacheService.delete_matched("projects/#{project_id}/*")

    # リストキャッシュも更新（バージョン変更で自動無効化）
  end
end
```

---

## まとめ

このレッスンでは以下を実装しました：

- **Redis キャッシュ**: 高速なインメモリキャッシュ
- **モデルキャッシュ**: ActiveRecord と連携したキャッシュ
- **HTTP キャッシュ**: ETag と条件付きリクエスト
- **フロントエンドキャッシュ**: TanStack Query による効率的なデータ管理
- **Service Worker**: オフライン対応と静的アセットキャッシュ
- **キャッシュ無効化**: イベントベースの適切な無効化

---

## チャレンジ課題

1. **マルチレイヤーキャッシュ**: L1（メモリ）+ L2（Redis）のキャッシュを実装してください

2. **キャッシュヒット率監視**: キャッシュのヒット率をメトリクスとして収集してください

3. **Smart Prefetch**: ユーザーの行動予測に基づくプリフェッチを実装してください

---

## 次のレッスン

[Lesson 15: パフォーマンス最適化](./lesson-15.md)

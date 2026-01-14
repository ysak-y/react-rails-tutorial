# Lesson 16: Docker コンテナ化

## このレッスンで学ぶこと

- マルチステージビルドによる最適な Docker イメージ作成
- Rails アプリケーションの本番用 Dockerfile
- React アプリケーションの Docker 化
- Docker Compose による開発環境構築
- ヘルスチェックとグレースフルシャットダウン

## なぜ Docker が重要なのか

コンテナ化は現代のアプリケーション開発において標準的なプラクティスです：

- **環境の一貫性**: 開発・ステージング・本番で同じ環境
- **デプロイの簡素化**: イメージをプッシュするだけ
- **スケーラビリティ**: コンテナオーケストレーションとの連携

## 前提条件

- Lesson 15 が完了していること
- Docker がインストールされていること

---

## Step 1: Rails API の Dockerfile

**taskflow-api/Dockerfile:**
```dockerfile
# syntax=docker/dockerfile:1

# ベースイメージ
ARG RUBY_VERSION=3.3.0
FROM ruby:${RUBY_VERSION}-slim AS base

# 本番環境設定
ENV RAILS_ENV=production \
    BUNDLE_DEPLOYMENT=1 \
    BUNDLE_PATH=/usr/local/bundle \
    BUNDLE_WITHOUT=development:test

WORKDIR /app

# ============================================================
# ビルドステージ
# ============================================================
FROM base AS builder

# ビルド依存パッケージ
RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    build-essential \
    git \
    libpq-dev \
    pkg-config && \
    rm -rf /var/lib/apt/lists/*

# Gems のインストール
COPY Gemfile Gemfile.lock ./
RUN bundle install && \
    rm -rf ~/.bundle/ "${BUNDLE_PATH}"/ruby/*/cache "${BUNDLE_PATH}"/ruby/*/bundler/gems/*/.git

# アプリケーションコードのコピー
COPY . .

# アセットのプリコンパイル（API モードでは不要だが、ブートストラップ用）
RUN SECRET_KEY_BASE_DUMMY=1 bundle exec rails assets:precompile

# ============================================================
# 本番イメージ
# ============================================================
FROM base AS production

# ランタイム依存パッケージ
RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 非 root ユーザー作成
RUN groupadd --system --gid 1000 rails && \
    useradd --system --uid 1000 --gid rails --create-home rails

# ビルドステージからコピー
COPY --from=builder /usr/local/bundle /usr/local/bundle
COPY --from=builder --chown=rails:rails /app /app

# 作業ディレクトリとユーザー設定
WORKDIR /app
USER rails

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:3000/api/v1/health/live || exit 1

# ポート公開
EXPOSE 3000

# Puma 設定
ENV RAILS_LOG_TO_STDOUT=true \
    RAILS_SERVE_STATIC_FILES=true \
    PUMA_THREADS=5:5 \
    PUMA_WORKERS=2

# エントリーポイント
ENTRYPOINT ["./bin/docker-entrypoint"]
CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

**taskflow-api/bin/docker-entrypoint:**
```bash
#!/bin/bash
set -e

# データベースの準備待ち
wait_for_db() {
    echo "Waiting for database..."
    while ! pg_isready -h "$DATABASE_HOST" -p "${DATABASE_PORT:-5432}" -q; do
        sleep 1
    done
    echo "Database is ready!"
}

# Redis の準備待ち
wait_for_redis() {
    echo "Waiting for Redis..."
    while ! redis-cli -h "$REDIS_HOST" -p "${REDIS_PORT:-6379}" ping > /dev/null 2>&1; do
        sleep 1
    done
    echo "Redis is ready!"
}

# 環境変数が設定されている場合のみ待機
[ -n "$DATABASE_HOST" ] && wait_for_db
[ -n "$REDIS_HOST" ] && wait_for_redis

# マイグレーション実行（オプション）
if [ "$RUN_MIGRATIONS" = "true" ]; then
    echo "Running database migrations..."
    bundle exec rails db:migrate
fi

# PID ファイルのクリーンアップ
rm -f /app/tmp/pids/server.pid

# コマンド実行
exec "$@"
```

**taskflow-api/config/puma.rb:**
```ruby
# frozen_string_literal: true

# ワーカー数（コンテナ環境では CPU 数に基づく）
workers ENV.fetch("PUMA_WORKERS") { [2, Etc.nprocessors].min }

# スレッド数
threads_count = ENV.fetch("PUMA_THREADS", 5)
threads threads_count, threads_count

# ポート
port ENV.fetch("PORT", 3000)

# 環境
environment ENV.fetch("RAILS_ENV", "development")

# ワーカータイムアウト
worker_timeout 30

# プリロード
preload_app!

# フォーク前の処理
before_fork do
  ActiveRecord::Base.connection_pool.disconnect! if defined?(ActiveRecord)
end

# フォーク後の処理
on_worker_boot do
  ActiveRecord::Base.establish_connection if defined?(ActiveRecord)
end

# シャットダウンタイムアウト
force_shutdown_after 30

# グレースフルシャットダウン
on_worker_shutdown do
  Sidekiq.redis { |r| r.close } if defined?(Sidekiq)
end

# メトリクスプラグイン（Prometheus 用）
plugin :yabeda if ENV.fetch("PROMETHEUS_EXPORTER_ENABLED", false)

# ログ
stdout_redirect(
  ENV.fetch("PUMA_STDOUT_LOG", "/dev/stdout"),
  ENV.fetch("PUMA_STDERR_LOG", "/dev/stderr"),
  true
) if ENV["RAILS_LOG_TO_STDOUT"].present?
```

---

## Step 2: Sidekiq ワーカーの Dockerfile

**taskflow-api/Dockerfile.sidekiq:**
```dockerfile
# syntax=docker/dockerfile:1

ARG RUBY_VERSION=3.3.0
FROM ruby:${RUBY_VERSION}-slim AS base

ENV RAILS_ENV=production \
    BUNDLE_DEPLOYMENT=1 \
    BUNDLE_PATH=/usr/local/bundle \
    BUNDLE_WITHOUT=development:test

WORKDIR /app

# ============================================================
# ビルドステージ（API と共有可能）
# ============================================================
FROM base AS builder

RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    build-essential \
    git \
    libpq-dev \
    pkg-config && \
    rm -rf /var/lib/apt/lists/*

COPY Gemfile Gemfile.lock ./
RUN bundle install && \
    rm -rf ~/.bundle/ "${BUNDLE_PATH}"/ruby/*/cache

COPY . .

# ============================================================
# Sidekiq イメージ
# ============================================================
FROM base AS sidekiq

RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --system --gid 1000 rails && \
    useradd --system --uid 1000 --gid rails --create-home rails

COPY --from=builder /usr/local/bundle /usr/local/bundle
COPY --from=builder --chown=rails:rails /app /app

WORKDIR /app
USER rails

# Sidekiq 用のヘルスチェック
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD bundle exec sidekiqmon processes | grep -q "busy" || exit 1

# Sidekiq 起動
CMD ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]
```

---

## Step 3: React フロントエンドの Dockerfile

**taskflow-frontend/Dockerfile:**
```dockerfile
# syntax=docker/dockerfile:1

# ============================================================
# ビルドステージ
# ============================================================
FROM node:20-alpine AS builder

WORKDIR /app

# 依存関係のインストール
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

# ソースコードのコピー
COPY . .

# 環境変数（ビルド時）
ARG VITE_API_URL
ARG VITE_APP_ENV=production
ARG VITE_SENTRY_DSN

ENV VITE_API_URL=${VITE_API_URL} \
    VITE_APP_ENV=${VITE_APP_ENV} \
    VITE_SENTRY_DSN=${VITE_SENTRY_DSN}

# ビルド
RUN pnpm build

# ============================================================
# 本番イメージ（Nginx）
# ============================================================
FROM nginx:1.25-alpine AS production

# タイムゾーン設定
RUN apk add --no-cache tzdata

# Nginx 設定
COPY nginx/nginx.conf /etc/nginx/nginx.conf
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

# ビルド成果物をコピー
COPY --from=builder /app/dist /usr/share/nginx/html

# 非 root ユーザー設定
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid

USER nginx

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:80/health || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**taskflow-frontend/nginx/nginx.conf:**
```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # ログフォーマット（JSON）
    log_format json escape=json
    '{'
        '"time":"$time_iso8601",'
        '"remote_addr":"$remote_addr",'
        '"method":"$request_method",'
        '"uri":"$request_uri",'
        '"status":$status,'
        '"body_bytes_sent":$body_bytes_sent,'
        '"request_time":$request_time,'
        '"upstream_response_time":"$upstream_response_time",'
        '"http_referer":"$http_referer",'
        '"http_user_agent":"$http_user_agent"'
    '}';

    access_log /var/log/nginx/access.log json;

    # パフォーマンス設定
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    # Gzip 圧縮
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml application/json application/javascript application/xml application/rss+xml image/svg+xml;

    # Brotli（モジュールがある場合）
    # brotli on;
    # brotli_comp_level 6;
    # brotli_types text/plain text/css text/xml application/json application/javascript application/xml;

    include /etc/nginx/conf.d/*.conf;
}
```

**taskflow-frontend/nginx/default.conf:**
```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # セキュリティヘッダー
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # ヘルスチェック用
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }

    # 静的アセット（長期キャッシュ）
    location /assets {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # favicon
    location /favicon.ico {
        expires 1M;
        access_log off;
        log_not_found off;
    }

    # SPA ルーティング
    location / {
        try_files $uri $uri/ /index.html;

        # HTML はキャッシュしない
        location = /index.html {
            expires -1;
            add_header Cache-Control "no-store, no-cache, must-revalidate";
        }
    }

    # API プロキシ（開発時）
    # location /api {
    #     proxy_pass http://api:3000;
    #     proxy_http_version 1.1;
    #     proxy_set_header Host $host;
    #     proxy_set_header X-Real-IP $remote_addr;
    #     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    #     proxy_set_header X-Forwarded-Proto $scheme;
    # }

    # エラーページ
    error_page 404 /index.html;
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        internal;
    }
}
```

---

## Step 4: Docker Compose（開発環境）

**docker-compose.yml:**
```yaml
version: "3.9"

services:
  # PostgreSQL
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: taskflow
      POSTGRES_PASSWORD: ${DB_PASSWORD:-password}
      POSTGRES_DB: taskflow_development
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./docker/postgres/init:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskflow"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Rails API
  api:
    build:
      context: ./taskflow-api
      target: builder
    command: bundle exec rails server -b 0.0.0.0
    environment:
      RAILS_ENV: development
      DATABASE_URL: postgres://taskflow:${DB_PASSWORD:-password}@db:5432/taskflow_development
      REDIS_URL: redis://redis:6379/0
      RAILS_MASTER_KEY: ${RAILS_MASTER_KEY}
    volumes:
      - ./taskflow-api:/app
      - api_bundle:/usr/local/bundle
      - api_node_modules:/app/node_modules
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    stdin_open: true
    tty: true

  # Sidekiq
  sidekiq:
    build:
      context: ./taskflow-api
      target: builder
    command: bundle exec sidekiq -C config/sidekiq.yml
    environment:
      RAILS_ENV: development
      DATABASE_URL: postgres://taskflow:${DB_PASSWORD:-password}@db:5432/taskflow_development
      REDIS_URL: redis://redis:6379/0
      RAILS_MASTER_KEY: ${RAILS_MASTER_KEY}
    volumes:
      - ./taskflow-api:/app
      - api_bundle:/usr/local/bundle
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  # React Frontend
  frontend:
    build:
      context: ./taskflow-frontend
      target: builder
    command: pnpm dev --host 0.0.0.0
    environment:
      VITE_API_URL: http://localhost:3000
    volumes:
      - ./taskflow-frontend:/app
      - frontend_node_modules:/app/node_modules
    ports:
      - "5173:5173"
    depends_on:
      - api

  # Mailhog（開発用メール確認）
  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"
      - "8025:8025"

volumes:
  postgres_data:
  redis_data:
  api_bundle:
  api_node_modules:
  frontend_node_modules:
```

---

## Step 5: Docker Compose（本番環境）

**docker-compose.production.yml:**
```yaml
version: "3.9"

services:
  api:
    image: ${REGISTRY}/taskflow-api:${TAG:-latest}
    environment:
      RAILS_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      RAILS_MASTER_KEY: ${RAILS_MASTER_KEY}
      SECRET_KEY_BASE: ${SECRET_KEY_BASE}
      RUN_MIGRATIONS: "true"
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      resources:
        limits:
          cpus: "1"
          memory: 1G
        reservations:
          cpus: "0.25"
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/v1/health/live"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  sidekiq:
    image: ${REGISTRY}/taskflow-api:${TAG:-latest}
    command: ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]
    environment:
      RAILS_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      RAILS_MASTER_KEY: ${RAILS_MASTER_KEY}
    deploy:
      replicas: 1
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  frontend:
    image: ${REGISTRY}/taskflow-frontend:${TAG:-latest}
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      resources:
        limits:
          cpus: "0.25"
          memory: 128M
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:80/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  default:
    driver: overlay
    attachable: true
```

---

## Step 6: .dockerignore 設定

**taskflow-api/.dockerignore:**
```
# Git
.git
.gitignore

# ログ・一時ファイル
log/*
tmp/*
!log/.keep
!tmp/.keep

# テスト
coverage/
spec/
test/

# 開発用ファイル
.rspec
.rubocop.yml
.rubocop_todo.yml
Guardfile

# ドキュメント
*.md
!README.md
docs/

# Docker 関連
docker-compose*.yml
Dockerfile*

# IDE
.idea/
.vscode/
*.swp
*.swo

# macOS
.DS_Store

# 環境ファイル
.env*
!.env.example

# ストレージ（本番では S3 等を使用）
storage/*
!storage/.keep

# ノードモジュール
node_modules/

# 自動生成ファイル
public/packs/
public/packs-test/
```

**taskflow-frontend/.dockerignore:**
```
# Git
.git
.gitignore

# 依存関係
node_modules/

# ビルド出力
dist/

# テスト
coverage/
playwright-report/
test-results/

# IDE
.idea/
.vscode/
*.swp

# 環境ファイル
.env*
!.env.example

# ドキュメント
*.md
!README.md

# Docker
Dockerfile*
docker-compose*.yml

# macOS
.DS_Store

# ESLint/Prettier キャッシュ
.eslintcache
.prettiercache
```

---

## Step 7: Makefile（便利コマンド）

**Makefile:**
```makefile
.PHONY: help build up down logs shell db-console test lint

# デフォルトタスク
help:
	@echo "TaskFlow Docker Commands"
	@echo "------------------------"
	@echo "make build      - イメージをビルド"
	@echo "make up         - コンテナを起動"
	@echo "make down       - コンテナを停止"
	@echo "make logs       - ログを表示"
	@echo "make shell      - API コンテナにシェル接続"
	@echo "make db-console - Rails コンソール"
	@echo "make test       - テストを実行"
	@echo "make lint       - Lint を実行"

# イメージビルド
build:
	docker compose build

# 本番イメージビルド
build-prod:
	docker build -t taskflow-api:latest -f taskflow-api/Dockerfile taskflow-api
	docker build -t taskflow-frontend:latest -f taskflow-frontend/Dockerfile taskflow-frontend

# コンテナ起動
up:
	docker compose up -d

# コンテナ起動（ログ付き）
up-logs:
	docker compose up

# コンテナ停止
down:
	docker compose down

# 完全クリーンアップ
clean:
	docker compose down -v --rmi all

# ログ表示
logs:
	docker compose logs -f

# API ログ
logs-api:
	docker compose logs -f api

# API シェル
shell:
	docker compose exec api bash

# Rails コンソール
console:
	docker compose exec api bundle exec rails console

# DB コンソール
db-console:
	docker compose exec db psql -U taskflow taskflow_development

# マイグレーション
db-migrate:
	docker compose exec api bundle exec rails db:migrate

# DB リセット
db-reset:
	docker compose exec api bundle exec rails db:reset

# テスト
test:
	docker compose exec api bundle exec rspec

# フロントエンドテスト
test-frontend:
	docker compose exec frontend pnpm test

# Lint
lint:
	docker compose exec api bundle exec rubocop
	docker compose exec frontend pnpm lint

# 依存関係更新
update-deps:
	docker compose exec api bundle update
	docker compose exec frontend pnpm update

# ヘルスチェック
health:
	curl -s http://localhost:3000/api/v1/health | jq
```

---

## Step 8: GitHub Container Registry へのプッシュ

**scripts/docker-push.sh:**
```bash
#!/bin/bash
set -e

# 変数
REGISTRY="ghcr.io/your-org"
TAG="${1:-latest}"
PLATFORMS="linux/amd64,linux/arm64"

# ログイン
echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin

# マルチプラットフォームビルド
echo "Building API image..."
docker buildx build \
  --platform "$PLATFORMS" \
  --tag "$REGISTRY/taskflow-api:$TAG" \
  --tag "$REGISTRY/taskflow-api:latest" \
  --push \
  -f taskflow-api/Dockerfile \
  taskflow-api

echo "Building Frontend image..."
docker buildx build \
  --platform "$PLATFORMS" \
  --tag "$REGISTRY/taskflow-frontend:$TAG" \
  --tag "$REGISTRY/taskflow-frontend:latest" \
  --build-arg VITE_API_URL="$VITE_API_URL" \
  --push \
  -f taskflow-frontend/Dockerfile \
  taskflow-frontend

echo "Done! Images pushed to $REGISTRY"
```

---

## まとめ

このレッスンでは以下を実装しました：

- **マルチステージビルド**: 軽量な本番イメージ
- **Rails Dockerfile**: Puma、ヘルスチェック、グレースフルシャットダウン
- **React Dockerfile**: Nginx による静的ファイル配信
- **Docker Compose**: 開発・本番環境の構成
- **最適化**: キャッシュ、圧縮、セキュリティ設定

---

## チャレンジ課題

1. **イメージサイズ最適化**: distroless ベースイメージで更に軽量化してください

2. **シークレット管理**: Docker Secrets を使用した機密情報管理を実装してください

3. **ローカル Kubernetes**: minikube または kind でローカル K8s 環境を構築してください

---

## 次のレッスン

[Lesson 17: Kubernetes デプロイメント](./lesson-17.md)

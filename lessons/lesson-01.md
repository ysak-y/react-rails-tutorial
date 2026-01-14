# Lesson 1: エンタープライズ開発環境のセットアップ

## このレッスンで学ぶこと

- Docker / Docker Compose による統一開発環境の構築
- asdf によるランタイムバージョン管理
- EditorConfig / Prettier / RuboCop によるコードスタイル統一
- Git Hooks（pre-commit）による品質ゲート
- IDE設定の共有とチーム開発のベストプラクティス

## なぜ開発環境の統一が重要なのか

エンタープライズ開発では、複数の開発者が同じコードベースで作業します。以下の問題を防ぐために、開発環境の統一は必須です：

- 「自分のマシンでは動くのに...」問題の解消
- コードスタイルの不統一によるレビューコストの増加
- 環境差異によるバグの混入
- 新規メンバーのオンボーディング時間の短縮

## 前提条件

- macOS、Linux、または Windows（WSL2必須）
- 管理者権限でソフトウェアをインストールできること
- 基本的なコマンドライン操作ができること

---

## Step 1: Docker Desktop のインストール

Docker は開発環境をコンテナとしてパッケージ化し、チーム全員が同一の環境で開発できるようにします。

### macOS / Windows

[Docker Desktop](https://www.docker.com/products/docker-desktop/) をダウンロードしてインストールします。

### Linux (Ubuntu/Debian)

```bash
# 古いバージョンを削除
sudo apt-get remove docker docker-engine docker.io containerd runc

# 必要なパッケージをインストール
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

# Docker の公式GPGキーを追加
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# リポジトリを設定
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Docker Engine をインストール
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# sudo なしで docker を実行できるようにする
sudo usermod -aG docker $USER
newgrp docker
```

### 動作確認

```bash
docker --version
# => Docker version 24.x.x, build xxxxxxx

docker compose version
# => Docker Compose version v2.x.x
```

---

## Step 2: asdf によるランタイム管理

asdf は複数の言語・ツールのバージョンを一元管理できるツールです。`.tool-versions` ファイルでプロジェクトごとのバージョンを固定できます。

### asdf のインストール

```bash
# macOS
brew install asdf

# Linux
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.14.0
```

### シェル設定

**bash (~/.bashrc):**
```bash
echo '. "$HOME/.asdf/asdf.sh"' >> ~/.bashrc
echo '. "$HOME/.asdf/completions/asdf.bash"' >> ~/.bashrc
source ~/.bashrc
```

**zsh (~/.zshrc):**
```bash
echo '. "$HOME/.asdf/asdf.sh"' >> ~/.zshrc
source ~/.zshrc
```

### プラグインのインストール

```bash
# Ruby
asdf plugin add ruby

# Node.js
asdf plugin add nodejs

# PostgreSQL クライアント（ローカル開発用）
asdf plugin add postgres
```

### Ruby と Node.js のインストール

```bash
# Ruby 3.3 のインストール
asdf install ruby 3.3.0
asdf global ruby 3.3.0

# Node.js 22 LTS のインストール
asdf install nodejs 22.11.0
asdf global nodejs 22.11.0

# 確認
ruby -v   # => ruby 3.3.0
node -v   # => v22.11.0
```

---

## Step 3: プロジェクトディレクトリの作成

```bash
mkdir -p ~/projects/taskflow
cd ~/projects/taskflow
git init
```

### .tool-versions の作成

プロジェクトルートにバージョン定義ファイルを作成します：

```bash
cat > .tool-versions << 'EOF'
ruby 3.3.0
nodejs 22.11.0
EOF
```

これにより、このディレクトリに入ると自動的に指定されたバージョンが使用されます。

---

## Step 4: EditorConfig の設定

EditorConfig はエディタ間でコーディングスタイルを統一するための設定ファイルです。

**.editorconfig:**
```ini
# EditorConfig helps maintain consistent coding styles
# https://editorconfig.org

root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false

[*.{yml,yaml}]
indent_size = 2

[Makefile]
indent_style = tab
```

---

## Step 5: Git 設定とフック

### .gitignore の作成

```bash
cat > .gitignore << 'EOF'
# OS
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
*.swp
*.swo

# Dependencies
node_modules/
vendor/bundle/

# Environment
.env
.env.local
.env.*.local

# Logs
*.log
logs/

# Build
dist/
build/
tmp/

# Docker
docker-compose.override.yml

# Coverage
coverage/
.nyc_output/
EOF
```

### Git Hooks のセットアップ

pre-commit フックを使用して、コミット前に自動的にコード品質チェックを実行します。

**lefthook のインストール（推奨）:**

lefthook は高速で設定が簡単な Git hooks マネージャーです。

```bash
# macOS
brew install lefthook

# npm（クロスプラットフォーム）
npm install -g @evilmartians/lefthook
```

**lefthook.yml:**
```yaml
# lefthook.yml
pre-commit:
  parallel: true
  commands:
    rubocop:
      tags: backend
      glob: "*.rb"
      run: |
        cd taskflow-api && bundle exec rubocop {staged_files} --force-exclusion
      stage_fixed: true

    eslint:
      tags: frontend
      glob: "*.{ts,tsx,js,jsx}"
      run: |
        cd taskflow-frontend && npx eslint {staged_files} --fix
      stage_fixed: true

    prettier:
      tags: frontend
      glob: "*.{ts,tsx,js,jsx,json,css,md}"
      run: |
        cd taskflow-frontend && npx prettier --write {staged_files}
      stage_fixed: true

pre-push:
  parallel: true
  commands:
    backend-tests:
      tags: backend
      run: |
        cd taskflow-api && bundle exec rspec --fail-fast

    frontend-tests:
      tags: frontend
      run: |
        cd taskflow-frontend && npm run test -- --run

commit-msg:
  commands:
    validate:
      run: |
        # Conventional Commits 形式を検証
        if ! head -1 {1} | grep -qE "^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .{1,50}"; then
          echo "Commit message must follow Conventional Commits format:"
          echo "  type(scope): description"
          echo ""
          echo "Types: feat, fix, docs, style, refactor, test, chore"
          exit 1
        fi
```

フックを有効化：

```bash
lefthook install
```

---

## Step 6: Docker Compose 開発環境

### docker-compose.yml の作成

```yaml
# docker-compose.yml
services:
  # PostgreSQL データベース
  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: taskflow
      POSTGRES_PASSWORD: taskflow_dev
      POSTGRES_DB: taskflow_development
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskflow"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Redis キャッシュ/セッション/ジョブキュー
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Rails API（開発用）
  api:
    build:
      context: ./taskflow-api
      dockerfile: Dockerfile.dev
    volumes:
      - ./taskflow-api:/app
      - bundle_cache:/usr/local/bundle
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://taskflow:taskflow_dev@db:5432/taskflow_development
      REDIS_URL: redis://redis:6379/0
      RAILS_ENV: development
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    stdin_open: true
    tty: true

  # React フロントエンド（開発用）
  frontend:
    build:
      context: ./taskflow-frontend
      dockerfile: Dockerfile.dev
    volumes:
      - ./taskflow-frontend:/app
      - node_modules:/app/node_modules
    ports:
      - "5173:5173"
    environment:
      VITE_API_URL: http://localhost:3000
    depends_on:
      - api

  # メールテスト用 (開発環境)
  mailhog:
    image: mailhog/mailhog
    ports:
      - "1025:1025"  # SMTP
      - "8025:8025"  # Web UI

volumes:
  postgres_data:
  redis_data:
  bundle_cache:
  node_modules:
```

### 開発用 Dockerfile（Rails API）

**taskflow-api/Dockerfile.dev:**
```dockerfile
FROM ruby:3.3-slim

# 必要なパッケージのインストール
RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Bundler の設定
ENV BUNDLE_PATH=/usr/local/bundle \
    BUNDLE_JOBS=4 \
    BUNDLE_RETRY=3

# Gemfile をコピーして依存関係をインストール
COPY Gemfile Gemfile.lock ./
RUN bundle install

# アプリケーションコードをコピー
COPY . .

# Rails サーバーを起動
EXPOSE 3000
CMD ["bundle", "exec", "rails", "server", "-b", "0.0.0.0"]
```

### 開発用 Dockerfile（React Frontend）

**taskflow-frontend/Dockerfile.dev:**
```dockerfile
FROM node:22-slim

WORKDIR /app

# 依存関係のインストール
COPY package.json package-lock.json ./
RUN npm ci

# ソースコードをコピー
COPY . .

# Vite 開発サーバーを起動
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host"]
```

---

## Step 7: Makefile によるタスク自動化

よく使うコマンドを Makefile にまとめることで、チーム全員が同じコマンドを使えます。

**Makefile:**
```makefile
.PHONY: help setup up down logs shell-api shell-frontend test lint db-reset

# デフォルトターゲット
help:
	@echo "TaskFlow 開発コマンド"
	@echo ""
	@echo "環境構築:"
	@echo "  make setup     - 初期セットアップ"
	@echo "  make up        - Docker環境を起動"
	@echo "  make down      - Docker環境を停止"
	@echo ""
	@echo "開発:"
	@echo "  make logs      - ログを表示"
	@echo "  make shell-api - APIコンテナにシェルアクセス"
	@echo "  make shell-frontend - フロントエンドコンテナにシェルアクセス"
	@echo ""
	@echo "テスト・品質:"
	@echo "  make test      - 全テストを実行"
	@echo "  make lint      - リンターを実行"
	@echo ""
	@echo "データベース:"
	@echo "  make db-reset  - データベースをリセット"

# 初期セットアップ
setup:
	@echo "==> Git hooks をインストール..."
	lefthook install
	@echo "==> Docker イメージをビルド..."
	docker compose build
	@echo "==> データベースを初期化..."
	docker compose run --rm api rails db:create db:migrate db:seed
	@echo "==> セットアップ完了！ 'make up' で起動できます。"

# Docker環境の起動
up:
	docker compose up -d
	@echo "API: http://localhost:3000"
	@echo "Frontend: http://localhost:5173"
	@echo "MailHog: http://localhost:8025"

# Docker環境の停止
down:
	docker compose down

# ログ表示
logs:
	docker compose logs -f

# APIコンテナにシェルアクセス
shell-api:
	docker compose exec api bash

# フロントエンドコンテナにシェルアクセス
shell-frontend:
	docker compose exec frontend sh

# 全テスト実行
test:
	docker compose exec api bundle exec rspec
	docker compose exec frontend npm run test -- --run

# リンター実行
lint:
	docker compose exec api bundle exec rubocop
	docker compose exec frontend npm run lint

# データベースリセット
db-reset:
	docker compose exec api rails db:drop db:create db:migrate db:seed
```

---

## Step 8: VS Code 推奨設定

チーム全員が同じエディタ設定を使用するために、設定ファイルをリポジトリに含めます。

**.vscode/settings.json:**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "editor.tabSize": 2,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,

  "[ruby]": {
    "editor.defaultFormatter": "Shopify.ruby-lsp",
    "editor.formatOnSave": true
  },

  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },

  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },

  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.suggest.autoImports": true
}
```

**.vscode/extensions.json:**
```json
{
  "recommendations": [
    "Shopify.ruby-lsp",
    "KoichiSasada.vscode-rdbg",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-azuretools.vscode-docker",
    "eamodio.gitlens",
    "EditorConfig.EditorConfig",
    "usernamehw.errorlens"
  ]
}
```

---

## Step 9: 動作確認

### 環境のセットアップ

```bash
cd ~/projects/taskflow

# セットアップを実行（後でRailsとReactプロジェクトを作成後に実行）
# make setup

# 環境を起動
# make up
```

### 確認項目

1. **Docker が正常に動作しているか**
   ```bash
   docker compose ps
   ```

2. **asdf でバージョンが正しく設定されているか**
   ```bash
   asdf current
   # ruby          3.3.0
   # nodejs        22.11.0
   ```

3. **Git hooks が設定されているか**
   ```bash
   ls -la .git/hooks/
   # pre-commit, pre-push などが存在すること
   ```

---

## プロジェクト構成

ここまでのセットアップで、以下のファイル構成になります：

```
taskflow/
├── .editorconfig
├── .gitignore
├── .tool-versions
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── docker-compose.yml
├── lefthook.yml
├── Makefile
├── taskflow-api/          # 次のレッスンで作成
│   └── Dockerfile.dev
└── taskflow-frontend/     # Lesson 3 で作成
    └── Dockerfile.dev
```

---

## トラブルシューティング

### Docker が起動しない

```bash
# Docker デーモンの状態を確認
docker info

# 権限エラーの場合（Linux）
sudo usermod -aG docker $USER
newgrp docker
```

### asdf でインストールに失敗する

```bash
# 必要な依存関係を確認
asdf plugin info ruby

# Ruby の場合、追加の依存関係が必要
# macOS
brew install openssl libyaml

# Ubuntu
sudo apt-get install -y libssl-dev libyaml-dev
```

### ポートが使用中

```bash
# 使用中のポートを確認
lsof -i :3000
lsof -i :5173

# プロセスを終了
kill -9 <PID>
```

---

## まとめ

このレッスンでは以下を設定しました：

- **Docker Compose**: 開発環境の完全なコンテナ化
- **asdf**: ランタイムバージョンの統一管理
- **EditorConfig**: エディタ間でのコーディングスタイル統一
- **lefthook**: Git hooks による自動品質チェック
- **Makefile**: チーム共通のコマンドインターフェース
- **VS Code 設定**: IDE設定の共有

これらの設定により、チーム開発での環境差異問題を解消し、コード品質を自動的に維持できる基盤が整いました。

---

## チャレンジ課題

1. **Docker Compose の拡張**: `docker-compose.override.yml` を作成して、ローカル固有の設定（ポート変更など）を追加してみましょう

2. **追加の Git hooks**: `commit-msg` フックを追加して、[Conventional Commits](https://www.conventionalcommits.org/) 形式のコミットメッセージを強制してみましょう

3. **CI 用の Docker Compose**: テスト実行用の `docker-compose.test.yml` を作成してみましょう

---

## 次のレッスン

[Lesson 2: Rails API アーキテクチャ](./lesson-02.md) - クリーンアーキテクチャとサービスレイヤーパターンを使用した Rails API プロジェクトを構築します。

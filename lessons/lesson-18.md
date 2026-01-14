# Lesson 18: CI/CD パイプライン

## このレッスンで学ぶこと

- GitHub Actions による CI/CD ワークフロー
- 自動テスト、Lint、セキュリティスキャン
- Docker イメージのビルドとプッシュ
- Kubernetes への自動デプロイ
- ブランチ戦略とプロテクション

## なぜ CI/CD が重要なのか

継続的インテグレーション/デリバリーは、高品質なソフトウェアを迅速にリリースするための基盤です：

- **品質保証**: 自動テストによる品質の担保
- **迅速なフィードバック**: 問題の早期発見
- **リリースの自動化**: ヒューマンエラーの削減

## 前提条件

- Lesson 17 が完了していること
- GitHub リポジトリが設定されていること

---

## Step 1: CI ワークフロー（API）

**.github/workflows/api-ci.yml:**
```yaml
name: API CI

on:
  push:
    branches: [main, develop]
    paths:
      - "taskflow-api/**"
      - ".github/workflows/api-ci.yml"
  pull_request:
    branches: [main, develop]
    paths:
      - "taskflow-api/**"

env:
  RUBY_VERSION: "3.3.0"
  RAILS_ENV: test

defaults:
  run:
    working-directory: taskflow-api

jobs:
  # Lint チェック
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: ${{ env.RUBY_VERSION }}
          bundler-cache: true
          working-directory: taskflow-api

      - name: Run RuboCop
        run: bundle exec rubocop --parallel

      - name: Run Brakeman
        run: bundle exec brakeman --no-exit-on-warn --format json --output brakeman-report.json

      - name: Upload Brakeman Report
        uses: actions/upload-artifact@v4
        with:
          name: brakeman-report
          path: taskflow-api/brakeman-report.json
        if: always()

  # テスト
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: taskflow_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: ${{ env.RUBY_VERSION }}
          bundler-cache: true
          working-directory: taskflow-api

      - name: Setup database
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/taskflow_test
          REDIS_URL: redis://localhost:6379/0
          RAILS_MASTER_KEY: ${{ secrets.RAILS_MASTER_KEY }}
        run: |
          bundle exec rails db:schema:load

      - name: Run tests
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/taskflow_test
          REDIS_URL: redis://localhost:6379/0
          RAILS_MASTER_KEY: ${{ secrets.RAILS_MASTER_KEY }}
        run: |
          bundle exec rspec --format progress --format RspecJunitFormatter --out tmp/rspec-results.xml

      - name: Upload test results
        uses: actions/upload-artifact@v4
        with:
          name: rspec-results
          path: taskflow-api/tmp/rspec-results.xml
        if: always()

      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: taskflow-api/coverage
        if: always()

      - name: Coverage Report
        uses: codecov/codecov-action@v4
        with:
          files: taskflow-api/coverage/coverage.xml
          fail_ci_if_error: true
          token: ${{ secrets.CODECOV_TOKEN }}

  # 依存関係の脆弱性チェック
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: ${{ env.RUBY_VERSION }}
          bundler-cache: true
          working-directory: taskflow-api

      - name: Run bundle audit
        run: |
          gem install bundler-audit
          bundle audit check --update

      - name: Run ruby_audit
        run: |
          gem install ruby_audit
          ruby-audit check
```

---

## Step 2: CI ワークフロー（Frontend）

**.github/workflows/frontend-ci.yml:**
```yaml
name: Frontend CI

on:
  push:
    branches: [main, develop]
    paths:
      - "taskflow-frontend/**"
      - ".github/workflows/frontend-ci.yml"
  pull_request:
    branches: [main, develop]
    paths:
      - "taskflow-frontend/**"

env:
  NODE_VERSION: "20"

defaults:
  run:
    working-directory: taskflow-frontend

jobs:
  # Lint & Type Check
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "pnpm"
          cache-dependency-path: taskflow-frontend/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run ESLint
        run: pnpm lint

      - name: Run TypeScript check
        run: pnpm type-check

      - name: Check formatting
        run: pnpm format:check

  # Unit Tests
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "pnpm"
          cache-dependency-path: taskflow-frontend/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run tests
        run: pnpm test:coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: taskflow-frontend/coverage/lcov.info
          flags: frontend
          token: ${{ secrets.CODECOV_TOKEN }}

  # E2E Tests
  e2e:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "pnpm"
          cache-dependency-path: taskflow-frontend/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Install Playwright browsers
        run: pnpm exec playwright install --with-deps chromium

      - name: Build
        run: pnpm build
        env:
          VITE_API_URL: http://localhost:3000

      - name: Run E2E tests
        run: pnpm test:e2e

      - name: Upload Playwright Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: taskflow-frontend/playwright-report

  # Bundle Size Analysis
  bundle-analysis:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 8

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "pnpm"
          cache-dependency-path: taskflow-frontend/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Build and analyze
        run: pnpm build
        env:
          ANALYZE: true
          VITE_API_URL: https://api.taskflow.example.com

      - name: Upload bundle stats
        uses: actions/upload-artifact@v4
        with:
          name: bundle-stats
          path: taskflow-frontend/dist/stats.html
```

---

## Step 3: Docker Build & Push

**.github/workflows/docker-build.yml:**
```yaml
name: Docker Build

on:
  push:
    branches: [main]
    tags:
      - "v*"
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        default: "staging"
        type: choice
        options:
          - staging
          - production

env:
  REGISTRY: ghcr.io
  API_IMAGE_NAME: ${{ github.repository }}/taskflow-api
  FRONTEND_IMAGE_NAME: ${{ github.repository }}/taskflow-frontend

jobs:
  build-api:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.API_IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=

      - name: Build and push API image
        uses: docker/build-push-action@v5
        with:
          context: ./taskflow-api
          file: ./taskflow-api/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            GIT_COMMIT=${{ github.sha }}
            APP_VERSION=${{ github.ref_name }}

  build-frontend:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.FRONTEND_IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=

      - name: Build and push Frontend image
        uses: docker/build-push-action@v5
        with:
          context: ./taskflow-frontend
          file: ./taskflow-frontend/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            VITE_API_URL=${{ vars.VITE_API_URL }}
            VITE_SENTRY_DSN=${{ secrets.VITE_SENTRY_DSN }}

  # イメージスキャン
  scan:
    runs-on: ubuntu-latest
    needs: [build-api, build-frontend]
    steps:
      - name: Run Trivy vulnerability scanner (API)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: "${{ env.REGISTRY }}/${{ env.API_IMAGE_NAME }}:${{ github.sha }}"
          format: "sarif"
          output: "trivy-api-results.sarif"

      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: "trivy-api-results.sarif"
```

---

## Step 4: デプロイワークフロー

**.github/workflows/deploy.yml:**
```yaml
name: Deploy

on:
  workflow_run:
    workflows: ["Docker Build"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: "Deployment environment"
        required: true
        default: "staging"
        type: choice
        options:
          - staging
          - production
      image_tag:
        description: "Image tag to deploy"
        required: true
        default: "main"

env:
  REGISTRY: ghcr.io
  CLUSTER_NAME: taskflow-cluster
  AWS_REGION: ap-northeast-1

jobs:
  deploy-staging:
    if: ${{ github.event.workflow_run.conclusion == 'success' || github.event.inputs.environment == 'staging' }}
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.taskflow.example.com
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --name ${{ env.CLUSTER_NAME }} --region ${{ env.AWS_REGION }}

      - name: Set image tag
        id: image
        run: |
          if [ "${{ github.event_name }}" == "workflow_dispatch" ]; then
            echo "tag=${{ github.event.inputs.image_tag }}" >> $GITHUB_OUTPUT
          else
            echo "tag=${{ github.sha }}" >> $GITHUB_OUTPUT
          fi

      - name: Deploy to staging
        run: |
          cd k8s/overlays/staging
          kustomize edit set image \
            ghcr.io/your-org/taskflow-api=${{ env.REGISTRY }}/your-org/taskflow-api:${{ steps.image.outputs.tag }} \
            ghcr.io/your-org/taskflow-frontend=${{ env.REGISTRY }}/your-org/taskflow-frontend:${{ steps.image.outputs.tag }}
          kubectl apply -k .

      - name: Wait for rollout
        run: |
          kubectl -n taskflow-staging rollout status deployment/staging-taskflow-api --timeout=300s
          kubectl -n taskflow-staging rollout status deployment/staging-taskflow-frontend --timeout=300s

      - name: Run smoke tests
        run: |
          STAGING_URL=https://staging.taskflow.example.com
          curl -sf $STAGING_URL/api/v1/health || exit 1

      - name: Notify Slack on success
        if: success()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "✅ Staging deployment successful",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "Deployed `${{ steps.image.outputs.tag }}` to staging"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

  deploy-production:
    if: ${{ github.event.inputs.environment == 'production' }}
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment:
      name: production
      url: https://app.taskflow.example.com
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Update kubeconfig
        run: |
          aws eks update-kubeconfig --name ${{ env.CLUSTER_NAME }} --region ${{ env.AWS_REGION }}

      - name: Deploy to production
        run: |
          cd k8s/overlays/production
          kustomize edit set image \
            ghcr.io/your-org/taskflow-api=${{ env.REGISTRY }}/your-org/taskflow-api:${{ github.event.inputs.image_tag }} \
            ghcr.io/your-org/taskflow-frontend=${{ env.REGISTRY }}/your-org/taskflow-frontend:${{ github.event.inputs.image_tag }}
          kubectl apply -k .

      - name: Wait for rollout
        run: |
          kubectl -n taskflow-production rollout status deployment/prod-taskflow-api --timeout=600s
          kubectl -n taskflow-production rollout status deployment/prod-taskflow-frontend --timeout=600s

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        if: startsWith(github.ref, 'refs/tags/')
        with:
          generate_release_notes: true

      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "${{ job.status == 'success' && '✅' || '❌' }} Production deployment ${{ job.status }}",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "Deployed `${{ github.event.inputs.image_tag }}` to production"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## Step 5: Pull Request ワークフロー

**.github/workflows/pr-check.yml:**
```yaml
name: PR Check

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  # 変更されたファイルの検出
  changes:
    runs-on: ubuntu-latest
    outputs:
      api: ${{ steps.filter.outputs.api }}
      frontend: ${{ steps.filter.outputs.frontend }}
      k8s: ${{ steps.filter.outputs.k8s }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            api:
              - 'taskflow-api/**'
            frontend:
              - 'taskflow-frontend/**'
            k8s:
              - 'k8s/**'

  # API チェック
  api-check:
    needs: changes
    if: needs.changes.outputs.api == 'true'
    uses: ./.github/workflows/api-ci.yml
    secrets: inherit

  # Frontend チェック
  frontend-check:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    uses: ./.github/workflows/frontend-ci.yml
    secrets: inherit

  # Kubernetes マニフェスト検証
  k8s-validate:
    needs: changes
    if: needs.changes.outputs.k8s == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install kubeval
        run: |
          wget https://github.com/instrumenta/kubeval/releases/latest/download/kubeval-linux-amd64.tar.gz
          tar xf kubeval-linux-amd64.tar.gz
          sudo mv kubeval /usr/local/bin/

      - name: Validate Kubernetes manifests
        run: |
          kustomize build k8s/overlays/staging | kubeval --strict
          kustomize build k8s/overlays/production | kubeval --strict

  # PR サマリー
  summary:
    runs-on: ubuntu-latest
    needs: [api-check, frontend-check, k8s-validate]
    if: always()
    steps:
      - name: Check results
        run: |
          if [ "${{ needs.api-check.result }}" == "failure" ] || \
             [ "${{ needs.frontend-check.result }}" == "failure" ] || \
             [ "${{ needs.k8s-validate.result }}" == "failure" ]; then
            echo "One or more checks failed"
            exit 1
          fi
          echo "All checks passed!"
```

---

## Step 6: Dependabot 設定

**.github/dependabot.yml:**
```yaml
version: 2
updates:
  # Ruby (API)
  - package-ecosystem: "bundler"
    directory: "/taskflow-api"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 5
    reviewers:
      - "backend-team"
    labels:
      - "dependencies"
      - "ruby"
    groups:
      rails:
        patterns:
          - "rails*"
          - "activerecord*"
          - "actionpack*"
      testing:
        patterns:
          - "rspec*"
          - "factory_bot*"

  # Node.js (Frontend)
  - package-ecosystem: "npm"
    directory: "/taskflow-frontend"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 5
    reviewers:
      - "frontend-team"
    labels:
      - "dependencies"
      - "javascript"
    groups:
      react:
        patterns:
          - "react*"
          - "@tanstack/*"
      testing:
        patterns:
          - "vitest*"
          - "@testing-library/*"
          - "playwright*"

  # GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    labels:
      - "dependencies"
      - "github-actions"

  # Docker
  - package-ecosystem: "docker"
    directory: "/taskflow-api"
    schedule:
      interval: "weekly"
    labels:
      - "dependencies"
      - "docker"

  - package-ecosystem: "docker"
    directory: "/taskflow-frontend"
    schedule:
      interval: "weekly"
    labels:
      - "dependencies"
      - "docker"
```

---

## Step 7: ブランチ保護ルール

**.github/settings.yml (GitHub Settings App 使用時):**
```yaml
repository:
  default_branch: main
  allow_squash_merge: true
  allow_merge_commit: false
  allow_rebase_merge: true
  delete_branch_on_merge: true

branches:
  - name: main
    protection:
      required_pull_request_reviews:
        required_approving_review_count: 1
        dismiss_stale_reviews: true
        require_code_owner_reviews: true
      required_status_checks:
        strict: true
        contexts:
          - "api-check"
          - "frontend-check"
      enforce_admins: false
      required_linear_history: true
      restrictions: null

  - name: develop
    protection:
      required_pull_request_reviews:
        required_approving_review_count: 1
      required_status_checks:
        strict: false
        contexts:
          - "api-check"
          - "frontend-check"
```

---

## Step 8: 環境変数とシークレット設定

```bash
# GitHub CLI で設定
# Repository Secrets
gh secret set RAILS_MASTER_KEY --body "your-master-key"
gh secret set AWS_ACCESS_KEY_ID --body "AKIA..."
gh secret set AWS_SECRET_ACCESS_KEY --body "..."
gh secret set SLACK_WEBHOOK_URL --body "https://hooks.slack.com/..."
gh secret set CODECOV_TOKEN --body "..."
gh secret set VITE_SENTRY_DSN --body "https://..."

# Repository Variables
gh variable set VITE_API_URL --body "https://api.taskflow.example.com"

# Environment Secrets (staging)
gh secret set DATABASE_URL --env staging --body "postgres://..."
gh secret set REDIS_URL --env staging --body "redis://..."

# Environment Secrets (production)
gh secret set DATABASE_URL --env production --body "postgres://..."
gh secret set REDIS_URL --env production --body "redis://..."
```

---

## まとめ

このレッスンでは以下を実装しました：

- **CI ワークフロー**: テスト、Lint、セキュリティスキャン
- **Docker ビルド**: マルチプラットフォーム対応
- **自動デプロイ**: Kubernetes への継続的デリバリー
- **PR チェック**: 変更検出と必須チェック
- **Dependabot**: 依存関係の自動更新

---

## チャレンジ課題

1. **カナリアデプロイ**: 段階的にトラフィックを切り替えるデプロイを実装してください

2. **Feature Flags**: 機能フラグによるリリース制御を導入してください

3. **Rollback 自動化**: メトリクスベースの自動ロールバックを実装してください

---

## 次のレッスン

[Lesson 19: 本番運用とモニタリング](./lesson-19.md)

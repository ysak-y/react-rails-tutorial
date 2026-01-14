# Lesson 4: RESTful API 設計と OpenAPI 仕様

## このレッスンで学ぶこと

- RESTful API 設計の原則（Richardson 成熟度モデル）
- OpenAPI (Swagger) 仕様による API 定義
- rswag を使用した API ドキュメント自動生成
- 統一レスポンス形式の設計

## なぜ API 設計が重要なのか

API は異なるシステム間の「契約」です。良い API 設計は以下をもたらします：

- **開発者体験**: 直感的で予測可能なインターフェース
- **保守性**: 変更に強い設計
- **ドキュメント**: 自己説明的な API

## 前提条件

- Lesson 2, 3 が完了していること

---

## Step 1: RESTful API の原則

### Richardson 成熟度モデル

| レベル | 説明 |
|--------|------|
| Level 0 | 単一エンドポイント |
| Level 1 | リソースの概念 |
| Level 2 | HTTP メソッドの適切な使用 |
| Level 3 | HATEOAS |

### リソース設計

```
GET    /api/v1/projects           # 一覧
POST   /api/v1/projects           # 作成
GET    /api/v1/projects/:id       # 詳細
PATCH  /api/v1/projects/:id       # 更新
DELETE /api/v1/projects/:id       # 削除

# ネストしたリソース
GET    /api/v1/projects/:id/tasks
POST   /api/v1/projects/:id/tasks
```

---

## Step 2: OpenAPI / rswag のセットアップ

```bash
cd ~/projects/taskflow/taskflow-api
rails generate rswag:install
```

**config/initializers/rswag_api.rb:**
```ruby
# frozen_string_literal: true

Rswag::Api.configure do |c|
  c.openapi_root = Rails.root.join("swagger").to_s
end
```

**config/initializers/rswag_ui.rb:**
```ruby
# frozen_string_literal: true

Rswag::Ui.configure do |c|
  c.openapi_endpoint "/api-docs/v1/swagger.yaml", "API V1 Docs"
end
```

---

## Step 3: Swagger 仕様テンプレート

**spec/swagger_helper.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.configure do |config|
  config.openapi_root = Rails.root.join("swagger").to_s

  config.openapi_specs = {
    "v1/swagger.yaml" => {
      openapi: "3.0.1",
      info: {
        title: "TaskFlow API",
        version: "v1",
        description: "エンタープライズタスク管理システム API"
      },
      paths: {},
      servers: [
        { url: "http://localhost:3000", description: "Development" },
        { url: "https://api.taskflow.example.com", description: "Production" }
      ],
      components: {
        securitySchemes: {
          bearer_auth: {
            type: :http,
            scheme: :bearer,
            bearerFormat: :JWT
          }
        },
        schemas: {
          Error: {
            type: :object,
            properties: {
              error: {
                type: :object,
                properties: {
                  code: { type: :string },
                  message: { type: :string },
                  details: { type: :object }
                },
                required: %w[code message]
              }
            }
          },
          PaginationMeta: {
            type: :object,
            properties: {
              currentPage: { type: :integer },
              totalPages: { type: :integer },
              totalCount: { type: :integer },
              perPage: { type: :integer }
            }
          },
          User: {
            type: :object,
            properties: {
              id: { type: :integer },
              email: { type: :string, format: :email },
              name: { type: :string },
              role: { type: :string, enum: %w[admin member guest] },
              createdAt: { type: :string, format: :"date-time" }
            },
            required: %w[id email name role]
          },
          Project: {
            type: :object,
            properties: {
              id: { type: :integer },
              name: { type: :string },
              description: { type: :string, nullable: true },
              status: { type: :string, enum: %w[active archived] },
              tasksCount: { type: :integer },
              createdAt: { type: :string, format: :"date-time" }
            },
            required: %w[id name status]
          },
          Task: {
            type: :object,
            properties: {
              id: { type: :integer },
              title: { type: :string },
              description: { type: :string, nullable: true },
              status: { type: :string, enum: %w[pending in_progress completed] },
              priority: { type: :string, enum: %w[low medium high urgent] },
              dueDate: { type: :string, format: :date, nullable: true },
              projectId: { type: :integer },
              createdAt: { type: :string, format: :"date-time" }
            },
            required: %w[id title status priority]
          }
        }
      }
    }
  }

  config.openapi_format = :yaml
end
```

---

## Step 4: API テスト作成

**spec/requests/api/v1/health_spec.rb:**
```ruby
# frozen_string_literal: true

require "swagger_helper"

RSpec.describe "Health API", type: :request do
  path "/api/v1/health" do
    get "ヘルスチェック" do
      tags "System"
      produces "application/json"

      response "200", "正常" do
        schema type: :object,
               properties: {
                 status: { type: :string },
                 timestamp: { type: :string, format: :"date-time" },
                 version: { type: :string },
                 checks: { type: :object }
               }

        run_test!
      end
    end
  end
end
```

**spec/requests/api/v1/projects_spec.rb:**
```ruby
# frozen_string_literal: true

require "swagger_helper"

RSpec.describe "Projects API", type: :request do
  let(:user) { create(:user) }
  let(:Authorization) { "Bearer #{JwtService.encode(user_id: user.id)}" }

  path "/api/v1/projects" do
    get "プロジェクト一覧" do
      tags "Projects"
      security [bearer_auth: []]
      produces "application/json"

      parameter name: :page, in: :query, type: :integer, required: false
      parameter name: :per_page, in: :query, type: :integer, required: false
      parameter name: :status, in: :query, type: :string, required: false,
                enum: %w[active archived]

      response "200", "成功" do
        schema type: :object,
               properties: {
                 data: { type: :array, items: { "$ref" => "#/components/schemas/Project" } },
                 meta: { "$ref" => "#/components/schemas/PaginationMeta" }
               }

        before { create_list(:project, 3, user: user) }
        run_test!
      end

      response "401", "認証エラー" do
        let(:Authorization) { nil }
        schema "$ref" => "#/components/schemas/Error"
        run_test!
      end
    end

    post "プロジェクト作成" do
      tags "Projects"
      security [bearer_auth: []]
      consumes "application/json"
      produces "application/json"

      parameter name: :project, in: :body, schema: {
        type: :object,
        properties: {
          project: {
            type: :object,
            properties: {
              name: { type: :string },
              description: { type: :string }
            },
            required: %w[name]
          }
        }
      }

      response "201", "作成成功" do
        let(:project) { { project: { name: "新規プロジェクト" } } }
        schema type: :object,
               properties: { data: { "$ref" => "#/components/schemas/Project" } }
        run_test!
      end

      response "422", "バリデーションエラー" do
        let(:project) { { project: { name: "" } } }
        schema "$ref" => "#/components/schemas/Error"
        run_test!
      end
    end
  end

  path "/api/v1/projects/{id}" do
    parameter name: :id, in: :path, type: :integer

    get "プロジェクト詳細" do
      tags "Projects"
      security [bearer_auth: []]
      produces "application/json"

      response "200", "成功" do
        let(:id) { create(:project, user: user).id }
        schema type: :object,
               properties: { data: { "$ref" => "#/components/schemas/Project" } }
        run_test!
      end

      response "404", "見つからない" do
        let(:id) { 0 }
        schema "$ref" => "#/components/schemas/Error"
        run_test!
      end
    end

    patch "プロジェクト更新" do
      tags "Projects"
      security [bearer_auth: []]
      consumes "application/json"
      produces "application/json"

      parameter name: :project, in: :body, schema: {
        type: :object,
        properties: {
          project: {
            type: :object,
            properties: {
              name: { type: :string },
              description: { type: :string },
              status: { type: :string }
            }
          }
        }
      }

      response "200", "更新成功" do
        let(:id) { create(:project, user: user).id }
        let(:project) { { project: { name: "更新後の名前" } } }
        run_test!
      end
    end

    delete "プロジェクト削除" do
      tags "Projects"
      security [bearer_auth: []]

      response "204", "削除成功" do
        let(:id) { create(:project, user: user).id }
        run_test!
      end
    end
  end
end
```

---

## Step 5: OpenAPI 仕様の生成

```bash
RAILS_ENV=test bundle exec rake rswag:specs:swaggerize
```

---

## Step 6: 統一レスポンス形式

### 成功レスポンス

```json
{
  "data": {
    "id": 1,
    "name": "プロジェクト名",
    "status": "active"
  }
}
```

### 一覧レスポンス

```json
{
  "data": [
    { "id": 1, "name": "プロジェクト1" },
    { "id": 2, "name": "プロジェクト2" }
  ],
  "meta": {
    "currentPage": 1,
    "totalPages": 5,
    "totalCount": 100,
    "perPage": 25
  }
}
```

### エラーレスポンス

```json
{
  "error": {
    "code": "validation_error",
    "message": "Validation failed",
    "details": {
      "name": ["can't be blank"]
    }
  }
}
```

---

## Step 7: シリアライザー実装

**app/serializers/user_serializer.rb:**
```ruby
# frozen_string_literal: true

class UserSerializer < BaseSerializer
  identifier :id
  fields :email, :name, :role
end
```

**app/serializers/project_serializer.rb:**
```ruby
# frozen_string_literal: true

class ProjectSerializer < BaseSerializer
  identifier :id
  fields :name, :description, :status

  association :owner, blueprint: UserSerializer

  field :tasks_count do |project|
    project.tasks.count
  end

  view :list do
    excludes :description
  end

  view :detail do
    association :tasks, blueprint: TaskSerializer
  end
end
```

**app/serializers/task_serializer.rb:**
```ruby
# frozen_string_literal: true

class TaskSerializer < BaseSerializer
  identifier :id
  fields :title, :description, :status, :priority, :due_date

  field :project_id do |task|
    task.project_id
  end

  association :assignee, blueprint: UserSerializer

  view :list do
    excludes :description
  end
end
```

---

## Step 8: コントローラー実装

**app/controllers/api/v1/projects_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class ProjectsController < BaseController
      before_action :authenticate!
      before_action :set_project, only: %i[show update destroy]

      def index
        projects = ProjectRepository.for_user(current_user)
        projects = apply_filters(projects)

        pagy, records = pagy(projects, limit: pagination_params[:per_page])

        render_success(
          ProjectSerializer.render_as_hash(records, view: :list),
          meta: pagination_meta(pagy)
        )
      end

      def show
        render_success(ProjectSerializer.render_as_hash(@project, view: :detail))
      end

      def create
        result = CreateProjectService.call(user: current_user, params: project_params)

        if result.success?
          render_created(ProjectSerializer.render_as_hash(result.data))
        else
          raise result.error
        end
      end

      def update
        result = UpdateProjectService.call(
          project: @project,
          params: project_params,
          user: current_user
        )

        if result.success?
          render_success(ProjectSerializer.render_as_hash(result.data))
        else
          raise result.error
        end
      end

      def destroy
        authorize @project
        @project.destroy!
        render_no_content
      end

      private

      def set_project
        @project = ProjectRepository.find_for_user(params[:id], current_user)
      end

      def project_params
        params.require(:project).permit(:name, :description, :status)
      end

      def apply_filters(scope)
        scope = scope.where(status: params[:status]) if params[:status].present?
        scope = scope.search(params[:q]) if params[:q].present?
        scope
      end

      def pagination_params
        {
          page: params.fetch(:page, 1).to_i,
          per_page: [params.fetch(:per_page, 25).to_i, 100].min
        }
      end
    end
  end
end
```

---

## Step 9: API ドキュメント確認

```bash
rails server
```

ブラウザで `http://localhost:3000/api-docs` にアクセスします。

---

## Step 10: HTTP ステータスコード

| コード | 用途 |
|--------|------|
| 200 OK | 取得・更新成功 |
| 201 Created | 作成成功 |
| 204 No Content | 削除成功 |
| 400 Bad Request | リクエスト形式エラー |
| 401 Unauthorized | 認証エラー |
| 403 Forbidden | 認可エラー |
| 404 Not Found | リソースなし |
| 422 Unprocessable Entity | バリデーションエラー |
| 429 Too Many Requests | レート制限 |
| 500 Internal Server Error | サーバーエラー |

---

## まとめ

このレッスンでは以下を学びました：

- **RESTful API 設計**: Richardson 成熟度モデル
- **OpenAPI 仕様**: rswag による自動ドキュメント生成
- **統一レスポンス形式**: 一貫したデータ構造
- **シリアライザー**: Blueprinter による JSON 構築

---

## チャレンジ課題

1. **タスク API**: `/api/v1/projects/:project_id/tasks` を作成してください

2. **検索 API**: 全文検索エンドポイントを設計してください

3. **バッチ操作**: 複数リソースの一括更新 API を設計してください

---

## 次のレッスン

[Lesson 5: セキュリティ基盤](./lesson-05.md)

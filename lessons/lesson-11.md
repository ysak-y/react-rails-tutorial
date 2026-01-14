# Lesson 11: バックエンドテスト戦略

## このレッスンで学ぶこと

- RSpec によるテスト駆動開発（TDD）
- モデル・サービス・リクエストスペック
- FactoryBot によるテストデータ生成
- テストカバレッジの測定
- CI/CD でのテスト自動化

## なぜテストが重要なのか

- **リグレッション防止**: 変更による既存機能の破壊を防ぐ
- **ドキュメント**: テストは実行可能な仕様書
- **設計改善**: テストしやすいコードは良い設計
- **自信を持ったリファクタリング**: 安全にコードを改善できる

## 前提条件

- Lesson 10 が完了していること

---

## Step 1: RSpec のセットアップ

**Gemfile:**
```ruby
group :development, :test do
  gem "rspec-rails"
  gem "factory_bot_rails"
  gem "faker"
  gem "shoulda-matchers"
  gem "database_cleaner-active_record"
end

group :test do
  gem "simplecov", require: false
  gem "webmock"
  gem "vcr"
  gem "timecop"
end
```

```bash
bundle install
rails generate rspec:install
```

---

## Step 2: RSpec 設定

**spec/rails_helper.rb:**
```ruby
# frozen_string_literal: true

require "simplecov"
SimpleCov.start "rails" do
  add_filter "/spec/"
  add_filter "/config/"
  add_filter "/vendor/"

  add_group "Models", "app/models"
  add_group "Controllers", "app/controllers"
  add_group "Services", "app/services"
  add_group "Policies", "app/policies"
  add_group "Contracts", "app/contracts"
end

require "spec_helper"
ENV["RAILS_ENV"] ||= "test"
require_relative "../config/environment"

abort("The Rails environment is running in production mode!") if Rails.env.production?

require "rspec/rails"

Dir[Rails.root.join("spec", "support", "**", "*.rb")].sort.each { |f| require f }

begin
  ActiveRecord::Migration.maintain_test_schema!
rescue ActiveRecord::PendingMigrationError => e
  abort e.to_s.strip
end

RSpec.configure do |config|
  config.fixture_path = Rails.root.join("spec/fixtures")
  config.use_transactional_fixtures = true
  config.infer_spec_type_from_file_location!
  config.filter_rails_from_backtrace!

  # FactoryBot
  config.include FactoryBot::Syntax::Methods

  # Shoulda Matchers
  Shoulda::Matchers.configure do |shoulda_config|
    shoulda_config.integrate do |with|
      with.test_framework :rspec
      with.library :rails
    end
  end
end
```

---

## Step 3: サポートファイル

**spec/support/auth_helper.rb:**
```ruby
# frozen_string_literal: true

module AuthHelper
  def auth_headers(user)
    token = JwtService.encode(user_id: user.id)
    { "Authorization" => "Bearer #{token}" }
  end

  def json_response
    JSON.parse(response.body, symbolize_names: true)
  end
end

RSpec.configure do |config|
  config.include AuthHelper, type: :request
end
```

**spec/support/shared_examples.rb:**
```ruby
# frozen_string_literal: true

RSpec.shared_examples "requires authentication" do
  it "returns 401 without token" do
    headers.delete("Authorization")
    make_request
    expect(response).to have_http_status(:unauthorized)
  end

  it "returns 401 with invalid token" do
    headers["Authorization"] = "Bearer invalid_token"
    make_request
    expect(response).to have_http_status(:unauthorized)
  end
end

RSpec.shared_examples "returns not found" do
  it "returns 404" do
    make_request
    expect(response).to have_http_status(:not_found)
    expect(json_response[:error][:code]).to eq("not_found")
  end
end

RSpec.shared_examples "returns validation error" do
  it "returns 422 with validation errors" do
    make_request
    expect(response).to have_http_status(:unprocessable_entity)
    expect(json_response[:error][:code]).to eq("validation_error")
  end
end
```

---

## Step 4: ファクトリ定義

**spec/factories/users.rb:**
```ruby
# frozen_string_literal: true

FactoryBot.define do
  factory :user do
    name { Faker::Name.name }
    email { Faker::Internet.unique.email }
    password { "Password123!" }
    password_confirmation { "Password123!" }
    role { :member }

    trait :admin do
      role { :admin }
    end

    trait :owner do
      role { :owner }
    end

    trait :viewer do
      role { :viewer }
    end

    trait :locked do
      locked_at { Time.current }
      failed_attempts { 5 }
    end
  end
end
```

**spec/factories/organizations.rb:**
```ruby
# frozen_string_literal: true

FactoryBot.define do
  factory :organization do
    name { Faker::Company.name }
    slug { Faker::Internet.slug }

    trait :with_members do
      transient do
        member_count { 3 }
      end

      after(:create) do |org, evaluator|
        create_list(:membership, evaluator.member_count, organization: org)
      end
    end
  end
end
```

**spec/factories/projects.rb:**
```ruby
# frozen_string_literal: true

FactoryBot.define do
  factory :project do
    name { Faker::App.name }
    description { Faker::Lorem.paragraph }
    status { :active }
    association :organization
    association :owner, factory: :user

    trait :archived do
      status { :archived }
    end

    trait :with_tasks do
      transient do
        task_count { 5 }
      end

      after(:create) do |project, evaluator|
        create_list(:task, evaluator.task_count, project: project)
      end
    end
  end
end
```

**spec/factories/tasks.rb:**
```ruby
# frozen_string_literal: true

FactoryBot.define do
  factory :task do
    title { Faker::Lorem.sentence }
    description { Faker::Lorem.paragraph }
    status { :pending }
    priority { :medium }
    due_date { 1.week.from_now }
    association :project
    association :created_by, factory: :user

    trait :in_progress do
      status { :in_progress }
    end

    trait :completed do
      status { :completed }
      completed_at { Time.current }
    end

    trait :overdue do
      due_date { 1.week.ago }
    end

    trait :urgent do
      priority { :urgent }
    end
  end
end
```

---

## Step 5: モデルスペック

**spec/models/user_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe User, type: :model do
  describe "associations" do
    it { is_expected.to have_many(:memberships).dependent(:destroy) }
    it { is_expected.to have_many(:organizations).through(:memberships) }
    it { is_expected.to have_many(:owned_projects).class_name("Project") }
  end

  describe "validations" do
    subject { build(:user) }

    it { is_expected.to validate_presence_of(:name) }
    it { is_expected.to validate_presence_of(:email) }
    it { is_expected.to validate_uniqueness_of(:email).case_insensitive }
    it { is_expected.to validate_length_of(:name).is_at_least(2).is_at_most(50) }
  end

  describe "password validation" do
    it "requires minimum 8 characters" do
      user = build(:user, password: "short1!", password_confirmation: "short1!")
      expect(user).not_to be_valid
      expect(user.errors[:password]).to include(/8文字以上/)
    end

    it "requires uppercase letter" do
      user = build(:user, password: "password1!", password_confirmation: "password1!")
      expect(user).not_to be_valid
    end

    it "requires lowercase letter" do
      user = build(:user, password: "PASSWORD1!", password_confirmation: "PASSWORD1!")
      expect(user).not_to be_valid
    end

    it "requires number" do
      user = build(:user, password: "Password!", password_confirmation: "Password!")
      expect(user).not_to be_valid
    end
  end

  describe "#at_least?" do
    it "returns true if user has required role or higher" do
      admin = build(:user, :admin)
      expect(admin.at_least?(:member)).to be true
      expect(admin.at_least?(:admin)).to be true
      expect(admin.at_least?(:owner)).to be false
    end
  end

  describe "#lock!" do
    it "locks the account" do
      user = create(:user)
      user.lock!
      expect(user.locked?).to be true
    end
  end
end
```

**spec/models/project_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe Project, type: :model do
  describe "associations" do
    it { is_expected.to belong_to(:organization) }
    it { is_expected.to belong_to(:owner).class_name("User") }
    it { is_expected.to have_many(:tasks).dependent(:destroy) }
  end

  describe "validations" do
    it { is_expected.to validate_presence_of(:name) }
    it { is_expected.to validate_length_of(:name).is_at_most(100) }
  end

  describe "scopes" do
    describe ".visible" do
      it "excludes deleted projects" do
        active = create(:project, status: :active)
        archived = create(:project, status: :archived)
        deleted = create(:project, status: :deleted)

        visible = described_class.visible

        expect(visible).to include(active, archived)
        expect(visible).not_to include(deleted)
      end
    end
  end

  describe "#owned_by?" do
    it "returns true if user is owner" do
      user = create(:user)
      project = create(:project, owner: user)

      expect(project.owned_by?(user)).to be true
    end

    it "returns false if user is not owner" do
      user = create(:user)
      project = create(:project)

      expect(project.owned_by?(user)).to be false
    end
  end
end
```

---

## Step 6: サービススペック

**spec/services/projects/create_service_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe Projects::CreateService do
  let(:user) { create(:user) }
  let(:organization) { create(:organization) }

  before do
    create(:membership, user: user, organization: organization, role: :member)
  end

  describe "#call" do
    context "with valid params" do
      let(:params) { { name: "Test Project", description: "Description" } }

      it "creates a project" do
        result = described_class.call(
          user: user,
          organization: organization,
          params: params
        )

        expect(result).to be_success
        expect(result.data).to be_a(Project)
        expect(result.data.name).to eq("Test Project")
        expect(result.data.owner).to eq(user)
      end

      it "sets the organization" do
        result = described_class.call(
          user: user,
          organization: organization,
          params: params
        )

        expect(result.data.organization).to eq(organization)
      end
    end

    context "with invalid params" do
      let(:params) { { name: "" } }

      it "returns failure result" do
        result = described_class.call(
          user: user,
          organization: organization,
          params: params
        )

        expect(result).to be_failure
        expect(result.error).to be_a(Errors::ValidationError)
      end

      it "includes validation details" do
        result = described_class.call(
          user: user,
          organization: organization,
          params: params
        )

        expect(result.error.details).to have_key(:name)
      end
    end

    context "when name is too long" do
      let(:params) { { name: "a" * 101 } }

      it "returns failure" do
        result = described_class.call(
          user: user,
          organization: organization,
          params: params
        )

        expect(result).to be_failure
      end
    end
  end
end
```

---

## Step 7: リクエストスペック

**spec/requests/api/v1/projects_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe "API V1 Projects", type: :request do
  let(:user) { create(:user) }
  let(:organization) { create(:organization) }
  let(:headers) { auth_headers(user) }

  before do
    create(:membership, user: user, organization: organization, role: :member)
  end

  describe "GET /api/v1/organizations/:slug/projects" do
    let!(:projects) { create_list(:project, 3, organization: organization) }
    let!(:other_project) { create(:project) }

    def make_request
      get "/api/v1/organizations/#{organization.slug}/projects", headers: headers
    end

    it_behaves_like "requires authentication"

    it "returns organization projects" do
      make_request

      expect(response).to have_http_status(:ok)
      expect(json_response[:data].length).to eq(3)
    end

    it "does not return other organization projects" do
      make_request

      project_ids = json_response[:data].map { |p| p[:id] }
      expect(project_ids).not_to include(other_project.id)
    end

    context "with status filter" do
      before do
        projects.first.update!(status: :archived)
      end

      it "filters by status" do
        get "/api/v1/organizations/#{organization.slug}/projects",
            params: { status: "active" },
            headers: headers

        expect(json_response[:data].length).to eq(2)
      end
    end

    context "with search query" do
      before do
        projects.first.update!(name: "Unique Project Name")
      end

      it "searches by name" do
        get "/api/v1/organizations/#{organization.slug}/projects",
            params: { q: "Unique" },
            headers: headers

        expect(json_response[:data].length).to eq(1)
        expect(json_response[:data].first[:name]).to eq("Unique Project Name")
      end
    end
  end

  describe "POST /api/v1/organizations/:slug/projects" do
    let(:valid_params) do
      {
        project: {
          name: "New Project",
          description: "Project description"
        }
      }
    end

    def make_request
      post "/api/v1/organizations/#{organization.slug}/projects",
           params: valid_params,
           headers: headers,
           as: :json
    end

    it_behaves_like "requires authentication"

    it "creates a project" do
      expect { make_request }.to change(Project, :count).by(1)
      expect(response).to have_http_status(:created)
    end

    it "returns created project" do
      make_request

      expect(json_response[:data][:name]).to eq("New Project")
      expect(json_response[:data][:ownerId]).to eq(user.id)
    end

    context "with invalid params" do
      let(:valid_params) { { project: { name: "" } } }

      it_behaves_like "returns validation error"

      it "does not create project" do
        expect { make_request }.not_to change(Project, :count)
      end
    end

    context "as viewer" do
      before do
        user.memberships.find_by(organization: organization).update!(role: :viewer)
      end

      it "returns 403" do
        make_request
        expect(response).to have_http_status(:forbidden)
      end
    end
  end

  describe "PATCH /api/v1/organizations/:slug/projects/:id" do
    let(:project) { create(:project, organization: organization, owner: user) }
    let(:valid_params) { { project: { name: "Updated Name" } } }

    def make_request
      patch "/api/v1/organizations/#{organization.slug}/projects/#{project.id}",
            params: valid_params,
            headers: headers,
            as: :json
    end

    it_behaves_like "requires authentication"

    it "updates the project" do
      make_request

      expect(response).to have_http_status(:ok)
      expect(project.reload.name).to eq("Updated Name")
    end

    context "when not owner" do
      let(:other_user) { create(:user) }
      let(:project) { create(:project, organization: organization, owner: other_user) }

      before do
        create(:membership, user: other_user, organization: organization)
      end

      it "returns 403" do
        make_request
        expect(response).to have_http_status(:forbidden)
      end

      context "but user is admin" do
        before do
          user.memberships.find_by(organization: organization).update!(role: :admin)
        end

        it "allows update" do
          make_request
          expect(response).to have_http_status(:ok)
        end
      end
    end
  end

  describe "DELETE /api/v1/organizations/:slug/projects/:id" do
    let!(:project) { create(:project, organization: organization, owner: user) }

    def make_request
      delete "/api/v1/organizations/#{organization.slug}/projects/#{project.id}",
             headers: headers
    end

    it_behaves_like "requires authentication"

    it "soft deletes the project" do
      make_request

      expect(response).to have_http_status(:no_content)
      expect(project.reload.status).to eq("deleted")
    end

    context "project not found" do
      def make_request
        delete "/api/v1/organizations/#{organization.slug}/projects/99999",
               headers: headers
      end

      it_behaves_like "returns not found"
    end
  end
end
```

---

## Step 8: ポリシースペック

**spec/policies/project_policy_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe ProjectPolicy, type: :policy do
  let(:organization) { create(:organization) }
  let(:project) { create(:project, organization: organization) }

  subject { described_class }

  permissions :index? do
    it "allows organization members" do
      user = create(:user)
      create(:membership, user: user, organization: organization)

      expect(subject).to permit(user, project)
    end

    it "denies non-members" do
      user = create(:user)

      expect(subject).not_to permit(user, project)
    end
  end

  permissions :create? do
    it "allows members" do
      user = create(:user)
      create(:membership, user: user, organization: organization, role: :member)

      expect(subject).to permit(user, project)
    end

    it "denies viewers" do
      user = create(:user)
      create(:membership, user: user, organization: organization, role: :viewer)

      expect(subject).not_to permit(user, project)
    end
  end

  permissions :update?, :destroy? do
    let(:owner) { project.owner }
    let(:admin) { create(:user) }
    let(:member) { create(:user) }

    before do
      create(:membership, user: owner, organization: organization, role: :member)
      create(:membership, user: admin, organization: organization, role: :admin)
      create(:membership, user: member, organization: organization, role: :member)
    end

    it "allows project owner" do
      expect(subject).to permit(owner, project)
    end

    it "allows admin" do
      expect(subject).to permit(admin, project)
    end

    it "denies other members" do
      expect(subject).not_to permit(member, project)
    end
  end

  describe "Scope" do
    let(:user) { create(:user) }
    let(:other_org) { create(:organization) }

    before do
      create(:membership, user: user, organization: organization, role: :member, accepted_at: Time.current)
      create(:project, organization: organization)
      create(:project, organization: other_org)
    end

    it "returns only accessible projects" do
      scope = described_class::Scope.new(user, Project.all).resolve

      expect(scope.pluck(:organization_id)).to all(eq(organization.id))
    end
  end
end
```

---

## Step 9: テスト実行とカバレッジ

```bash
# 全テスト実行
bundle exec rspec

# 特定のファイル
bundle exec rspec spec/models/user_spec.rb

# 特定のテスト
bundle exec rspec spec/models/user_spec.rb:25

# タグでフィルタ
bundle exec rspec --tag focus

# 並列実行（parallel_tests gem使用）
bundle exec parallel_rspec spec/

# カバレッジレポート生成
open coverage/index.html
```

---

## Step 10: CI 設定

**.github/workflows/test.yml:**
```yaml
name: Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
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
        image: redis:7
        ports:
          - 6379:6379

    env:
      RAILS_ENV: test
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/taskflow_test
      REDIS_URL: redis://localhost:6379/1

    steps:
      - uses: actions/checkout@v4

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true

      - name: Setup database
        run: |
          bundle exec rails db:create
          bundle exec rails db:schema:load

      - name: Run tests
        run: bundle exec rspec --format progress --format RspecJunitFormatter --out tmp/rspec-results.xml

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: coverage/.resultset.json

      - name: Upload test results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: test-results
          path: tmp/rspec-results.xml
```

---

## まとめ

このレッスンでは以下を実装しました：

- **RSpec セットアップ**: テスト環境の構築
- **ファクトリ**: 柔軟なテストデータ生成
- **モデルスペック**: ビジネスロジックのテスト
- **サービススペック**: ユースケースのテスト
- **リクエストスペック**: API エンドポイントのテスト
- **ポリシースペック**: 認可ロジックのテスト
- **CI 統合**: 自動テストパイプライン

---

## チャレンジ課題

1. **テストカバレッジ**: カバレッジ80%以上を達成してください

2. **コントラクトテスト**: OpenAPI スキーマに基づくコントラクトテストを追加してください

3. **パフォーマンステスト**: N+1クエリを検出するテストを追加してください

---

## 次のレッスン

[Lesson 12: フロントエンドテスト](./lesson-12.md)

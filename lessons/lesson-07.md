# Lesson 7: 認可システム（RBAC/ABAC）

## このレッスンで学ぶこと

- ロールベースアクセス制御（RBAC）の設計
- 属性ベースアクセス制御（ABAC）の概念
- Pundit による認可ポリシーの実装
- 階層的権限モデル
- リソースオーナーシップの管理

## なぜ認可が重要なのか

認証（Authentication）は「誰か」を確認し、認可（Authorization）は「何ができるか」を決定します：

- **データ保護**: 権限のないアクセスを防止
- **コンプライアンス**: 監査要件への対応
- **マルチテナント**: 組織間のデータ分離

## 前提条件

- Lesson 6 が完了していること

---

## Step 1: RBAC の設計

### ロール階層

```
Owner (オーナー)
  └── Admin (管理者)
        └── Member (メンバー)
              └── Viewer (閲覧者)
```

### パーミッションマトリックス

| リソース | Owner | Admin | Member | Viewer |
|----------|-------|-------|--------|--------|
| プロジェクト作成 | ✓ | ✓ | ✓ | - |
| プロジェクト編集 | ✓ | ✓ | 自分のみ | - |
| プロジェクト削除 | ✓ | ✓ | 自分のみ | - |
| メンバー招待 | ✓ | ✓ | - | - |
| タスク作成 | ✓ | ✓ | ✓ | - |
| タスク編集 | ✓ | ✓ | ✓ | - |
| 閲覧 | ✓ | ✓ | ✓ | ✓ |

---

## Step 2: Pundit のセットアップ

**Gemfile:**
```ruby
gem "pundit"
```

```bash
bundle install
rails g pundit:install
```

---

## Step 3: ロールモデルの実装

**db/migrate/XXXXXXXX_add_role_to_users.rb:**
```ruby
# frozen_string_literal: true

class AddRoleToUsers < ActiveRecord::Migration[7.2]
  def change
    add_column :users, :role, :integer, default: 0, null: false
    add_index :users, :role
  end
end
```

**app/models/user.rb に追加:**
```ruby
# frozen_string_literal: true

class User < ApplicationRecord
  # ロール定義
  enum :role, {
    viewer: 0,
    member: 1,
    admin: 2,
    owner: 3
  }, prefix: true

  # ロール階層のチェック
  def at_least?(required_role)
    self.class.roles[role] >= self.class.roles[required_role.to_s]
  end

  def can_manage_users?
    role_admin? || role_owner?
  end

  def can_manage_organization?
    role_owner?
  end
end
```

---

## Step 4: 組織モデルの追加

マルチテナントをサポートするための組織モデル：

**db/migrate/XXXXXXXX_create_organizations.rb:**
```ruby
# frozen_string_literal: true

class CreateOrganizations < ActiveRecord::Migration[7.2]
  def change
    create_table :organizations do |t|
      t.string :name, null: false
      t.string :slug, null: false
      t.jsonb :settings, default: {}
      t.timestamps
    end

    add_index :organizations, :slug, unique: true
  end
end
```

**db/migrate/XXXXXXXX_create_memberships.rb:**
```ruby
# frozen_string_literal: true

class CreateMemberships < ActiveRecord::Migration[7.2]
  def change
    create_table :memberships do |t|
      t.references :user, null: false, foreign_key: true
      t.references :organization, null: false, foreign_key: true
      t.integer :role, default: 0, null: false
      t.datetime :invited_at
      t.datetime :accepted_at
      t.timestamps
    end

    add_index :memberships, [:user_id, :organization_id], unique: true
    add_index :memberships, :role
  end
end
```

**app/models/organization.rb:**
```ruby
# frozen_string_literal: true

class Organization < ApplicationRecord
  has_many :memberships, dependent: :destroy
  has_many :users, through: :memberships
  has_many :projects, dependent: :destroy

  validates :name, presence: true, length: { maximum: 100 }
  validates :slug, presence: true, uniqueness: true,
                   format: { with: /\A[a-z0-9-]+\z/ }

  before_validation :generate_slug, on: :create

  private

  def generate_slug
    self.slug ||= name.parameterize if name.present?
  end
end
```

**app/models/membership.rb:**
```ruby
# frozen_string_literal: true

class Membership < ApplicationRecord
  belongs_to :user
  belongs_to :organization

  enum :role, {
    viewer: 0,
    member: 1,
    admin: 2,
    owner: 3
  }, prefix: true

  validates :user_id, uniqueness: { scope: :organization_id }

  scope :accepted, -> { where.not(accepted_at: nil) }
  scope :pending, -> { where(accepted_at: nil) }

  def accepted?
    accepted_at.present?
  end

  def accept!
    update!(accepted_at: Time.current)
  end
end
```

---

## Step 5: プロジェクトモデルの更新

**db/migrate/XXXXXXXX_create_projects.rb:**
```ruby
# frozen_string_literal: true

class CreateProjects < ActiveRecord::Migration[7.2]
  def change
    create_table :projects do |t|
      t.string :name, null: false
      t.text :description
      t.integer :status, default: 0, null: false
      t.references :organization, null: false, foreign_key: true
      t.references :owner, null: false, foreign_key: { to_table: :users }
      t.timestamps
    end

    add_index :projects, [:organization_id, :status]
  end
end
```

**app/models/project.rb:**
```ruby
# frozen_string_literal: true

class Project < ApplicationRecord
  belongs_to :organization
  belongs_to :owner, class_name: "User"
  has_many :tasks, dependent: :destroy
  has_many :project_members, dependent: :destroy
  has_many :members, through: :project_members, source: :user

  enum :status, {
    active: 0,
    archived: 1,
    deleted: 2
  }, prefix: true

  validates :name, presence: true, length: { maximum: 100 }

  scope :visible, -> { where.not(status: :deleted) }

  def owned_by?(user)
    owner_id == user.id
  end
end
```

---

## Step 6: 基本ポリシーの実装

**app/policies/application_policy.rb:**
```ruby
# frozen_string_literal: true

class ApplicationPolicy
  attr_reader :user, :record

  def initialize(user, record)
    @user = user
    @record = record
  end

  def index?
    false
  end

  def show?
    false
  end

  def create?
    false
  end

  def new?
    create?
  end

  def update?
    false
  end

  def edit?
    update?
  end

  def destroy?
    false
  end

  class Scope
    attr_reader :user, :scope

    def initialize(user, scope)
      @user = user
      @scope = scope
    end

    def resolve
      raise NoMethodError, "You must define #resolve in #{self.class}"
    end
  end

  private

  def membership
    @membership ||= user.memberships.find_by(organization: record_organization)
  end

  def record_organization
    case record
    when Organization
      record
    when Project, Task
      record.organization
    else
      nil
    end
  end

  def organization_role?(required_role)
    return false unless membership

    Membership.roles[membership.role] >= Membership.roles[required_role.to_s]
  end

  def organization_owner?
    organization_role?(:owner)
  end

  def organization_admin?
    organization_role?(:admin)
  end

  def organization_member?
    organization_role?(:member)
  end

  def organization_viewer?
    organization_role?(:viewer)
  end
end
```

---

## Step 7: プロジェクトポリシー

**app/policies/project_policy.rb:**
```ruby
# frozen_string_literal: true

class ProjectPolicy < ApplicationPolicy
  def index?
    # 組織のメンバーなら一覧取得可能
    membership.present?
  end

  def show?
    # メンバーまたはプロジェクトメンバーなら閲覧可能
    return true if membership.present?

    record.members.exists?(id: user.id)
  end

  def create?
    # メンバー以上なら作成可能
    organization_member? || organization_admin? || organization_owner?
  end

  def update?
    return true if organization_admin? || organization_owner?

    # 自分が作成したプロジェクトのみ編集可能
    record.owned_by?(user)
  end

  def destroy?
    return true if organization_admin? || organization_owner?

    # 自分が作成したプロジェクトのみ削除可能
    record.owned_by?(user)
  end

  def archive?
    update?
  end

  def manage_members?
    # プロジェクトオーナーまたは組織管理者
    record.owned_by?(user) || organization_admin? || organization_owner?
  end

  class Scope < ApplicationPolicy::Scope
    def resolve
      # 組織内の可視プロジェクトを返す
      if user_membership
        scope.visible.where(organization_id: organization_ids)
      else
        scope.none
      end
    end

    private

    def user_membership
      @user_membership ||= user.memberships.accepted
    end

    def organization_ids
      user_membership.pluck(:organization_id)
    end
  end
end
```

---

## Step 8: タスクポリシー

**app/policies/task_policy.rb:**
```ruby
# frozen_string_literal: true

class TaskPolicy < ApplicationPolicy
  delegate :organization, to: :project

  def index?
    project_accessible?
  end

  def show?
    project_accessible?
  end

  def create?
    project_editable?
  end

  def update?
    return true if project_admin?
    return true if record.assignee_id == user.id

    project_editable?
  end

  def destroy?
    return true if project_admin?

    record.created_by_id == user.id
  end

  def assign?
    project_editable?
  end

  class Scope < ApplicationPolicy::Scope
    def resolve
      # プロジェクトにアクセスできるタスクのみ
      project_ids = ProjectPolicy::Scope.new(user, Project).resolve.pluck(:id)
      scope.where(project_id: project_ids)
    end
  end

  private

  def project
    record.project
  end

  def project_accessible?
    ProjectPolicy.new(user, project).show?
  end

  def project_editable?
    membership = user.memberships.find_by(organization: project.organization)
    return false unless membership

    !membership.role_viewer?
  end

  def project_admin?
    ProjectPolicy.new(user, project).manage_members?
  end
end
```

---

## Step 9: コントローラーへの統合

**app/controllers/api/v1/base_controller.rb に追加:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class BaseController < ApplicationController
      include Pundit::Authorization

      after_action :verify_authorized, except: :index
      after_action :verify_policy_scoped, only: :index

      rescue_from Pundit::NotAuthorizedError, with: :handle_forbidden

      private

      def handle_forbidden(exception)
        render_error(
          code: "forbidden",
          message: I18n.t("errors.forbidden"),
          status: :forbidden,
          details: { policy: exception.policy.class.to_s }
        )
      end

      def current_organization
        @current_organization ||= Organization.find_by!(
          slug: params[:organization_slug]
        )
      rescue ActiveRecord::RecordNotFound
        render_error(
          code: "organization_not_found",
          message: "Organization not found",
          status: :not_found
        )
      end
    end
  end
end
```

**app/controllers/api/v1/projects_controller.rb:**
```ruby
# frozen_string_literal: true

module Api
  module V1
    class ProjectsController < BaseController
      before_action :authenticate!
      before_action :set_organization
      before_action :set_project, only: %i[show update destroy archive]

      def index
        projects = policy_scope(Project)
                   .where(organization: @organization)
        projects = apply_filters(projects)

        pagy, records = pagy(projects)

        render_success(
          ProjectSerializer.render_as_hash(records, view: :list),
          meta: pagination_meta(pagy)
        )
      end

      def show
        authorize @project

        render_success(
          ProjectSerializer.render_as_hash(@project, view: :detail)
        )
      end

      def create
        @project = @organization.projects.build(project_params)
        @project.owner = current_user

        authorize @project

        if @project.save
          render_created(ProjectSerializer.render_as_hash(@project))
        else
          raise Errors::ValidationError.new(
            details: @project.errors.to_hash
          )
        end
      end

      def update
        authorize @project

        if @project.update(project_params)
          render_success(ProjectSerializer.render_as_hash(@project))
        else
          raise Errors::ValidationError.new(
            details: @project.errors.to_hash
          )
        end
      end

      def destroy
        authorize @project

        @project.update!(status: :deleted)

        render_no_content
      end

      def archive
        authorize @project

        @project.update!(status: :archived)

        render_success(ProjectSerializer.render_as_hash(@project))
      end

      private

      def set_organization
        @organization = Organization.find_by!(slug: params[:organization_slug])
      end

      def set_project
        @project = @organization.projects.find(params[:id])
      end

      def project_params
        params.require(:project).permit(:name, :description)
      end

      def apply_filters(scope)
        scope = scope.where(status: params[:status]) if params[:status].present?
        scope = scope.where("name ILIKE ?", "%#{params[:q]}%") if params[:q].present?
        scope.order(created_at: :desc)
      end
    end
  end
end
```

---

## Step 10: 組織スコープ付きルーティング

**config/routes.rb:**
```ruby
# frozen_string_literal: true

Rails.application.routes.draw do
  namespace :api do
    namespace :v1 do
      # ヘルスチェック
      get "health", to: "health#index"

      # 認証
      namespace :auth do
        post "signup", to: "registrations#create"
        post "login", to: "sessions#create"
        post "refresh", to: "sessions#refresh"
        delete "logout", to: "sessions#destroy"
        get "me", to: "me#show"
      end

      # 組織管理
      resources :organizations, param: :slug, only: %i[index show create update] do
        # 組織メンバー
        resources :memberships, only: %i[index create destroy] do
          member do
            patch :update_role
          end
        end

        # プロジェクト
        resources :projects do
          member do
            patch :archive
          end

          # タスク
          resources :tasks do
            member do
              patch :assign
              patch :change_status
            end
          end
        end
      end
    end
  end
end
```

---

## Step 11: 認可のテスト

**spec/policies/project_policy_spec.rb:**
```ruby
# frozen_string_literal: true

require "rails_helper"

RSpec.describe ProjectPolicy, type: :policy do
  let(:organization) { create(:organization) }
  let(:project) { create(:project, organization: organization) }

  subject { described_class }

  describe "index?" do
    context "組織のメンバーの場合" do
      let(:user) { create(:user) }
      before { create(:membership, user: user, organization: organization, role: :member) }

      it { expect(subject.new(user, project).index?).to be true }
    end

    context "組織外のユーザーの場合" do
      let(:user) { create(:user) }

      it { expect(subject.new(user, project).index?).to be false }
    end
  end

  describe "create?" do
    context "viewerの場合" do
      let(:user) { create(:user) }
      before { create(:membership, user: user, organization: organization, role: :viewer) }

      it { expect(subject.new(user, project).create?).to be false }
    end

    context "memberの場合" do
      let(:user) { create(:user) }
      before { create(:membership, user: user, organization: organization, role: :member) }

      it { expect(subject.new(user, project).create?).to be true }
    end
  end

  describe "update?" do
    let(:owner) { project.owner }
    let(:admin_user) { create(:user) }
    let(:member_user) { create(:user) }

    before do
      create(:membership, user: owner, organization: organization, role: :member)
      create(:membership, user: admin_user, organization: organization, role: :admin)
      create(:membership, user: member_user, organization: organization, role: :member)
    end

    it "プロジェクトオーナーは編集可能" do
      expect(subject.new(owner, project).update?).to be true
    end

    it "管理者は編集可能" do
      expect(subject.new(admin_user, project).update?).to be true
    end

    it "他のメンバーは編集不可" do
      expect(subject.new(member_user, project).update?).to be false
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

    it "所属組織のプロジェクトのみ返す" do
      result = described_class::Scope.new(user, Project.all).resolve
      expect(result.pluck(:organization_id).uniq).to eq([organization.id])
    end
  end
end
```

---

## Step 12: ABAC（属性ベースアクセス制御）の拡張

より細かい制御が必要な場合：

**app/services/authorization/attribute_evaluator.rb:**
```ruby
# frozen_string_literal: true

module Authorization
  class AttributeEvaluator
    attr_reader :user, :resource, :action, :context

    def initialize(user:, resource:, action:, context: {})
      @user = user
      @resource = resource
      @action = action
      @context = context
    end

    def authorized?
      rules.all? { |rule| evaluate_rule(rule) }
    end

    private

    def rules
      @rules ||= fetch_rules_for(resource.class.name, action)
    end

    def fetch_rules_for(resource_type, action)
      # 設定やDBからルールを取得
      case [resource_type, action]
      when ["Task", "update"]
        [
          { type: :role, minimum: :member },
          { type: :ownership, check: :assignee_or_creator },
          { type: :time_window, check: :within_business_hours }
        ]
      else
        [{ type: :role, minimum: :viewer }]
      end
    end

    def evaluate_rule(rule)
      case rule[:type]
      when :role
        check_role(rule[:minimum])
      when :ownership
        check_ownership(rule[:check])
      when :time_window
        check_time_window(rule[:check])
      else
        false
      end
    end

    def check_role(minimum_role)
      user_role_level >= role_level(minimum_role)
    end

    def check_ownership(check_type)
      case check_type
      when :assignee_or_creator
        resource.respond_to?(:assignee_id) && resource.assignee_id == user.id ||
          resource.respond_to?(:created_by_id) && resource.created_by_id == user.id
      when :owner
        resource.respond_to?(:owner_id) && resource.owner_id == user.id
      else
        false
      end
    end

    def check_time_window(check_type)
      case check_type
      when :within_business_hours
        current_hour = Time.current.hour
        current_hour >= 9 && current_hour < 18
      else
        true
      end
    end

    def user_role_level
      @user_role_level ||= role_level(user.role)
    end

    def role_level(role)
      { viewer: 0, member: 1, admin: 2, owner: 3 }[role.to_sym] || 0
    end
  end
end
```

---

## まとめ

このレッスンでは以下を実装しました：

- **RBAC 設計**: ロール階層とパーミッションマトリックス
- **Pundit ポリシー**: リソースごとのアクセス制御
- **組織モデル**: マルチテナントのサポート
- **スコープ**: データアクセスの制限
- **ABAC 拡張**: 属性ベースの細粒度制御

---

## チャレンジ課題

1. **カスタムロール**: 動的にロールを作成・管理できる機能を実装してください

2. **権限委譲**: 特定の権限を他のユーザーに一時的に委譲する機能を追加してください

3. **監査ログ**: 認可判定の履歴を記録するシステムを実装してください

---

## 次のレッスン

[Lesson 8: フロントエンド認証・認可](./lesson-08.md)

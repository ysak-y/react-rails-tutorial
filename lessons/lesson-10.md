# Lesson 10: バリデーションとエラーハンドリング

## このレッスンで学ぶこと

- dry-validation による堅牢なバリデーション
- フロントエンド・バックエンド一貫したバリデーション
- グローバルエラーハンドリング
- ユーザーフレンドリーなエラー表示
- バリデーションエラーの国際化

## なぜバリデーションが重要なのか

- **データ整合性**: 不正なデータの保存を防止
- **セキュリティ**: インジェクション攻撃の防止
- **UX向上**: 即座のフィードバックでユーザー体験を改善

## 前提条件

- Lesson 9 が完了していること

---

## Step 1: dry-validation のセットアップ

**Gemfile:**
```ruby
gem "dry-validation"
gem "dry-types"
```

```bash
bundle install
```

---

## Step 2: カスタム型の定義

**app/types/types.rb:**
```ruby
# frozen_string_literal: true

require "dry-types"

module Types
  include Dry.Types()

  # カスタム型
  Email = String.constrained(
    format: /\A[^@\s]+@[^@\s]+\z/
  )

  Password = String.constrained(
    min_size: 8
  )

  UUID = String.constrained(
    format: /\A[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\z/i
  )

  # Enum型
  ProjectStatus = String.enum("active", "archived", "deleted")
  TaskStatus = String.enum("pending", "in_progress", "completed")
  TaskPriority = String.enum("low", "medium", "high", "urgent")
  UserRole = String.enum("viewer", "member", "admin", "owner")
end
```

---

## Step 3: バリデーションコントラクト

**app/contracts/application_contract.rb:**
```ruby
# frozen_string_literal: true

class ApplicationContract < Dry::Validation::Contract
  # 共通設定
  config.messages.backend = :i18n
  config.messages.default_locale = :ja

  # 共通ルール
  register_macro(:email_format) do
    unless /\A[^@\s]+@[^@\s]+\.[^@\s]+\z/.match?(value)
      key.failure(:invalid_email)
    end
  end

  register_macro(:strong_password) do
    if value.length < 8
      key.failure(:too_short)
    elsif !value.match?(/[A-Z]/)
      key.failure(:missing_uppercase)
    elsif !value.match?(/[a-z]/)
      key.failure(:missing_lowercase)
    elsif !value.match?(/[0-9]/)
      key.failure(:missing_number)
    elsif !value.match?(/[!@#$%^&*(),.?":{}|<>]/)
      key.failure(:missing_special)
    end
  end

  register_macro(:no_html_tags) do
    if value.match?(/<[^>]*>/)
      key.failure(:html_not_allowed)
    end
  end

  register_macro(:future_date) do
    if value < Date.current
      key.failure(:must_be_future)
    end
  end
end
```

---

## Step 4: ユーザー登録バリデーション

**app/contracts/users/create_contract.rb:**
```ruby
# frozen_string_literal: true

module Users
  class CreateContract < ApplicationContract
    params do
      required(:name).filled(:string)
      required(:email).filled(:string)
      required(:password).filled(:string)
      required(:password_confirmation).filled(:string)
    end

    rule(:name) do
      key.failure(:too_short) if value.length < 2
      key.failure(:too_long) if value.length > 50
      key.failure(:html_not_allowed) if value.match?(/<[^>]*>/)
    end

    rule(:email).validate(:email_format)

    rule(:email) do
      if User.exists?(email: value.downcase)
        key.failure(:already_taken)
      end
    end

    rule(:password).validate(:strong_password)

    rule(:password, :password_confirmation) do
      if values[:password] != values[:password_confirmation]
        key(:password_confirmation).failure(:must_match)
      end
    end
  end
end
```

---

## Step 5: プロジェクトバリデーション

**app/contracts/projects/create_contract.rb:**
```ruby
# frozen_string_literal: true

module Projects
  class CreateContract < ApplicationContract
    params do
      required(:name).filled(:string)
      optional(:description).maybe(:string)
    end

    rule(:name) do
      key.failure(:too_short) if value.length < 1
      key.failure(:too_long) if value.length > 100
    end

    rule(:description) do
      if value && value.length > 2000
        key.failure(:too_long)
      end
    end
  end
end
```

**app/contracts/projects/update_contract.rb:**
```ruby
# frozen_string_literal: true

module Projects
  class UpdateContract < ApplicationContract
    params do
      optional(:name).filled(:string)
      optional(:description).maybe(:string)
      optional(:status).filled(:string)
    end

    rule(:name) do
      if key? && value
        key.failure(:too_short) if value.length < 1
        key.failure(:too_long) if value.length > 100
      end
    end

    rule(:status) do
      if key? && !%w[active archived].include?(value)
        key.failure(:invalid_status)
      end
    end
  end
end
```

---

## Step 6: タスクバリデーション

**app/contracts/tasks/create_contract.rb:**
```ruby
# frozen_string_literal: true

module Tasks
  class CreateContract < ApplicationContract
    params do
      required(:title).filled(:string)
      optional(:description).maybe(:string)
      optional(:priority).filled(:string)
      optional(:due_date).maybe(:date)
      optional(:assignee_id).maybe(:integer)
    end

    rule(:title) do
      key.failure(:too_short) if value.length < 1
      key.failure(:too_long) if value.length > 200
    end

    rule(:description) do
      if value && value.length > 2000
        key.failure(:too_long)
      end
    end

    rule(:priority) do
      if key? && !%w[low medium high urgent].include?(value)
        key.failure(:invalid_priority)
      end
    end

    rule(:due_date) do
      if value && value < Date.current
        key.failure(:must_be_future)
      end
    end

    rule(:assignee_id) do |context:|
      if value && !context[:organization].users.exists?(id: value)
        key.failure(:invalid_assignee)
      end
    end
  end
end
```

---

## Step 7: サービスでのバリデーション統合

**app/services/projects/create_service.rb:**
```ruby
# frozen_string_literal: true

module Projects
  class CreateService < BaseService
    def initialize(user:, organization:, params:)
      @user = user
      @organization = organization
      @params = params
    end

    def call
      # バリデーション
      validation = CreateContract.new.call(@params)
      return Result.failure(validation_error(validation)) if validation.failure?

      # プロジェクト作成
      project = @organization.projects.build(validation.to_h)
      project.owner = @user

      if project.save
        Result.success(project)
      else
        Result.failure(
          Errors::ValidationError.new(
            details: project.errors.to_hash
          )
        )
      end
    end

    private

    def validation_error(validation)
      Errors::ValidationError.new(
        message: I18n.t("errors.validation_failed"),
        details: format_errors(validation.errors.to_h)
      )
    end

    def format_errors(errors)
      errors.transform_values do |messages|
        messages.map { |msg| translate_error(msg) }
      end
    end

    def translate_error(error)
      case error
      when Symbol
        I18n.t("errors.messages.#{error}", default: error.to_s)
      else
        error.to_s
      end
    end
  end
end
```

---

## Step 8: エラーメッセージの国際化

**config/locales/validation.ja.yml:**
```yaml
ja:
  errors:
    validation_failed: "入力内容に問題があります"
    messages:
      blank: "を入力してください"
      too_short: "が短すぎます"
      too_long: "が長すぎます"
      invalid_email: "の形式が正しくありません"
      already_taken: "はすでに使用されています"
      must_match: "が一致しません"
      missing_uppercase: "に大文字を含めてください"
      missing_lowercase: "に小文字を含めてください"
      missing_number: "に数字を含めてください"
      missing_special: "に特殊文字を含めてください"
      html_not_allowed: "にHTMLタグは使用できません"
      must_be_future: "は未来の日付を指定してください"
      invalid_status: "は無効なステータスです"
      invalid_priority: "は無効な優先度です"
      invalid_assignee: "は無効な担当者です"

  activerecord:
    attributes:
      user:
        name: "名前"
        email: "メールアドレス"
        password: "パスワード"
        password_confirmation: "パスワード（確認）"
      project:
        name: "プロジェクト名"
        description: "説明"
        status: "ステータス"
      task:
        title: "タイトル"
        description: "説明"
        status: "ステータス"
        priority: "優先度"
        due_date: "締切日"
        assignee: "担当者"
```

---

## Step 9: グローバルエラーハンドリング

**app/controllers/concerns/error_handler.rb:**
```ruby
# frozen_string_literal: true

module ErrorHandler
  extend ActiveSupport::Concern

  included do
    rescue_from StandardError, with: :handle_internal_error
    rescue_from Errors::ApplicationError, with: :handle_application_error
    rescue_from ActiveRecord::RecordNotFound, with: :handle_not_found
    rescue_from ActiveRecord::RecordInvalid, with: :handle_record_invalid
    rescue_from ActionController::ParameterMissing, with: :handle_parameter_missing
    rescue_from JWT::DecodeError, with: :handle_jwt_error
  end

  private

  def handle_application_error(exception)
    render_error(
      code: exception.code,
      message: exception.message,
      status: exception.status,
      details: exception.details
    )
  end

  def handle_not_found(exception)
    render_error(
      code: "not_found",
      message: I18n.t("errors.not_found", resource: exception.model),
      status: :not_found
    )
  end

  def handle_record_invalid(exception)
    render_error(
      code: "validation_error",
      message: I18n.t("errors.validation_failed"),
      status: :unprocessable_entity,
      details: exception.record.errors.to_hash
    )
  end

  def handle_parameter_missing(exception)
    render_error(
      code: "parameter_missing",
      message: I18n.t("errors.parameter_missing", param: exception.param),
      status: :bad_request
    )
  end

  def handle_jwt_error(exception)
    render_error(
      code: "invalid_token",
      message: I18n.t("errors.invalid_token"),
      status: :unauthorized
    )
  end

  def handle_internal_error(exception)
    # 本番環境ではエラー詳細を隠す
    Rails.logger.error("Internal error: #{exception.message}")
    Rails.logger.error(exception.backtrace.join("\n"))

    # エラー監視サービスに通知
    ErrorReporter.report(exception) if defined?(ErrorReporter)

    render_error(
      code: "internal_error",
      message: Rails.env.production? ? I18n.t("errors.internal") : exception.message,
      status: :internal_server_error
    )
  end

  def render_error(code:, message:, status:, details: nil)
    error_body = {
      error: {
        code: code,
        message: message
      }
    }

    error_body[:error][:details] = details if details.present?

    render json: error_body, status: status
  end
end
```

---

## Step 10: フロントエンド - バリデーションスキーマ

**src/lib/validations/index.ts:**
```typescript
import { z } from 'zod';

// 共通バリデーション
export const emailSchema = z
  .string()
  .min(1, 'メールアドレスを入力してください')
  .email('有効なメールアドレスを入力してください');

export const passwordSchema = z
  .string()
  .min(8, 'パスワードは8文字以上で入力してください')
  .regex(/[A-Z]/, '大文字を含めてください')
  .regex(/[a-z]/, '小文字を含めてください')
  .regex(/[0-9]/, '数字を含めてください')
  .regex(/[!@#$%^&*(),.?":{}|<>]/, '特殊文字を含めてください');

export const nameSchema = z
  .string()
  .min(2, '名前は2文字以上で入力してください')
  .max(50, '名前は50文字以内で入力してください')
  .refine((val) => !/<[^>]*>/.test(val), 'HTMLタグは使用できません');

// ユーザー登録
export const signupSchema = z
  .object({
    name: nameSchema,
    email: emailSchema,
    password: passwordSchema,
    passwordConfirmation: z.string(),
  })
  .refine((data) => data.password === data.passwordConfirmation, {
    message: 'パスワードが一致しません',
    path: ['passwordConfirmation'],
  });

// ログイン
export const loginSchema = z.object({
  email: emailSchema,
  password: z.string().min(1, 'パスワードを入力してください'),
});

// プロジェクト
export const projectSchema = z.object({
  name: z
    .string()
    .min(1, 'プロジェクト名を入力してください')
    .max(100, '100文字以内で入力してください'),
  description: z
    .string()
    .max(2000, '2000文字以内で入力してください')
    .optional(),
});

// タスク
export const taskSchema = z.object({
  title: z
    .string()
    .min(1, 'タイトルを入力してください')
    .max(200, '200文字以内で入力してください'),
  description: z
    .string()
    .max(2000, '2000文字以内で入力してください')
    .optional(),
  priority: z.enum(['low', 'medium', 'high', 'urgent']).optional(),
  dueDate: z
    .string()
    .optional()
    .refine(
      (val) => {
        if (!val) return true;
        return new Date(val) >= new Date(new Date().toDateString());
      },
      { message: '過去の日付は指定できません' }
    ),
  assigneeId: z.number().optional(),
});

// 型のエクスポート
export type SignupFormData = z.infer<typeof signupSchema>;
export type LoginFormData = z.infer<typeof loginSchema>;
export type ProjectFormData = z.infer<typeof projectSchema>;
export type TaskFormData = z.infer<typeof taskSchema>;
```

---

## Step 11: エラーバウンダリ

**src/components/errors/ErrorBoundary.tsx:**
```typescript
import { Component, type ReactNode, type ErrorInfo } from 'react';
import { Button } from '@/components/ui/Button';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Uncaught error:', error, errorInfo);
    this.props.onError?.(error, errorInfo);

    // エラー報告サービスに送信
    if (import.meta.env.PROD) {
      // Sentry.captureException(error);
    }
  }

  handleReset = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      if (this.props.fallback) {
        return this.props.fallback;
      }

      return (
        <div className="min-h-screen flex items-center justify-center bg-gray-50">
          <div className="max-w-md w-full bg-white shadow-lg rounded-lg p-8 text-center">
            <div className="text-red-500 text-6xl mb-4">!</div>
            <h1 className="text-2xl font-bold text-gray-900 mb-2">
              エラーが発生しました
            </h1>
            <p className="text-gray-600 mb-6">
              予期しないエラーが発生しました。ページを再読み込みしてください。
            </p>

            {import.meta.env.DEV && this.state.error && (
              <pre className="text-left text-xs bg-gray-100 p-4 rounded mb-6 overflow-auto">
                {this.state.error.message}
              </pre>
            )}

            <div className="flex gap-4 justify-center">
              <Button onClick={() => window.location.reload()}>
                ページを再読み込み
              </Button>
              <Button variant="outline" onClick={this.handleReset}>
                再試行
              </Button>
            </div>
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

## Step 12: API エラーハンドリング

**src/lib/api/errors.ts:**
```typescript
export class ApiError extends Error {
  constructor(
    public code: string,
    message: string,
    public status: number,
    public details?: Record<string, string[]>
  ) {
    super(message);
    this.name = 'ApiError';
  }

  get isValidationError(): boolean {
    return this.code === 'validation_error';
  }

  get isAuthenticationError(): boolean {
    return this.code === 'unauthorized' || this.code === 'invalid_token';
  }

  get isAuthorizationError(): boolean {
    return this.code === 'forbidden';
  }

  get isNotFoundError(): boolean {
    return this.code === 'not_found';
  }

  getFieldErrors(): Record<string, string> {
    if (!this.details) return {};

    return Object.entries(this.details).reduce(
      (acc, [field, messages]) => {
        acc[field] = messages[0] ?? '';
        return acc;
      },
      {} as Record<string, string>
    );
  }
}

export async function parseApiError(response: Response): Promise<ApiError> {
  try {
    const body = await response.json();
    const error = body.error;

    return new ApiError(
      error.code,
      error.message,
      response.status,
      error.details
    );
  } catch {
    return new ApiError(
      'unknown_error',
      'エラーが発生しました',
      response.status
    );
  }
}
```

**src/hooks/useApiError.ts:**
```typescript
import { useState, useCallback } from 'react';
import { ApiError } from '@/lib/api/errors';
import { useToast } from '@/hooks/useToast';

export function useApiError() {
  const [fieldErrors, setFieldErrors] = useState<Record<string, string>>({});
  const { toast } = useToast();

  const handleError = useCallback(
    (error: unknown) => {
      if (error instanceof ApiError) {
        if (error.isValidationError) {
          setFieldErrors(error.getFieldErrors());
        } else {
          toast({
            title: error.message,
            variant: 'error',
          });
        }
      } else if (error instanceof Error) {
        toast({
          title: error.message || 'エラーが発生しました',
          variant: 'error',
        });
      }
    },
    [toast]
  );

  const clearErrors = useCallback(() => {
    setFieldErrors({});
  }, []);

  return {
    fieldErrors,
    handleError,
    clearErrors,
  };
}
```

---

## まとめ

このレッスンでは以下を実装しました：

- **dry-validation**: 型安全なバリデーションコントラクト
- **Zod スキーマ**: フロントエンドでの一貫したバリデーション
- **国際化**: エラーメッセージの多言語対応
- **エラーバウンダリ**: React コンポーネントのエラーハンドリング
- **API エラー処理**: 構造化されたエラーレスポンス

---

## チャレンジ課題

1. **カスタムバリデーション**: 電話番号や郵便番号のバリデーションを追加してください

2. **非同期バリデーション**: メールアドレスの重複チェックをリアルタイムで行う機能を実装してください

3. **フォーム永続化**: 入力途中のフォームデータをローカルストレージに保存する機能を追加してください

---

## 次のレッスン

[Lesson 11: バックエンドテスト戦略](./lesson-11.md)

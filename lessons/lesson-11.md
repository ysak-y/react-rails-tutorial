# Lesson 11: テストの書き方

## このレッスンで学ぶこと

- RSpecを使ったRails APIのテスト
- モデルスペックの書き方
- リクエストスペックの書き方
- Jest + React Testing Libraryでのフロントエンドテスト
- テスト駆動開発（TDD）の基礎

## 前提条件

- Lesson 10が完了していること
- アプリケーションが正常に動作していること

---

## Part 1: Rails APIのテスト

### Step 1: RSpecのセットアップ

**Gemfile** に追加：

```ruby
group :development, :test do
  gem "rspec-rails"
  gem "factory_bot_rails"
  gem "faker"
end
```

インストールと初期設定：

```bash
cd ~/taskflow/taskflow-api
bundle install
rails generate rspec:install
```

---

### Step 2: RSpec設定

**spec/rails_helper.rb** に追加：

```ruby
# ファイルの先頭付近に追加
require 'factory_bot_rails'

RSpec.configure do |config|
  # FactoryBot のメソッドを直接呼び出せるようにする
  config.include FactoryBot::Syntax::Methods

  # トランザクションでデータベースをクリーンに保つ
  config.use_transactional_fixtures = true
end
```

---

### Step 3: ファクトリの作成

**spec/factories/users.rb** (新規作成)
```ruby
FactoryBot.define do
  factory :user do
    name { Faker::Name.name }
    email { Faker::Internet.unique.email }
    password { 'password123' }
    password_confirmation { 'password123' }
  end
end
```

**spec/factories/projects.rb** (新規作成)
```ruby
FactoryBot.define do
  factory :project do
    name { Faker::App.name }
    description { Faker::Lorem.paragraph }
    association :user
  end
end
```

**spec/factories/tasks.rb** (新規作成)
```ruby
FactoryBot.define do
  factory :task do
    title { Faker::Lorem.sentence }
    description { Faker::Lorem.paragraph }
    status { :pending }
    due_date { Faker::Date.forward(days: 30) }
    association :project
  end
end
```

ディレクトリを作成：

```bash
mkdir -p spec/factories
```

---

### Step 4: モデルスペック

**spec/models/user_spec.rb** (新規作成)
```ruby
require 'rails_helper'

RSpec.describe User, type: :model do
  describe 'バリデーション' do
    it '有効な属性であれば有効であること' do
      user = build(:user)
      expect(user).to be_valid
    end

    it 'emailがなければ無効であること' do
      user = build(:user, email: nil)
      expect(user).not_to be_valid
      expect(user.errors[:email]).to include('を入力してください')
    end

    it 'emailが重複していれば無効であること' do
      create(:user, email: 'test@example.com')
      user = build(:user, email: 'test@example.com')
      expect(user).not_to be_valid
    end

    it 'emailの形式が不正であれば無効であること' do
      user = build(:user, email: 'invalid-email')
      expect(user).not_to be_valid
    end

    it 'nameがなければ無効であること' do
      user = build(:user, name: nil)
      expect(user).not_to be_valid
    end

    it 'passwordが6文字未満であれば無効であること' do
      user = build(:user, password: '12345', password_confirmation: '12345')
      expect(user).not_to be_valid
    end
  end

  describe 'アソシエーション' do
    it 'プロジェクトを複数持てること' do
      user = create(:user)
      create_list(:project, 3, user: user)
      expect(user.projects.count).to eq 3
    end

    it 'ユーザー削除時にプロジェクトも削除されること' do
      user = create(:user)
      create(:project, user: user)
      expect { user.destroy }.to change(Project, :count).by(-1)
    end
  end
end
```

**spec/models/project_spec.rb** (新規作成)
```ruby
require 'rails_helper'

RSpec.describe Project, type: :model do
  describe 'バリデーション' do
    it '有効な属性であれば有効であること' do
      project = build(:project)
      expect(project).to be_valid
    end

    it 'nameがなければ無効であること' do
      project = build(:project, name: nil)
      expect(project).not_to be_valid
    end

    it 'nameが100文字を超えると無効であること' do
      project = build(:project, name: 'a' * 101)
      expect(project).not_to be_valid
    end
  end

  describe 'アソシエーション' do
    it 'タスクを複数持てること' do
      project = create(:project)
      create_list(:task, 3, project: project)
      expect(project.tasks.count).to eq 3
    end
  end
end
```

**spec/models/task_spec.rb** (新規作成)
```ruby
require 'rails_helper'

RSpec.describe Task, type: :model do
  describe 'バリデーション' do
    it '有効な属性であれば有効であること' do
      task = build(:task)
      expect(task).to be_valid
    end

    it 'titleがなければ無効であること' do
      task = build(:task, title: nil)
      expect(task).not_to be_valid
    end
  end

  describe 'enum' do
    it 'ステータスを正しく管理できること' do
      task = create(:task, status: :pending)
      expect(task.pending?).to be true

      task.in_progress!
      expect(task.in_progress?).to be true

      task.completed!
      expect(task.completed?).to be true
    end
  end
end
```

ディレクトリを作成：

```bash
mkdir -p spec/models
```

---

### Step 5: リクエストスペック用のヘルパー

**spec/support/auth_helper.rb** (新規作成)
```ruby
module AuthHelper
  def auth_headers(user)
    token = JwtService.encode(user_id: user.id)
    { 'Authorization' => "Bearer #{token}" }
  end
end

RSpec.configure do |config|
  config.include AuthHelper, type: :request
end
```

**spec/rails_helper.rb** に追加：

```ruby
# supportディレクトリのファイルを読み込む
Dir[Rails.root.join('spec', 'support', '**', '*.rb')].sort.each { |f| require f }
```

ディレクトリを作成：

```bash
mkdir -p spec/support
```

---

### Step 6: 認証APIのリクエストスペック

**spec/requests/api/v1/auth_spec.rb** (新規作成)
```ruby
require 'rails_helper'

RSpec.describe 'Auth API', type: :request do
  describe 'POST /api/v1/auth/signup' do
    let(:valid_params) do
      {
        user: {
          name: 'テストユーザー',
          email: 'test@example.com',
          password: 'password123',
          password_confirmation: 'password123'
        }
      }
    end

    context '有効なパラメータの場合' do
      it 'ユーザーが作成されること' do
        expect {
          post '/api/v1/auth/signup', params: valid_params
        }.to change(User, :count).by(1)
      end

      it '201 createdが返ること' do
        post '/api/v1/auth/signup', params: valid_params
        expect(response).to have_http_status(:created)
      end

      it 'JWTトークンが返ること' do
        post '/api/v1/auth/signup', params: valid_params
        json = JSON.parse(response.body)
        expect(json['token']).to be_present
      end
    end

    context '無効なパラメータの場合' do
      it 'emailが重複している場合エラーになること' do
        create(:user, email: 'test@example.com')
        post '/api/v1/auth/signup', params: valid_params
        expect(response).to have_http_status(:unprocessable_entity)
      end
    end
  end

  describe 'POST /api/v1/auth/login' do
    let!(:user) { create(:user, email: 'test@example.com', password: 'password123') }

    context '正しい認証情報の場合' do
      it 'ログインできること' do
        post '/api/v1/auth/login', params: { email: 'test@example.com', password: 'password123' }
        expect(response).to have_http_status(:ok)
        expect(JSON.parse(response.body)['token']).to be_present
      end
    end

    context '間違った認証情報の場合' do
      it '401が返ること' do
        post '/api/v1/auth/login', params: { email: 'test@example.com', password: 'wrong' }
        expect(response).to have_http_status(:unauthorized)
      end
    end
  end

  describe 'GET /api/v1/auth/me' do
    let(:user) { create(:user) }

    context '認証済みの場合' do
      it 'ユーザー情報が返ること' do
        get '/api/v1/auth/me', headers: auth_headers(user)
        expect(response).to have_http_status(:ok)
        json = JSON.parse(response.body)
        expect(json['user']['id']).to eq user.id
      end
    end

    context '未認証の場合' do
      it '401が返ること' do
        get '/api/v1/auth/me'
        expect(response).to have_http_status(:unauthorized)
      end
    end
  end
end
```

ディレクトリを作成：

```bash
mkdir -p spec/requests/api/v1
```

---

### Step 7: プロジェクトAPIのリクエストスペック

**spec/requests/api/v1/projects_spec.rb** (新規作成)
```ruby
require 'rails_helper'

RSpec.describe 'Projects API', type: :request do
  let(:user) { create(:user) }
  let(:headers) { auth_headers(user) }

  describe 'GET /api/v1/projects' do
    before do
      create_list(:project, 3, user: user)
      create(:project) # 別ユーザーのプロジェクト
    end

    it '自分のプロジェクト一覧を取得できること' do
      get '/api/v1/projects', headers: headers
      expect(response).to have_http_status(:ok)
      json = JSON.parse(response.body)
      expect(json['projects'].length).to eq 3
    end
  end

  describe 'POST /api/v1/projects' do
    let(:valid_params) { { project: { name: 'テストプロジェクト', description: '説明' } } }

    it 'プロジェクトを作成できること' do
      expect {
        post '/api/v1/projects', params: valid_params, headers: headers
      }.to change(Project, :count).by(1)
      expect(response).to have_http_status(:created)
    end

    it 'nameがない場合エラーになること' do
      post '/api/v1/projects', params: { project: { name: '' } }, headers: headers
      expect(response).to have_http_status(:unprocessable_entity)
    end
  end

  describe 'PATCH /api/v1/projects/:id' do
    let!(:project) { create(:project, user: user) }

    it 'プロジェクトを更新できること' do
      patch "/api/v1/projects/#{project.id}",
            params: { project: { name: '更新後の名前' } },
            headers: headers
      expect(response).to have_http_status(:ok)
      expect(project.reload.name).to eq '更新後の名前'
    end

    it '他人のプロジェクトは更新できないこと' do
      other_project = create(:project)
      patch "/api/v1/projects/#{other_project.id}",
            params: { project: { name: '更新' } },
            headers: headers
      expect(response).to have_http_status(:not_found)
    end
  end

  describe 'DELETE /api/v1/projects/:id' do
    let!(:project) { create(:project, user: user) }

    it 'プロジェクトを削除できること' do
      expect {
        delete "/api/v1/projects/#{project.id}", headers: headers
      }.to change(Project, :count).by(-1)
      expect(response).to have_http_status(:ok)
    end
  end
end
```

---

### Step 8: テストの実行

```bash
cd ~/taskflow/taskflow-api
bundle exec rspec
```

特定のファイルだけ実行：

```bash
bundle exec rspec spec/models/user_spec.rb
```

---

## Part 2: React フロントエンドのテスト

### Step 9: テスト環境のセットアップ

```bash
cd ~/taskflow/taskflow-frontend
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**vite.config.js** を更新：

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.js',
  },
});
```

---

### Step 10: テストセットアップファイル

**src/test/setup.js** (新規作成)
```javascript
import '@testing-library/jest-dom';
import { vi } from 'vitest';

// localStorageのモック
const localStorageMock = {
  getItem: vi.fn(),
  setItem: vi.fn(),
  removeItem: vi.fn(),
  clear: vi.fn(),
};
global.localStorage = localStorageMock;

// window.confirmのモック
global.confirm = vi.fn(() => true);
```

ディレクトリを作成：

```bash
mkdir src/test
```

---

### Step 11: コンポーネントのテスト

**src/components/FormInput.test.jsx** (新規作成)
```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import FormInput from './FormInput';

describe('FormInput', () => {
  it('ラベルが表示されること', () => {
    render(
      <FormInput
        label="メールアドレス"
        name="email"
        value=""
        onChange={() => {}}
      />
    );
    expect(screen.getByText('メールアドレス')).toBeInTheDocument();
  });

  it('必須マークが表示されること', () => {
    render(
      <FormInput
        label="メールアドレス"
        name="email"
        value=""
        onChange={() => {}}
        required
      />
    );
    expect(screen.getByText('*')).toBeInTheDocument();
  });

  it('エラーメッセージが表示されること', () => {
    render(
      <FormInput
        label="メールアドレス"
        name="email"
        value=""
        onChange={() => {}}
        error="メールアドレスを入力してください"
      />
    );
    expect(screen.getByText('メールアドレスを入力してください')).toBeInTheDocument();
  });

  it('入力時にonChangeが呼ばれること', async () => {
    const handleChange = vi.fn();
    const user = userEvent.setup();

    render(
      <FormInput
        label="メールアドレス"
        name="email"
        value=""
        onChange={handleChange}
      />
    );

    const input = screen.getByRole('textbox');
    await user.type(input, 'test@example.com');

    expect(handleChange).toHaveBeenCalled();
  });

  it('disabledの場合入力できないこと', () => {
    render(
      <FormInput
        label="メールアドレス"
        name="email"
        value=""
        onChange={() => {}}
        disabled
      />
    );
    expect(screen.getByRole('textbox')).toBeDisabled();
  });
});
```

---

### Step 12: カスタムフックのテスト

**src/hooks/useApi.test.js** (新規作成)
```javascript
import { renderHook, act, waitFor } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useApi } from './useApi';

describe('useApi', () => {
  it('初期状態が正しいこと', () => {
    const mockFn = vi.fn();
    const { result } = renderHook(() => useApi(mockFn));

    expect(result.current.data).toBeNull();
    expect(result.current.loading).toBe(false);
    expect(result.current.error).toBeNull();
  });

  it('APIが成功した場合dataが設定されること', async () => {
    const mockData = { id: 1, name: 'Test' };
    const mockFn = vi.fn().mockResolvedValue(mockData);
    const { result } = renderHook(() => useApi(mockFn));

    await act(async () => {
      await result.current.execute();
    });

    expect(result.current.data).toEqual(mockData);
    expect(result.current.error).toBeNull();
  });

  it('API呼び出し中はloadingがtrueになること', async () => {
    const mockFn = vi.fn().mockImplementation(
      () => new Promise((resolve) => setTimeout(() => resolve({}), 100))
    );
    const { result } = renderHook(() => useApi(mockFn));

    act(() => {
      result.current.execute();
    });

    expect(result.current.loading).toBe(true);

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });
  });

  it('APIが失敗した場合errorが設定されること', async () => {
    const mockFn = vi.fn().mockRejectedValue({
      response: { data: { error: 'エラーが発生しました' } }
    });
    const { result } = renderHook(() => useApi(mockFn));

    await act(async () => {
      try {
        await result.current.execute();
      } catch (e) {
        // エラーは想定通り
      }
    });

    expect(result.current.error).toBe('エラーが発生しました');
  });
});
```

---

### Step 13: package.jsonにテストスクリプトを追加

**package.json** に追加：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

### Step 14: テストの実行

```bash
# テストを実行（ウォッチモード）
npm test

# 一度だけ実行
npm test -- --run

# カバレッジ付きで実行
npm run test:coverage
```

---

## Step 15: Gitにコミット

```bash
# Rails側
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add RSpec tests for models and requests"

# React側
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add Vitest tests for components and hooks"
```

---

## まとめ

このレッスンでは以下を学びました：

**Rails側：**
- RSpecのセットアップ
- FactoryBotでのテストデータ作成
- モデルスペック（バリデーション、アソシエーション）
- リクエストスペック（API エンドポイントのテスト）

**React側：**
- Vitest + React Testing Libraryのセットアップ
- コンポーネントのテスト
- カスタムフックのテスト

次のレッスンでは、アプリケーションをデプロイします。

---

## チャレンジ課題

1. タスクAPIのリクエストスペックを追加してみましょう

2. ログインページのコンポーネントテストを作成してみましょう

3. テストカバレッジを80%以上にしてみましょう

---

## 次のレッスン

[Lesson 12: デプロイメント](./lesson-12.md)

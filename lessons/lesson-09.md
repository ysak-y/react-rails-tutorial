# Lesson 9: UIの改善とバリデーション

## このレッスンで学ぶこと

- TailwindCSSの導入と活用
- フロントエンドバリデーションの実装
- バックエンドエラーの適切な表示
- ローディング状態の改善
- トースト通知の実装

## 前提条件

- Lesson 8が完了していること
- プロジェクトとタスクのCRUD機能が動作していること

---

## Step 1: TailwindCSSのインストール

TailwindCSSはユーティリティファーストのCSSフレームワークです。

```bash
cd ~/taskflow/taskflow-frontend
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

---

## Step 2: Tailwind設定

**tailwind.config.js** を編集：

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0f1f5',
          100: '#d9dce6',
          500: '#1a1a2e',
          600: '#151527',
          700: '#101020',
        },
      },
    },
  },
  plugins: [],
}
```

**src/index.css** を更新：

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen,
    Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

/* カスタムコンポーネントクラス */
@layer components {
  .btn {
    @apply px-4 py-2 rounded font-medium transition-colors duration-200;
  }

  .btn-primary {
    @apply bg-primary-500 text-white hover:bg-primary-600;
  }

  .btn-secondary {
    @apply bg-gray-500 text-white hover:bg-gray-600;
  }

  .btn-danger {
    @apply bg-red-500 text-white hover:bg-red-600;
  }

  .btn-sm {
    @apply px-3 py-1.5 text-sm;
  }

  .form-input {
    @apply w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent;
  }

  .form-label {
    @apply block mb-1 font-medium text-gray-700;
  }

  .card {
    @apply bg-white rounded-lg shadow p-6;
  }
}
```

---

## Step 3: バリデーションユーティリティの作成

**src/utils/validation.js** (新規作成)
```javascript
export const validateEmail = (email) => {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return re.test(email);
};

export const validatePassword = (password) => {
  return password.length >= 6;
};

export const validateRequired = (value) => {
  return value && value.trim().length > 0;
};

export const validateMaxLength = (value, max) => {
  return !value || value.length <= max;
};

export const validateMinLength = (value, min) => {
  return value && value.length >= min;
};

// フォームバリデーションヘルパー
export const validateForm = (data, rules) => {
  const errors = {};

  Object.keys(rules).forEach((field) => {
    const value = data[field];
    const fieldRules = rules[field];

    if (fieldRules.required && !validateRequired(value)) {
      errors[field] = fieldRules.requiredMessage || 'この項目は必須です';
      return;
    }

    if (fieldRules.email && value && !validateEmail(value)) {
      errors[field] = 'メールアドレスの形式が正しくありません';
      return;
    }

    if (fieldRules.minLength && value && !validateMinLength(value, fieldRules.minLength)) {
      errors[field] = `${fieldRules.minLength}文字以上で入力してください`;
      return;
    }

    if (fieldRules.maxLength && value && !validateMaxLength(value, fieldRules.maxLength)) {
      errors[field] = `${fieldRules.maxLength}文字以内で入力してください`;
      return;
    }

    if (fieldRules.match && value !== data[fieldRules.match]) {
      errors[field] = fieldRules.matchMessage || '値が一致しません';
      return;
    }

    if (fieldRules.custom && value) {
      const customError = fieldRules.custom(value, data);
      if (customError) {
        errors[field] = customError;
      }
    }
  });

  return errors;
};
```

ディレクトリを作成：

```bash
mkdir src/utils
```

---

## Step 4: 共通入力コンポーネントの作成

**src/components/FormInput.jsx** (新規作成)
```jsx
function FormInput({
  label,
  type = 'text',
  name,
  value,
  onChange,
  error,
  required = false,
  disabled = false,
  placeholder,
  maxLength,
  ...props
}) {
  return (
    <div className="mb-4">
      {label && (
        <label htmlFor={name} className="form-label">
          {label}
          {required && <span className="text-red-500 ml-1">*</span>}
        </label>
      )}
      <input
        type={type}
        id={name}
        name={name}
        value={value}
        onChange={onChange}
        disabled={disabled}
        placeholder={placeholder}
        maxLength={maxLength}
        className={`form-input ${error ? 'border-red-500 focus:ring-red-500' : ''} ${
          disabled ? 'bg-gray-100 cursor-not-allowed' : ''
        }`}
        {...props}
      />
      {error && (
        <p className="mt-1 text-sm text-red-500">{error}</p>
      )}
      {maxLength && (
        <p className="mt-1 text-xs text-gray-400 text-right">
          {value?.length || 0} / {maxLength}
        </p>
      )}
    </div>
  );
}

export default FormInput;
```

---

## Step 5: トースト通知システムの作成

**src/contexts/ToastContext.jsx** (新規作成)
```jsx
import { createContext, useContext, useState, useCallback } from 'react';

const ToastContext = createContext(null);

export function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([]);

  const addToast = useCallback((message, type = 'info', duration = 3000) => {
    const id = Date.now();
    setToasts((prev) => [...prev, { id, message, type }]);

    setTimeout(() => {
      setToasts((prev) => prev.filter((toast) => toast.id !== id));
    }, duration);
  }, []);

  const success = useCallback((message) => addToast(message, 'success'), [addToast]);
  const error = useCallback((message) => addToast(message, 'error'), [addToast]);
  const info = useCallback((message) => addToast(message, 'info'), [addToast]);
  const warning = useCallback((message) => addToast(message, 'warning'), [addToast]);

  const removeToast = useCallback((id) => {
    setToasts((prev) => prev.filter((toast) => toast.id !== id));
  }, []);

  return (
    <ToastContext.Provider value={{ success, error, info, warning }}>
      {children}
      <ToastContainer toasts={toasts} onRemove={removeToast} />
    </ToastContext.Provider>
  );
}

function ToastContainer({ toasts, onRemove }) {
  if (toasts.length === 0) return null;

  return (
    <div className="fixed bottom-4 right-4 z-50 flex flex-col gap-2">
      {toasts.map((toast) => (
        <Toast key={toast.id} toast={toast} onRemove={onRemove} />
      ))}
    </div>
  );
}

function Toast({ toast, onRemove }) {
  const bgColors = {
    success: 'bg-green-500',
    error: 'bg-red-500',
    info: 'bg-blue-500',
    warning: 'bg-yellow-500',
  };

  return (
    <div
      className={`${bgColors[toast.type]} text-white px-4 py-3 rounded-lg shadow-lg flex items-center gap-3 min-w-[300px] animate-slide-in`}
    >
      <span className="flex-1">{toast.message}</span>
      <button
        onClick={() => onRemove(toast.id)}
        className="text-white/80 hover:text-white"
      >
        &times;
      </button>
    </div>
  );
}

export function useToast() {
  const context = useContext(ToastContext);
  if (!context) {
    throw new Error('useToast must be used within a ToastProvider');
  }
  return context;
}
```

**src/index.css** にアニメーションを追加：

```css
@keyframes slide-in {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.animate-slide-in {
  animation: slide-in 0.3s ease-out;
}
```

---

## Step 6: ローディングコンポーネントの作成

**src/components/Loading.jsx** (新規作成)
```jsx
function Loading({ size = 'md', text = '読み込み中...' }) {
  const sizes = {
    sm: 'h-4 w-4',
    md: 'h-8 w-8',
    lg: 'h-12 w-12',
  };

  return (
    <div className="flex flex-col items-center justify-center py-8">
      <div
        className={`${sizes[size]} border-4 border-gray-200 border-t-primary-500 rounded-full animate-spin`}
      />
      {text && <p className="mt-3 text-gray-600">{text}</p>}
    </div>
  );
}

export default Loading;
```

**src/components/LoadingOverlay.jsx** (新規作成)
```jsx
function LoadingOverlay({ text = '処理中...' }) {
  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-6 flex flex-col items-center">
        <div className="h-10 w-10 border-4 border-gray-200 border-t-primary-500 rounded-full animate-spin" />
        <p className="mt-3 text-gray-700">{text}</p>
      </div>
    </div>
  );
}

export default LoadingOverlay;
```

---

## Step 7: エラーメッセージコンポーネントの作成

**src/components/ErrorMessage.jsx** (新規作成)
```jsx
function ErrorMessage({ errors, className = '' }) {
  if (!errors || (Array.isArray(errors) && errors.length === 0)) {
    return null;
  }

  const errorList = Array.isArray(errors) ? errors : [errors];

  return (
    <div className={`bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded mb-4 ${className}`}>
      {errorList.length === 1 ? (
        <p>{errorList[0]}</p>
      ) : (
        <ul className="list-disc list-inside">
          {errorList.map((error, index) => (
            <li key={index}>{error}</li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default ErrorMessage;
```

---

## Step 8: ログインフォームの改善

**src/pages/Login.jsx** を更新：

```jsx
import { useState } from 'react';
import { Link, useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { useToast } from '../contexts/ToastContext';
import { login } from '../services/authService';
import { validateForm } from '../utils/validation';
import FormInput from '../components/FormInput';
import ErrorMessage from '../components/ErrorMessage';

function Login() {
  const [formData, setFormData] = useState({ email: '', password: '' });
  const [errors, setErrors] = useState({});
  const [serverError, setServerError] = useState('');
  const [loading, setLoading] = useState(false);

  const { login: loginUser } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const toast = useToast();

  const validationRules = {
    email: { required: true, email: true },
    password: { required: true },
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({ ...prev, [name]: value }));

    // リアルタイムバリデーション
    if (errors[name]) {
      const newErrors = validateForm({ ...formData, [name]: value }, validationRules);
      setErrors((prev) => ({ ...prev, [name]: newErrors[name] }));
    }
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setServerError('');

    // バリデーション
    const validationErrors = validateForm(formData, validationRules);
    if (Object.keys(validationErrors).length > 0) {
      setErrors(validationErrors);
      return;
    }

    setLoading(true);

    try {
      const data = await login(formData);
      loginUser(data.user, data.token);
      toast.success('ログインしました');

      // リダイレクト先の決定
      const from = location.state?.from?.pathname || '/projects';
      navigate(from, { replace: true });
    } catch (err) {
      setServerError(err.response?.data?.error || 'ログインに失敗しました');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100 py-12 px-4">
      <div className="card w-full max-w-md">
        <h1 className="text-2xl font-bold text-center text-primary-500 mb-6">
          ログイン
        </h1>

        <ErrorMessage errors={serverError} />

        <form onSubmit={handleSubmit}>
          <FormInput
            label="メールアドレス"
            type="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
            error={errors.email}
            required
            disabled={loading}
            placeholder="example@email.com"
          />

          <FormInput
            label="パスワード"
            type="password"
            name="password"
            value={formData.password}
            onChange={handleChange}
            error={errors.password}
            required
            disabled={loading}
          />

          <button
            type="submit"
            className="btn btn-primary w-full mt-4"
            disabled={loading}
          >
            {loading ? '処理中...' : 'ログイン'}
          </button>
        </form>

        <p className="text-center mt-6 text-gray-600">
          アカウントをお持ちでない方は{' '}
          <Link to="/signup" className="text-primary-500 font-medium hover:underline">
            新規登録
          </Link>
        </p>
      </div>
    </div>
  );
}

export default Login;
```

---

## Step 9: Appの更新（ToastProvider追加）

**src/App.jsx** を更新：

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import { ToastProvider } from './contexts/ToastContext';
import Header from './components/Header';
import Home from './pages/Home';
import Login from './pages/Login';
import Signup from './pages/Signup';
import Projects from './pages/Projects';
import ProjectForm from './pages/ProjectForm';
import ProjectDetail from './pages/ProjectDetail';
import ProtectedRoute from './components/ProtectedRoute';

function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <ToastProvider>
          <div className="min-h-screen flex flex-col bg-gray-100">
            <Header
              title="TaskFlow"
              subtitle="シンプルなタスク管理アプリ"
            />
            <main className="flex-1">
              <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/login" element={<Login />} />
                <Route path="/signup" element={<Signup />} />
                <Route
                  path="/projects"
                  element={
                    <ProtectedRoute>
                      <Projects />
                    </ProtectedRoute>
                  }
                />
                <Route
                  path="/projects/new"
                  element={
                    <ProtectedRoute>
                      <ProjectForm />
                    </ProtectedRoute>
                  }
                />
                <Route
                  path="/projects/:id"
                  element={
                    <ProtectedRoute>
                      <ProjectDetail />
                    </ProtectedRoute>
                  }
                />
                <Route
                  path="/projects/:id/edit"
                  element={
                    <ProtectedRoute>
                      <ProjectForm />
                    </ProtectedRoute>
                  }
                />
              </Routes>
            </main>
            <footer className="bg-gray-200 py-4 text-center text-gray-600">
              <p>&copy; 2024 TaskFlow</p>
            </footer>
          </div>
        </ToastProvider>
      </AuthProvider>
    </BrowserRouter>
  );
}

export default App;
```

---

## Step 10: Rails側のバリデーションエラーメッセージ日本語化

**config/locales/ja.yml** (新規作成)
```yaml
ja:
  activerecord:
    errors:
      messages:
        blank: "を入力してください"
        taken: "はすでに使用されています"
        too_short: "は%{count}文字以上で入力してください"
        too_long: "は%{count}文字以内で入力してください"
        invalid: "は不正な値です"
    attributes:
      user:
        email: "メールアドレス"
        password: "パスワード"
        name: "名前"
      project:
        name: "プロジェクト名"
        description: "説明"
      task:
        title: "タイトル"
        description: "説明"
        status: "ステータス"
        due_date: "締切日"
```

**config/application.rb** に追加：

```ruby
config.i18n.default_locale = :ja
```

---

## Step 11: 動作確認

1. ログインフォームでバリデーションを確認
2. 不正な入力でリアルタイムにエラー表示されることを確認
3. ログイン成功時にトースト通知が表示されることを確認
4. ローディング状態が適切に表示されることを確認

---

## Step 12: Gitにコミット

```bash
# Rails側
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add Japanese validation messages"

# React側
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add TailwindCSS, validation, and toast notifications"
```

---

## まとめ

このレッスンでは以下を学びました：

- TailwindCSSの導入と設定
- フロントエンドバリデーションの実装
- 再利用可能なフォームコンポーネントの作成
- トースト通知システムの実装
- ローディング状態の改善
- Railsのエラーメッセージ日本語化

次のレッスンでは、カスタムフックを使った状態管理の改善を学びます。

---

## チャレンジ課題

1. パスワード強度インジケーターを追加してみましょう

2. フォームの入力内容をlocalStorageに保存して、ページリロード後も復元できるようにしてみましょう

3. ダークモードを実装してみましょう

---

## 次のレッスン

[Lesson 10: 状態管理の改善](./lesson-10.md)

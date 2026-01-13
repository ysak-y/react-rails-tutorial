# Lesson 6: フロントエンド認証UI

## このレッスンで学ぶこと

- React Routerによるページ遷移
- Context APIによるグローバル状態管理
- ログイン・サインアップフォームの作成
- JWTトークンの保存と管理
- Protected Routeの実装

## 前提条件

- Lesson 5が完了していること
- Rails APIの認証エンドポイントが動作していること

---

## Step 1: 必要なパッケージのインストール

```bash
cd ~/taskflow/taskflow-frontend
npm install react-router-dom
```

---

## Step 2: 認証サービスの作成

APIとの認証通信を行うサービスを作成します。

**src/services/authService.js** (新規作成)
```javascript
import api from './api';

export const signup = async (userData) => {
  const response = await api.post('/api/v1/auth/signup', { user: userData });
  return response.data;
};

export const login = async (credentials) => {
  const response = await api.post('/api/v1/auth/login', credentials);
  return response.data;
};

export const getCurrentUser = async () => {
  const response = await api.get('/api/v1/auth/me');
  return response.data;
};
```

---

## Step 3: 認証コンテキストの作成

グローバルな認証状態を管理するContextを作成します。

**src/contexts/AuthContext.jsx** (新規作成)
```jsx
import { createContext, useContext, useState, useEffect } from 'react';
import { getCurrentUser } from '../services/authService';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    checkAuth();
  }, []);

  const checkAuth = async () => {
    const token = localStorage.getItem('token');
    if (!token) {
      setLoading(false);
      return;
    }

    try {
      const data = await getCurrentUser();
      setUser(data.user);
    } catch (error) {
      localStorage.removeItem('token');
    } finally {
      setLoading(false);
    }
  };

  const loginUser = (userData, token) => {
    localStorage.setItem('token', token);
    setUser(userData);
  };

  const logoutUser = () => {
    localStorage.removeItem('token');
    setUser(null);
  };

  const value = {
    user,
    loading,
    isAuthenticated: !!user,
    login: loginUser,
    logout: logoutUser,
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
}
```

ディレクトリを作成：

```bash
mkdir src/contexts
```

---

## Step 4: ログインページの作成

**src/pages/Login.jsx** (新規作成)
```jsx
import { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { login } from '../services/authService';
import './Auth.css';

function Login() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  const { login: loginUser } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setError('');
    setLoading(true);

    try {
      const data = await login({ email, password });
      loginUser(data.user, data.token);
      navigate('/');
    } catch (err) {
      setError(err.response?.data?.error || 'ログインに失敗しました');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="auth-container">
      <div className="auth-card">
        <h1>ログイン</h1>

        {error && <div className="error-message">{error}</div>}

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="email">メールアドレス</label>
            <input
              type="email"
              id="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              disabled={loading}
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">パスワード</label>
            <input
              type="password"
              id="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
              disabled={loading}
            />
          </div>

          <button type="submit" className="btn btn-primary" disabled={loading}>
            {loading ? 'ログイン中...' : 'ログイン'}
          </button>
        </form>

        <p className="auth-link">
          アカウントをお持ちでない方は <Link to="/signup">新規登録</Link>
        </p>
      </div>
    </div>
  );
}

export default Login;
```

ディレクトリを作成：

```bash
mkdir src/pages
```

---

## Step 5: サインアップページの作成

**src/pages/Signup.jsx** (新規作成)
```jsx
import { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import { signup } from '../services/authService';
import './Auth.css';

function Signup() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
    password_confirmation: '',
  });
  const [errors, setErrors] = useState([]);
  const [loading, setLoading] = useState(false);

  const { login: loginUser } = useAuth();
  const navigate = useNavigate();

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setErrors([]);
    setLoading(true);

    try {
      const data = await signup(formData);
      loginUser(data.user, data.token);
      navigate('/');
    } catch (err) {
      setErrors(err.response?.data?.errors || ['登録に失敗しました']);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="auth-container">
      <div className="auth-card">
        <h1>新規登録</h1>

        {errors.length > 0 && (
          <div className="error-message">
            <ul>
              {errors.map((error, index) => (
                <li key={index}>{error}</li>
              ))}
            </ul>
          </div>
        )}

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="name">名前</label>
            <input
              type="text"
              id="name"
              name="name"
              value={formData.name}
              onChange={handleChange}
              required
              disabled={loading}
            />
          </div>

          <div className="form-group">
            <label htmlFor="email">メールアドレス</label>
            <input
              type="email"
              id="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              required
              disabled={loading}
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">パスワード（6文字以上）</label>
            <input
              type="password"
              id="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              required
              minLength={6}
              disabled={loading}
            />
          </div>

          <div className="form-group">
            <label htmlFor="password_confirmation">パスワード（確認）</label>
            <input
              type="password"
              id="password_confirmation"
              name="password_confirmation"
              value={formData.password_confirmation}
              onChange={handleChange}
              required
              disabled={loading}
            />
          </div>

          <button type="submit" className="btn btn-primary" disabled={loading}>
            {loading ? '登録中...' : '登録する'}
          </button>
        </form>

        <p className="auth-link">
          すでにアカウントをお持ちの方は <Link to="/login">ログイン</Link>
        </p>
      </div>
    </div>
  );
}

export default Signup;
```

---

## Step 6: 認証ページのスタイル

**src/pages/Auth.css** (新規作成)
```css
.auth-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f0f2f5;
  padding: 1rem;
}

.auth-card {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
}

.auth-card h1 {
  margin: 0 0 1.5rem;
  text-align: center;
  color: #1a1a2e;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group input:focus {
  outline: none;
  border-color: #1a1a2e;
  box-shadow: 0 0 0 2px rgba(26, 26, 46, 0.1);
}

.form-group input:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

.btn {
  width: 100%;
  padding: 0.75rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  margin-top: 1rem;
}

.btn-primary {
  background-color: #1a1a2e;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background-color: #2d2d4a;
}

.btn-primary:disabled {
  background-color: #999;
  cursor: not-allowed;
}

.error-message {
  background-color: #fee;
  border: 1px solid #fcc;
  color: #c00;
  padding: 0.75rem;
  border-radius: 4px;
  margin-bottom: 1rem;
}

.error-message ul {
  margin: 0;
  padding-left: 1.25rem;
}

.auth-link {
  text-align: center;
  margin-top: 1rem;
  color: #666;
}

.auth-link a {
  color: #1a1a2e;
  font-weight: 500;
}
```

---

## Step 7: ホームページの更新

**src/pages/Home.jsx** (新規作成)
```jsx
import { useAuth } from '../contexts/AuthContext';
import './Home.css';

function Home() {
  const { user, isAuthenticated, logout } = useAuth();

  return (
    <div className="home">
      <section className="welcome-section">
        {isAuthenticated ? (
          <>
            <h2>ようこそ、{user.name}さん！</h2>
            <p>TaskFlowでプロジェクトとタスクを管理しましょう。</p>
            <button onClick={logout} className="btn btn-secondary">
              ログアウト
            </button>
          </>
        ) : (
          <>
            <h2>TaskFlowへようこそ！</h2>
            <p>タスク管理を始めるには、ログインまたは新規登録してください。</p>
          </>
        )}
      </section>
    </div>
  );
}

export default Home;
```

**src/pages/Home.css** (新規作成)
```css
.home {
  padding: 2rem;
  max-width: 800px;
  margin: 0 auto;
}

.welcome-section {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.welcome-section h2 {
  margin-top: 0;
  color: #1a1a2e;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 1rem;
}

.btn-secondary:hover {
  background-color: #5a6268;
}
```

---

## Step 8: Protected Route の実装

認証が必要なページを保護するコンポーネントを作成します。

**src/components/ProtectedRoute.jsx** (新規作成)
```jsx
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';

function ProtectedRoute({ children }) {
  const { isAuthenticated, loading } = useAuth();
  const location = useLocation();

  if (loading) {
    return (
      <div className="loading-container">
        <p>読み込み中...</p>
      </div>
    );
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

export default ProtectedRoute;
```

---

## Step 9: ヘッダーの更新

**src/components/Header.jsx** を更新
```jsx
import { Link } from 'react-router-dom';
import { useAuth } from '../contexts/AuthContext';
import './Header.css';

function Header({ title, subtitle }) {
  const { isAuthenticated, user, logout } = useAuth();

  return (
    <header className="header">
      <div className="header-content">
        <div className="header-title">
          <Link to="/">
            <h1>{title}</h1>
          </Link>
          <p>{subtitle}</p>
        </div>

        <nav className="header-nav">
          {isAuthenticated ? (
            <>
              <span className="user-name">{user.name}</span>
              <button onClick={logout} className="nav-btn">
                ログアウト
              </button>
            </>
          ) : (
            <>
              <Link to="/login" className="nav-link">
                ログイン
              </Link>
              <Link to="/signup" className="nav-btn">
                新規登録
              </Link>
            </>
          )}
        </nav>
      </div>
    </header>
  );
}

export default Header;
```

**src/components/Header.css** を更新
```css
.header {
  background-color: #1a1a2e;
  color: white;
  padding: 1rem 2rem;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-title h1 {
  margin: 0;
  font-size: 1.5rem;
}

.header-title a {
  color: white;
  text-decoration: none;
}

.header-title p {
  margin: 0.25rem 0 0;
  font-size: 0.875rem;
  opacity: 0.8;
}

.header-nav {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.nav-link {
  color: white;
  text-decoration: none;
}

.nav-link:hover {
  text-decoration: underline;
}

.nav-btn {
  background-color: white;
  color: #1a1a2e;
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  text-decoration: none;
  cursor: pointer;
  font-size: 0.875rem;
}

.nav-btn:hover {
  background-color: #f0f0f0;
}

.user-name {
  font-size: 0.875rem;
}
```

---

## Step 10: Appの更新とルーティング設定

**src/App.jsx** を更新
```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider } from './contexts/AuthContext';
import Header from './components/Header';
import Home from './pages/Home';
import Login from './pages/Login';
import Signup from './pages/Signup';
import ProtectedRoute from './components/ProtectedRoute';
import './App.css';

function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <div className="app">
          <Header
            title="TaskFlow"
            subtitle="シンプルなタスク管理アプリ"
          />
          <main className="main">
            <Routes>
              <Route path="/" element={<Home />} />
              <Route path="/login" element={<Login />} />
              <Route path="/signup" element={<Signup />} />
              {/* 認証が必要なルートの例 */}
              <Route
                path="/dashboard"
                element={
                  <ProtectedRoute>
                    <div>ダッシュボード（次のレッスンで実装）</div>
                  </ProtectedRoute>
                }
              />
            </Routes>
          </main>
          <footer className="footer">
            <p>&copy; 2024 TaskFlow</p>
          </footer>
        </div>
      </AuthProvider>
    </BrowserRouter>
  );
}

export default App;
```

**src/App.css** を更新
```css
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main {
  flex: 1;
  background-color: #f0f2f5;
}

.footer {
  background-color: #f5f5f5;
  padding: 1rem;
  text-align: center;
  color: #666;
}

.loading-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 200px;
}
```

---

## Step 11: 動作確認

両方のサーバーを起動：

**ターミナル1（Rails）:**
```bash
cd ~/taskflow/taskflow-api
rails s
```

**ターミナル2（React）:**
```bash
cd ~/taskflow/taskflow-frontend
npm run dev
```

### 確認手順

1. `http://localhost:5173` にアクセス
2. ヘッダーの「新規登録」をクリック
3. フォームに入力して登録
4. 自動的にログイン状態になることを確認
5. ヘッダーに名前が表示されることを確認
6. 「ログアウト」をクリックしてログアウト
7. 「ログイン」からログインできることを確認

---

## Step 12: Gitにコミット

```bash
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add authentication UI with React Router and Context"
```

---

## まとめ

このレッスンでは以下を学びました：

- React Routerによるページ遷移の実装
- Context APIによるグローバル状態管理
- ログイン・サインアップフォームの作成
- JWTトークンのlocalStorage保存と管理
- Protected Routeによるルート保護

これで認証機能が完成しました！次のレッスンでは、プロジェクト機能（CRUD）を実装します。

---

## チャレンジ課題

1. ログイン後に元のページにリダイレクトする機能を実装してみましょう（`location.state.from`を使用）

2. 「パスワードを忘れた方」リンクを追加してみましょう（UIのみでOK）

3. フォームのバリデーションをリアルタイムで表示してみましょう（入力中にエラーを表示）

---

## 次のレッスン

[Lesson 7: プロジェクト機能（CRUD基礎）](./lesson-07.md)

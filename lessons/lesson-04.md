# Lesson 4: Rails APIとReactの接続

## このレッスンで学ぶこと

- CORSとは何か、なぜ必要か
- Rails側のCORS設定
- Axiosを使ったHTTPリクエスト
- ReactからAPIを呼び出す方法
- 環境変数の管理

## 前提条件

- Lesson 2、3が完了していること
- Rails APIとReactプロジェクトが作成済みであること

---

## Step 1: CORSとは

**CORS（Cross-Origin Resource Sharing）**は、異なるオリジン間でのリソース共有を制御する仕組みです。

### オリジンとは

オリジンは「プロトコル + ドメイン + ポート」の組み合わせです：

- `http://localhost:3000` (Rails API)
- `http://localhost:5173` (React)

この2つは**異なるオリジン**です（ポートが違う）。

### なぜCORSが必要か

セキュリティ上の理由から、ブラウザは異なるオリジンへのリクエストをデフォルトでブロックします。ReactアプリからRails APIにアクセスするには、Rails側でCORSを許可する設定が必要です。

---

## Step 2: rack-corsの設定（Rails側）

### gemのインストール

**taskflow-api/Gemfile** を開き、`rack-cors`のコメントアウトを解除します：

```ruby
# コメントアウトを解除
gem "rack-cors"
```

gemをインストール：

```bash
cd ~/taskflow/taskflow-api
bundle install
```

### CORS設定ファイルの編集

**config/initializers/cors.rb** を編集します：

```ruby
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    # 開発環境では React の開発サーバーからのアクセスを許可
    origins "http://localhost:5173"

    resource "*",
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head],
      credentials: true
  end
end
```

### 設定の説明

- **origins**: 許可するオリジン（Reactの開発サーバー）
- **resource "*"**: すべてのパスに対して適用
- **headers: :any**: すべてのヘッダーを許可
- **methods**: 許可するHTTPメソッド
- **credentials: true**: 認証情報（Cookieなど）の送信を許可

---

## Step 3: Axiosのインストール（React側）

AxiosはHTTPリクエストを簡単に行えるライブラリです。

```bash
cd ~/taskflow/taskflow-frontend
npm install axios
```

---

## Step 4: API設定ファイルの作成

APIの呼び出しを一元管理するファイルを作成します。

**src/services/api.js** (新規作成)
```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3000',
  headers: {
    'Content-Type': 'application/json',
  },
});

// リクエストインターセプター（認証トークンの付与など）
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// レスポンスインターセプター（エラーハンドリング）
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // 認証エラーの処理（後で実装）
      localStorage.removeItem('token');
    }
    return Promise.reject(error);
  }
);

export default api;
```

ディレクトリを作成：

```bash
mkdir src/services
```

---

## Step 5: 環境変数の設定

APIのURLを環境変数で管理します。

**taskflow-frontend/.env** (新規作成)
```
VITE_API_URL=http://localhost:3000
```

**重要**: `.env`ファイルはGitにコミットしないことを推奨します。`.gitignore`に追加しましょう。

**taskflow-frontend/.gitignore** に追加
```
.env
.env.local
```

### Viteの環境変数

- `VITE_`で始まる環境変数のみがフロントエンドからアクセス可能
- `import.meta.env.VITE_XXX`でアクセス

---

## Step 6: ヘルスチェックAPIの呼び出し

ReactからRails APIのヘルスチェックを呼び出してみましょう。

**src/App.jsx** を更新
```jsx
import { useState, useEffect } from 'react';
import Header from './components/Header';
import api from './services/api';
import './App.css';

function App() {
  const [apiStatus, setApiStatus] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const checkApiHealth = async () => {
      try {
        const response = await api.get('/api/v1/health');
        setApiStatus(response.data);
        setLoading(false);
      } catch (err) {
        setError('APIに接続できません');
        setLoading(false);
      }
    };

    checkApiHealth();
  }, []);

  return (
    <div className="app">
      <Header
        title="TaskFlow"
        subtitle="シンプルなタスク管理アプリ"
      />

      <main className="main">
        <section className="welcome">
          <h2>ようこそ！</h2>
          <p>TaskFlowは、プロジェクトとタスクを管理するためのアプリケーションです。</p>
        </section>

        <section className="api-status">
          <h3>API接続状態</h3>
          {loading && <p>確認中...</p>}
          {error && <p className="error">{error}</p>}
          {apiStatus && (
            <div className="status-info">
              <p>ステータス: <span className="success">{apiStatus.status}</span></p>
              <p>メッセージ: {apiStatus.message}</p>
            </div>
          )}
        </section>
      </main>

      <footer className="footer">
        <p>&copy; 2024 TaskFlow</p>
      </footer>
    </div>
  );
}

export default App;
```

**src/App.css** に追加
```css
.api-status {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  margin-top: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.api-status h3 {
  margin-top: 0;
  color: #1a1a2e;
}

.status-info {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 4px;
}

.success {
  color: #28a745;
  font-weight: bold;
}

.error {
  color: #dc3545;
}
```

---

## Step 7: useStateとuseEffectの解説

### useState

コンポーネントの状態（データ）を管理するフックです。

```jsx
const [apiStatus, setApiStatus] = useState(null);
//     ↑ 現在の値    ↑ 値を更新する関数    ↑ 初期値
```

`setApiStatus(newValue)`を呼ぶと、コンポーネントが再レンダリングされます。

### useEffect

副作用（データフェッチ、DOM操作など）を実行するフックです。

```jsx
useEffect(() => {
  // この中の処理はコンポーネントがマウントされた後に実行される
  checkApiHealth();
}, []); // 空の配列 = マウント時に1回だけ実行
```

第2引数の配列（依存配列）について：
- `[]`: マウント時に1回だけ実行
- `[value]`: `value`が変更されるたびに実行
- 省略: 毎回レンダリング後に実行（非推奨）

---

## Step 8: 動作確認

両方のサーバーを起動して確認しましょう。

**ターミナル1（Rails API）:**
```bash
cd ~/taskflow/taskflow-api
rails s
```

**ターミナル2（React）:**
```bash
cd ~/taskflow/taskflow-frontend
npm run dev
```

ブラウザで `http://localhost:5173` にアクセスすると、API接続状態に「ステータス: ok」と表示されれば成功です！

### うまくいかない場合

1. **両方のサーバーが起動しているか確認**
   - Rails: `http://localhost:3000/api/v1/health` にアクセスしてJSONが返るか
   - React: `http://localhost:5173` にアクセスできるか

2. **CORSエラーが出る場合**
   - ブラウザの開発者ツール（F12）でConsoleを確認
   - cors.rbの設定を再確認
   - Railsサーバーを再起動

3. **ネットワークエラーの場合**
   - `.env`のAPIのURLが正しいか確認
   - `http://localhost:3000`（末尾にスラッシュなし）

---

## Step 9: APIサービス関数の追加

今後のAPI呼び出しをまとめるために、サービス関数を追加しましょう。

**src/services/healthService.js** (新規作成)
```javascript
import api from './api';

export const checkHealth = async () => {
  const response = await api.get('/api/v1/health');
  return response.data;
};
```

**src/App.jsx** を更新（インポート部分）
```jsx
import { useState, useEffect } from 'react';
import Header from './components/Header';
import { checkHealth } from './services/healthService';
import './App.css';

function App() {
  const [apiStatus, setApiStatus] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchHealth = async () => {
      try {
        const data = await checkHealth();
        setApiStatus(data);
        setLoading(false);
      } catch (err) {
        setError('APIに接続できません');
        setLoading(false);
      }
    };

    fetchHealth();
  }, []);

  // ... 以下同じ
}
```

このように、API呼び出しをサービスファイルに分離することで、コードの管理がしやすくなります。

---

## Step 10: Gitにコミット

```bash
# Rails側
cd ~/taskflow/taskflow-api
git add .
git commit -m "Add CORS configuration"

# React側
cd ~/taskflow/taskflow-frontend
git add .
git commit -m "Add API connection with Axios"
```

---

## まとめ

このレッスンでは以下を学びました：

- CORSの概念と必要性
- rack-corsを使ったRails側のCORS設定
- Axiosの導入とAPI設定
- 環境変数の管理
- useStateとuseEffectを使ったデータフェッチ
- ReactからRails APIへの接続

これでフロントエンドとバックエンドが繋がりました！次のレッスンからは、本格的な機能を実装していきます。

---

## チャレンジ課題

1. API接続に失敗した場合、3秒後に再試行するリトライ機能を実装してみましょう

2. ローディング中にスピナーアニメーションを表示してみましょう

3. APIからのレスポンスに含まれるtimestampを、日本語の日付形式で表示してみましょう

---

## 次のレッスン

[Lesson 5: Userモデルとバックエンド認証](./lesson-05.md)

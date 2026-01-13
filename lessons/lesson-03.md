# Lesson 3: Reactプロジェクトの作成

## このレッスンで学ぶこと

- Viteを使ったReactプロジェクトの作成
- Reactプロジェクトの構成理解
- JSXの基本
- コンポーネントの作成方法
- 開発サーバーの起動と確認

## 前提条件

- Lesson 1、2が完了していること
- Node.js 20以上がインストールされていること

---

## Step 1: Viteとは

**Vite（ヴィート）**は、高速なフロントエンド開発ツールです。

**Viteの特徴：**
- 超高速な開発サーバー起動
- ホットモジュールリプレイス（HMR）でコード変更が即座に反映
- 本番ビルドも最適化済み
- 設定が簡単

従来のCreate React App（CRA）より圧倒的に高速なため、現在はViteが主流になっています。

---

## Step 2: Reactプロジェクトの作成

taskflowディレクトリに移動し、Reactプロジェクトを作成します：

```bash
cd ~/taskflow
npm create vite@latest taskflow-frontend -- --template react
```

プロジェクトディレクトリに移動し、依存関係をインストール：

```bash
cd taskflow-frontend
npm install
```

---

## Step 3: プロジェクト構成の確認

作成されたディレクトリ構成を確認しましょう：

```
taskflow-frontend/
├── node_modules/       # 依存パッケージ
├── public/             # 静的ファイル
│   └── vite.svg
├── src/                # ソースコード
│   ├── assets/         # 画像などのアセット
│   ├── App.css         # Appコンポーネントのスタイル
│   ├── App.jsx         # メインのAppコンポーネント
│   ├── index.css       # グローバルスタイル
│   └── main.jsx        # エントリーポイント
├── index.html          # HTMLテンプレート
├── package.json        # プロジェクト設定と依存関係
└── vite.config.js      # Viteの設定
```

### 重要なファイルの説明

**index.html**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite + React</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

ReactアプリはこのHTMLの`<div id="root">`の中にレンダリングされます。

**src/main.jsx**
```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

これがReactアプリのエントリーポイントです。`App`コンポーネントを`#root`要素にレンダリングしています。

---

## Step 4: 開発サーバーの起動

開発サーバーを起動しましょう：

```bash
npm run dev
```

以下のような出力が表示されます：

```
  VITE v5.0.0  ready in 300 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

ブラウザで `http://localhost:5173` にアクセスすると、Vite + Reactのデモページが表示されます。

---

## Step 5: JSXの基本

ReactではJSXという構文を使います。JSXはJavaScriptの中にHTMLのような記述ができる拡張構文です。

**通常のJavaScript：**
```javascript
const element = React.createElement('h1', null, 'Hello, World!');
```

**JSX：**
```jsx
const element = <h1>Hello, World!</h1>;
```

JSXの方が直感的で読みやすいですね。

### JSXのルール

1. **必ず1つの親要素で囲む**
```jsx
// ❌ エラー
return (
  <h1>Title</h1>
  <p>Content</p>
)

// ✅ OK - divで囲む
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
)

// ✅ OK - フラグメントを使う
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
)
```

2. **classではなくclassNameを使う**
```jsx
// ❌ classはJavaScriptの予約語
<div class="container">

// ✅ classNameを使う
<div className="container">
```

3. **JavaScriptの式は{}で囲む**
```jsx
const name = "TaskFlow";
return <h1>Welcome to {name}</h1>;
```

---

## Step 6: 最初のコンポーネントを作成

Appコンポーネントを編集して、TaskFlowの基本画面を作りましょう。

**src/App.jsx**
```jsx
import './App.css'

function App() {
  return (
    <div className="app">
      <header className="header">
        <h1>TaskFlow</h1>
        <p>シンプルなタスク管理アプリ</p>
      </header>

      <main className="main">
        <section className="welcome">
          <h2>ようこそ！</h2>
          <p>TaskFlowは、プロジェクトとタスクを管理するためのアプリケーションです。</p>
        </section>
      </main>

      <footer className="footer">
        <p>&copy; 2024 TaskFlow</p>
      </footer>
    </div>
  )
}

export default App
```

**src/App.css**
```css
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background-color: #1a1a2e;
  color: white;
  padding: 2rem;
  text-align: center;
}

.header h1 {
  margin: 0;
  font-size: 2.5rem;
}

.header p {
  margin: 0.5rem 0 0;
  opacity: 0.8;
}

.main {
  flex: 1;
  padding: 2rem;
  max-width: 800px;
  margin: 0 auto;
  width: 100%;
}

.welcome {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.welcome h2 {
  margin-top: 0;
  color: #1a1a2e;
}

.footer {
  background-color: #f5f5f5;
  padding: 1rem;
  text-align: center;
  color: #666;
}
```

**src/index.css**
```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen,
    Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  background-color: #f0f2f5;
  color: #333;
}
```

ブラウザを確認すると、変更が即座に反映されているはずです（ホットリロード）。

---

## Step 7: コンポーネントの分割

Reactの強みはコンポーネントによる再利用可能なUI構築です。ヘッダーを別のコンポーネントに分割してみましょう。

**src/components/Header.jsx** (新規作成)
```jsx
import './Header.css'

function Header() {
  return (
    <header className="header">
      <h1>TaskFlow</h1>
      <p>シンプルなタスク管理アプリ</p>
    </header>
  )
}

export default Header
```

**src/components/Header.css** (新規作成)
```css
.header {
  background-color: #1a1a2e;
  color: white;
  padding: 2rem;
  text-align: center;
}

.header h1 {
  margin: 0;
  font-size: 2.5rem;
}

.header p {
  margin: 0.5rem 0 0;
  opacity: 0.8;
}
```

先にcomponentsディレクトリを作成します：

```bash
mkdir src/components
```

**src/App.jsx** を更新
```jsx
import Header from './components/Header'
import './App.css'

function App() {
  return (
    <div className="app">
      <Header />

      <main className="main">
        <section className="welcome">
          <h2>ようこそ！</h2>
          <p>TaskFlowは、プロジェクトとタスクを管理するためのアプリケーションです。</p>
        </section>
      </main>

      <footer className="footer">
        <p>&copy; 2024 TaskFlow</p>
      </footer>
    </div>
  )
}

export default App
```

**src/App.css** から header関連のスタイルを削除
```css
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main {
  flex: 1;
  padding: 2rem;
  max-width: 800px;
  margin: 0 auto;
  width: 100%;
}

.welcome {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.welcome h2 {
  margin-top: 0;
  color: #1a1a2e;
}

.footer {
  background-color: #f5f5f5;
  padding: 1rem;
  text-align: center;
  color: #666;
}
```

---

## Step 8: Propsの基本

コンポーネントに値を渡すには**props**を使います。

**src/components/Header.jsx** を更新
```jsx
import './Header.css'

function Header({ title, subtitle }) {
  return (
    <header className="header">
      <h1>{title}</h1>
      <p>{subtitle}</p>
    </header>
  )
}

export default Header
```

**src/App.jsx** を更新
```jsx
import Header from './components/Header'
import './App.css'

function App() {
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
      </main>

      <footer className="footer">
        <p>&copy; 2024 TaskFlow</p>
      </footer>
    </div>
  )
}

export default App
```

これで、Headerコンポーネントは再利用可能になりました。異なるタイトルやサブタイトルを渡せば、違う表示にできます。

---

## Step 9: Gitにコミット

```bash
cd ~/taskflow/taskflow-frontend
git init
git add .
git commit -m "Initial React project setup with Vite"
```

---

## ディレクトリ構成のベストプラクティス

今後のプロジェクトを見据えて、以下のようなディレクトリ構成を推奨します：

```
src/
├── components/        # 再利用可能なUIコンポーネント
│   ├── Header/
│   │   ├── Header.jsx
│   │   └── Header.css
│   └── Button/
│       ├── Button.jsx
│       └── Button.css
├── pages/            # ページコンポーネント
│   ├── Home.jsx
│   └── Login.jsx
├── hooks/            # カスタムフック
├── contexts/         # Reactコンテキスト
├── services/         # API呼び出し関数
├── utils/            # ユーティリティ関数
├── App.jsx
├── App.css
├── main.jsx
└── index.css
```

---

## まとめ

このレッスンでは以下を学びました：

- Viteを使ったReactプロジェクトの作成
- プロジェクト構成の理解
- JSXの基本構文とルール
- コンポーネントの作成と分割
- Propsを使ったデータの受け渡し

次のレッスンでは、Rails APIとReactを接続します。

---

## チャレンジ課題

1. `Footer`コンポーネントを別ファイルに分離してみましょう

2. `Button`コンポーネントを作成し、propsで`text`と`onClick`を受け取れるようにしてみましょう

3. 変数を使って、現在の年を動的に表示してみましょう（例：&copy; 2024 → &copy; {currentYear}）

---

## 次のレッスン

[Lesson 4: Rails APIとReactの接続](./lesson-04.md)

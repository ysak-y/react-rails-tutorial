# React + Ruby on Rails 実践チュートリアル

## TaskFlow - タスク管理アプリを作ろう

このチュートリアルでは、React（フロントエンド）と Ruby on Rails（バックエンドAPI）を使って、実践的なタスク管理アプリケーション「TaskFlow」を構築します。

## このチュートリアルで学べること

- Rails APIモードでのバックエンド開発
- Reactを使ったモダンなフロントエンド開発
- JWT認証の実装
- RESTful APIの設計と実装
- フロントエンドとバックエンドの連携
- テストの書き方
- 本番環境へのデプロイ

## 作成するアプリケーションの機能

- ユーザー登録・ログイン
- プロジェクトの作成・編集・削除
- タスクの作成・編集・削除
- タスクのステータス管理（未着手/進行中/完了）
- 締め切り管理

## 技術スタック

### バックエンド
- Ruby 3.2+
- Rails 7.1+ (API mode)
- PostgreSQL
- JWT認証
- RSpec

### フロントエンド
- React 18+
- Vite
- React Router v6
- Axios
- TailwindCSS

## 前提知識

- HTML/CSS/JavaScriptの基礎
- コマンドラインの基本操作
- Gitの基本操作

RubyやReactの経験がなくても大丈夫です。このチュートリアルで一から学べます。

## レッスン一覧

### Part 1: 基礎編
| Lesson | タイトル | 内容 |
|--------|---------|------|
| [Lesson 1](./lessons/lesson-01.md) | 開発環境のセットアップ | Ruby, Rails, Node.js, npmのインストール |
| [Lesson 2](./lessons/lesson-02.md) | Rails APIモードの基礎 | APIモードでのRailsプロジェクト作成 |
| [Lesson 3](./lessons/lesson-03.md) | Reactプロジェクトの作成 | Viteを使ったReact環境構築 |
| [Lesson 4](./lessons/lesson-04.md) | Rails APIとReactの接続 | CORSの設定とAPI呼び出し |

### Part 2: 認証編
| Lesson | タイトル | 内容 |
|--------|---------|------|
| [Lesson 5](./lessons/lesson-05.md) | バックエンド認証 | Userモデルと JWT認証の実装 |
| [Lesson 6](./lessons/lesson-06.md) | フロントエンド認証UI | ログイン・サインアップ画面 |

### Part 3: メイン機能編
| Lesson | タイトル | 内容 |
|--------|---------|------|
| [Lesson 7](./lessons/lesson-07.md) | プロジェクト機能 | CRUD操作の基礎 |
| [Lesson 8](./lessons/lesson-08.md) | タスク機能 | リレーションシップの実装 |
| [Lesson 9](./lessons/lesson-09.md) | UIの改善 | バリデーションとスタイリング |

### Part 4: 応用編
| Lesson | タイトル | 内容 |
|--------|---------|------|
| [Lesson 10](./lessons/lesson-10.md) | 状態管理の改善 | カスタムフックと最適化 |
| [Lesson 11](./lessons/lesson-11.md) | テストの書き方 | RSpecとJestでのテスト |
| [Lesson 12](./lessons/lesson-12.md) | デプロイメント | Render.comとVercelへの公開 |

## 始め方

1. [Lesson 1](./lessons/lesson-01.md) から順番に進めてください
2. 各レッスンには動作確認の手順があります。必ず確認してから次に進みましょう
3. わからないところがあれば、コードをじっくり読み直してください

## サンプルコード

各レッスンの完成版コードは以下のディレクトリにあります：

- `taskflow-api/` - Rails APIの完成版
- `taskflow-frontend/` - Reactフロントエンドの完成版

困ったときの参考にしてください。

## ライセンス

MIT License

---

さあ、始めましょう！ [Lesson 1: 開発環境のセットアップ](./lessons/lesson-01.md)

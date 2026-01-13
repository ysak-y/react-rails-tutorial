# Lesson 2: Rails APIモードの基礎

## このレッスンで学ぶこと

- Rails APIモードとは何か
- APIモードでのRailsプロジェクト作成
- MVCアーキテクチャの基本
- 最初のAPIエンドポイント作成
- RailsにおけるJSONレスポンスの返し方

## 前提条件

- Lesson 1が完了していること
- Ruby、Rails、PostgreSQLがインストールされていること

---

## Step 1: Rails APIモードとは

通常のRailsアプリケーションは、サーバーサイドでHTMLを生成して返します。しかし、ReactやVue.jsなどのフロントエンドフレームワークと組み合わせる場合、RailsはJSONデータを返すAPIサーバーとして機能させます。

**Rails APIモードの特徴：**
- ビュー（ERB/HTMLテンプレート）が生成されない
- ブラウザ向けの機能（Cookie、Session、CSRFトークンなど）が最小限
- APIに必要な機能だけを持つ軽量な構成
- JSONレスポンスに最適化

---

## Step 2: Railsプロジェクトの作成

taskflowディレクトリに移動し、Rails APIプロジェクトを作成します。

```bash
cd ~/taskflow
rails new taskflow-api --api --database=postgresql
```

**オプションの説明：**
- `--api`: APIモードで作成
- `--database=postgresql`: PostgreSQLを使用

作成が完了したら、プロジェクトディレクトリに移動します：

```bash
cd taskflow-api
```

---

## Step 3: プロジェクト構成の確認

作成されたディレクトリ構成を確認しましょう：

```
taskflow-api/
├── app/
│   ├── controllers/      # コントローラー（リクエスト処理）
│   ├── models/           # モデル（データベース操作）
│   └── ...
├── config/
│   ├── routes.rb         # ルーティング設定
│   ├── database.yml      # データベース設定
│   └── ...
├── db/
│   ├── migrate/          # マイグレーションファイル
│   └── seeds.rb          # 初期データ
├── Gemfile               # Rubyの依存関係
└── ...
```

### MVCアーキテクチャ

RailsはMVC（Model-View-Controller）パターンを採用しています：

```
リクエスト → Routes → Controller → Model → Database
                         ↓
                    JSONレスポンス
```

- **Model**: データベースとのやり取り、ビジネスロジック
- **View**: APIモードでは基本的に使わない（JSONを直接返す）
- **Controller**: リクエストを受け取り、レスポンスを返す

---

## Step 4: データベースの作成

データベースを作成します：

```bash
rails db:create
```

成功すると以下のように表示されます：
```
Created database 'taskflow_api_development'
Created database 'taskflow_api_test'
```

---

## Step 5: サーバーの起動

開発サーバーを起動してみましょう：

```bash
rails server
```

または短縮形：
```bash
rails s
```

ブラウザで `http://localhost:3000` にアクセスします。

APIモードなので、通常のRailsウェルカムページは表示されません。代わりにルーティングエラーが表示されますが、これは正常です。サーバーは`Ctrl + C`で停止できます。

---

## Step 6: 最初のコントローラー作成

ヘルスチェック用のAPIエンドポイントを作成しましょう。これはサーバーが正常に動作しているか確認するためのエンドポイントです。

```bash
rails generate controller Api::V1::Health index
```

このコマンドは以下を作成します：
- `app/controllers/api/v1/health_controller.rb`

### コントローラーの編集

作成されたコントローラーを編集します：

**app/controllers/api/v1/health_controller.rb**
```ruby
module Api
  module V1
    class HealthController < ApplicationController
      def index
        render json: {
          status: 'ok',
          message: 'TaskFlow API is running',
          timestamp: Time.current
        }
      end
    end
  end
end
```

### 名前空間の説明

`Api::V1`という名前空間を使っています：

- **Api**: これがAPIであることを明示
- **V1**: APIのバージョン管理

バージョン管理することで、将来APIを変更する際に古いバージョンを維持しながら新しいバージョンを提供できます。

---

## Step 7: ルーティングの設定

**config/routes.rb**を編集して、エンドポイントを定義します：

```ruby
Rails.application.routes.draw do
  namespace :api do
    namespace :v1 do
      get 'health', to: 'health#index'
    end
  end
end
```

### ルーティングの確認

設定したルーティングを確認しましょう：

```bash
rails routes
```

以下のような出力が表示されます：
```
       Prefix Verb URI Pattern              Controller#Action
api_v1_health GET  /api/v1/health(.:format) api/v1/health#index
```

これで `/api/v1/health` にGETリクエストを送ると、`HealthController`の`index`アクションが実行されます。

---

## Step 8: 動作確認

サーバーを起動します：

```bash
rails s
```

別のターミナルウィンドウを開いて、curlコマンドでAPIを呼び出します：

```bash
curl http://localhost:3000/api/v1/health
```

以下のようなJSONレスポンスが返ってきたら成功です：

```json
{
  "status": "ok",
  "message": "TaskFlow API is running",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

ブラウザで `http://localhost:3000/api/v1/health` にアクセスしても同じ結果が表示されます。

---

## Step 9: ApplicationControllerの設定

APIモードでは、すべてのコントローラーが`ApplicationController`を継承します。JSONレスポンスの設定などをここで行います。

**app/controllers/application_controller.rb**
```ruby
class ApplicationController < ActionController::API
  # 共通の設定やメソッドをここに追加

  # 例外ハンドリング
  rescue_from StandardError do |e|
    render json: { error: e.message }, status: :internal_server_error
  end

  rescue_from ActiveRecord::RecordNotFound do |e|
    render json: { error: 'Record not found' }, status: :not_found
  end
end
```

これで、予期しないエラーが発生してもJSONで適切にエラーレスポンスを返せます。

---

## Step 10: Gitにコミット

ここまでの変更をGitにコミットしましょう：

```bash
cd ~/taskflow/taskflow-api
git init
git add .
git commit -m "Initial Rails API setup with health endpoint"
```

---

## コード解説

### renderメソッド

```ruby
render json: { status: 'ok' }
```

`render json:`は、Rubyのハッシュを自動的にJSON形式に変換してレスポンスとして返します。

### HTTPステータスコード

レスポンスにはステータスコードを付けることができます：

```ruby
render json: { message: 'Created' }, status: :created      # 201
render json: { error: 'Not found' }, status: :not_found    # 404
render json: { error: 'Bad request' }, status: :bad_request # 400
```

### よく使うステータスコード

| コード | シンボル | 意味 |
|--------|----------|------|
| 200 | :ok | 成功 |
| 201 | :created | 作成成功 |
| 204 | :no_content | 成功（レスポンスなし） |
| 400 | :bad_request | 不正なリクエスト |
| 401 | :unauthorized | 認証が必要 |
| 403 | :forbidden | アクセス禁止 |
| 404 | :not_found | 見つからない |
| 422 | :unprocessable_entity | バリデーションエラー |
| 500 | :internal_server_error | サーバーエラー |

---

## まとめ

このレッスンでは以下を学びました：

- Rails APIモードの特徴と利点
- `rails new --api`でのプロジェクト作成
- MVCアーキテクチャの基本
- 名前空間を使ったコントローラーの作成
- ルーティングの設定
- JSONレスポンスの返し方

次のレッスンでは、Reactでフロントエンドプロジェクトを作成します。

---

## チャレンジ課題

1. 新しいエンドポイント `/api/v1/info` を作成し、アプリケーション名とバージョンをJSONで返してみましょう

2. エラーハンドリングを追加して、存在しないエンドポイントにアクセスした際にカスタムエラーメッセージを返すようにしてみましょう

---

## 次のレッスン

[Lesson 3: Reactプロジェクトの作成](./lesson-03.md)

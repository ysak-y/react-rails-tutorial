# Lesson 12: デプロイメント

## このレッスンで学ぶこと

- 本番環境の設定
- Render.comへのRails APIデプロイ
- VercelへのReactフロントエンドデプロイ
- 環境変数の設定
- デプロイ後の動作確認

## 前提条件

- Lesson 11が完了していること
- GitHubアカウントを持っていること
- アプリケーションがローカルで正常に動作すること

---

## Part 1: GitHubへのプッシュ

### Step 1: GitHubリポジトリの作成

1. GitHubにログイン
2. 新しいリポジトリを2つ作成：
   - `taskflow-api` (Rails API用)
   - `taskflow-frontend` (React用)

### Step 2: リポジトリにプッシュ

**Rails API:**
```bash
cd ~/taskflow/taskflow-api
git remote add origin git@github.com:YOUR_USERNAME/taskflow-api.git
git branch -M main
git push -u origin main
```

**React フロントエンド:**
```bash
cd ~/taskflow/taskflow-frontend
git remote add origin git@github.com:YOUR_USERNAME/taskflow-frontend.git
git branch -M main
git push -u origin main
```

---

## Part 2: Rails APIのデプロイ（Render.com）

### Step 3: Render.comのアカウント作成

1. [Render.com](https://render.com) にアクセス
2. GitHubアカウントでサインアップ

### Step 4: 本番用の設定ファイル

**Procfile** (新規作成 - プロジェクトルート)
```
web: bundle exec puma -C config/puma.rb
release: bundle exec rails db:migrate
```

**config/puma.rb** を確認・更新：
```ruby
max_threads_count = ENV.fetch("RAILS_MAX_THREADS") { 5 }
min_threads_count = ENV.fetch("RAILS_MIN_THREADS") { max_threads_count }
threads min_threads_count, max_threads_count

port ENV.fetch("PORT") { 3000 }
environment ENV.fetch("RAILS_ENV") { "development" }

pidfile ENV.fetch("PIDFILE") { "tmp/pids/server.pid" }

workers ENV.fetch("WEB_CONCURRENCY") { 2 }
preload_app!

plugin :tmp_restart
```

**config/database.yml** のproduction設定を確認：
```yaml
production:
  <<: *default
  url: <%= ENV['DATABASE_URL'] %>
```

---

### Step 5: CORS設定の更新

**config/initializers/cors.rb** を更新：

```ruby
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    # 開発環境
    origins "http://localhost:5173"

    resource "*",
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head],
      credentials: true
  end

  allow do
    # 本番環境（Vercelのドメインに更新してください）
    origins ENV['FRONTEND_URL'] || "https://your-app.vercel.app"

    resource "*",
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head],
      credentials: true
  end
end
```

### Step 6: Renderにデプロイ

1. Renderダッシュボードで「New +」→「Web Service」
2. GitHubリポジトリ `taskflow-api` を選択
3. 以下を設定：
   - **Name**: taskflow-api
   - **Region**: Singapore (or closest)
   - **Branch**: main
   - **Runtime**: Ruby
   - **Build Command**: `bundle install`
   - **Start Command**: `bundle exec puma -C config/puma.rb`

4. 「Advanced」で環境変数を設定：
   - `RAILS_ENV`: production
   - `RAILS_MASTER_KEY`: (config/master.keyの内容)
   - `FRONTEND_URL`: (後でVercelのURLに更新)

5. 「Create Web Service」をクリック

### Step 7: PostgreSQLデータベースの追加

1. Renderダッシュボードで「New +」→「PostgreSQL」
2. 以下を設定：
   - **Name**: taskflow-db
   - **Region**: Same as web service
   - **Plan**: Free

3. データベースが作成されたら、Internal Database URLをコピー
4. Web Serviceの環境変数に追加：
   - `DATABASE_URL`: (Internal Database URL)

5. Web Serviceを再デプロイ

---

## Part 3: Reactフロントエンドのデプロイ（Vercel）

### Step 8: Vercelのセットアップ

1. [Vercel](https://vercel.com) にアクセス
2. GitHubアカウントでサインアップ

### Step 9: 本番用環境変数ファイル

**taskflow-frontend/.env.production** (新規作成)
```
VITE_API_URL=https://taskflow-api.onrender.com
```

※ URLはRenderでデプロイ後に確定したものに置き換えてください

### Step 10: Vercelにデプロイ

1. Vercelダッシュボードで「Add New...」→「Project」
2. GitHubリポジトリ `taskflow-frontend` をインポート
3. 以下を設定：
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

4. 環境変数を設定：
   - `VITE_API_URL`: https://taskflow-api.onrender.com

5. 「Deploy」をクリック

### Step 11: Render側のCORS設定を更新

VercelのデプロイURLが確定したら：

1. Renderダッシュボードで `taskflow-api` を選択
2. Environment → `FRONTEND_URL` を Vercelの本番URLに更新
3. 再デプロイ

---

## Part 4: デプロイ後の確認

### Step 12: 動作確認

1. Vercelの本番URLにアクセス
2. 新規登録してアカウント作成
3. プロジェクトとタスクを作成
4. すべての機能が正常に動作することを確認

### Step 13: トラブルシューティング

**APIに接続できない場合:**
```bash
# Renderのログを確認
# Render Dashboard → Logs
```

**CORS エラーが出る場合:**
- `FRONTEND_URL` 環境変数が正しく設定されているか確認
- cors.rb の設定を再確認

**データベースエラーの場合:**
```bash
# Renderのシェルでマイグレーション実行
rails db:migrate
```

---

## Part 5: 継続的デプロイの設定

### Step 14: 自動デプロイ

Render と Vercel は、GitHubのmainブランチにプッシュすると自動でデプロイされます。

```bash
# 変更をプッシュするだけで自動デプロイ
git add .
git commit -m "Update feature"
git push origin main
```

### Step 15: プレビューデプロイ（Vercel）

Vercelでは、プルリクエストごとにプレビュー環境が自動作成されます。

1. 新しいブランチを作成
2. 変更をプッシュ
3. プルリクエストを作成
4. プレビューURLで確認
5. 問題なければマージ

---

## デプロイチェックリスト

### Rails API
- [ ] `Procfile` が作成されている
- [ ] `config/puma.rb` が本番用に設定されている
- [ ] `DATABASE_URL` 環境変数が設定されている
- [ ] `RAILS_MASTER_KEY` が設定されている
- [ ] `FRONTEND_URL` でCORSが設定されている
- [ ] マイグレーションが実行されている

### React フロントエンド
- [ ] `VITE_API_URL` が本番APIのURLになっている
- [ ] ビルドが成功する (`npm run build`)
- [ ] 環境変数がVercelに設定されている

---

## セキュリティの考慮事項

### 本番環境での重要な設定

1. **HTTPS強制**
   - RenderとVercelはデフォルトでHTTPS

2. **環境変数の管理**
   - シークレットはすべて環境変数で管理
   - `.env` ファイルはGitにコミットしない

3. **RAILS_MASTER_KEY**
   - 絶対に公開しない
   - Renderの環境変数として安全に保存

4. **データベースのバックアップ**
   - Renderの有料プランでは自動バックアップあり

---

## 次のステップ

おめでとうございます！TaskFlowアプリケーションのデプロイが完了しました。

### さらなる改善アイデア

1. **カスタムドメインの設定**
   - Vercel: Settings → Domains
   - Render: Settings → Custom Domains

2. **監視とログ**
   - Sentry でエラー監視
   - LogRocket でフロントエンド監視

3. **パフォーマンス最適化**
   - CDNの活用
   - 画像の最適化
   - キャッシュ戦略

4. **CI/CD パイプライン**
   - GitHub Actions でテスト自動実行
   - テスト成功時のみデプロイ

---

## まとめ

このレッスンでは以下を学びました：

- 本番環境用の設定
- Render.comへのRails APIデプロイ
- VercelへのReactフロントエンドデプロイ
- 環境変数の安全な管理
- 継続的デプロイの設定

---

## チュートリアル完了！

12のレッスンを通じて、以下を学びました：

1. **開発環境のセットアップ**
2. **Rails APIモードの基礎**
3. **Reactプロジェクトの作成**
4. **APIとフロントエンドの接続**
5. **JWT認証の実装**
6. **フロントエンド認証UI**
7. **CRUD操作の基礎**
8. **リレーションシップ**
9. **UIの改善とバリデーション**
10. **状態管理の改善**
11. **テストの書き方**
12. **デプロイメント**

これらの知識を基に、さらに複雑なアプリケーションを構築していきましょう！

---

## リソース

- [Ruby on Rails Guides](https://guides.rubyonrails.org/)
- [React Documentation](https://react.dev/)
- [Render Documentation](https://render.com/docs)
- [Vercel Documentation](https://vercel.com/docs)

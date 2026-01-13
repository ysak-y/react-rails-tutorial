# Lesson 1: 開発環境のセットアップ

## このレッスンで学ぶこと

- Rubyのインストールと設定
- Ruby on Railsのインストール
- Node.jsとnpmのインストール
- PostgreSQLのインストール
- VSCodeの設定と推奨拡張機能
- プロジェクトの初期構成

## 前提条件

- macOS、Linux、またはWindows（WSL2推奨）
- コマンドラインの基本操作ができること

---

## Step 1: Homebrewのインストール（macOSの場合）

macOSを使っている場合、Homebrewをインストールします。Homebrewは様々なソフトウェアを簡単にインストールできるパッケージマネージャーです。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

インストール後、Homebrewが正しくインストールされたか確認します：

```bash
brew --version
```

バージョン番号が表示されれば成功です。

---

## Step 2: Rubyのインストール

### rbenvを使ったRubyのインストール

rbenvはRubyのバージョン管理ツールです。プロジェクトごとに異なるバージョンのRubyを使い分けることができます。

**macOSの場合：**
```bash
brew install rbenv ruby-build
```

**Ubuntuの場合：**
```bash
sudo apt update
sudo apt install -y rbenv
```

### rbenvの初期設定

シェルの設定ファイルに以下を追加します。

**bashの場合（~/.bashrc）：**
```bash
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc
```

**zshの場合（~/.zshrc）：**
```bash
echo 'eval "$(rbenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

### Ruby 3.2のインストール

```bash
rbenv install 3.2.2
rbenv global 3.2.2
```

インストールの確認：
```bash
ruby -v
# => ruby 3.2.2 (2023-03-30 revision e51014f9c0) [arm64-darwin22]
```

---

## Step 3: Ruby on Railsのインストール

RubyがインストールできたらRailsをインストールします。

```bash
gem install rails -v 7.1.2
```

インストールの確認：
```bash
rails -v
# => Rails 7.1.2
```

---

## Step 4: Node.jsのインストール

Reactの開発にはNode.jsが必要です。nvmを使ってNode.jsをインストールします。

### nvmのインストール

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

ターミナルを再起動するか、以下を実行：
```bash
source ~/.bashrc  # または source ~/.zshrc
```

### Node.js 20のインストール

```bash
nvm install 20
nvm use 20
nvm alias default 20
```

インストールの確認：
```bash
node -v
# => v20.x.x

npm -v
# => 10.x.x
```

---

## Step 5: PostgreSQLのインストール

PostgreSQLは本番環境でもよく使われる堅牢なデータベースです。

**macOSの場合：**
```bash
brew install postgresql@15
brew services start postgresql@15
```

**Ubuntuの場合：**
```bash
sudo apt install -y postgresql postgresql-contrib libpq-dev
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### PostgreSQLの動作確認

```bash
psql --version
# => psql (PostgreSQL) 15.x
```

### データベースユーザーの作成（Ubuntuの場合）

```bash
sudo -u postgres createuser -s $(whoami)
```

---

## Step 6: Gitの設定

Gitがまだ設定されていない場合は設定します。

```bash
git config --global user.name "あなたの名前"
git config --global user.email "your.email@example.com"
```

設定の確認：
```bash
git config --list
```

---

## Step 7: VSCodeの設定

### 推奨拡張機能

以下の拡張機能をインストールすることをお勧めします：

**Ruby/Rails開発用：**
- **Ruby LSP** - Rubyの言語サポート
- **Rails** - Railsのシンタックスハイライト
- **endwise** - Rubyのendを自動補完

**React/JavaScript開発用：**
- **ES7+ React/Redux/React-Native snippets** - Reactのスニペット
- **Prettier - Code formatter** - コードフォーマッター
- **ESLint** - JavaScriptのリンター
- **Tailwind CSS IntelliSense** - TailwindCSSの補完

**その他：**
- **GitLens** - Git履歴の可視化
- **Thunder Client** - API テストツール

### VSCodeの設定

`Cmd + ,`（または`Ctrl + ,`）で設定を開き、以下を設定：

```json
{
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "files.trimTrailingWhitespace": true
}
```

---

## Step 8: プロジェクトディレクトリの作成

チュートリアル用のディレクトリを作成します。

```bash
mkdir ~/taskflow
cd ~/taskflow
```

このディレクトリの中に、これから以下の2つのプロジェクトを作成します：

```
taskflow/
├── taskflow-api/       # Rails API（バックエンド）
└── taskflow-frontend/  # React（フロントエンド）
```

---

## 動作確認

すべてのツールが正しくインストールされているか確認しましょう：

```bash
# Rubyのバージョン確認
ruby -v

# Railsのバージョン確認
rails -v

# Node.jsのバージョン確認
node -v

# npmのバージョン確認
npm -v

# PostgreSQLのバージョン確認
psql --version

# Gitのバージョン確認
git --version
```

すべてのコマンドでバージョン番号が表示されれば、環境構築は完了です！

---

## トラブルシューティング

### rbenvでRubyがインストールできない

OpenSSLが必要な場合があります：
```bash
brew install openssl
RUBY_CONFIGURE_OPTS="--with-openssl-dir=$(brew --prefix openssl)" rbenv install 3.2.2
```

### PostgreSQLに接続できない

サービスが起動しているか確認：
```bash
# macOS
brew services list

# Linux
sudo systemctl status postgresql
```

### パーミッションエラーが出る

npmのグローバルインストールでエラーが出る場合：
```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

---

## まとめ

このレッスンでは以下をセットアップしました：

- Ruby 3.2 と Rails 7.1
- Node.js 20 と npm
- PostgreSQL 15
- Git
- VSCodeと推奨拡張機能

これで開発環境の準備が整いました。次のレッスンでは、Rails APIモードでバックエンドプロジェクトを作成します。

---

## 次のレッスン

[Lesson 2: Rails APIモードの基礎](./lesson-02.md)

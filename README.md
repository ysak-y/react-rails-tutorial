# React + Ruby on Rails エンタープライズ実践チュートリアル

## TaskFlow Pro - プロダクションレディなタスク管理システム

このチュートリアルでは、エンタープライズレベルの品質基準を満たすフルスタックアプリケーションを構築します。React（TypeScript）とRuby on Rails APIを使用し、実際の業務で必要とされるアーキテクチャパターン、セキュリティ対策、運用ノウハウを習得します。

## 対象読者

- Webアプリケーション開発の基礎知識がある方
- エンタープライズ開発のベストプラクティスを学びたい方
- チームでの開発経験を積みたい方
- 本番運用を見据えた設計・実装を学びたい方

## このチュートリアルで習得できるスキル

### アーキテクチャ・設計
- クリーンアーキテクチャ / サービスレイヤーパターン
- RESTful API設計（Richardson成熟度モデル Level 3）
- OpenAPI (Swagger) 仕様によるAPI定義
- ドメイン駆動設計（DDD）の基礎

### セキュリティ
- OWASP Top 10 対策
- JWT + リフレッシュトークンによる認証
- OAuth 2.0 / OpenID Connect の概念
- RBAC（ロールベースアクセス制御）/ ABAC
- セキュリティヘッダー、CORS、Rate Limiting

### 品質保証
- テスト駆動開発（TDD）
- 単体テスト、統合テスト、E2Eテスト
- コントラクトテスト
- コードカバレッジとミューテーションテスト

### DevOps / SRE
- Docker / Docker Compose によるコンテナ化
- CI/CD パイプライン（GitHub Actions）
- Infrastructure as Code
- ログ集約、メトリクス収集、分散トレーシング

### パフォーマンス最適化
- N+1問題の解決
- Redis によるキャッシング戦略
- データベースインデックス最適化
- フロントエンドのコード分割と遅延ロード

## 技術スタック

### バックエンド
| カテゴリ | 技術 |
|---------|------|
| 言語 | Ruby 3.3+ |
| フレームワーク | Rails 7.2+ (API mode) |
| データベース | PostgreSQL 16 |
| キャッシュ | Redis 7 |
| 認証 | JWT (RS256) + リフレッシュトークン |
| API仕様 | OpenAPI 3.0 / rswag |
| バックグラウンドジョブ | Sidekiq |
| テスト | RSpec, FactoryBot, Faker |
| コード品質 | RuboCop, Brakeman |

### フロントエンド
| カテゴリ | 技術 |
|---------|------|
| 言語 | TypeScript 5+ |
| フレームワーク | React 19 |
| ビルドツール | Vite 6 |
| ルーティング | React Router v7 |
| 状態管理 | TanStack Query + Zustand |
| HTTPクライアント | ky |
| スタイリング | Tailwind CSS 4 |
| フォーム | React Hook Form + Zod |
| テスト | Vitest, React Testing Library, Playwright |
| コード品質 | ESLint, Prettier |

### インフラ・DevOps
| カテゴリ | 技術 |
|---------|------|
| コンテナ | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| 監視 | Prometheus, Grafana |
| ログ | Lograge, Loki |
| トレーシング | OpenTelemetry |
| 本番環境 | AWS (ECS/Fargate) または GCP (Cloud Run) |

## アプリケーション機能

### コア機能
- ユーザー認証・認可（マルチテナント対応）
- 組織/チーム管理
- プロジェクト管理（CRUD + 検索・フィルタリング）
- タスク管理（ステータス、優先度、担当者、期限）
- コメント・アクティビティログ
- 通知システム

### 非機能要件
- レスポンスタイム: API 200ms以内（P95）
- 可用性: 99.9% SLA
- セキュリティ: OWASP Top 10 対策済み
- スケーラビリティ: 水平スケール対応

## レッスン構成

### Part 1: 基盤構築 (Foundation)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 1](./lessons/lesson-01.md) | エンタープライズ開発環境 | Docker, asdf, EditorConfig, Git hooks |
| [Lesson 2](./lessons/lesson-02.md) | Rails API アーキテクチャ | クリーンアーキテクチャ, サービスレイヤー |
| [Lesson 3](./lessons/lesson-03.md) | React TypeScript プロジェクト | Vite, ESLint, Prettier, パス設定 |

### Part 2: API設計 (API Design)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 4](./lessons/lesson-04.md) | RESTful API設計 | リソース設計, OpenAPI, バージョニング |
| [Lesson 5](./lessons/lesson-05.md) | セキュリティ基盤 | CORS, セキュリティヘッダー, Rate Limiting |

### Part 3: 認証・認可 (Auth)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 6](./lessons/lesson-06.md) | エンタープライズ認証 | JWT RS256, リフレッシュトークン, OAuth2 |
| [Lesson 7](./lessons/lesson-07.md) | 認可システム | RBAC, ABAC, Pundit |
| [Lesson 8](./lessons/lesson-08.md) | フロントエンド認証 | 認証フロー, トークン管理, 保護されたルート |

### Part 4: コア機能実装 (Core Features)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 9](./lessons/lesson-09.md) | プロジェクト・タスク実装 | TanStack Query, 楽観的更新, Kanban |
| [Lesson 10](./lessons/lesson-10.md) | バリデーション・エラー処理 | dry-validation, Zod, エラーハンドリング |

### Part 5: 品質保証 (Quality Assurance)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 11](./lessons/lesson-11.md) | バックエンドテスト | RSpec, FactoryBot, Service/Request Specs |
| [Lesson 12](./lessons/lesson-12.md) | フロントエンドテスト | Vitest, MSW, Playwright E2E |

### Part 6: 運用・パフォーマンス (Operations)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 13](./lessons/lesson-13.md) | ログと監視 | 構造化ログ, Prometheus, OpenTelemetry, Sentry |
| [Lesson 14](./lessons/lesson-14.md) | キャッシング戦略 | Redis, HTTP キャッシュ, TanStack Query |
| [Lesson 15](./lessons/lesson-15.md) | パフォーマンス最適化 | N+1対策, インデックス, バンドル最適化 |

### Part 7: デプロイ (Deployment)

| Lesson | タイトル | 学習内容 |
|--------|---------|----------|
| [Lesson 16](./lessons/lesson-16.md) | Docker コンテナ化 | Dockerfile, マルチステージビルド, Docker Compose |
| [Lesson 17](./lessons/lesson-17.md) | Kubernetes デプロイ | Deployment, Service, HPA, Kustomize |
| [Lesson 18](./lessons/lesson-18.md) | CI/CD パイプライン | GitHub Actions, 自動テスト, 自動デプロイ |
| [Lesson 19](./lessons/lesson-19.md) | 本番運用 | AWS/Terraform, SLO, インシデント対応 |

## プロジェクト構成

```
taskflow/
├── taskflow-api/           # Rails API バックエンド
│   ├── app/
│   │   ├── controllers/    # APIコントローラー
│   │   ├── services/       # ビジネスロジック
│   │   ├── repositories/   # データアクセス層
│   │   ├── serializers/    # JSONシリアライズ
│   │   ├── policies/       # 認可ポリシー
│   │   └── validators/     # カスタムバリデーション
│   ├── spec/               # RSpecテスト
│   └── swagger/            # OpenAPI定義
│
├── taskflow-frontend/      # React TypeScript フロントエンド
│   ├── src/
│   │   ├── features/       # 機能別モジュール
│   │   ├── shared/         # 共有コンポーネント
│   │   ├── lib/            # ユーティリティ
│   │   └── test/           # テスト設定
│   └── e2e/                # Playwright E2Eテスト
│
├── docker/                 # Docker設定
├── .github/                # GitHub Actions
└── terraform/              # インフラ定義
```

## 始め方

### 前提条件

- Docker Desktop がインストールされていること
- Git がインストールされていること
- 基本的なコマンドライン操作ができること

### クイックスタート

```bash
# リポジトリのクローン
git clone https://github.com/your-org/taskflow.git
cd taskflow

# Docker環境の起動
docker compose up -d

# APIサーバー: http://localhost:3000
# フロントエンド: http://localhost:5173
# API仕様書: http://localhost:3000/api-docs
```

## 学習のポイント

1. **段階的に進める**: 各レッスンは前のレッスンの知識を前提としています
2. **手を動かす**: コードを写すだけでなく、なぜそうするのかを考えながら進めましょう
3. **チャレンジ課題に挑戦**: 各レッスン末のチャレンジ課題で理解を深めましょう
4. **エラーを恐れない**: エラーは学習の機会です。スタックトレースを読む習慣をつけましょう

## 参考資料

- [Ruby on Rails Guides](https://guides.rubyonrails.org/)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [The Twelve-Factor App](https://12factor.net/ja/)

## ライセンス

MIT License

---

さあ、エンタープライズレベルの開発を始めましょう！

[Lesson 1: エンタープライズ開発環境のセットアップ](./lessons/lesson-01.md)

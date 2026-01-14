# Lesson 19: 本番運用とモニタリング

## このレッスンで学ぶこと

- 本番環境のセットアップ
- インフラストラクチャの構築（AWS/GCP）
- データベースの運用とバックアップ
- 障害対応とインシデント管理
- 運用ドキュメントの整備

## なぜ本番運用が重要なのか

アプリケーションの開発は本番稼働がゴールではありません。継続的な運用こそが真の価値を生み出します：

- **可用性**: ユーザーがいつでもサービスを利用できる
- **信頼性**: データの整合性と安全性の確保
- **パフォーマンス**: 快適なユーザー体験の維持

## 前提条件

- Lesson 18 が完了していること
- AWS または GCP アカウントがあること

---

## Step 1: AWS インフラストラクチャ（Terraform）

**terraform/main.tf:**
```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "taskflow-terraform-state"
    key            = "production/terraform.tfstate"
    region         = "ap-northeast-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = "TaskFlow"
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}

# VPC
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "taskflow-${var.environment}"
  cidr = var.vpc_cidr

  azs             = var.availability_zones
  private_subnets = var.private_subnets
  public_subnets  = var.public_subnets

  enable_nat_gateway     = true
  single_nat_gateway     = var.environment != "production"
  enable_dns_hostnames   = true
  enable_dns_support     = true

  tags = {
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }

  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
  }
}

# EKS Cluster
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = var.cluster_name
  cluster_version = "1.29"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = true

  eks_managed_node_groups = {
    main = {
      name           = "main-node-group"
      instance_types = ["t3.medium"]

      min_size     = 2
      max_size     = 10
      desired_size = 3

      labels = {
        role = "main"
      }
    }
  }

  # OIDC Provider for IAM Roles for Service Accounts
  enable_irsa = true
}

# RDS PostgreSQL
module "rds" {
  source  = "terraform-aws-modules/rds/aws"
  version = "~> 6.0"

  identifier = "taskflow-${var.environment}"

  engine               = "postgres"
  engine_version       = "16.1"
  family               = "postgres16"
  major_engine_version = "16"
  instance_class       = var.db_instance_class

  allocated_storage     = 20
  max_allocated_storage = 100
  storage_encrypted     = true

  db_name  = "taskflow"
  username = "taskflow"
  port     = 5432

  multi_az               = var.environment == "production"
  db_subnet_group_name   = module.vpc.database_subnet_group_name
  vpc_security_group_ids = [aws_security_group.rds.id]

  maintenance_window      = "Mon:00:00-Mon:03:00"
  backup_window           = "03:00-06:00"
  backup_retention_period = var.environment == "production" ? 30 : 7

  performance_insights_enabled = true
  deletion_protection          = var.environment == "production"

  parameters = [
    {
      name  = "log_statement"
      value = "all"
    },
    {
      name  = "log_min_duration_statement"
      value = "1000"
    }
  ]
}

# ElastiCache Redis
module "elasticache" {
  source = "terraform-aws-modules/elasticache/aws"

  cluster_id           = "taskflow-${var.environment}"
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = var.redis_node_type
  num_cache_nodes      = var.environment == "production" ? 2 : 1
  parameter_group_name = "default.redis7"
  port                 = 6379

  subnet_group_name  = module.vpc.elasticache_subnet_group_name
  security_group_ids = [aws_security_group.redis.id]

  snapshot_retention_limit = var.environment == "production" ? 7 : 1
  snapshot_window          = "05:00-09:00"

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
}

# S3 for file storage
resource "aws_s3_bucket" "storage" {
  bucket = "taskflow-${var.environment}-storage"
}

resource "aws_s3_bucket_versioning" "storage" {
  bucket = aws_s3_bucket.storage.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "storage" {
  bucket = aws_s3_bucket.storage.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# CloudFront CDN
resource "aws_cloudfront_distribution" "cdn" {
  enabled = true
  comment = "TaskFlow CDN - ${var.environment}"

  origin {
    domain_name = aws_s3_bucket.storage.bucket_regional_domain_name
    origin_id   = "S3-storage"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.storage.cloudfront_access_identity_path
    }
  }

  default_cache_behavior {
    allowed_methods        = ["GET", "HEAD", "OPTIONS"]
    cached_methods         = ["GET", "HEAD"]
    target_origin_id       = "S3-storage"
    viewer_protocol_policy = "redirect-to-https"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    min_ttl     = 0
    default_ttl = 86400
    max_ttl     = 31536000
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}
```

**terraform/variables.tf:**
```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "ap-northeast-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "vpc_cidr" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "Availability zones"
  type        = list(string)
  default     = ["ap-northeast-1a", "ap-northeast-1c", "ap-northeast-1d"]
}

variable "private_subnets" {
  description = "Private subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}

variable "public_subnets" {
  description = "Public subnet CIDR blocks"
  type        = list(string)
  default     = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
}

variable "cluster_name" {
  description = "EKS cluster name"
  type        = string
  default     = "taskflow-cluster"
}

variable "db_instance_class" {
  description = "RDS instance class"
  type        = string
  default     = "db.t3.medium"
}

variable "redis_node_type" {
  description = "ElastiCache node type"
  type        = string
  default     = "cache.t3.micro"
}
```

---

## Step 2: データベースバックアップと復旧

**scripts/backup/database-backup.sh:**
```bash
#!/bin/bash
set -euo pipefail

# 設定
BACKUP_DIR="/backups/postgresql"
RETENTION_DAYS=30
S3_BUCKET="taskflow-backups"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="taskflow_${DATE}.sql.gz"

# バックアップ作成
echo "Starting backup..."
pg_dump "$DATABASE_URL" | gzip > "$BACKUP_DIR/$BACKUP_FILE"

# ファイルサイズ確認
FILE_SIZE=$(stat -f%z "$BACKUP_DIR/$BACKUP_FILE" 2>/dev/null || stat -c%s "$BACKUP_DIR/$BACKUP_FILE")
echo "Backup created: $BACKUP_FILE ($FILE_SIZE bytes)"

# S3 にアップロード
echo "Uploading to S3..."
aws s3 cp "$BACKUP_DIR/$BACKUP_FILE" "s3://$S3_BUCKET/postgresql/$BACKUP_FILE" \
  --storage-class STANDARD_IA

# 古いバックアップの削除（ローカル）
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete

# S3 のライフサイクルポリシーで古いバックアップは自動削除

echo "Backup completed successfully!"
```

**scripts/backup/database-restore.sh:**
```bash
#!/bin/bash
set -euo pipefail

# 使用方法確認
if [ $# -lt 1 ]; then
  echo "Usage: $0 <backup_file_or_s3_path>"
  echo "Examples:"
  echo "  $0 /backups/postgresql/taskflow_20240101_120000.sql.gz"
  echo "  $0 s3://taskflow-backups/postgresql/taskflow_20240101_120000.sql.gz"
  exit 1
fi

BACKUP_PATH=$1
TEMP_DIR=$(mktemp -d)

# S3 からダウンロード（必要な場合）
if [[ $BACKUP_PATH == s3://* ]]; then
  echo "Downloading from S3..."
  LOCAL_FILE="$TEMP_DIR/$(basename "$BACKUP_PATH")"
  aws s3 cp "$BACKUP_PATH" "$LOCAL_FILE"
  BACKUP_PATH=$LOCAL_FILE
fi

# バックアップファイル確認
if [ ! -f "$BACKUP_PATH" ]; then
  echo "Error: Backup file not found: $BACKUP_PATH"
  exit 1
fi

# 確認プロンプト
echo "WARNING: This will restore the database from $BACKUP_PATH"
echo "All current data will be REPLACED."
read -p "Are you sure? (yes/no): " CONFIRM

if [ "$CONFIRM" != "yes" ]; then
  echo "Restore cancelled."
  exit 0
fi

# リストア実行
echo "Restoring database..."
gunzip -c "$BACKUP_PATH" | psql "$DATABASE_URL"

# クリーンアップ
rm -rf "$TEMP_DIR"

echo "Database restored successfully!"
```

---

## Step 3: 監視ダッシュボード（Grafana）

**monitoring/grafana/dashboards/overview.json:**
```json
{
  "dashboard": {
    "title": "TaskFlow Overview",
    "uid": "taskflow-overview",
    "tags": ["taskflow", "production"],
    "timezone": "Asia/Tokyo",
    "refresh": "30s",
    "panels": [
      {
        "id": 1,
        "title": "Request Rate",
        "type": "timeseries",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{app=\"taskflow-api\"}[5m])) by (status)",
            "legendFormat": "{{status}}"
          }
        ]
      },
      {
        "id": 2,
        "title": "Response Time (p95)",
        "type": "timeseries",
        "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{app=\"taskflow-api\"}[5m])) by (le))",
            "legendFormat": "p95"
          }
        ]
      },
      {
        "id": 3,
        "title": "Error Rate",
        "type": "stat",
        "gridPos": { "h": 4, "w": 6, "x": 0, "y": 8 },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{app=\"taskflow-api\",status=~\"5..\"}[5m])) / sum(rate(http_requests_total{app=\"taskflow-api\"}[5m])) * 100"
          }
        ],
        "options": {
          "reduceOptions": { "calcs": ["lastNotNull"] },
          "colorMode": "value",
          "graphMode": "area"
        },
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "green", "value": null },
                { "color": "yellow", "value": 1 },
                { "color": "red", "value": 5 }
              ]
            }
          }
        }
      },
      {
        "id": 4,
        "title": "Active Users",
        "type": "stat",
        "gridPos": { "h": 4, "w": 6, "x": 6, "y": 8 },
        "targets": [
          {
            "expr": "sum(taskflow_active_users)"
          }
        ]
      },
      {
        "id": 5,
        "title": "Database Connections",
        "type": "gauge",
        "gridPos": { "h": 4, "w": 6, "x": 12, "y": 8 },
        "targets": [
          {
            "expr": "sum(pg_stat_activity_count{datname=\"taskflow\"})"
          }
        ],
        "options": {
          "showThresholdLabels": false,
          "showThresholdMarkers": true
        },
        "fieldConfig": {
          "defaults": {
            "max": 100,
            "thresholds": {
              "mode": "absolute",
              "steps": [
                { "color": "green", "value": null },
                { "color": "yellow", "value": 70 },
                { "color": "red", "value": 90 }
              ]
            }
          }
        }
      },
      {
        "id": 6,
        "title": "Sidekiq Queue Size",
        "type": "timeseries",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 12 },
        "targets": [
          {
            "expr": "sidekiq_queue_size",
            "legendFormat": "{{queue}}"
          }
        ]
      },
      {
        "id": 7,
        "title": "Pod Status",
        "type": "table",
        "gridPos": { "h": 8, "w": 12, "x": 12, "y": 12 },
        "targets": [
          {
            "expr": "kube_pod_status_phase{namespace=\"taskflow\"}"
          }
        ]
      }
    ]
  }
}
```

---

## Step 4: アラートルール

**monitoring/prometheus/alerts/taskflow.yml:**
```yaml
groups:
  - name: taskflow.rules
    rules:
      # 可用性アラート
      - alert: TaskFlowAPIDown
        expr: up{job="taskflow-api"} == 0
        for: 1m
        labels:
          severity: critical
          team: backend
        annotations:
          summary: "TaskFlow API is down"
          description: "TaskFlow API has been down for more than 1 minute"
          runbook_url: "https://wiki.example.com/runbooks/taskflow-api-down"

      # エラーレートアラート
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{app="taskflow-api",status=~"5.."}[5m]))
          / sum(rate(http_requests_total{app="taskflow-api"}[5m])) > 0.05
        for: 5m
        labels:
          severity: warning
          team: backend
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"

      # レスポンスタイムアラート
      - alert: SlowResponseTime
        expr: |
          histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{app="taskflow-api"}[5m])) by (le)) > 2
        for: 5m
        labels:
          severity: warning
          team: backend
        annotations:
          summary: "Slow response time detected"
          description: "95th percentile response time is {{ $value | humanizeDuration }}"

      # データベースアラート
      - alert: DatabaseConnectionPoolExhausted
        expr: |
          pg_stat_activity_count{datname="taskflow"} / pg_settings_max_connections > 0.8
        for: 2m
        labels:
          severity: warning
          team: dba
        annotations:
          summary: "Database connection pool nearly exhausted"
          description: "{{ $value | humanizePercentage }} of connections are in use"

      - alert: DatabaseReplicationLag
        expr: pg_replication_lag_seconds > 10
        for: 5m
        labels:
          severity: warning
          team: dba
        annotations:
          summary: "Database replication lag detected"
          description: "Replication lag is {{ $value }} seconds"

      # Redis アラート
      - alert: RedisMemoryHigh
        expr: redis_memory_used_bytes / redis_memory_max_bytes > 0.9
        for: 5m
        labels:
          severity: warning
          team: backend
        annotations:
          summary: "Redis memory usage is high"
          description: "Redis memory usage is at {{ $value | humanizePercentage }}"

      # Sidekiq アラート
      - alert: SidekiqQueueBacklog
        expr: sidekiq_queue_size > 10000
        for: 10m
        labels:
          severity: warning
          team: backend
        annotations:
          summary: "Sidekiq queue backlog"
          description: "{{ $value }} jobs waiting in queue {{ $labels.queue }}"

      - alert: SidekiqDeadJobs
        expr: increase(sidekiq_dead_jobs_total[1h]) > 10
        labels:
          severity: warning
          team: backend
        annotations:
          summary: "Sidekiq dead jobs increasing"
          description: "{{ $value }} jobs moved to dead queue in the last hour"

      # Kubernetes アラート
      - alert: PodCrashLooping
        expr: |
          increase(kube_pod_container_status_restarts_total{namespace="taskflow"}[1h]) > 3
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Pod is crash looping"
          description: "Pod {{ $labels.pod }} has restarted {{ $value }} times in the last hour"

      - alert: PodNotReady
        expr: |
          kube_pod_status_ready{namespace="taskflow",condition="true"} == 0
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Pod is not ready"
          description: "Pod {{ $labels.pod }} has been not ready for 5 minutes"

      # 証明書アラート
      - alert: CertificateExpiringSoon
        expr: |
          (probe_ssl_earliest_cert_expiry - time()) / 86400 < 30
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "SSL certificate expiring soon"
          description: "Certificate for {{ $labels.instance }} expires in {{ $value }} days"
```

---

## Step 5: インシデント対応手順

**docs/runbooks/incident-response.md:**
```markdown
# インシデント対応手順

## 1. インシデント検知

### アラート受信時の初動
1. アラートの内容を確認
2. 影響範囲の把握
3. インシデントレベルの判定

### インシデントレベル

| レベル | 定義 | 対応時間 |
|--------|------|----------|
| P1 (Critical) | サービス全体停止 | 15分以内 |
| P2 (Major) | 主要機能の障害 | 30分以内 |
| P3 (Minor) | 一部機能の障害 | 2時間以内 |
| P4 (Low) | 軽微な問題 | 24時間以内 |

## 2. 初期対応

### ステータスページ更新
```bash
# ステータスページを更新
./scripts/update-status.sh --status investigating --message "現在調査中です"
```

### チーム通知
```bash
# Slack 通知
./scripts/notify-team.sh --channel #incidents --severity P1
```

## 3. 調査

### ログ確認
```bash
# API ログ
kubectl -n taskflow logs -l app=taskflow-api --tail=100 -f

# エラーログのみ
kubectl -n taskflow logs -l app=taskflow-api | grep -i error

# 特定の時間帯
kubectl -n taskflow logs -l app=taskflow-api --since=1h
```

### メトリクス確認
- Grafana ダッシュボード: https://grafana.example.com/d/taskflow-overview
- エラーレート、レスポンスタイム、リソース使用率を確認

### データベース確認
```sql
-- アクティブなクエリ
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;

-- ロック確認
SELECT * FROM pg_locks WHERE NOT granted;
```

## 4. 復旧手順

### ロールバック
```bash
# 前のバージョンにロールバック
kubectl -n taskflow rollout undo deployment/taskflow-api

# 特定のリビジョンにロールバック
kubectl -n taskflow rollout undo deployment/taskflow-api --to-revision=5
```

### スケールアウト
```bash
# Pod 数を増やす
kubectl -n taskflow scale deployment/taskflow-api --replicas=10
```

### Pod 再起動
```bash
# 全 Pod を再起動
kubectl -n taskflow rollout restart deployment/taskflow-api
```

### データベース復旧
```bash
# バックアップからリストア
./scripts/backup/database-restore.sh s3://taskflow-backups/postgresql/latest.sql.gz
```

## 5. 事後対応

### ポストモーテム作成
- 発生日時
- 影響範囲
- 根本原因
- タイムライン
- 再発防止策

### ステータスページ更新
```bash
./scripts/update-status.sh --status resolved --message "問題は解決しました"
```
```

---

## Step 6: SLO/SLA 定義

**docs/slo.md:**
```markdown
# Service Level Objectives (SLO)

## 可用性

| メトリクス | 目標値 | 計測方法 |
|-----------|--------|----------|
| Uptime | 99.9% | (稼働時間 / 全時間) × 100 |
| Error Rate | < 0.1% | エラーレスポンス / 全リクエスト |

### エラーバジェット計算
- 月間許容ダウンタイム: 43.2分 (99.9%)
- 四半期許容ダウンタイム: 129.6分

## パフォーマンス

| メトリクス | 目標値 |
|-----------|--------|
| API Response Time (p50) | < 100ms |
| API Response Time (p95) | < 500ms |
| API Response Time (p99) | < 1000ms |
| Page Load Time | < 3s |

## データ整合性

| メトリクス | 目標値 |
|-----------|--------|
| Data Durability | 99.999999999% (11 nines) |
| Backup Success Rate | 100% |
| RPO (Recovery Point Objective) | 1 hour |
| RTO (Recovery Time Objective) | 4 hours |

## 監視指標

```promql
# 可用性 (30日間)
1 - (
  sum(increase(http_requests_total{status=~"5.."}[30d]))
  / sum(increase(http_requests_total[30d]))
)

# レスポンスタイム SLO 達成率
sum(rate(http_request_duration_seconds_bucket{le="0.5"}[30d]))
/ sum(rate(http_request_duration_seconds_count[30d]))
```
```

---

## Step 7: 運用チェックリスト

**docs/checklists/daily-ops.md:**
```markdown
# 日次運用チェックリスト

## 毎朝確認事項

- [ ] アラート確認（未対応のアラートがないか）
- [ ] ダッシュボード確認（異常な傾向がないか）
- [ ] バックアップ確認（正常に完了しているか）
- [ ] 証明書期限確認（30日以内に期限切れがないか）
- [ ] ディスク使用量確認（80%を超えていないか）

## 週次確認事項

- [ ] セキュリティアップデート確認
- [ ] Dependabot PR のレビュー
- [ ] パフォーマンスレポート確認
- [ ] エラーログの傾向分析
- [ ] コスト最適化レビュー

## 月次確認事項

- [ ] SLO 達成状況レビュー
- [ ] キャパシティプランニング
- [ ] 障害訓練の実施
- [ ] ドキュメントの更新
- [ ] アクセス権限の棚卸し
```

---

## Step 8: コスト最適化

**monitoring/cost-optimization.md:**
```markdown
# コスト最適化ガイド

## リソースの適正化

### Kubernetes リソース
```yaml
# 推奨設定
resources:
  requests:
    cpu: 実際の使用量の 80%
    memory: 実際の使用量の 80%
  limits:
    cpu: requests の 2-3 倍
    memory: requests の 1.5 倍
```

### RDS インスタンス
- 開発/ステージング: t3.small
- 本番: r6g.large（ARM ベースで 20% コスト削減）

### スポットインスタンス活用
```hcl
# EKS ノードグループでスポットインスタンス使用
eks_managed_node_groups = {
  spot = {
    capacity_type  = "SPOT"
    instance_types = ["t3.medium", "t3.large", "t3a.medium"]
    desired_size   = 2
  }
}
```

## リザーブドインスタンス

| サービス | タイプ | 年間コスト削減 |
|----------|--------|---------------|
| RDS | 1年RI | 約30% |
| ElastiCache | 1年RI | 約30% |
| EC2/EKS | Savings Plans | 約20-30% |

## 不要リソースの削除

### 定期的にチェック
- 未使用の EBS ボリューム
- 古いスナップショット
- 未アタッチの Elastic IP
- 古い AMI
```

---

## まとめ

このレッスンでは以下を学びました：

- **インフラ構築**: Terraform による IaC
- **データベース運用**: バックアップと復旧
- **監視**: Grafana ダッシュボードとアラート
- **インシデント対応**: ランブックと手順書
- **SLO/SLA**: 目標設定と測定
- **コスト最適化**: リソースの適正化

---

## チュートリアル完了

おめでとうございます！これでエンタープライズレベルの React + Rails アプリケーション開発チュートリアルは完了です。

### 学んだこと

1. **開発環境**: Docker, Dev Containers
2. **アーキテクチャ**: Clean Architecture, Service Layer
3. **認証・認可**: JWT, RBAC, Pundit
4. **API 設計**: RESTful, OpenAPI
5. **セキュリティ**: OWASP Top 10 対策
6. **テスト**: RSpec, Vitest, Playwright
7. **CI/CD**: GitHub Actions
8. **コンテナ化**: Docker, Kubernetes
9. **監視**: Prometheus, Grafana, Sentry
10. **運用**: IaC, SLO, インシデント対応

### 次のステップ

- マイクロサービスアーキテクチャへの移行
- GraphQL API の導入
- リアルタイム機能（WebSocket）
- 機械学習機能の統合
- マルチリージョン展開

---

## 参考資料

- [Rails Guides](https://guides.rubyonrails.org/)
- [React Documentation](https://react.dev/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Google SRE Books](https://sre.google/books/)

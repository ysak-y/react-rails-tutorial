# Lesson 17: Kubernetes デプロイメント

## このレッスンで学ぶこと

- Kubernetes リソースの設計
- Deployment、Service、Ingress の設定
- ConfigMap と Secret による設定管理
- Horizontal Pod Autoscaler (HPA)
- ヘルスチェックと Rolling Update

## なぜ Kubernetes が重要なのか

Kubernetes はコンテナオーケストレーションのデファクトスタンダードです：

- **自動スケーリング**: 負荷に応じたスケールアウト/イン
- **自己修復**: 障害時の自動復旧
- **宣言的構成**: Infrastructure as Code

## 前提条件

- Lesson 16 が完了していること
- kubectl がインストールされていること

---

## Step 1: 名前空間とリソースクォータ

**k8s/base/namespace.yaml:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: taskflow
  labels:
    name: taskflow
    environment: production
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: taskflow-quota
  namespace: taskflow
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
    services: "10"
    secrets: "20"
    configmaps: "20"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: taskflow-limits
  namespace: taskflow
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      max:
        cpu: 2
        memory: 2Gi
      min:
        cpu: 50m
        memory: 64Mi
```

---

## Step 2: ConfigMap

**k8s/base/configmap.yaml:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: taskflow-config
  namespace: taskflow
data:
  RAILS_ENV: "production"
  RAILS_LOG_TO_STDOUT: "true"
  RAILS_SERVE_STATIC_FILES: "false"
  PUMA_WORKERS: "2"
  PUMA_THREADS: "5"
  SIDEKIQ_CONCURRENCY: "10"
  TZ: "Asia/Tokyo"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
  namespace: taskflow
data:
  default.conf: |
    server {
        listen 80;
        server_name _;
        root /usr/share/nginx/html;
        index index.html;

        location /health {
            access_log off;
            return 200 "healthy\n";
        }

        location /assets {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        location / {
            try_files $uri $uri/ /index.html;
        }
    }
```

---

## Step 3: Secret（External Secrets Operator 連携）

**k8s/base/external-secret.yaml:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: taskflow-secrets
  namespace: taskflow
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: taskflow-secrets
    creationPolicy: Owner
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: taskflow/production
        property: DATABASE_URL
    - secretKey: REDIS_URL
      remoteRef:
        key: taskflow/production
        property: REDIS_URL
    - secretKey: SECRET_KEY_BASE
      remoteRef:
        key: taskflow/production
        property: SECRET_KEY_BASE
    - secretKey: RAILS_MASTER_KEY
      remoteRef:
        key: taskflow/production
        property: RAILS_MASTER_KEY
    - secretKey: JWT_SECRET
      remoteRef:
        key: taskflow/production
        property: JWT_SECRET
---
# 手動作成する場合
apiVersion: v1
kind: Secret
metadata:
  name: taskflow-secrets-manual
  namespace: taskflow
type: Opaque
stringData:
  DATABASE_URL: "postgres://user:pass@host:5432/db"
  REDIS_URL: "redis://redis:6379/0"
  SECRET_KEY_BASE: "your-secret-key"
  RAILS_MASTER_KEY: "your-master-key"
```

---

## Step 4: API Deployment

**k8s/base/api-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: taskflow-api
  namespace: taskflow
  labels:
    app: taskflow
    component: api
spec:
  replicas: 2
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: taskflow
      component: api
  template:
    metadata:
      labels:
        app: taskflow
        component: api
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9394"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: taskflow-api
      terminationGracePeriodSeconds: 30

      # Init Container: マイグレーション
      initContainers:
        - name: migrate
          image: ghcr.io/your-org/taskflow-api:latest
          command: ["bundle", "exec", "rails", "db:migrate"]
          envFrom:
            - configMapRef:
                name: taskflow-config
            - secretRef:
                name: taskflow-secrets
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi

      containers:
        - name: api
          image: ghcr.io/your-org/taskflow-api:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 3000
              protocol: TCP
            - name: metrics
              containerPort: 9394
              protocol: TCP

          envFrom:
            - configMapRef:
                name: taskflow-config
            - secretRef:
                name: taskflow-secrets

          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP

          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: 1000m
              memory: 1Gi

          # Liveness Probe
          livenessProbe:
            httpGet:
              path: /api/v1/health/live
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3

          # Readiness Probe
          readinessProbe:
            httpGet:
              path: /api/v1/health/ready
              port: http
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3

          # Startup Probe
          startupProbe:
            httpGet:
              path: /api/v1/health/live
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 30

          # Lifecycle Hooks
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "10"]

          # セキュリティ設定
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            runAsUser: 1000
            capabilities:
              drop:
                - ALL

          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: rails-tmp
              mountPath: /app/tmp

      volumes:
        - name: tmp
          emptyDir: {}
        - name: rails-tmp
          emptyDir: {}

      # Pod Disruption Budget との連携用
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: taskflow
                    component: api
                topologyKey: kubernetes.io/hostname

      # Node selector
      nodeSelector:
        kubernetes.io/os: linux

      # Tolerations
      tolerations:
        - key: "node.kubernetes.io/not-ready"
          operator: "Exists"
          effect: "NoExecute"
          tolerationSeconds: 300
```

---

## Step 5: Sidekiq Deployment

**k8s/base/sidekiq-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: taskflow-sidekiq
  namespace: taskflow
  labels:
    app: taskflow
    component: sidekiq
spec:
  replicas: 1
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: taskflow
      component: sidekiq
  template:
    metadata:
      labels:
        app: taskflow
        component: sidekiq
    spec:
      serviceAccountName: taskflow-api
      terminationGracePeriodSeconds: 60

      containers:
        - name: sidekiq
          image: ghcr.io/your-org/taskflow-api:latest
          command: ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]

          envFrom:
            - configMapRef:
                name: taskflow-config
            - secretRef:
                name: taskflow-secrets

          resources:
            requests:
              cpu: 200m
              memory: 512Mi
            limits:
              cpu: 500m
              memory: 1Gi

          # Sidekiq のヘルスチェック
          livenessProbe:
            exec:
              command:
                - /bin/sh
                - -c
                - "bundle exec sidekiqmon processes | grep -q busy"
            initialDelaySeconds: 30
            periodSeconds: 30
            timeoutSeconds: 10
            failureThreshold: 3

          lifecycle:
            preStop:
              exec:
                # Sidekiq の graceful shutdown
                command: ["bundle", "exec", "sidekiqctl", "quiet"]

          securityContext:
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            runAsUser: 1000
```

---

## Step 6: Frontend Deployment

**k8s/base/frontend-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: taskflow-frontend
  namespace: taskflow
  labels:
    app: taskflow
    component: frontend
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: taskflow
      component: frontend
  template:
    metadata:
      labels:
        app: taskflow
        component: frontend
    spec:
      containers:
        - name: nginx
          image: ghcr.io/your-org/taskflow-frontend:latest
          ports:
            - name: http
              containerPort: 80

          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi

          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5

          securityContext:
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            runAsUser: 101

          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: default.conf
            - name: cache
              mountPath: /var/cache/nginx
            - name: run
              mountPath: /var/run

      volumes:
        - name: nginx-config
          configMap:
            name: nginx-config
        - name: cache
          emptyDir: {}
        - name: run
          emptyDir: {}
```

---

## Step 7: Service

**k8s/base/services.yaml:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: taskflow-api
  namespace: taskflow
  labels:
    app: taskflow
    component: api
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 3000
      protocol: TCP
    - name: metrics
      port: 9394
      targetPort: 9394
      protocol: TCP
  selector:
    app: taskflow
    component: api
---
apiVersion: v1
kind: Service
metadata:
  name: taskflow-frontend
  namespace: taskflow
  labels:
    app: taskflow
    component: frontend
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
  selector:
    app: taskflow
    component: frontend
```

---

## Step 8: Ingress

**k8s/base/ingress.yaml:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: taskflow-ingress
  namespace: taskflow
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://app.taskflow.example.com"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, PATCH, DELETE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-headers: "Authorization, Content-Type"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
    - hosts:
        - api.taskflow.example.com
        - app.taskflow.example.com
      secretName: taskflow-tls
  rules:
    - host: api.taskflow.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: taskflow-api
                port:
                  number: 80
    - host: app.taskflow.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: taskflow-frontend
                port:
                  number: 80
```

---

## Step 9: Horizontal Pod Autoscaler

**k8s/base/hpa.yaml:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: taskflow-api-hpa
  namespace: taskflow
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: taskflow-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
      selectPolicy: Max
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: taskflow-frontend-hpa
  namespace: taskflow
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: taskflow-frontend
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Step 10: Pod Disruption Budget

**k8s/base/pdb.yaml:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: taskflow-api-pdb
  namespace: taskflow
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: taskflow
      component: api
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: taskflow-frontend-pdb
  namespace: taskflow
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: taskflow
      component: frontend
```

---

## Step 11: Kustomize 構成

**k8s/base/kustomization.yaml:**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: taskflow

resources:
  - namespace.yaml
  - configmap.yaml
  - external-secret.yaml
  - api-deployment.yaml
  - sidekiq-deployment.yaml
  - frontend-deployment.yaml
  - services.yaml
  - ingress.yaml
  - hpa.yaml
  - pdb.yaml

commonLabels:
  app.kubernetes.io/name: taskflow
  app.kubernetes.io/managed-by: kustomize
```

**k8s/overlays/production/kustomization.yaml:**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: taskflow-production

resources:
  - ../../base

namePrefix: prod-

commonLabels:
  environment: production

images:
  - name: ghcr.io/your-org/taskflow-api
    newTag: v1.2.3
  - name: ghcr.io/your-org/taskflow-frontend
    newTag: v1.2.3

replicas:
  - name: taskflow-api
    count: 3
  - name: taskflow-frontend
    count: 3

patches:
  - target:
      kind: Deployment
      name: taskflow-api
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 2Gi
```

---

## デプロイコマンド

```bash
# 開発環境へのデプロイ
kubectl apply -k k8s/overlays/development

# 本番環境へのデプロイ
kubectl apply -k k8s/overlays/production

# デプロイ状況確認
kubectl -n taskflow get pods -w

# ロールバック
kubectl -n taskflow rollout undo deployment/taskflow-api

# スケール変更
kubectl -n taskflow scale deployment/taskflow-api --replicas=5
```

---

## まとめ

このレッスンでは以下を実装しました：

- **Deployment**: Rolling Update、ヘルスチェック
- **Service/Ingress**: ルーティングと TLS
- **ConfigMap/Secret**: 設定管理
- **HPA**: 自動スケーリング
- **PDB**: 可用性保証
- **Kustomize**: 環境別設定

---

## チャレンジ課題

1. **Istio Service Mesh**: サービスメッシュを導入してトラフィック制御を実装してください

2. **ArgoCD**: GitOps によるデプロイ自動化を実装してください

3. **Cert Manager**: Let's Encrypt による自動証明書管理を設定してください

---

## 次のレッスン

[Lesson 18: CI/CD パイプライン](./lesson-18.md)

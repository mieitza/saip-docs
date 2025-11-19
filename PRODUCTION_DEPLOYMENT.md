# Sentinel AIP - Production Deployment Guide

**Version:** 1.2
**Last Updated:** November 13, 2025
**Target Audience:** DevOps, Platform Engineers, Site Reliability Engineers

## Overview

This guide provides a comprehensive checklist and procedures for deploying Sentinel AIP to production environments. It covers infrastructure setup, security configuration, deployment procedures, monitoring, and disaster recovery.

## Table of Contents

1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Infrastructure Requirements](#infrastructure-requirements)
3. [Security Configuration](#security-configuration)
4. [Database Setup](#database-setup)
5. [Service Deployment](#service-deployment)
6. [Monitoring & Observability](#monitoring--observability)
7. [Backup & Disaster Recovery](#backup--disaster-recovery)
8. [Post-Deployment Verification](#post-deployment-verification)
9. [Troubleshooting](#troubleshooting)
10. [Rollback Procedures](#rollback-procedures)

---

## Pre-Deployment Checklist

### Planning Phase

- [ ] **Deployment Strategy Defined**
  - [ ] Blue-green, canary, or rolling deployment chosen
  - [ ] Rollback plan documented
  - [ ] Maintenance window scheduled (if needed)

- [ ] **Resource Requirements Calculated**
  - [ ] CPU, memory, storage needs estimated
  - [ ] Network bandwidth calculated
  - [ ] GPU nodes provisioned (for self-hosted LLMs)

- [ ] **Stakeholders Notified**
  - [ ] Operations team informed
  - [ ] Development team on standby
  - [ ] Business stakeholders aware of deployment

- [ ] **Backups Verified**
  - [ ] Database backups tested and verified
  - [ ] Configuration backups created
  - [ ] Previous working version tagged

### Environment Readiness

- [ ] **Kubernetes Cluster**
  - [ ] Version 1.27 or higher
  - [ ] Multi-node for high availability
  - [ ] Resource quotas configured
  - [ ] Network policies enabled

- [ ] **Container Registry**
  - [ ] Registry accessible from cluster
  - [ ] Images scanned for vulnerabilities
  - [ ] Retention policies configured

- [ ] **Domain & DNS**
  - [ ] Domain names registered
  - [ ] DNS records configured
  - [ ] TLS certificates obtained (Let's Encrypt or commercial)
  - [ ] Certificate auto-renewal configured

- [ ] **External Services**
  - [ ] API keys obtained (OpenAI, Anthropic, etc.)
  - [ ] Rate limits understood
  - [ ] Billing alarms configured

### Documentation Review

- [ ] **Architecture Review**
  - [ ] [ARCHITECTURE.md](ARCHITECTURE.md) reviewed
  - [ ] System diagram current
  - [ ] Data flows understood

- [ ] **Runbooks Prepared**
  - [ ] Common issues documented
  - [ ] Escalation procedures defined
  - [ ] On-call rotation established

---

## Infrastructure Requirements

### Kubernetes Cluster Specifications

#### Production Environment

**Minimum Requirements**:
- **Nodes**: 6+ nodes (3 control plane, 3+ workers)
- **Node Size**: 8 vCPU, 32 GB RAM per node
- **Storage**: 500 GB per node (SSD)
- **Network**: 10 Gbps internal, 1 Gbps external

**Recommended**:
- **Nodes**: 12+ nodes (3 control plane, 9+ workers)
- **Node Size**: 16 vCPU, 64 GB RAM per worker
- **Storage**: 1 TB per node (NVMe SSD)
- **Network**: 25 Gbps internal, 10 Gbps external

**GPU Nodes** (for self-hosted LLMs):
- **Quantity**: 2-4 GPU nodes
- **GPU**: NVIDIA A100 (40GB/80GB) or H100
- **CPU**: 32+ vCPU
- **RAM**: 256+ GB
- **Storage**: 2+ TB NVMe

#### Node Pools

Create separate node pools for workload isolation:

```bash
# System components (Linkerd, ingress, monitoring)
gcloud container node-pools create system \
  --cluster=sentinel-prod \
  --machine-type=n2-standard-8 \
  --num-nodes=3 \
  --node-labels=workload=system

# Backend services
gcloud container node-pools create backend \
  --cluster=sentinel-prod \
  --machine-type=n2-standard-16 \
  --num-nodes=6 \
  --enable-autoscaling \
  --min-nodes=3 \
  --max-nodes=20 \
  --node-labels=workload=backend

# AI/ML workloads
gcloud container node-pools create ai-gpu \
  --cluster=sentinel-prod \
  --machine-type=a2-highgpu-1g \
  --accelerator=type=nvidia-tesla-a100,count=1 \
  --num-nodes=2 \
  --enable-autoscaling \
  --min-nodes=0 \
  --max-nodes=10 \
  --node-labels=workload=ai-gpu

# Frontend applications
gcloud container node-pools create frontend \
  --cluster=sentinel-prod \
  --machine-type=n2-standard-4 \
  --num-nodes=3 \
  --enable-autoscaling \
  --min-nodes=2 \
  --max-nodes=10 \
  --node-labels=workload=frontend
```

### Storage Requirements

#### Block Storage (PersistentVolumes)

- **PostgreSQL**: 500 GB - 2 TB, SSD, IOPS > 10,000
- **Qdrant**: 1 TB - 5 TB, NVMe, IOPS > 20,000
- **Neo4j**: 500 GB - 2 TB, SSD
- **Redis**: 50 GB - 200 GB, SSD

#### Object Storage (MinIO/S3)

- **Document Storage**: 5 TB - 50 TB
- **Audit Logs**: 1 TB - 10 TB (WORM-enabled)
- **Model Artifacts**: 500 GB - 2 TB

### Network Configuration

#### Load Balancer

```yaml
# External load balancer for ingress
apiVersion: v1
kind: Service
metadata:
  name: nginx-ingress
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
spec:
  type: LoadBalancer
  ports:
  - port: 443
    targetPort: 443
    protocol: TCP
    name: https
  - port: 80
    targetPort: 80
    protocol: TCP
    name: http
  selector:
    app: nginx-ingress
```

#### Network Policies

```yaml
# Only allow API gateway to access backend services
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-network-policy
  namespace: sentinel-backend
spec:
  podSelector:
    matchLabels:
      tier: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: sentinel-gateway
    - podSelector:
        matchLabels:
          app: api-gateway
    ports:
    - protocol: TCP
      port: 8000
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: sentinel-system
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
```

---

## Security Configuration

### Step 1: Install Security Components

#### 1.1 Service Mesh (Linkerd)

```bash
# Install Linkerd CLI
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
export PATH=$PATH:$HOME/.linkerd2/bin

# Install CRDs
linkerd install --crds | kubectl apply -f -

# Install control plane
linkerd install \
  --identity-trust-domain=cluster.local \
  --identity-trust-anchors-file=ca.crt \
  | kubectl apply -f -

# Verify installation
linkerd check

# Enable mTLS for namespaces
kubectl annotate namespace sentinel-backend linkerd.io/inject=enabled
kubectl annotate namespace sentinel-frontend linkerd.io/inject=enabled
```

#### 1.2 Policy Engine (OPA Gatekeeper)

```bash
# Install Gatekeeper
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml

# Wait for deployment
kubectl wait --for=condition=available --timeout=300s deployment/gatekeeper-controller-manager -n gatekeeper-system

# Apply constraint templates
kubectl apply -f deployment/gatekeeper/templates/

# Apply constraints
kubectl apply -f deployment/gatekeeper/constraints/
```

#### 1.3 Secrets Management (Vault)

```bash
# Add Vault Helm repo
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

# Install Vault
helm install vault hashicorp/vault \
  --namespace sentinel-system \
  --create-namespace \
  -f deployment/helm/vault/values.yaml

# Initialize Vault
kubectl exec -it vault-0 -n sentinel-system -- vault operator init

# Unseal Vault (on each pod)
kubectl exec -it vault-0 -n sentinel-system -- vault operator unseal <unseal-key-1>
kubectl exec -it vault-0 -n sentinel-system -- vault operator unseal <unseal-key-2>
kubectl exec -it vault-0 -n sentinel-system -- vault operator unseal <unseal-key-3>

# Enable Kubernetes auth
kubectl exec -it vault-0 -n sentinel-system -- vault auth enable kubernetes

# Configure Vault
kubectl exec -it vault-0 -n sentinel-system -- sh
vault write auth/kubernetes/config \
    kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
    token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
    kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
    issuer="https://kubernetes.default.svc.cluster.local"
```

### Step 2: Configure Authentication

#### 2.1 Install Keycloak

```bash
# Add Bitnami Helm repo
helm repo add bitnami https://charts.bitnami.com/bitnami

# Install Keycloak
helm install keycloak bitnami/keycloak \
  --namespace sentinel-system \
  --set auth.adminUser=admin \
  --set auth.adminPassword=<strong-password> \
  --set postgresql.enabled=true \
  --set postgresql.auth.password=<postgres-password> \
  -f deployment/helm/keycloak/values.yaml

# Wait for Keycloak
kubectl wait --for=condition=available --timeout=600s deployment/keycloak -n sentinel-system
```

#### 2.2 Configure Keycloak

```bash
# Port-forward to access admin console
kubectl port-forward svc/keycloak 8080:80 -n sentinel-system

# Access http://localhost:8080
# Username: admin
# Password: <admin-password>

# Manual steps in Keycloak UI:
# 1. Create realm: "sentinel"
# 2. Create client: "sentinel-frontend"
#    - Client Protocol: openid-connect
#    - Access Type: confidential
#    - Valid Redirect URIs: https://sentinel.yourdomain.com/*
#    - Web Origins: https://sentinel.yourdomain.com
# 3. Create client: "sentinel-backend"
#    - Access Type: bearer-only
# 4. Create roles: viewer, editor, admin
# 5. Create users and assign roles
```

### Step 3: TLS Certificates

#### Option A: Let's Encrypt (cert-manager)

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Create ClusterIssuer
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@yourdomain.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
EOF

# Create Certificate
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind:Certificate
metadata:
  name: sentinel-tls
  namespace: sentinel-frontend
spec:
  secretName: sentinel-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - sentinel.yourdomain.com
  - *.sentinel.yourdomain.com
EOF
```

#### Option B: Commercial Certificate

```bash
# Create secret from certificate files
kubectl create secret tls sentinel-tls \
  --cert=path/to/tls.crt \
  --key=path/to/tls.key \
  -n sentinel-frontend
```

### Step 4: Configure RBAC

```bash
# Apply RBAC policies
kubectl apply -f deployment/kubernetes/rbac/

# Create ServiceAccounts for services
kubectl create serviceaccount rag-service -n sentinel-backend
kubectl create serviceaccount agent-orchestrator -n sentinel-backend
# ... etc for all services

# Bind roles
kubectl create rolebinding rag-service-binding \
  --role=rag-service-role \
  --serviceaccount=sentinel-backend:rag-service \
  -n sentinel-backend
```

---

## Database Setup

### Step 1: Deploy PostgreSQL

```bash
# Add Bitnami Helm repo (if not already added)
helm repo add bitnami https://charts.bitnami.com/bitnami

# Create values file
cat > postgresql-values.yaml <<EOF
auth:
  username: sentinel
  password: <strong-password>
  database: sentinel
  postgresPassword: <postgres-password>

primary:
  persistence:
    size: 500Gi
    storageClass: fast-ssd
  resources:
    requests:
      memory: 8Gi
      cpu: 2000m
    limits:
      memory: 16Gi
      cpu: 4000m

readReplicas:
  replicaCount: 2
  persistence:
    size: 500Gi
  resources:
    requests:
      memory: 8Gi
      cpu: 2000m
    limits:
      memory: 16Gi
      cpu: 4000m

metrics:
  enabled: true
  serviceMonitor:
    enabled: true

postgresqlExtendedConf:
  max_connections: "500"
  shared_buffers: "4GB"
  effective_cache_size: "12GB"
  maintenance_work_mem: "1GB"
  checkpoint_completion_target: "0.9"
  wal_buffers: "16MB"
  default_statistics_target: "100"
  random_page_cost: "1.1"
  effective_io_concurrency: "200"
  work_mem: "10MB"
  min_wal_size: "1GB"
  max_wal_size: "4GB"
EOF

# Install PostgreSQL
helm install postgresql bitnami/postgresql \
  --namespace sentinel-system \
  -f postgresql-values.yaml

# Wait for PostgreSQL
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=postgresql -n sentinel-system --timeout=300s
```

### Step 2: Run Database Migrations

```bash
# Create migration job
kubectl apply -f - <<EOF
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrations
  namespace: sentinel-backend
spec:
  template:
    spec:
      containers:
      - name: migrations
        image: your-registry/sentinel-migrations:latest
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: url
        command:
        - /bin/sh
        - -c
        - |
          cd /app/database
          alembic upgrade head
      restartPolicy: Never
  backoffLimit: 3
EOF

# Check migration status
kubectl logs job/db-migrations -n sentinel-backend

# Verify migration
kubectl exec -it postgresql-0 -n sentinel-system -- psql -U sentinel -d sentinel -c "\dt"
```

### Step 3: Deploy Vector Database (Qdrant)

```bash
# Create PVC for Qdrant
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: qdrant-data
  namespace: sentinel-system
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Ti
  storageClassName: fast-nvme
EOF

# Deploy Qdrant
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: qdrant
  namespace: sentinel-system
spec:
  serviceName: qdrant
  replicas: 3
  selector:
    matchLabels:
      app: qdrant
  template:
    metadata:
      labels:
        app: qdrant
    spec:
      containers:
      - name: qdrant
        image: qdrant/qdrant:v1.7.0
        ports:
        - containerPort: 6333
          name: http
        - containerPort: 6334
          name: grpc
        volumeMounts:
        - name: data
          mountPath: /qdrant/storage
        resources:
          requests:
            memory: 16Gi
            cpu: 4000m
          limits:
            memory: 32Gi
            cpu: 8000m
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast-nvme
      resources:
        requests:
          storage: 1Ti
---
apiVersion: v1
kind: Service
metadata:
  name: qdrant
  namespace: sentinel-system
spec:
  clusterIP: None
  selector:
    app: qdrant
  ports:
  - port: 6333
    name: http
  - port: 6334
    name: grpc
EOF
```

### Step 4: Deploy Object Storage (MinIO)

```bash
# Add MinIO Helm repo
helm repo add minio https://charts.min.io/

# Install MinIO
helm install minio minio/minio \
  --namespace sentinel-system \
  --set mode=distributed \
  --set replicas=4 \
  --set persistence.size=5Ti \
  --set persistence.storageClass=fast-ssd \
  --set resources.requests.memory=8Gi \
  --set resources.requests.cpu=2000m \
  --set auth.rootUser=admin \
  --set auth.rootPassword=<strong-password> \
  --set metrics.serviceMonitor.enabled=true

# Enable WORM (Write-Once-Read-Many) for audit logs
kubectl exec -it minio-0 -n sentinel-system -- mc admin config set local retention mode=compliance validity=7y
```

---

## Service Deployment

### Step 1: Deploy Infrastructure Services

#### NATS JetStream

```bash
helm install nats deployment/helm/nats-jetstream/ \
  --namespace sentinel-system \
  --set nats.jetstream.enabled=true \
  --set nats.jetstream.memStorage.enabled=true \
  --set nats.jetstream.memStorage.size=10Gi \
  --set nats.jetstream.fileStorage.enabled=true \
  --set nats.jetstream.fileStorage.size=100Gi

# Verify
kubectl exec -it nats-0 -n sentinel-system -- nats server check jetstream
```

#### Kafka (Optional, for high-throughput data)

```bash
helm install kafka deployment/helm/kafka-cluster/ \
  --namespace sentinel-system \
  --set replicas=3 \
  --set persistence.size=500Gi \
  --set resources.requests.memory=8Gi \
  --set resources.requests.cpu=2000m
```

### Step 2: Deploy AI/ML Runtime

#### vLLM (Self-hosted LLM Inference)

```bash
helm install vllm deployment/helm/vllm-openai/ \
  --namespace sentinel-ai \
  --create-namespace \
  --set model=meta-llama/Llama-2-70b-chat-hf \
  --set gpuType=nvidia-tesla-a100 \
  --set replicas=2 \
  --set resources.requests.nvidia\.com/gpu=1

# Wait for model download and loading (may take 10-30 minutes)
kubectl logs -f deployment/vllm -n sentinel-ai
```

#### TEI (Text Embeddings Inference)

```bash
helm install tei deployment/helm/tei-embeddings/ \
  --namespace sentinel-ai \
  --set model=sentence-transformers/all-MiniLM-L6-v2 \
  --set replicas=3 \
  --set resources.requests.cpu=2000m \
  --set resources.requests.memory=4Gi
```

### Step 3: Deploy Backend Services

```bash
# Apply base manifests
kubectl apply -k deployment/kustomize/base/

# Or apply production overlay with environment-specific configs
kubectl apply -k deployment/kustomize/overlays/prod/

# Verify deployments
kubectl get deployments -n sentinel-backend
kubectl get pods -n sentinel-backend

# Check all pods are running
kubectl wait --for=condition=ready pod -l tier=backend -n sentinel-backend --timeout=300s
```

### Step 4: Deploy Frontend Applications

```bash
# Deploy frontends
kubectl apply -k deployment/kustomize/frontend/

# Verify deployments
kubectl get deployments -n sentinel-frontend

# Check ingress
kubectl get ingress -n sentinel-frontend
```

### Step 5: Configure Ingress

```bash
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sentinel-ingress
  namespace: sentinel-frontend
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - sentinel.yourdomain.com
    secretName: sentinel-tls
  rules:
  - host: sentinel.yourdomain.com
    http:
      paths:
      - path: /rag
        pathType: Prefix
        backend:
          service:
            name: rag-studio
            port:
              number: 3000
      - path: /agents
        pathType: Prefix
        backend:
          service:
            name: agent-studio
            port:
              number: 3001
      - path: /workflows
        pathType: Prefix
        backend:
          service:
            name: workflow-builder
            port:
              number: 3003
      - path: /guardrails
        pathType: Prefix
        backend:
          service:
            name: guardrails-studio
            port:
              number: 3005
      - path: /evaluation
        pathType: Prefix
        backend:
          service:
            name: evaluation-dashboard
            port:
              number: 3006
      - path: /api/rag
        pathType: Prefix
        backend:
          service:
            name: rag-service
            port:
              number: 8004
      - path: /api/agents
        pathType: Prefix
        backend:
          service:
            name: agent-orchestrator
            port:
              number: 8002
      # ... other services
EOF
```

---

## Monitoring & Observability

### Step 1: Deploy Prometheus Stack

```bash
# Add Prometheus Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace sentinel-monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=500Gi \
  --set grafana.enabled=true \
  --set grafana.adminPassword=<strong-password>

# Verify
kubectl get pods -n sentinel-monitoring
```

### Step 2: Configure Service Monitors

```bash
# Apply ServiceMonitors for backend services
kubectl apply -f - <<EOF
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: rag-service
  namespace: sentinel-backend
spec:
  selector:
    matchLabels:
      app: rag-service
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
EOF

# Repeat for all services
```

### Step 3: Deploy Logging (Loki)

```bash
# Add Grafana Helm repo
helm repo add grafana https://grafana.github.io/helm-charts

# Install Loki
helm install loki grafana/loki-stack \
  --namespace sentinel-monitoring \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=100Gi \
  --set promtail.enabled=true

# Configure Grafana to use Loki as data source
# (Done via Grafana UI or ConfigMap)
```

### Step 4: Deploy Tracing (Tempo)

```bash
# Install Tempo
helm install tempo grafana/tempo \
  --namespace sentinel-monitoring \
  --set persistence.enabled=true \
  --set persistence.size=50Gi
```

### Step 5: Configure Alerts

```bash
kubectl apply -f - <<EOF
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: sentinel-alerts
  namespace: sentinel-monitoring
spec:
  groups:
  - name: sentinel.rules
    interval: 30s
    rules:
    - alert: HighErrorRate
      expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High error rate detected"
        description: "{{ $labels.service }} has error rate > 10%"
    
    - alert: HighLatency
      expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "High latency detected"
        description: "{{ $labels.service }} P95 latency > 2s"
    
    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 15m
      labels:
        severity: warning
      annotations:
        summary: "Pod is crash looping"
        description: "{{ $labels.pod }} is restarting frequently"
    
    - alert: DatabaseConnectionPoolExhausted
      expr: pg_stat_database_numbackends / pg_settings_max_connections > 0.9
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Database connection pool nearly exhausted"
        description: "PostgreSQL using > 90% of connection pool"
EOF
```

### Step 6: Configure Alertmanager

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: sentinel-monitoring
data:
  alertmanager.yml: |
    global:
      resolve_timeout: 5m
    
    route:
      group_by: ['alertname', 'cluster']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 12h
      receiver: 'slack'
      routes:
      - match:
          severity: critical
        receiver: pagerduty
        continue: true
    
    receivers:
    - name: 'slack'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'
        channel: '#sentinel-alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}\n{{ end }}'
    
    - name: 'pagerduty'
      pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
EOF
```

---

## Backup & Disaster Recovery

### Step 1: Database Backups

#### PostgreSQL Backups

```bash
# Install Velero for Kubernetes backups
helm install velero vmware-tanzu/velero \
  --namespace velero \
  --create-namespace \
  --set configuration.provider=aws \
  --set configuration.backupStorageLocation.bucket=sentinel-backups \
  --set configuration.backupStorageLocation.config.region=us-east-1 \
  --set initContainers[0].name=velero-plugin-for-aws \
  --set initContainers[0].image=velero/velero-plugin-for-aws:v1.8.0

# Create backup schedule for PostgreSQL
velero schedule create postgres-daily \
  --schedule="0 2 * * *" \
  --include-namespaces sentinel-system \
  --include-resources pvc,pv \
  --selector app.kubernetes.io/name=postgresql

# Manual backup
velero backup create postgres-manual-$(date +%Y%m%d-%H%M%S) \
  --include-namespaces sentinel-system \
  --selector app.kubernetes.io/name=postgresql

# Verify backups
velero backup get
```

#### Application Data Backups

```bash
# Backup Qdrant data
velero schedule create qdrant-daily \
  --schedule="0 3 * * *" \
  --include-namespaces sentinel-system \
  --selector app=qdrant

# Backup MinIO (handled by MinIO versioning + replication)
# Enable versioning on buckets
kubectl exec -it minio-0 -n sentinel-system -- mc version enable local/documents
kubectl exec -it minio-0 -n sentinel-system -- mc version enable local/audit-logs
```

### Step 2: Configuration Backups

```bash
# Backup all Kubernetes manifests
kubectl get all -n sentinel-backend -o yaml > backup-backend-$(date +%Y%m%d).yaml
kubectl get all -n sentinel-frontend -o yaml > backup-frontend-$(date +%Y%m%d).yaml
kubectl get configmaps,secrets -n sentinel-system -o yaml > backup-config-$(date +%Y%m%d).yaml

# Store in version control
git add backup-*.yaml
git commit -m "backup: kubernetes manifests $(date +%Y-%m-%d)"
git push
```

### Step 3: Disaster Recovery Plan

**Recovery Time Objective (RTO)**: 4 hours
**Recovery Point Objective (RPO)**: 1 hour

#### DR Procedure

1. **Provision new cluster** (if primary cluster lost)
2. **Restore from backups**:
   ```bash
   # Restore PostgreSQL
   velero restore create --from-backup postgres-daily-<timestamp>
   
   # Restore Qdrant
   velero restore create --from-backup qdrant-daily-<timestamp>
   
   # Restore configurations
   kubectl apply -f backup-*.yaml
   ```
3. **Verify data integrity**
4. **Update DNS** to point to new cluster
5. **Run smoke tests**
6. **Notify stakeholders**

---

## Post-Deployment Verification

### Automated Health Checks

```bash
# Create health check script
cat > verify-deployment.sh <<'EOF'
#!/bin/bash
set -e

echo "=== Sentinel AIP Production Deployment Verification ==="
echo ""

# Check all pods are running
echo "Checking pod status..."
kubectl get pods -n sentinel-backend --no-headers | grep -v Running && echo "❌ Some backend pods not running" || echo "✅ All backend pods running"
kubectl get pods -n sentinel-frontend --no-headers | grep -v Running && echo "❌ Some frontend pods not running" || echo "✅ All frontend pods running"

# Check services are accessible
echo ""
echo "Checking service health endpoints..."
for service in rag-service:8004 agent-orchestrator:8002 guardrails-service:8003 evaluation-service:8006; do
  svc_name=$(echo $service | cut -d: -f1)
  svc_port=$(echo $service | cut -d: -f2)
  kubectl exec -it deployment/$svc_name -n sentinel-backend -- curl -f http://localhost:$svc_port/health > /dev/null 2>&1 && echo "✅ $svc_name healthy" || echo "❌ $svc_name unhealthy"
done

# Check databases
echo ""
echo "Checking databases..."
kubectl exec -it postgresql-0 -n sentinel-system -- pg_isready && echo "✅ PostgreSQL ready" || echo "❌ PostgreSQL not ready"
kubectl exec -it qdrant-0 -n sentinel-system -- curl -f http://localhost:6333/health > /dev/null 2>&1 && echo "✅ Qdrant ready" || echo "❌ Qdrant not ready"

# Check Prometheus targets
echo ""
echo "Checking Prometheus targets..."
kubectl port-forward -n sentinel-monitoring svc/prometheus-operated 9090:9090 &
sleep 5
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.health != "up") | .labels.job' && echo "❌ Some Prometheus targets down" || echo "✅ All Prometheus targets up"
kill %1

# Check ingress
echo ""
echo "Checking ingress..."
kubectl get ingress -n sentinel-frontend sentinel-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' && echo "✅ Ingress configured" || echo "❌ Ingress not ready"

echo ""
echo "=== Verification Complete ==="
EOF

chmod +x verify-deployment.sh
./verify-deployment.sh
```

### Manual Verification

1. **Access Frontend Applications**:
   ```bash
   # Get ingress URL
   INGRESS_URL=$(kubectl get ingress -n sentinel-frontend sentinel-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
   echo "Access Sentinel AIP at: https://$INGRESS_URL"
   ```

2. **Test RAG Workflow**:
   - Create knowledge base via RAG Studio
   - Upload sample document
   - Perform search query
   - Verify results returned

3. **Test Agent Workflow**:
   - Create agent session via Agent Studio
   - Execute simple task
   - Verify response received

4. **Test Guardrails**:
   - Submit text with PII via Guardrails Studio
   - Verify PII detected correctly
   - Test content safety check

5. **Check Metrics**:
   ```bash
   # Port-forward Grafana
   kubectl port-forward -n sentinel-monitoring svc/prometheus-grafana 3000:80
   
   # Access http://localhost:3000
   # Login: admin / <password>
   # Verify dashboards show data
   ```

6. **Check Logs**:
   ```bash
   # View recent logs
   kubectl logs -n sentinel-backend deployment/rag-service --tail=100
   
   # Search for errors
   kubectl logs -n sentinel-backend deployment/rag-service | grep ERROR
   ```

---

## Troubleshooting

### Issue: Pods Stuck in Pending

**Symptom**: `kubectl get pods` shows pods in Pending state

**Diagnosis**:
```bash
kubectl describe pod <pod-name> -n <namespace>
```

**Solutions**:
1. **Insufficient Resources**: Scale up cluster or adjust resource requests
2. **PVC Not Bound**: Check PersistentVolumeClaim status
3. **Node Selector Mismatch**: Verify node labels match pod requirements

### Issue: Service Returning 503

**Symptom**: Ingress returns 503 Service Unavailable

**Diagnosis**:
```bash
# Check backend pods
kubectl get pods -n sentinel-backend

# Check service endpoints
kubectl get endpoints -n sentinel-backend <service-name>

# Check service logs
kubectl logs -n sentinel-backend deployment/<service-name> --tail=50
```

**Solutions**:
1. **No Healthy Pods**: Check pod health and readiness probes
2. **Database Connection Failed**: Verify database credentials and connectivity
3. **Dependency Service Down**: Check all required services are running

### Issue: High Latency

**Symptom**: Requests taking > 5 seconds

**Diagnosis**:
```bash
# Check resource usage
kubectl top pods -n sentinel-backend

# Check database performance
kubectl exec -it postgresql-0 -n sentinel-system -- psql -U sentinel -c "SELECT * FROM pg_stat_activity;"

# Check Prometheus metrics
# Query: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

**Solutions**:
1. **Database Query Slow**: Add indexes, optimize queries
2. **Insufficient Resources**: Scale horizontally or vertically
3. **Network Latency**: Check service mesh configuration

### Issue: Database Connection Pool Exhausted

**Symptom**: "too many connections" errors

**Diagnosis**:
```bash
kubectl exec -it postgresql-0 -n sentinel-system -- psql -U sentinel -c "SELECT count(*) FROM pg_stat_activity;"
```

**Solutions**:
1. **Increase max_connections**: Edit PostgreSQL config
2. **Connection Leak**: Check application code for unclosed connections
3. **Add Connection Pooler**: Deploy PgBouncer

### Issue: Certificate Errors

**Symptom**: SSL/TLS errors when accessing services

**Diagnosis**:
```bash
# Check certificate status
kubectl describe certificate sentinel-tls -n sentinel-frontend

# Check cert-manager logs
kubectl logs -n cert-manager deployment/cert-manager
```

**Solutions**:
1. **Certificate Not Issued**: Check DNS records for Let's Encrypt validation
2. **Certificate Expired**: Renew certificate
3. **Wrong Certificate**: Verify certificate matches domain

---

## Rollback Procedures

### Scenario 1: Rollback Single Service

```bash
# List deployment history
kubectl rollout history deployment/rag-service -n sentinel-backend

# Rollback to previous version
kubectl rollout undo deployment/rag-service -n sentinel-backend

# Rollback to specific revision
kubectl rollout undo deployment/rag-service -n sentinel-backend --to-revision=3

# Verify rollback
kubectl rollout status deployment/rag-service -n sentinel-backend
```

### Scenario 2: Rollback All Services

```bash
# Rollback all backend services
for deployment in $(kubectl get deployments -n sentinel-backend -o name); do
  kubectl rollout undo $deployment -n sentinel-backend
done

# Rollback all frontend services
for deployment in $(kubectl get deployments -n sentinel-frontend -o name); do
  kubectl rollout undo $deployment -n sentinel-frontend
done
```

### Scenario 3: Complete System Rollback

```bash
# 1. Tag current state
git tag -a prod-failed-$(date +%Y%m%d-%H%M%S) -m "Failed production deployment"
git push origin --tags

# 2. Checkout previous working version
git checkout <previous-working-tag>

# 3. Redeploy
kubectl apply -k deployment/kustomize/overlays/prod/

# 4. Verify deployment
./verify-deployment.sh

# 5. Restore database if needed
velero restore create --from-backup <backup-name>
```

### Rollback Decision Tree

```
Is the issue affecting users?
├─ Yes → Immediate rollback
│  └─ Severity: Critical → Rollback all services
│  └─ Severity: High → Rollback affected service only
└─ No → Investigate and fix forward
   └─ Can fix in < 30min? → Fix forward
   └─ Otherwise → Rollback and investigate
```

---

## Production Readiness Checklist

### Pre-Go-Live

- [ ] **Load Testing Completed**
  - [ ] System tested at 2x expected load
  - [ ] Autoscaling verified
  - [ ] Performance SLOs met

- [ ] **Security Audit Completed**
  - [ ] Penetration testing performed
  - [ ] Vulnerability scan passed
  - [ ] Security policies reviewed

- [ ] **Disaster Recovery Tested**
  - [ ] Backup restoration tested
  - [ ] Failover procedure documented
  - [ ] RTO/RPO verified

- [ ] **Runbooks Created**
  - [ ] Common issues documented
  - [ ] Escalation procedures defined
  - [ ] On-call rotation established

- [ ] **Monitoring Configured**
  - [ ] All services have dashboards
  - [ ] Alerts configured
  - [ ] On-call notified

### Go-Live

- [ ] **Deployment Executed**
  - [ ] Services deployed in order
  - [ ] Health checks passed
  - [ ] Smoke tests passed

- [ ] **DNS Updated**
  - [ ] Production domain points to new cluster
  - [ ] TLS certificates valid
  - [ ] CDN configured (if applicable)

- [ ] **User Access Configured**
  - [ ] User accounts created
  - [ ] Permissions assigned
  - [ ] SSO configured

### Post-Go-Live

- [ ] **24-Hour Monitoring**
  - [ ] No critical alerts
  - [ ] Performance within SLOs
  - [ ] Error rates acceptable

- [ ] **User Feedback**
  - [ ] Users can access system
  - [ ] Core workflows working
  - [ ] No blocking issues reported

- [ ] **Documentation Updated**
  - [ ] As-built documentation current
  - [ ] User guides updated
  - [ ] Operations runbooks reviewed

---

## Support & Escalation

### Support Tiers

**Tier 1: Self-Service**
- Check documentation
- Review runbooks
- Search GitHub issues

**Tier 2: Team Support**
- Slack #sentinel-ops
- Email: ops@yourdomain.com
- Response time: 4 hours

**Tier 3: On-Call Engineer**
- PagerDuty: sentinel-oncall
- Phone: +1-XXX-XXX-XXXX
- Response time: 30 minutes (24/7)

**Tier 4: Vendor Support**
- For infrastructure issues (AWS, GCP, etc.)
- For third-party service issues

### Escalation Criteria

Escalate to next tier if:
- Issue not resolved within tier SLA
- Issue severity increased
- Multiple services affected
- Security incident suspected

---

**Deployment Checklist Complete!**

*For questions or issues during deployment, contact the platform team.*

**Last Updated**: November 13, 2025
**Maintained By**: Platform Engineering Team


# Sentinel AIP Deployment Guide

Complete guide for deploying Sentinel AIP platform locally and in production.

## Quick Start (Local Development)

### Prerequisites

- Docker 20.10+ and Docker Compose 2.0+
- 16GB RAM minimum (32GB recommended)
- 50GB disk space
- API Keys for Anthropic/OpenAI

### 1. Clone and Setup

```bash
git clone https://github.com/your-org/sentinel-aip.git
cd sentinel-aip

# Copy environment file
cp .env.example .env

# Edit with your API keys
nano .env
```

### 2. Configure API Keys

Edit `.env` and set:
```bash
ANTHROPIC_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
JWT_SECRET_KEY=$(openssl rand -base64 32)
```

### 3. Start Platform

```bash
# Start all services
docker-compose up -d

# Watch logs
docker-compose logs -f

# Check service health
docker-compose ps
```

### 4. Access Services

| Service | URL | Purpose |
|---------|-----|---------|
| Agent Studio | http://localhost:3000 | Web UI |
| Model Gateway | http://localhost:8000 | LLM API |
| Auth Service | http://localhost:8001 | Authentication |
| RAG Service | http://localhost:8002 | Vector Search |
| Agent Orchestrator | http://localhost:8003 | Agent Execution |
| Guardrails | http://localhost:8005 | Content Safety |
| Ontology | http://localhost:8006 | Knowledge Graph |
| Evaluations | http://localhost:8007 | Testing |
| Geospatial | http://localhost:8008 | SIGINT/Targeting |
| PostgreSQL | localhost:5432 | Database |
| Redis | localhost:6379 | Cache |
| Neo4j Browser | http://localhost:7474 | Graph DB UI |
| MinIO Console | http://localhost:9001 | Object Storage UI |

### 5. Create First User

```bash
curl -X POST http://localhost:8001/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "username": "admin",
    "password": "YourSecurePassword123!",
    "first_name": "Admin",
    "last_name": "User"
  }'
```

### 6. Login and Get Token

```bash
curl -X POST http://localhost:8001/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "YourSecurePassword123!"
  }'
```

Save the `access_token` from the response.

### 7. Create First Agent

```bash
TOKEN="your_access_token_here"

curl -X POST http://localhost:8003/v1/agents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Research Assistant",
    "model": "claude-3-5-sonnet-20241022",
    "instructions": "You are a helpful research assistant.",
    "temperature": 0.7,
    "max_tokens": 2000,
    "tools": ["web_search"]
  }'
```

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                     Sentinel AIP Platform                     │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │   Agent     │  │    Model    │  │    Auth     │          │
│  │   Studio    │─>│   Gateway   │  │   Service   │          │
│  │  (Next.js)  │  │   (8000)    │  │   (8001)    │          │
│  └─────────────┘  └──────┬──────┘  └─────────────┘          │
│                           │                                    │
│  ┌─────────────┐  ┌──────▼──────┐  ┌─────────────┐          │
│  │     RAG     │  │    Agent    │  │ Guardrails  │          │
│  │   Service   │<─│Orchestrator │─>│   Runtime   │          │
│  │   (8002)    │  │   (8003)    │  │   (8005)    │          │
│  └──────┬──────┘  └──────┬──────┘  └─────────────┘          │
│         │                │                                    │
│  ┌──────▼──────┐  ┌─────▼─────┐  ┌─────────────┐           │
│  │   Qdrant    │  │ Ontology  │  │    Evals    │           │
│  │  (Vector)   │  │ (Neo4j)   │  │   (8007)    │           │
│  └─────────────┘  └───────────┘  └─────────────┘           │
│                                                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │ PostgreSQL  │  │    Redis    │  │   MinIO     │          │
│  │   (5432)    │  │   (6379)    │  │   (9000)    │          │
│  └─────────────┘  └─────────────┘  └─────────────┘          │
└──────────────────────────────────────────────────────────────┘
```

## Service Dependencies

### Startup Order

1. **Infrastructure** (0-30s)
   - PostgreSQL
   - Redis
   - Neo4j
   - Qdrant
   - MinIO

2. **Core Services** (30-60s)
   - Auth Service (depends on: PostgreSQL, Redis)
   - Model Gateway (depends on: PostgreSQL, Redis, Auth)

3. **Application Services** (60-90s)
   - RAG Service (depends on: PostgreSQL, Redis, Qdrant, Model Gateway, Auth)
   - Guardrails (depends on: PostgreSQL, Redis, Model Gateway, Auth)
   - Ontology (depends on: PostgreSQL, Neo4j, Auth)
   - Geospatial (depends on: PostgreSQL, Auth)

4. **Workflow Services** (90-120s)
   - Agent Orchestrator (depends on: PostgreSQL, Redis, Model Gateway, RAG, Guardrails, Ontology, Auth)
   - Evaluations (depends on: PostgreSQL, MinIO, Agent Orchestrator, Model Gateway, Guardrails, Auth)

5. **Frontend** (120s+)
   - Agent Studio (depends on: Agent Orchestrator, Auth)

### Health Checks

All services expose a `/health` endpoint:

```bash
# Check all services
for port in 8000 8001 8002 8003 8005 8006 8007 8008; do
  echo -n "Port $port: "
  curl -s http://localhost:$port/health | jq -r '.status'
done
```

## Common Operations

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f agent-orchestrator

# Last 100 lines
docker-compose logs --tail=100 model-gateway
```

### Restart Service

```bash
docker-compose restart agent-orchestrator
```

### Scale Service

```bash
docker-compose up -d --scale model-gateway=3
```

### Stop Platform

```bash
# Stop all services
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop and remove volumes (WARNING: deletes data)
docker-compose down -v
```

### Update Service

```bash
# Rebuild specific service
docker-compose build agent-orchestrator

# Restart with new image
docker-compose up -d agent-orchestrator
```

## Database Management

### Access PostgreSQL

```bash
docker-compose exec postgres psql -U postgres -d agents
```

### Backup Database

```bash
docker-compose exec postgres pg_dumpall -U postgres > backup.sql
```

### Restore Database

```bash
cat backup.sql | docker-compose exec -T postgres psql -U postgres
```

### Run Migrations

```bash
# Model Gateway
docker-compose exec model-gateway alembic upgrade head

# RAG Service
docker-compose exec rag-service alembic upgrade head

# Agent Orchestrator
docker-compose exec agent-orchestrator alembic upgrade head

# Auth Service
docker-compose exec auth-service alembic upgrade head
```

## Monitoring

### Start Observability Stack

```bash
cd infrastructure/observability
docker-compose up -d
```

Access:
- **Grafana**: http://localhost:3001 (admin/admin)
- **Prometheus**: http://localhost:9090
- **AlertManager**: http://localhost:9093

### Check Metrics

```bash
# Service up/down
curl http://localhost:9090/api/v1/query?query=up

# Request rate
curl 'http://localhost:9090/api/v1/query?query=rate(http_requests_total[5m])'
```

## Troubleshooting

### Service Won't Start

```bash
# Check logs
docker-compose logs service-name

# Check dependencies
docker-compose ps

# Verify environment variables
docker-compose config
```

### Database Connection Issues

```bash
# Check PostgreSQL is running
docker-compose exec postgres pg_isready

# Check connections
docker-compose exec postgres psql -U postgres -c "SELECT * FROM pg_stat_activity;"
```

### High Memory Usage

```bash
# Check resource usage
docker stats

# Adjust memory limits in docker-compose.yml
services:
  model-gateway:
    deploy:
      resources:
        limits:
          memory: 4G
```

### Port Conflicts

```bash
# Check what's using a port
lsof -i :8000

# Change port in docker-compose.yml
ports:
  - "8080:8000"  # Map to different host port
```

## Production Deployment

### Security Checklist

- [ ] Change all default passwords
- [ ] Set strong JWT_SECRET_KEY
- [ ] Use secrets management (Vault, AWS Secrets Manager)
- [ ] Enable TLS/HTTPS
- [ ] Configure firewall rules
- [ ] Set up backup strategy
- [ ] Enable audit logging
- [ ] Configure rate limiting
- [ ] Set up intrusion detection
- [ ] Review CORS settings

### Performance Tuning

```yaml
# docker-compose.override.yml
version: '3.8'
services:
  model-gateway:
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G
    environment:
      WORKERS: 8
      DB_POOL_SIZE: 50
```

### High Availability

For production, use Kubernetes deployment (see `infrastructure/kubernetes/`).

## Kubernetes Deployment

See [Kubernetes Deployment Guide](infrastructure/kubernetes/README.md)

Quick start:
```bash
cd infrastructure/kubernetes
kubectl apply -f namespace.yaml
kubectl apply -f secrets/
kubectl apply -f databases/
kubectl apply -f services/
kubectl apply -f ingress/
```

## Environment Variables Reference

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `ANTHROPIC_API_KEY` | Anthropic Claude API key | `sk-ant-...` |
| `OPENAI_API_KEY` | OpenAI API key | `sk-...` |
| `JWT_SECRET_KEY` | JWT signing secret | Random 32+ char string |
| `POSTGRES_PASSWORD` | PostgreSQL password | Secure password |
| `NEO4J_PASSWORD` | Neo4j password | Secure password |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `LOG_LEVEL` | Logging level | `INFO` |
| `WORKERS_PER_SERVICE` | Worker processes | `4` |
| `DB_POOL_SIZE` | Connection pool size | `20` |
| `ENABLE_TEMPORAL` | Enable Temporal workflows | `false` |

## Support

- **Documentation**: https://docs.sentinel-aip.com
- **Issues**: https://github.com/your-org/sentinel-aip/issues
- **Slack**: #sentinel-aip channel

## License

Proprietary - Ventivo 2025

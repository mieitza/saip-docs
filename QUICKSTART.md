# Sentinel AIP - Quick Start Guide

Get Sentinel AIP running locally in under 5 minutes!

## Prerequisites

- Docker 20.10+ and Docker Compose 2.0+
- 16GB RAM minimum (32GB recommended)
- 50GB disk space
- API Keys: Anthropic and/or OpenAI

## Step 1: Clone Repository

```bash
git clone https://github.com/your-org/sentinel-aip.git
cd sentinel-aip
```

## Step 2: Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit with your API keys
nano .env
```

**Required configuration:**
```bash
# At minimum, set these three values:
ANTHROPIC_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
JWT_SECRET_KEY=$(openssl rand -base64 32)  # Generate random key
```

## Step 3: Start Platform

```bash
# Start all services (this may take 2-3 minutes on first run)
docker-compose up -d

# Watch startup logs (optional)
docker-compose logs -f

# Wait for services to be healthy (this takes ~2 minutes)
```

## Step 4: Verify Services

```bash
# Check all services are running
docker-compose ps

# Should see 14 containers running:
# ✓ postgres, redis, neo4j, qdrant, minio
# ✓ auth-service, model-gateway, rag-service
# ✓ agent-orchestrator, guardrails, ontology
# ✓ evals, geospatial, agent-studio
```

## Step 5: Access Web UI

Open your browser to:
- **Agent Studio**: http://localhost:3000

## Step 6: Create Your First User

```bash
curl -X POST http://localhost:8001/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "username": "admin",
    "password": "SecurePassword123!",
    "first_name": "Admin",
    "last_name": "User"
  }'
```

## Step 7: Login and Get Token

```bash
curl -X POST http://localhost:8001/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "SecurePassword123!"
  }'
```

Save the `access_token` from response:
```bash
export TOKEN="your_access_token_here"
```

## Step 8: Create Your First Agent

```bash
curl -X POST http://localhost:8003/v1/agents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Research Assistant",
    "model": "claude-3-5-sonnet-20241022",
    "instructions": "You are a helpful research assistant. Provide detailed, accurate answers with citations when possible.",
    "temperature": 0.7,
    "max_tokens": 2000,
    "tools": ["web_search"],
    "guardrails": {
      "preset": "secret",
      "custom_checks": []
    }
  }'
```

Save the `agent_id` from response.

## Step 9: Chat with Your Agent

```bash
# Create a chat session
AGENT_ID="your_agent_id_here"

curl -X POST http://localhost:8003/v1/sessions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d "{
    \"agent_id\": \"$AGENT_ID\"
  }"
```

Save the `session_id`, then send a message:

```bash
SESSION_ID="your_session_id_here"

curl -X POST http://localhost:8003/v1/sessions/$SESSION_ID/messages \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "content": "What are the key principles of AI safety?"
  }'
```

## 🎉 Success!

You now have a fully operational Sentinel AIP platform!

## What's Available

### Services Running

| Service | URL | Purpose |
|---------|-----|---------|
| **Agent Studio** | http://localhost:3000 | Web UI for building agents |
| **Model Gateway** | http://localhost:8000 | LLM API routing |
| **Auth Service** | http://localhost:8001 | Authentication & RBAC |
| **RAG Service** | http://localhost:8002 | Knowledge bases & vector search |
| **Agent Orchestrator** | http://localhost:8003 | Agent execution & workflows |
| **Guardrails** | http://localhost:8005 | Content safety & compliance |
| **Ontology** | http://localhost:8006 | Knowledge graph |
| **Evaluations** | http://localhost:8007 | Testing & red teaming |
| **Geospatial** | http://localhost:8008 | SIGINT & targeting |

### Database UIs

| Service | URL | Credentials |
|---------|-----|-------------|
| **Neo4j Browser** | http://localhost:7474 | neo4j / password |
| **MinIO Console** | http://localhost:9001 | minioadmin / minioadmin |

### Monitoring (Optional)

To start the observability stack:

```bash
cd infrastructure/observability
docker-compose up -d
```

Access:
- **Grafana**: http://localhost:3001 (admin/admin)
- **Prometheus**: http://localhost:9090
- **AlertManager**: http://localhost:9093

## Next Steps

### 1. Build Knowledge Bases

```bash
# Create a knowledge base
curl -X POST http://localhost:8002/v1/knowledge-bases \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Company Docs",
    "description": "Internal documentation",
    "embedding_model": "text-embedding-3-small"
  }'

# Upload documents
KB_ID="your_kb_id"
curl -X POST http://localhost:8002/v1/knowledge-bases/$KB_ID/documents \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@document.pdf"
```

### 2. Configure Guardrails

```bash
# List available presets
curl http://localhost:8005/v1/presets \
  -H "Authorization: Bearer $TOKEN"

# Test guardrails
curl -X POST http://localhost:8005/v1/check \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "preset": "secret",
    "text": "The password is 12345"
  }'
```

### 3. Run Evaluations

```bash
# Create eval suite
curl -X POST http://localhost:8007/v1/eval-suites \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Agent Quality Tests",
    "framework": "promptfoo",
    "config": {
      "prompts": ["You are a helpful assistant"],
      "providers": ["claude-3-5-sonnet-20241022"],
      "tests": [
        {
          "vars": {"question": "What is AI?"},
          "assert": [{"type": "contains", "value": "artificial intelligence"}]
        }
      ]
    }
  }'

# Run evaluation
SUITE_ID="your_suite_id"
curl -X POST http://localhost:8007/v1/eval-suites/$SUITE_ID/run \
  -H "Authorization: Bearer $TOKEN" \
  -d "{\"agent_id\": \"$AGENT_ID\"}"
```

### 4. Use the Web UI

1. Navigate to http://localhost:3000
2. Login with your credentials
3. Click "New Agent" to use the visual builder
4. Configure your agent with:
   - Model selection
   - System instructions
   - Tools (web search, code execution, etc.)
   - Knowledge bases
   - Guardrails
5. Click "Create" and start chatting!

## Common Commands

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f agent-orchestrator
```

### Restart Service
```bash
docker-compose restart model-gateway
```

### Check Health
```bash
# Check all service health
for port in 8000 8001 8002 8003 8005 8006 8007 8008; do
  echo -n "Port $port: "
  curl -s http://localhost:$port/health | jq -r '.status'
done
```

### Stop Platform
```bash
# Stop all services
docker-compose stop

# Stop and remove containers (keeps data)
docker-compose down

# Stop and remove everything including data (WARNING!)
docker-compose down -v
```

## Troubleshooting

### Services Won't Start

```bash
# Check logs for errors
docker-compose logs | grep -i error

# Restart problematic service
docker-compose restart service-name
```

### Out of Memory

```bash
# Check resource usage
docker stats

# Reduce service replicas in docker-compose.yml
# Or add more RAM to your system
```

### Port Already in Use

```bash
# Find what's using the port
lsof -i :8000

# Either stop that process or change ports in docker-compose.yml
```

### Database Connection Errors

```bash
# Wait for databases to be fully ready
docker-compose logs postgres | grep "ready to accept connections"

# Or manually wait 30 seconds after starting
```

## Production Deployment

For production deployment:
- See [DEPLOYMENT.md](DEPLOYMENT.md) for Docker Compose production setup
- See [infrastructure/kubernetes/README.md](infrastructure/kubernetes/README.md) for Kubernetes

## Getting Help

- **Full Documentation**: [DEPLOYMENT.md](DEPLOYMENT.md)
- **Architecture**: See README.md for system architecture
- **Issues**: https://github.com/your-org/sentinel-aip/issues
- **API Docs**: http://localhost:8003/docs (when running)

## Security Note

The default configuration is for **development only**. For production:
1. Change all passwords in `.env`
2. Use strong JWT secret key
3. Enable TLS/HTTPS
4. Configure firewalls
5. Review security checklist in DEPLOYMENT.md

---

**Need help?** Check out the full [DEPLOYMENT.md](DEPLOYMENT.md) guide or open an issue on GitHub.

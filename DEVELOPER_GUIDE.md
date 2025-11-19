# Sentinel AIP - Developer Guide

**Version:** 1.2
**Last Updated:** November 13, 2025
**Target Audience:** New developers joining the Sentinel AIP project

## Welcome!

This guide will help you get up and running with Sentinel AIP development. Whether you're working on backend services, frontend applications, or SDKs, this document provides everything you need to contribute effectively.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Development Workflow](#development-workflow)
5. [Testing Strategy](#testing-strategy)
6. [Code Standards](#code-standards)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Resources](#resources)

---

## Prerequisites

### Required Software

- **Git** (2.30+)
- **Docker** (20.10+) and Docker Compose (2.0+)
- **Kubernetes** (1.27+) or K3s
- **kubectl** configured for your cluster
- **Helm** (3.x)
- **Python** (3.8+)
- **Node.js** (16+) and npm (8+)
- **Code Editor**: VS Code (recommended) or your preference

### Recommended Tools

- **k9s**: Terminal UI for Kubernetes
- **kubectx/kubens**: Switch between clusters/namespaces
- **jq**: JSON processor for CLI
- **httpie**: User-friendly HTTP client
- **pgcli**: PostgreSQL CLI with autocomplete
- **redis-cli**: Redis command line interface

### Account Access

Before starting, ensure you have:
- [ ] GitHub repository access
- [ ] Docker Hub credentials (for pulling/pushing images)
- [ ] Kubernetes cluster access
- [ ] Slack channel access (for team communication)
- [ ] API keys for external services (OpenAI, Anthropic if needed)

---

## Development Environment Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/sentinel-aip.git
cd sentinel-aip
```

### 2. Set Up Local Development Environment

#### Option A: Docker Compose (Recommended for Quick Start)

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your configuration
# Required: Set API keys, database passwords, etc.
nano .env

# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f rag-service
```

#### Option B: Kubernetes (Production-Like Environment)

```bash
# Start local K3s cluster (if not already running)
curl -sfL https://get.k3s.io | sh -

# Install infrastructure
kubectl create namespace sentinel-system
kubectl create namespace sentinel-backend

# Deploy PostgreSQL
helm install postgresql bitnami/postgresql \
  -n sentinel-system \
  -f deployment/helm/postgresql/values.yaml

# Deploy NATS
helm install nats deployment/helm/nats-jetstream/ \
  -n sentinel-system

# Deploy backend services
kubectl apply -k deployment/kustomize/base/

# Check deployments
kubectl get pods -n sentinel-backend
```

### 3. Set Up SDK Development Environments

#### Python SDK

```bash
cd sdk/python

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in editable mode with dev dependencies
pip install -e ".[dev]"

# Verify installation
python -c "import sentinel_aip; print('SDK installed!')"

# Run tests
pytest --cov=sentinel_aip
```

#### TypeScript SDK

```bash
cd sdk/typescript

# Install dependencies
npm install

# Build the SDK
npm run build

# Run tests
npm test

# Run in watch mode for development
npm run dev
```

#### CLI Tool

```bash
cd cli

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install in editable mode
pip install -e .

# Verify installation
sentinel --version

# Initialize configuration
sentinel config init
```

### 4. Set Up Frontend Development

Each frontend application can run independently:

```bash
# Example: RAG Studio
cd frontend/rag-studio

# Install dependencies
npm install

# Start development server
npm run dev

# Application runs on http://localhost:3000
```

**All Frontend Ports**:
- RAG Studio: 3000
- Agent Studio: 3001
- Geospatial Studio: 3002
- Workflow Builder: 3003
- Guardrails Studio: 3005
- Evaluation Dashboard: 3006

### 5. Database Setup

#### PostgreSQL

```bash
# Connect to PostgreSQL
docker exec -it sentinel-postgres psql -U postgres

# Or using pgcli
pgcli postgresql://postgres:password@localhost:5432/sentinel

# Run migrations
cd database
alembic upgrade head

# Verify tables
alembic current
```

#### Seed Data (Optional)

```bash
cd database/seeds
python seed_development_data.py
```

### 6. Verify Setup

Run the verification script:

```bash
./scripts/verify-setup.sh
```

Expected output:
```
✓ Docker is running
✓ Kubernetes cluster is accessible
✓ PostgreSQL is running
✓ NATS is running
✓ All backend services are healthy
✓ Frontend applications are accessible
```

---

## Project Structure

### Repository Layout

```
SentinelAIP/
├── frontend/              # Frontend applications (Next.js)
│   ├── rag-studio/
│   ├── agent-studio/
│   ├── geospatial-studio/
│   ├── workflow-builder/
│   ├── guardrails-studio/
│   └── evaluation-dashboard/
│
├── sdk/                   # SDK implementations
│   ├── python/
│   │   ├── sentinel_aip/  # Source code
│   │   ├── tests/         # Unit tests
│   │   └── examples/      # Usage examples
│   ├── typescript/
│   │   ├── src/          # Source code
│   │   ├── tests/        # Unit tests
│   │   └── examples/     # Usage examples
│   └── cli/
│       ├── sentinel_cli/  # Source code
│       └── examples/      # Usage examples
│
├── services/              # Backend microservices
│   ├── rag/              # RAG service
│   ├── agent-orchestrator/
│   ├── guardrails/
│   ├── geospatial/
│   ├── workflows/
│   ├── evaluation/
│   ├── model-gateway/
│   └── ontology/
│
├── database/              # Database schemas and migrations
│   ├── models/           # SQLAlchemy models
│   ├── migrations/       # Alembic migrations
│   └── seeds/            # Sample data
│
├── api-docs/              # API documentation
│   ├── openapi/          # OpenAPI specs
│   └── postman/          # Postman collections
│
├── deployment/            # Deployment configurations
│   ├── helm/            # Helm charts
│   ├── kustomize/       # Kustomize manifests
│   └── docker-compose/  # Docker Compose files
│
├── tests/                 # Integration tests
│   ├── integration/
│   └── e2e/
│
├── scripts/               # Development scripts
│   ├── verify-setup.sh
│   ├── run-tests.sh
│   └── build-all.sh
│
└── docs/                  # Documentation
    ├── ARCHITECTURE.md
    ├── DEVELOPER_GUIDE.md (this file)
    └── PRODUCTION_DEPLOYMENT.md
```

### Service Structure

Each backend service follows this structure:

```
services/rag/
├── app/
│   ├── main.py           # FastAPI app entry point
│   ├── api/              # API routes
│   │   ├── v1/
│   │   │   ├── routes.py
│   │   │   └── models.py
│   ├── core/             # Core business logic
│   │   ├── config.py
│   │   └── security.py
│   ├── db/               # Database
│   │   ├── session.py
│   │   └── models.py
│   └── services/         # Service layer
│       ├── rag_service.py
│       └── embedding_service.py
├── tests/
│   ├── test_api.py
│   ├── test_services.py
│   └── conftest.py
├── Dockerfile
├── requirements.txt
├── README.md
└── openapi.yaml
```

### Frontend Structure

Each frontend application follows this structure:

```
frontend/rag-studio/
├── app/                  # Next.js App Router
│   ├── layout.tsx       # Root layout
│   ├── page.tsx         # Home page
│   ├── knowledge-bases/ # KB routes
│   └── search/          # Search routes
├── components/
│   ├── knowledge-bases/
│   ├── documents/
│   └── search/
├── lib/
│   ├── api.ts           # API client
│   └── utils.ts         # Utility functions
├── types/
│   └── index.ts         # TypeScript types
├── public/              # Static assets
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── README.md
```

---

## Development Workflow

### 1. Feature Development

#### Step 1: Create a Branch

```bash
# Update main branch
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/bug-description
```

#### Step 2: Make Changes

Follow the code standards (see [Code Standards](#code-standards)).

#### Step 3: Write Tests

- Backend: Add tests in `tests/` directory
- Frontend: Add tests alongside components
- SDK: Add tests in `tests/` directory

```bash
# Python SDK
pytest tests/test_your_feature.py

# TypeScript SDK
npm test -- your-feature.test.ts

# Backend service
pytest services/rag/tests/test_your_feature.py
```

#### Step 4: Run Linters and Formatters

```bash
# Python
black .
ruff check .
mypy .

# TypeScript
npm run lint
npm run format
```

#### Step 5: Commit Changes

```bash
# Stage changes
git add .

# Commit with conventional commit message
git commit -m "feat: add new RAG search filter"

# Or for bug fixes
git commit -m "fix: resolve PII detection issue"

# Or for documentation
git commit -m "docs: update API documentation"
```

**Commit Message Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

#### Step 6: Push and Create Pull Request

```bash
# Push branch
git push origin feature/your-feature-name

# Create PR on GitHub
# Fill out PR template with:
# - Description of changes
# - Testing performed
# - Screenshots (if UI changes)
# - Related issues
```

### 2. Code Review Process

1. **Automated Checks**: CI runs tests, linters, security scans
2. **Peer Review**: At least one team member reviews
3. **Address Feedback**: Make requested changes
4. **Approval**: Get approval from reviewer
5. **Merge**: Squash and merge to main

### 3. Deployment Process

```bash
# After merge to main, CI/CD automatically:
# 1. Builds Docker images
# 2. Pushes to registry
# 3. Updates staging environment
# 4. Runs integration tests
# 5. (Manual) Deploy to production
```

---

## Testing Strategy

### Unit Tests

**Purpose**: Test individual functions/methods in isolation.

**Python Example**:
```python
# sdk/python/tests/test_rag.py
import pytest
from sentinel_aip.rag import RAGClient

def test_create_knowledge_base(mock_request):
    mock_request.return_value = {'kb_id': 'kb_123'}

    client = RAGClient()
    result = client.create_knowledge_base(name="Test")

    assert result['kb_id'] == 'kb_123'
    mock_request.assert_called_once()
```

**TypeScript Example**:
```typescript
// sdk/typescript/tests/rag.test.ts
import { RAGClient } from '../src/rag';

describe('RAGClient', () => {
  it('should create knowledge base', async () => {
    const mockResponse = { data: { kb_id: 'kb_123' } };
    mockedAxios.request.mockResolvedValue(mockResponse);

    const client = new RAGClient();
    const result = await client.createKnowledgeBase({ name: 'Test' });

    expect(result.kb_id).toBe('kb_123');
  });
});
```

**Run Unit Tests**:
```bash
# Python SDK
cd sdk/python
pytest --cov=sentinel_aip --cov-report=html

# TypeScript SDK
cd sdk/typescript
npm test -- --coverage

# Backend service
cd services/rag
pytest --cov=app
```

### Integration Tests

**Purpose**: Test multiple components working together.

**Example**:
```python
# tests/integration/test_rag_workflow.py
import pytest
from sentinel_aip import SentinelAIP

@pytest.mark.integration
def test_complete_rag_workflow():
    client = SentinelAIP(base_url="http://localhost")

    # Create KB
    kb = client.rag.create_knowledge_base(name="Integration Test")

    # Upload document
    doc = client.rag.upload_document(kb['kb_id'], "test.txt")

    # Search
    results = client.rag.search(kb['kb_id'], "test query")

    assert len(results['results']) > 0

    # Cleanup
    client.rag.delete_knowledge_base(kb['kb_id'])
```

**Run Integration Tests**:
```bash
# Requires services to be running
docker-compose up -d

# Run tests
pytest tests/integration/ -v
```

### End-to-End Tests

**Purpose**: Test complete user workflows through the UI.

**Example** (using Playwright):
```typescript
// tests/e2e/rag-studio.spec.ts
import { test, expect } from '@playwright/test';

test('create knowledge base and search', async ({ page }) => {
  await page.goto('http://localhost:3000');

  // Create KB
  await page.click('button:has-text("New Knowledge Base")');
  await page.fill('input[name="name"]', 'Test KB');
  await page.click('button:has-text("Create")');

  // Verify created
  await expect(page.locator('text=Test KB')).toBeVisible();

  // Upload document
  await page.click('button:has-text("Upload Document")');
  await page.setInputFiles('input[type="file"]', 'test.pdf');

  // Search
  await page.fill('input[name="query"]', 'test query');
  await page.click('button:has-text("Search")');

  // Verify results
  await expect(page.locator('.search-result')).toHaveCount(1);
});
```

### Test Coverage Goals

- **Unit Tests**: >80% coverage
- **Integration Tests**: Critical workflows covered
- **E2E Tests**: Major user journeys covered

### Running All Tests

```bash
# Run everything
./scripts/run-tests.sh

# This script:
# 1. Starts services
# 2. Runs unit tests
# 3. Runs integration tests
# 4. Runs E2E tests
# 5. Generates coverage report
# 6. Stops services
```

---

## Code Standards

### Python

**Formatting**: Black (line length 100)
```bash
black --line-length 100 .
```

**Linting**: Ruff
```bash
ruff check .
ruff check --fix .  # Auto-fix
```

**Type Checking**: mypy
```bash
mypy sentinel_aip/
```

**Style Guide**:
- Follow PEP 8
- Use type hints for all functions
- Docstrings for public APIs (Google style)
- Max line length: 100 characters

**Example**:
```python
from typing import List, Optional

def search_knowledge_base(
    kb_id: str,
    query: str,
    top_k: int = 5,
    filters: Optional[dict] = None
) -> List[dict]:
    """Search a knowledge base for relevant documents.

    Args:
        kb_id: Knowledge base ID
        query: Search query text
        top_k: Number of results to return
        filters: Optional metadata filters

    Returns:
        List of search results with scores

    Raises:
        ResourceNotFoundError: If KB doesn't exist
        APIError: On other failures
    """
    # Implementation
    pass
```

### TypeScript

**Formatting**: Prettier
```bash
npm run format
```

**Linting**: ESLint
```bash
npm run lint
npm run lint -- --fix  # Auto-fix
```

**Style Guide**:
- Use TypeScript strict mode
- Explicit return types for functions
- Interfaces for data structures
- Enums for constants

**Example**:
```typescript
interface SearchOptions {
  topK?: number;
  filters?: Record<string, any>;
}

interface SearchResult {
  chunkId: string;
  text: string;
  score: number;
  metadata: Record<string, any>;
}

async function searchKnowledgeBase(
  kbId: string,
  query: string,
  options: SearchOptions = {}
): Promise<SearchResult[]> {
  // Implementation
}
```

### React/Next.js

**Component Structure**:
```typescript
// components/knowledge-bases/kb-card.tsx
import React from 'react';

interface KBCardProps {
  kb: KnowledgeBase;
  onDelete: (kbId: string) => void;
}

export function KBCard({ kb, onDelete }: KBCardProps) {
  const handleDelete = () => {
    onDelete(kb.kb_id);
  };

  return (
    <div className="kb-card">
      <h3>{kb.name}</h3>
      <p>{kb.description}</p>
      <button onClick={handleDelete}>Delete</button>
    </div>
  );
}
```

**Best Practices**:
- Use functional components and hooks
- Extract reusable logic to custom hooks
- Keep components small and focused
- Use TypeScript for all components
- Consistent naming: `ComponentName.tsx`

### Git Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(rag): add metadata filtering to search
fix(guardrails): correct PII detection for phone numbers
docs(sdk): update Python SDK examples
test(agents): add tests for session management
refactor(api): simplify error handling
chore(deps): update dependencies
```

### Documentation

**Code Comments**:
- Explain **why**, not **what**
- Document complex algorithms
- Add TODO/FIXME with ticket references

**README Files**:
- Every service/component has a README
- Includes: Purpose, Setup, Usage, API
- Keep up-to-date with changes

**API Documentation**:
- OpenAPI specs for all endpoints
- Examples for each operation
- Document error responses

---

## Common Tasks

### Task 1: Add a New Backend Service

1. **Create service directory**:
```bash
mkdir -p services/new-service/app
cd services/new-service
```

2. **Set up FastAPI app**:
```python
# app/main.py
from fastapi import FastAPI

app = FastAPI(title="New Service")

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

3. **Create Dockerfile**:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app/ ./app/
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

4. **Add to docker-compose.yml**:
```yaml
new-service:
  build: ./services/new-service
  ports:
    - "8000:8000"
  environment:
    - DATABASE_URL=postgresql://postgres:password@postgres:5432/sentinel
```

5. **Create OpenAPI spec**:
```bash
# Generate from code
python -c "import json; from app.main import app; print(json.dumps(app.openapi()))" > openapi.yaml
```

### Task 2: Add SDK Method

**Python SDK**:
```python
# sdk/python/sentinel_aip/rag.py
def new_method(self, param1: str, param2: int) -> dict:
    """New method description.

    Args:
        param1: First parameter
        param2: Second parameter

    Returns:
        Result dictionary
    """
    return self.post('/new-endpoint', json={
        'param1': param1,
        'param2': param2
    })
```

**TypeScript SDK**:
```typescript
// sdk/typescript/src/rag.ts
async newMethod(param1: string, param2: number): Promise<Result> {
  return this.post('/new-endpoint', {
    param1,
    param2,
  });
}
```

**Add Tests**:
```python
# sdk/python/tests/test_rag.py
def test_new_method(mock_request):
    mock_request.return_value = {'result': 'success'}
    client = RAGClient()
    result = client.new_method('test', 42)
    assert result['result'] == 'success'
```

### Task 3: Add Database Migration

```bash
# Generate migration
cd database
alembic revision -m "add new table"

# Edit generated migration file
# database/migrations/versions/xxx_add_new_table.py

def upgrade():
    op.create_table(
        'new_table',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('name', sa.String(255), nullable=False),
        sa.Column('created_at', sa.DateTime, default=sa.func.now())
    )

def downgrade():
    op.drop_table('new_table')

# Run migration
alembic upgrade head

# Verify
alembic current
```

### Task 4: Add Frontend Component

```typescript
// frontend/rag-studio/components/new-feature.tsx
import React, { useState } from 'react';

interface NewFeatureProps {
  initialValue?: string;
}

export function NewFeature({ initialValue = '' }: NewFeatureProps) {
  const [value, setValue] = useState(initialValue);

  return (
    <div className="new-feature">
      <input
        type="text"
        value={value}
        onChange={(e) => setValue(e.target.value)}
      />
    </div>
  );
}
```

### Task 5: Debug a Service

```bash
# View logs
docker-compose logs -f rag-service

# Or in Kubernetes
kubectl logs -f deployment/rag-service -n sentinel-backend

# Execute into container
docker-compose exec rag-service bash

# Or in Kubernetes
kubectl exec -it deployment/rag-service -n sentinel-backend -- bash

# Inside container
# Check environment
env | grep DATABASE

# Test database connection
psql $DATABASE_URL

# Check API health
curl http://localhost:8004/health
```

### Task 6: Run Performance Tests

```bash
# Install tools
pip install locust

# Create test file
# tests/performance/locustfile.py
from locust import HttpUser, task, between

class RAGUser(HttpUser):
    wait_time = between(1, 3)

    @task
    def search(self):
        self.client.post("/knowledge-bases/kb_123/search", json={
            "query": "test query"
        })

# Run test
locust -f tests/performance/locustfile.py --host=http://localhost:8004
```

---

## Troubleshooting

### Issue: Services Won't Start

**Symptom**: `docker-compose up` fails

**Solutions**:
1. Check ports are not in use: `lsof -i :8004`
2. Check Docker is running: `docker ps`
3. Clean and rebuild: `docker-compose down -v && docker-compose up --build`

### Issue: Database Connection Fails

**Symptom**: `could not connect to PostgreSQL`

**Solutions**:
1. Check PostgreSQL is running: `docker-compose ps postgres`
2. Verify connection string in `.env`
3. Check database logs: `docker-compose logs postgres`
4. Reset database: `docker-compose down postgres && docker-compose up -d postgres`

### Issue: Frontend Shows API Errors

**Symptom**: Frontend displays 404 or 500 errors

**Solutions**:
1. Check backend service is running: `curl http://localhost:8004/health`
2. Verify API URL in frontend config
3. Check browser console for errors
4. Check CORS configuration

### Issue: Tests Failing

**Symptom**: `pytest` or `npm test` shows failures

**Solutions**:
1. Check service dependencies are running
2. Clear test cache: `pytest --cache-clear`
3. Reinstall dependencies: `pip install -e ".[dev]"`
4. Check test environment variables

### Issue: Hot Reload Not Working

**Symptom**: Changes don't reflect in running app

**Solutions**:
1. Restart dev server
2. Check file permissions (Docker on macOS/Windows)
3. Verify volume mounts in docker-compose.yml
4. Clear build cache: `npm run clean && npm run build`

### Getting Help

1. **Check Documentation**: README files, architecture docs
2. **Search Issues**: GitHub issues for similar problems
3. **Ask Team**: Slack #sentinel-dev channel
4. **Create Issue**: If bug, create GitHub issue with reproduction steps

---

## Resources

### Documentation

- [Architecture Overview](ARCHITECTURE.md)
- [Production Deployment](PRODUCTION_DEPLOYMENT.md)
- [API Documentation](api-docs/README.md)
- [SDK Examples](sdk/examples/README.md)

### External Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### Code Examples

- [Python SDK Examples](sdk/python/examples/)
- [TypeScript SDK Examples](sdk/typescript/examples/)
- [CLI Examples](cli/examples/)

### Tools

- [k9s](https://k9scli.io/) - Kubernetes CLI
- [Postman](https://www.postman.com/) - API testing
- [pgAdmin](https://www.pgadmin.org/) - PostgreSQL GUI
- [Qdrant Console](https://qdrant.tech/) - Vector DB GUI

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Pull request process
- Code review guidelines
- Release process
- Security disclosure

---

## Quick Reference

### Useful Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f [service]

# Rebuild service
docker-compose build [service]

# Run tests
pytest                     # Python
npm test                  # TypeScript

# Format code
black .                   # Python
npm run format           # TypeScript

# Database migrations
alembic upgrade head     # Apply migrations
alembic downgrade -1     # Rollback one migration

# Kubernetes
kubectl get pods -n sentinel-backend
kubectl logs -f pod/[pod-name]
kubectl describe pod/[pod-name]
```

### Service Ports

| Service | Port | URL |
|---------|------|-----|
| RAG Service | 8004 | http://localhost:8004 |
| Agent Orchestrator | 8002 | http://localhost:8002 |
| Guardrails Service | 8003 | http://localhost:8003 |
| Geospatial Service | 8005 | http://localhost:8005 |
| Workflows Service | 8005 | http://localhost:8005 |
| Evaluation Service | 8006 | http://localhost:8006 |
| RAG Studio | 3000 | http://localhost:3000 |
| Agent Studio | 3001 | http://localhost:3001 |
| Geospatial Studio | 3002 | http://localhost:3002 |
| Workflow Builder | 3003 | http://localhost:3003 |
| Guardrails Studio | 3005 | http://localhost:3005 |
| Evaluation Dashboard | 3006 | http://localhost:3006 |

---

**Happy Coding! 🚀**

*Questions? Reach out on Slack #sentinel-dev*


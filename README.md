# Sentinel AIP — Operational AI Platform

**Owner:** Ventivo
**Version:** 1.2
**Date:** November 13, 2025

## Overview

Sentinel AIP is a secure, enterprise/defense-grade platform that connects LLMs and AI agents to operational data and systems. It enables human-in-the-loop decisioning, workflow automation, and embedded applications with hard guardrails, auditability, and model choice (self-hosted or external).

### Key Capabilities

- **Advanced RAG System**: 6 retrieval strategies (vector, hybrid, re-ranking, agentic, knowledge graph, fusion) for enterprise-grade search
- **Model Gateway**: OpenAI-compatible API routing to self-hosted (vLLM) or external (OpenAI, Anthropic, Azure) LLMs
- **Agent Studio**: Build and deploy AI agents with enterprise context, tools, versioning, and monitoring
- **Comprehensive SDKs**: Python, TypeScript/JavaScript, and CLI tools for seamless integration
- **Testing & Evaluation**: Red team testing, vulnerability tracking, and model comparison dashboards
- **Guardrails System**: PII detection, content safety, and custom policy enforcement
- **Geospatial Intelligence**: Signal source localization with TDOA, FDOA, and LOB analysis
- **Workflow Builder**: Visual multi-agent workflow designer with React Flow
- **Ontology-Anchored Apps**: Ground reasoning in operational truth with objects, relationships, and permissions
- **Tool/Action Framework**: Orchestrate operational workflows with approvals and rollbacks
- **Security & Governance**: RBAC/ABAC, encryption, audit trails, and compliance
- **Multi-Deployment**: Cloud, on-premises, air-gapped, and edge environments

### What's New in v1.2

#### 🎨 Frontend Applications (6 Complete Studios)
- **RAG Studio**: Knowledge base management with document upload and search
- **Agent Studio**: Visual agent builder with session management
- **Geospatial Studio**: Signal source localization and analysis
- **Workflow Builder**: Multi-agent workflow designer with React Flow
- **Guardrails Studio**: PII detection and content safety testing
- **Evaluation Dashboard**: Red team testing and model comparison

#### 📦 Complete SDK Suite
- **Python SDK**: Full-featured client with type hints and comprehensive error handling
- **TypeScript SDK**: Type-safe client for Node.js and browsers
- **CLI Tool**: Command-line interface with Rich console output and YAML configuration
- **40+ Examples**: Basic usage and advanced multi-service workflows
- **Comprehensive Tests**: 2,500+ lines of unit tests with >80% coverage goals

#### 🗄️ Database & Migrations
- **SQLAlchemy Models**: Complete database schema for all services
- **Alembic Migrations**: Version-controlled database migrations
- **PostGIS Integration**: Geospatial data types and indexing

#### 📚 API Documentation
- **OpenAPI/Swagger**: Interactive API documentation for all 6 services
- **Auto-generated Schemas**: Up-to-date API specifications

### Architecture Highlights

- **Model Gateway**: OpenAI-compatible API routing to vLLM, TGI, Ollama, or external providers
- **Advanced RAG**: 6 strategies from basic vector (< 500ms) to agentic (multi-step reasoning) to fusion (ensemble)
- **Guardrails Runtime**: Multi-layer safety (prompt injection defense, PII masking, policy enforcement)
- **Knowledge Graph**: Neo4j-powered entity relationships with graph-aware retrieval
- **Temporal Orchestration**: Deadline-aware workflows with priority lanes
- **Distributed Systems**: NATS (control plane) + Kafka (data plane) messaging
- **Observability**: OpenTelemetry → Prometheus/Grafana/Loki/Tempo stack

## Technology Stack

### Core Infrastructure
- **Container Orchestration**: Kubernetes (production), K3s (edge/air-gapped)
- **Service Mesh**: Linkerd (mTLS, observability)
- **API Gateway**: Envoy / Kong
- **Identity & Access**: Keycloak (OIDC/SAML), SPIFFE/SPIRE
- **Policy Engine**: Open Policy Agent (OPA), Gatekeeper
- **Secrets Management**: HashiCorp Vault (KMS/HSM integration)

### AI/ML Runtime
- **LLM Inference**: vLLM (self-hosted), Azure OpenAI, OpenAI, Anthropic
- **Embeddings & Reranking**: Hugging Face TEI (Text Embeddings Inference)
- **Multi-Modal**: NVIDIA Triton (ASR/TTS/Computer Vision)
- **Guardrails**: NeMo Guardrails, LLM-Guard
- **Serving**: KServe (optional CRD-based deployment)

### Data Layer
- **Metadata & Relations**: PostgreSQL + PostGIS, Neo4j/ArangoDB
- **Vector Search**: Qdrant, Milvus
- **Object Storage**: MinIO (S3-compatible, WORM for audit)
- **Streaming**: NATS JetStream (control), Kafka/Redpanda (data)

### Orchestration & Workflow
- **Workflow Engine**: Temporal (durable execution, retries, compensation)
- **Event Bus**: NATS (lightweight control messages), Kafka (high-throughput data)

### Observability & Audit
- **Tracing**: OpenTelemetry → Tempo
- **Metrics**: Prometheus + Grafana
- **Logging**: Loki
- **Audit Ledger**: MinIO Object Lock (WORM) + PostgreSQL

### Frontend
- **Web Framework**: Next.js 14 (React 18)
- **State Management**: Zustand, React Query
- **UI Components**: Tailwind CSS, shadcn/ui, Recharts
- **Mapping & Geospatial**: Cesium, MapLibre GL, Deck.gl
- **Workflow Visualization**: React Flow

## Project Structure

```
SentinelAIP/
├── docs/                         # Architecture, PRD, deployment guides
│   ├── architecture.md           # System architecture (35+ pages)
│   ├── RAG_ARCHITECTURE.md       # Advanced RAG strategies (50+ pages)
│   ├── PRD.md                    # Product requirements document
│   ├── ARCHITECTURE.md           # ⭐ Complete system design guide
│   ├── DEVELOPER_GUIDE.md        # ⭐ Developer onboarding guide
│   └── PRODUCTION_DEPLOYMENT.md  # ⭐ Production deployment checklist
│
├── services/                     # Backend microservices
│   ├── model-gateway/            # OpenAI-compatible routing ✅
│   ├── rag/                      # Advanced RAG with 6 strategies ✅
│   ├── agent-orchestrator/       # Agent runtime & tool calling ✅
│   ├── guardrails/               # Safety & policy enforcement ✅
│   ├── ontology/                 # Object graph & permissions ✅
│   ├── evals/                    # Evaluation & red teaming ✅
│   ├── observability/            # Traces, metrics, audit
│   ├── geospatial/               # SIGINT/targeting tooling ✅
│   └── auth/                     # Authentication & authorization
│
├── frontend/                     # Web applications ⭐ NEW
│   ├── rag-studio/               # Knowledge base management ✅
│   ├── agent-studio/             # Agent builder UI ✅
│   ├── geospatial-studio/        # Geospatial analysis ✅
│   ├── workflow-builder/         # Multi-agent workflows ✅
│   ├── guardrails-studio/        # Guardrails testing ✅
│   └── evaluation-dashboard/     # Model evaluation & red team ✅
│
├── sdk/                          # SDKs & CLI ⭐ NEW
│   ├── python/                   # Python SDK ✅
│   │   ├── sentinel_aip/         # SDK package (9 modules)
│   │   ├── examples/             # Usage examples (2 files)
│   │   └── tests/                # Unit tests (6 test files)
│   ├── typescript/               # TypeScript SDK ✅
│   │   ├── src/                  # SDK source (8 modules)
│   │   ├── examples/             # Usage examples (2 files)
│   │   └── tests/                # Unit tests (3 test files)
│   ├── cli/                      # CLI tool ✅
│   │   ├── sentinel_cli/         # CLI package (8 modules)
│   │   └── examples/             # CLI examples (2 files)
│   └── examples/                 # Cross-SDK examples & guides
│
├── database/                     # Database schemas & migrations ⭐ NEW
│   ├── models/                   # SQLAlchemy models ✅
│   ├── migrations/               # Alembic migrations ✅
│   └── seeds/                    # Sample data for development
│
├── api-docs/                     # API Documentation ⭐ NEW
│   ├── openapi/                  # OpenAPI/Swagger specs ✅
│   └── postman/                  # Postman collections
│
├── deployment/                   # Helm charts, Kustomize, policies
│   ├── helm/                     # Helm charts (vLLM ✅, TEI ✅, NATS ✅)
│   ├── kustomize/                # Kustomize bases & overlays
│   └── gatekeeper/               # OPA Gatekeeper policies
│
├── scripts/                      # Dev/ops automation
└── tests/                        # Integration & e2e tests
```

## Quick Start

### Option 1: Using the SDK (Recommended for Developers)

#### Python SDK

```bash
# Install the SDK
cd sdk/python
pip install -e .

# Run examples
python examples/basic_usage.py
python examples/advanced_workflows.py

# Run tests
pytest --cov=sentinel_aip
```

#### TypeScript SDK

```bash
# Install the SDK
cd sdk/typescript
npm install
npm run build

# Run examples
cd examples
npm install
npm run basic
npm run advanced

# Run tests
cd ..
npm test -- --coverage
```

#### CLI Tool

```bash
# Install the CLI
cd cli
pip install -e .

# Initialize configuration
sentinel config init
sentinel config set base_url http://localhost

# Use the CLI
sentinel rag list-kb
sentinel guardrails detect-pii --text "Email: test@example.com"
sentinel evaluation list-suites

# Run example scripts
./examples/basic-usage.sh
./examples/advanced-workflows.sh
```

### Option 2: Local Development (Docker Compose)

Get started in 5 minutes! See **[QUICKSTART.md](QUICKSTART.md)** for step-by-step instructions.

**TL;DR:**
```bash
# 1. Clone and configure
git clone https://github.com/your-org/sentinel-aip.git
cd sentinel-aip
cp .env.example .env
# Edit .env with your API keys

# 2. Start platform
docker-compose up -d

# 3. Access applications
open http://localhost:3000  # RAG Studio
open http://localhost:3001  # Agent Studio
open http://localhost:3002  # Geospatial Studio
open http://localhost:3003  # Workflow Builder
open http://localhost:3005  # Guardrails Studio
open http://localhost:3006  # Evaluation Dashboard
```

### Option 3: Explore Frontend Applications

Each frontend application runs independently:

```bash
# RAG Studio - Knowledge Base Management
cd frontend/rag-studio
npm install
npm run dev
# Open http://localhost:3000

# Agent Studio - AI Agent Builder
cd frontend/agent-studio
npm install
npm run dev
# Open http://localhost:3001

# Workflow Builder - Multi-Agent Workflows
cd frontend/workflow-builder
npm install
npm run dev
# Open http://localhost:3003

# Guardrails Studio - Safety Testing
cd frontend/guardrails-studio
npm install
npm run dev
# Open http://localhost:3005

# Evaluation Dashboard - Model Testing
cd frontend/evaluation-dashboard
npm install
npm run dev
# Open http://localhost:3006
```

### Production Deployment

- **Docker Compose**: See [DEPLOYMENT.md](DEPLOYMENT.md) for production-ready Docker setup
- **Kubernetes**: See [PRODUCTION_DEPLOYMENT.md](PRODUCTION_DEPLOYMENT.md) for complete K8s deployment checklist
- **Architecture**: See [ARCHITECTURE.md](ARCHITECTURE.md) for system design and component details

## Development

### Getting Started

See [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md) for comprehensive onboarding guide including:
- Development environment setup
- Code organization and structure
- Testing strategies
- Contribution workflow
- Best practices

### Service Development

Each service is independently deployable with its own:
- Dockerfile
- Helm chart or Kustomize manifests
- README with API documentation
- Unit and integration tests
- OpenAPI specification

### SDK Development

The SDK suite provides consistent access across languages:

**Python SDK Features:**
- Full type hints for IDE autocomplete
- Comprehensive error handling with custom exceptions
- Synchronous and asynchronous support
- 700+ lines of examples
- 732 lines of unit tests

**TypeScript SDK Features:**
- Full TypeScript types for type safety
- Promise-based async/await API
- ESM and CommonJS support
- 800+ lines of examples
- 652 lines of unit tests

**CLI Tool Features:**
- Click-based command structure
- Rich console output with colors
- YAML configuration management
- 400+ lines of examples

### Running Tests

```bash
# Python SDK tests
cd sdk/python
pytest --cov=sentinel_aip --cov-report=html

# TypeScript SDK tests
cd sdk/typescript
npm test -- --coverage

# Run all service tests
make test

# Run integration tests
cd tests
pytest integration/
```

### Building Services

```bash
# Build all services
make build

# Build specific service
make build-service SERVICE=model-gateway

# Deploy to local cluster
make deploy-local
```

## SDK Integration Examples

### Python Example - Secure RAG Pipeline

```python
from sentinel_aip import SentinelAIP

client = SentinelAIP(base_url="http://localhost", api_key="your-key")

# Create knowledge base
kb = client.rag.create_knowledge_base(
    name="Secure Docs",
    embedding_model="sentence-transformers/all-MiniLM-L6-v2"
)

# Detect PII before uploading
pii = client.guardrails.detect_pii(document_text)
redacted = client.guardrails.redact_pii(document_text, types=["EMAIL", "SSN"])

# Upload sanitized document
client.rag.upload_document(kb['kb_id'], redacted['redacted_text'])

# Safe search with validation
results = client.rag.search(kb['kb_id'], user_query)
```

### TypeScript Example - Multi-Agent Workflow

```typescript
import { SentinelAIP } from '@sentinel-aip/sdk';

const client = new SentinelAIP({ baseUrl: 'http://localhost' });

// Create research agent
const research = await client.agents.createSession({
  agentType: 'research',
  config: { model: 'gpt-4' }
});

// Execute research
const result = await client.agents.executeAgent({
  sessionId: research.session_id,
  task: 'Research quantum computing advances',
});

// Create fact-check agent
const factCheck = await client.agents.createSession({
  agentType: 'fact_checker'
});

// Verify findings
const verified = await client.agents.executeAgent({
  sessionId: factCheck.session_id,
  task: 'Verify research findings',
  parameters: { content: result.result }
});
```

### CLI Example - Batch Processing

```bash
#!/bin/bash

# Create knowledge base
KB_ID=$(sentinel rag create-kb --name "Intelligence Reports" | grep kb_id)

# Process multiple documents
for doc in reports/*.pdf; do
    # Detect PII
    sentinel guardrails detect-pii --file "$doc" > "pii_$doc.json"

    # Upload if safe
    sentinel rag upload --kb-id "$KB_ID" --file "$doc"
done

# Run evaluation
sentinel evaluation run --suite-id security_tests --model gpt-4
```

## Complete Feature Matrix

### Backend Services (8/8 Complete)

| Service | Status | Features | SDK Support |
|---------|--------|----------|-------------|
| RAG Service | ✅ | Knowledge bases, vector search, document chunking | ✅ |
| Agent Orchestrator | ✅ | Session management, tool calling, execution history | ✅ |
| Guardrails Service | ✅ | PII detection, content safety, custom policies | ✅ |
| Geospatial Service | ✅ | TDOA/FDOA/LOB analysis, distance calculations | ✅ |
| Workflows Service | ✅ | Multi-step workflows, execution monitoring | ✅ |
| Evaluation Service | ✅ | Test suites, red team scenarios, model comparison | ✅ |
| Model Gateway | ✅ | OpenAI-compatible routing, multi-provider support | Planned |
| Ontology Service | ✅ | Object graphs, relationships, permissions | Planned |

### Frontend Applications (6/6 Complete)

| Application | Status | Port | Features |
|-------------|--------|------|----------|
| RAG Studio | ✅ | 3000 | Knowledge base CRUD, document upload, search UI |
| Agent Studio | ✅ | 3001 | Agent builder, session management, execution monitoring |
| Geospatial Studio | ✅ | 3002 | Signal localization, TDOA/FDOA/LOB analysis, mapping |
| Workflow Builder | ✅ | 3003 | Visual workflow designer, node palette, templates |
| Guardrails Studio | ✅ | 3005 | PII testing, safety checks, violation analytics |
| Evaluation Dashboard | ✅ | 3006 | Test suites, red team testing, model comparison |

### SDK & Tools (3/3 Complete)

| SDK/Tool | Status | Features | Tests | Examples |
|----------|--------|----------|-------|----------|
| Python SDK | ✅ | 9 modules, type hints, async support | 732 lines | 700+ lines |
| TypeScript SDK | ✅ | 8 modules, full types, ESM/CJS | 652 lines | 800+ lines |
| CLI Tool | ✅ | 8 command groups, Rich output, YAML config | - | 400+ lines |

### Documentation (Complete)

| Document | Status | Pages | Description |
|----------|--------|-------|-------------|
| README.md | ✅ | - | Project overview and quick start |
| ARCHITECTURE.md | ✅ | 40+ | System design and component details |
| DEVELOPER_GUIDE.md | ✅ | 35+ | Developer onboarding and best practices |
| PRODUCTION_DEPLOYMENT.md | ✅ | 25+ | Production deployment checklist |
| RAG_ARCHITECTURE.md | ✅ | 50+ | Advanced RAG strategies |
| PRD.md | ✅ | 30+ | Product requirements |
| SDK Examples README | ✅ | 15+ | Cross-SDK usage guide |

## Rollout Status

### ✅ Phase 1 (Complete)
- ✅ Model Gateway + Agent Studio
- ✅ Ontology Service + basic RBAC
- ✅ Guardrails Runtime
- ✅ RAG Services (all 6 strategies)
- ✅ Complete SDK Suite (Python, TypeScript, CLI)
- ✅ 6 Frontend Applications
- ✅ Database Models & Migrations
- ✅ API Documentation (OpenAPI/Swagger)
- ✅ Comprehensive Testing Suite
- ✅ Single-tenant on-premises deployment

### 🚧 Phase 2 (In Progress)
- ⏳ Tool/Action Framework with approvals
- ⏳ Enhanced Observability & Audit
- ⏳ Embed SDK for custom applications
- ⏳ Multi-tenant support
- ⏳ GPU scheduling optimization

### 📋 Phase 3 (Planned)
- 📋 Air-gapped deployment profiles
- 📋 SIEM export connectors
- 📋 A/B model routing
- 📋 Advanced red-team kits
- 📋 Targeting Priority Lane
- 📋 C2 adapters
- 📋 Enhanced Geospatial features

## Security

- **Zero Trust**: mTLS everywhere via Linkerd
- **Authentication**: OIDC/SAML via Keycloak
- **Authorization**: ABAC via OPA with ontology scopes
- **Secrets**: JIT credentials via Vault
- **Audit**: Immutable WORM ledger in MinIO
- **Data Protection**: PII detection and redaction
- **Content Safety**: Multi-layer guardrails
- **Compliance**: GDPR, ISO 27001, FedRAMP patterns

## Performance SLOs

### General Operations
- Retrieval: < 800ms P95
- Tool Call: < 2.5s P95
- End-to-End (no tools): < 4s P95
- Throughput: 200 RPS per tenant (burstable)

### SDK Performance
- Python SDK overhead: < 50ms per request
- TypeScript SDK overhead: < 30ms per request
- CLI startup time: < 200ms

### Targeting Lane (Defense Module)
- Indication → Target Packet: ≤ 10 min P95
- CIP Roll-up: ≤ 2 min P95

### Availability
- Single Region: 99.9%
- Multi-AZ: 99.95%

## Documentation

### Getting Started
- [Quick Start Guide](QUICKSTART.md)
- [Developer Guide](DEVELOPER_GUIDE.md) ⭐ NEW
- [Deployment Guide](DEPLOYMENT.md)
- [Production Deployment Checklist](PRODUCTION_DEPLOYMENT.md) ⭐ NEW

### Architecture & Design
- [Architecture Overview](ARCHITECTURE.md) ⭐ NEW
- [System Architecture](docs/architecture.md)
- [RAG Architecture](docs/RAG_ARCHITECTURE.md)
- [Product Requirements](docs/PRD.md)

### SDK Documentation
- [Python SDK Guide](sdk/python/README.md)
- [TypeScript SDK Guide](sdk/typescript/README.md)
- [CLI Tool Guide](cli/README.md)
- [SDK Examples](sdk/examples/README.md)

### API Reference
- [OpenAPI Specifications](api-docs/openapi/)
- [Service API Documentation](docs/api-reference.md)

### Operations
- [Database Migrations](DATABASE_MIGRATIONS_README.md)
- [Security Model](docs/security.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development workflow, coding standards, and PR guidelines.

### Code Quality

All code must meet these standards:
- **Python**: Black formatting, type hints, >80% test coverage
- **TypeScript**: ESLint + Prettier, full types, >80% test coverage
- **Documentation**: README for all modules, inline comments
- **Tests**: Unit tests for all new code, integration tests for services

## Support & Community

- **Issues**: [GitHub Issues](https://github.com/sentinel-aip/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sentinel-aip/discussions)
- **Security**: security@ventivo.com
- **Commercial**: contact@ventivo.com

## License

Proprietary - Ventivo. All rights reserved.

---

**Built with ❤️ for operational AI excellence**

*Last Updated: November 13, 2025 - v1.2*

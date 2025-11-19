# Sentinel AIP - System Architecture

**Version:** 1.2
**Last Updated:** November 13, 2025
**Status:** Production Ready

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Overview](#system-overview)
3. [Architecture Principles](#architecture-principles)
4. [Component Architecture](#component-architecture)
5. [Data Architecture](#data-architecture)
6. [Integration Patterns](#integration-patterns)
7. [Security Architecture](#security-architecture)
8. [Scalability & Performance](#scalability--performance)
9. [Deployment Architecture](#deployment-architecture)
10. [Technology Decisions](#technology-decisions)

---

## Executive Summary

Sentinel AIP is an enterprise-grade operational AI platform designed for defense, intelligence, and high-security applications. The system integrates Large Language Models (LLMs), AI agents, and operational data through a secure, scalable microservices architecture.

### Key Architectural Highlights

- **Microservices Architecture**: 8 independent backend services
- **Modern Frontend Stack**: 6 specialized web applications built with Next.js 14
- **Comprehensive SDK Suite**: Python, TypeScript, and CLI for seamless integration
- **Event-Driven Design**: NATS JetStream + Kafka for messaging
- **Zero-Trust Security**: mTLS service mesh, ABAC authorization, PII protection
- **Multi-Deployment**: Supports cloud, on-premises, air-gapped environments
- **Production-Ready**: Complete testing, documentation, and monitoring

---

## System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend Layer                            │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │   RAG    │  │  Agent   │  │Geospatial│  │ Workflow │        │
│  │  Studio  │  │  Studio  │  │  Studio  │  │ Builder  │        │
│  │  :3000   │  │  :3001   │  │  :3002   │  │  :3003   │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
│                                                                   │
│  ┌──────────┐  ┌──────────┐                                     │
│  │Guardrails│  │Evaluation│                                     │
│  │  Studio  │  │Dashboard │                                     │
│  │  :3005   │  │  :3006   │                                     │
│  └──────────┘  └──────────┘                                     │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                        SDK Layer                                 │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│  │  Python  │  │TypeScript│  │   CLI    │                      │
│  │   SDK    │  │   SDK    │  │   Tool   │                      │
│  └──────────┘  └──────────┘  └──────────┘                      │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Envoy / Kong API Gateway                                 │  │
│  │  - Rate Limiting  - Authentication  - Load Balancing      │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                    Backend Services Layer                        │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │   RAG    │  │  Agent   │  │Guardrails│  │Geospatial│        │
│  │ Service  │  │Orchestr. │  │ Service  │  │ Service  │        │
│  │  :8004   │  │  :8002   │  │  :8003   │  │  :8005   │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │Workflows │  │Evaluation│  │  Model   │  │ Ontology │        │
│  │ Service  │  │ Service  │  │ Gateway  │  │ Service  │        │
│  │  :8005   │  │  :8006   │  │  :8001   │  │  :8007   │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │PostgreSQL│  │  Qdrant  │  │  Neo4j   │  │  MinIO   │        │
│  │ +PostGIS │  │  Vector  │  │Knowledge │  │ Object   │        │
│  │ Relational│  │   DB     │  │  Graph   │  │ Storage  │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                   Messaging & Orchestration                      │
│                                                                   │
│  ┌──────────────────┐          ┌──────────────────┐            │
│  │  NATS JetStream  │          │  Kafka/Redpanda  │            │
│  │  Control Plane   │          │   Data Plane     │            │
│  └──────────────────┘          └──────────────────┘            │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Temporal Workflow Engine                                 │  │
│  │  - Durable Execution  - Retries  - Compensation           │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│                    AI/ML Runtime Layer                           │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │  vLLM    │  │   TEI    │  │  Triton  │  │ External │        │
│  │LLM Infer.│  │Embeddings│  │Multi-Modal│ │  APIs    │        │
│  │          │  │          │  │  Models  │  │OpenAI/   │        │
│  │          │  │          │  │          │  │Anthropic │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

### Component Overview

| Layer | Components | Technology | Purpose |
|-------|------------|------------|---------|
| Frontend | 6 Applications | Next.js 14, React 18 | User interfaces for different operational needs |
| SDK | Python, TypeScript, CLI | Native implementations | Programmatic access to platform |
| API Gateway | Envoy/Kong | Reverse proxy | Request routing, auth, rate limiting |
| Backend Services | 8 Microservices | Python FastAPI | Core business logic |
| Data Layer | PostgreSQL, Qdrant, Neo4j, MinIO | Specialized DBs | Data persistence |
| Messaging | NATS, Kafka | Event streaming | Asynchronous communication |
| AI/ML | vLLM, TEI, Triton | GPU-accelerated | LLM inference and embeddings |
| Infrastructure | Kubernetes, Linkerd | Container orchestration | Deployment and service mesh |

---

## Architecture Principles

### 1. Microservices First

**Principle**: Each service owns its domain, data, and API contract.

**Benefits**:
- Independent deployment and scaling
- Technology diversity (Python, Node.js, etc.)
- Fault isolation
- Team autonomy

**Implementation**:
- Domain-driven design (DDD) boundaries
- RESTful APIs with OpenAPI specs
- Event-driven inter-service communication
- Database per service pattern

### 2. API-First Design

**Principle**: All functionality exposed through well-defined APIs.

**Benefits**:
- SDK generation from OpenAPI specs
- Contract testing
- Multiple client types (web, mobile, CLI)
- Third-party integrations

**Implementation**:
- OpenAPI 3.0 specifications for all services
- Comprehensive SDK suite (Python, TypeScript, CLI)
- Interactive API documentation (Swagger UI)
- Versioned APIs for backward compatibility

### 3. Zero-Trust Security

**Principle**: Never trust, always verify - even internal communication.

**Benefits**:
- Protection against lateral movement
- Defense in depth
- Compliance (FedRAMP, ISO 27001)
- Audit trail

**Implementation**:
- mTLS via Linkerd service mesh
- SPIFFE/SPIRE for workload identity
- OPA policy engine for authorization
- Vault for secrets management
- PII detection and redaction

### 4. Event-Driven Architecture

**Principle**: Services communicate through events, not direct calls.

**Benefits**:
- Loose coupling
- Asynchronous processing
- Event sourcing for audit
- Scalability

**Implementation**:
- NATS JetStream for control plane (< 1KB messages)
- Kafka for data plane (documents, vectors, logs)
- Event schemas with versioning
- Dead letter queues for failures

### 5. Observability by Design

**Principle**: Every component emits telemetry (logs, metrics, traces).

**Benefits**:
- Rapid troubleshooting
- Performance optimization
- Capacity planning
- SLO monitoring

**Implementation**:
- OpenTelemetry instrumentation
- Distributed tracing (Tempo)
- Metrics (Prometheus)
- Structured logging (Loki)
- Audit logs in WORM storage

### 6. Multi-Deployment Ready

**Principle**: Support cloud, on-prem, air-gapped deployments.

**Benefits**:
- Flexibility for customer needs
- Compliance with data residency
- Edge/tactical deployments
- Disaster recovery

**Implementation**:
- Kubernetes/K3s for orchestration
- Helm charts + Kustomize overlays
- Offline artifact bundles
- Config-driven deployment

---

## Component Architecture

### Frontend Applications

#### 1. RAG Studio (Port 3000)

**Purpose**: Knowledge base management and document search interface.

**Key Features**:
- Knowledge base CRUD operations
- Document upload with drag-and-drop
- Vector search with filters
- Document chunk visualization
- Embedding model selection

**Technology Stack**:
- Framework: Next.js 14 with App Router
- State: React hooks, React Query for server state
- UI: Tailwind CSS, shadcn/ui components
- File Upload: React Dropzone
- API Client: Axios

**Architecture**:
```
┌─────────────────────────────────────┐
│        RAG Studio Frontend          │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Knowledge Base List Page    │  │
│  │  - List all KBs              │  │
│  │  - Create new KB             │  │
│  │  - Delete KB                 │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Document Upload Page        │  │
│  │  - Drag & drop files         │  │
│  │  - Upload progress           │  │
│  │  - Metadata tagging          │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Search Interface            │  │
│  │  - Query input               │  │
│  │  - Filters (metadata, date)  │  │
│  │  - Result cards with scores  │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    API Layer (lib/api.ts)
         ↓
    RAG Service :8004
```

#### 2. Agent Studio (Port 3001)

**Purpose**: Build, configure, and monitor AI agents.

**Key Features**:
- Agent session creation
- Model selection (GPT-4, Claude, self-hosted)
- Tool/function calling configuration
- Execution monitoring
- History and chat interface

**Technology Stack**:
- Framework: Next.js 14
- Real-time Updates: Server-Sent Events (SSE)
- State: Zustand for global state
- UI: Tailwind CSS, React Markdown
- Syntax Highlighting: Prism.js

**Architecture**:
```
┌─────────────────────────────────────┐
│       Agent Studio Frontend         │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Agent Configuration         │  │
│  │  - Agent type selection      │  │
│  │  - Model params (temp, etc.) │  │
│  │  - Tool configuration        │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Chat Interface              │  │
│  │  - Message input             │  │
│  │  - Streaming responses       │  │
│  │  - Code highlighting         │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Execution Monitor           │  │
│  │  - Live status updates       │  │
│  │  - Tool call visualization   │  │
│  │  - Performance metrics       │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    Agent Orchestrator :8002
```

#### 3. Geospatial Studio (Port 3002)

**Purpose**: Signal source localization and geospatial analysis.

**Key Features**:
- TDOA (Time Difference of Arrival) analysis
- FDOA (Frequency Difference of Arrival) analysis
- LOB (Line of Bearing) triangulation
- Interactive mapping with Cesium/MapLibre
- Confidence visualization

**Technology Stack**:
- Framework: Next.js 14
- Mapping: Cesium.js, MapLibre GL
- Visualization: Recharts for analytics
- 3D Graphics: Three.js (for 3D terrain)
- Geospatial Math: Turf.js

**Architecture**:
```
┌─────────────────────────────────────┐
│    Geospatial Studio Frontend       │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Signal Input Panel          │  │
│  │  - Station positions         │  │
│  │  - TDOA/FDOA/LOB data        │  │
│  │  - Signal parameters         │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Map Visualization           │  │
│  │  - Station markers           │  │
│  │  - Estimated location        │  │
│  │  - Confidence ellipse        │  │
│  │  - Terrain overlay           │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Analysis Results            │  │
│  │  - Location coordinates      │  │
│  │  - Accuracy metrics          │  │
│  │  - Method comparison         │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    Geospatial Service :8005
```

#### 4. Workflow Builder (Port 3003)

**Purpose**: Visual multi-agent workflow designer.

**Key Features**:
- Drag-and-drop node editor (React Flow)
- Node palette (agents, actions, conditions)
- Edge connections with validation
- Template library
- Execution monitoring

**Technology Stack**:
- Framework: Next.js 14
- Workflow Editor: React Flow
- State: Zustand for workflow state
- UI: Tailwind CSS
- Persistence: localStorage + API sync

**Architecture**:
```
┌─────────────────────────────────────┐
│     Workflow Builder Frontend       │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Node Palette                │  │
│  │  - Agent nodes               │  │
│  │  - Action nodes              │  │
│  │  - Condition nodes           │  │
│  │  - Trigger nodes             │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Canvas (React Flow)         │  │
│  │  - Drag & drop nodes         │  │
│  │  - Connect edges             │  │
│  │  - Node configuration        │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Properties Panel            │  │
│  │  - Node settings             │  │
│  │  - Validation rules          │  │
│  │  - Preview mode              │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Execution Monitor           │  │
│  │  - Current node highlight    │  │
│  │  - Status indicators         │  │
│  │  - Debug output              │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    Workflows Service :8005
```

#### 5. Guardrails Studio (Port 3005)

**Purpose**: Test and configure content safety guardrails.

**Key Features**:
- PII detection testing
- Content safety checking
- Guardrail preset management
- Real-time execution monitoring
- Violation analytics

**Technology Stack**:
- Framework: Next.js 14
- Charts: Recharts for analytics
- UI: Tailwind CSS
- Real-time: Polling with configurable intervals
- Export: CSV/JSON report generation

**Architecture**:
```
┌─────────────────────────────────────┐
│    Guardrails Studio Frontend       │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  PII Detector                │  │
│  │  - Text input                │  │
│  │  - Type selection            │  │
│  │  - Results with highlights   │  │
│  │  - Redaction preview         │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Safety Checker              │  │
│  │  - Content input             │  │
│  │  - Category selection        │  │
│  │  - Score visualization       │  │
│  │  - Flagged content display   │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Real-time Monitor           │  │
│  │  - Active guardrails         │  │
│  │  - Violation stream          │  │
│  │  - Performance metrics       │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Analytics Dashboard         │  │
│  │  - Violation trends (charts) │  │
│  │  - Category distribution     │  │
│  │  - Historical data           │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    Guardrails Service :8003
```

#### 6. Evaluation Dashboard (Port 3006)

**Purpose**: Model testing, red teaming, and comparison.

**Key Features**:
- Test suite creation
- Red team scenario builder
- Evaluation execution
- Vulnerability tracking
- Model comparison charts

**Technology Stack**:
- Framework: Next.js 14
- Charts: Recharts (Bar, Line, Pie, Radar)
- Code Display: React Syntax Highlighter
- UI: Tailwind CSS
- Tables: TanStack Table

**Architecture**:
```
┌─────────────────────────────────────┐
│   Evaluation Dashboard Frontend     │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Test Suite Manager          │  │
│  │  - Create/edit suites        │  │
│  │  - Test case builder         │  │
│  │  - Category organization     │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Red Team Builder            │  │
│  │  - Attack type selection     │  │
│  │  - Prompt templates          │  │
│  │  - Success criteria          │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Results Viewer              │  │
│  │  - Pass/fail metrics         │  │
│  │  - Detailed breakdowns       │  │
│  │  - Export reports            │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Model Comparison            │  │
│  │  - Multi-model selection     │  │
│  │  - Side-by-side metrics      │  │
│  │  - Radar chart visualization │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Vulnerability Tracker       │  │
│  │  - Trend analysis            │  │
│  │  - Severity distribution     │  │
│  │  - Remediation tracking      │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
         ↓
    Evaluation Service :8006
```

### SDK Layer

#### Python SDK

**Purpose**: Native Python client for Sentinel AIP services.

**Architecture**:
```python
sentinel_aip/
├── __init__.py          # Package exports
├── client.py            # Main SentinelAIP client
├── base.py              # BaseClient (HTTP handling)
├── exceptions.py        # Custom exception classes
├── rag.py               # RAGClient
├── agents.py            # AgentClient
├── guardrails.py        # GuardrailsClient
├── geospatial.py        # GeospatialClient
├── workflows.py         # WorkflowClient
└── evaluation.py        # EvaluationClient
```

**Key Design Decisions**:
- **Type Hints**: Full type annotations for IDE support
- **Error Handling**: Custom exception hierarchy mapped to HTTP status codes
- **Sync/Async**: Synchronous by default, async support via httpx (optional)
- **Dependencies**: Minimal (requests, pydantic, typing-extensions)
- **Testing**: pytest with comprehensive mocks (>80% coverage)

**Example Usage**:
```python
from sentinel_aip import SentinelAIP

client = SentinelAIP(base_url="http://localhost", api_key="key")

# RAG operations
kb = client.rag.create_knowledge_base(name="Docs")
client.rag.upload_document(kb['kb_id'], "file.pdf")
results = client.rag.search(kb['kb_id'], "query")

# Agent operations
session = client.agents.create_session(agent_type="research")
result = client.agents.execute_agent(
    session_id=session['session_id'],
    task="Research topic"
)

# Guardrails operations
pii = client.guardrails.detect_pii("Email: test@example.com")
safety = client.guardrails.check_safety("Content to check")
```

#### TypeScript SDK

**Purpose**: Type-safe client for Node.js and browsers.

**Architecture**:
```typescript
src/
├── index.ts             # Package exports
├── client.ts            # Main SentinelAIP class
├── base.ts              # BaseClient (Axios wrapper)
├── rag.ts               # RAGClient
├── agents.ts            # AgentClient
├── guardrails.ts        # GuardrailsClient
├── geospatial.ts        # GeospatialClient
├── workflows.ts         # WorkflowClient
└── evaluation.ts        # EvaluationClient
```

**Key Design Decisions**:
- **Full TypeScript**: Complete type definitions for all APIs
- **Dual Format**: ESM and CommonJS via tsup
- **Promise-Based**: All methods return promises
- **Error Handling**: Custom error classes extending Error
- **Dependencies**: Axios for HTTP, minimal footprint
- **Testing**: Jest with ts-jest (>80% coverage)

**Example Usage**:
```typescript
import { SentinelAIP } from '@sentinel-aip/sdk';

const client = new SentinelAIP({ baseUrl: 'http://localhost' });

// RAG operations
const kb = await client.rag.createKnowledgeBase({ name: 'Docs' });
await client.rag.uploadDocument(kb.kb_id, './file.pdf');
const results = await client.rag.search(kb.kb_id, 'query');

// Agent operations
const session = await client.agents.createSession({
  agentType: 'research'
});
const result = await client.agents.executeAgent({
  sessionId: session.session_id,
  task: 'Research topic'
});
```

#### CLI Tool

**Purpose**: Command-line interface for operations and automation.

**Architecture**:
```python
sentinel_cli/
├── main.py              # CLI entry point (click group)
├── config.py            # Configuration management
├── rag.py               # RAG commands
├── agents.py            # Agent commands
├── guardrails.py        # Guardrails commands
├── geospatial.py        # Geospatial commands
├── workflows.py         # Workflow commands
└── evaluation.py        # Evaluation commands
```

**Key Design Decisions**:
- **Framework**: Click for command structure
- **Output**: Rich library for colored, formatted output
- **Configuration**: YAML file at `~/.sentinel-aip/config.yaml`
- **Error Handling**: Graceful errors with helpful messages
- **Scripting**: Exit codes for shell integration

**Example Usage**:
```bash
# Configuration
sentinel config init
sentinel config set base_url http://localhost

# RAG operations
sentinel rag create-kb --name "Docs"
sentinel rag upload --kb-id kb_123 --file doc.pdf
sentinel rag search --kb-id kb_123 --query "search term"

# Guardrails operations
sentinel guardrails detect-pii --text "Email: test@example.com"
sentinel guardrails check-safety --text "Content"

# Evaluation operations
sentinel evaluation list-suites
sentinel evaluation run --suite-id suite_123 --model gpt-4
```

### Backend Services

#### 1. RAG Service (Port 8004)

**Responsibility**: Retrieval Augmented Generation - knowledge base and document search.

**Key Features**:
- Knowledge base CRUD
- Document ingestion with chunking
- Vector search (6 strategies)
- Embedding generation
- Metadata filtering

**Technology Stack**:
- Framework: FastAPI (Python)
- Vector DB: Qdrant
- Embeddings: Hugging Face TEI
- Chunking: LangChain text splitters
- Database: PostgreSQL (metadata)

**API Endpoints**:
```
POST   /knowledge-bases              Create KB
GET    /knowledge-bases              List KBs
GET    /knowledge-bases/{kb_id}      Get KB
DELETE /knowledge-bases/{kb_id}      Delete KB
POST   /knowledge-bases/{kb_id}/documents    Upload document
POST   /knowledge-bases/{kb_id}/search       Search
GET    /knowledge-bases/{kb_id}/documents/{doc_id}/chunks  Get chunks
```

**Data Model**:
```python
class KnowledgeBase:
    kb_id: str
    name: str
    embedding_model: str
    chunk_size: int
    chunk_overlap: int
    created_at: datetime

class Document:
    document_id: str
    kb_id: str
    filename: str
    file_size: int
    chunks: int
    metadata: dict
    uploaded_at: datetime

class Chunk:
    chunk_id: str
    document_id: str
    text: str
    embedding: List[float]
    metadata: dict
    position: int
```

#### 2. Agent Orchestrator (Port 8002)

**Responsibility**: Manage AI agent sessions and execute agent tasks.

**Key Features**:
- Session management
- LLM integration (OpenAI, Anthropic, self-hosted)
- Tool/function calling
- Execution history
- Context management

**Technology Stack**:
- Framework: FastAPI (Python)
- LLM Integration: LangChain
- Database: PostgreSQL (sessions, history)
- Caching: Redis

**API Endpoints**:
```
POST   /sessions                     Create session
GET    /sessions                     List sessions
GET    /sessions/{session_id}        Get session
DELETE /sessions/{session_id}        Delete session
POST   /sessions/{session_id}/execute        Execute agent
GET    /sessions/{session_id}/history        Get execution history
POST   /workflows                    Create workflow
POST   /workflows/{workflow_id}/execute      Execute workflow
```

**Data Model**:
```python
class AgentSession:
    session_id: str
    agent_type: str  # research, analyst, summarizer, etc.
    config: dict     # model, temperature, max_tokens
    status: str      # active, paused, completed
    created_at: datetime

class AgentExecution:
    execution_id: str
    session_id: str
    task: str
    parameters: dict
    result: str
    status: str      # pending, running, completed, failed
    created_at: datetime
    completed_at: datetime
```

#### 3. Guardrails Service (Port 8003)

**Responsibility**: Content safety, PII detection, policy enforcement.

**Key Features**:
- PII detection (EMAIL, PHONE, SSN, etc.)
- PII redaction
- Content safety classification
- Custom guardrail creation
- Preset management

**Technology Stack**:
- Framework: FastAPI (Python)
- NLP: Hugging Face Transformers
- PII Detection: spaCy, regex patterns
- Safety Models: Perspective API, local classifiers
- Database: PostgreSQL

**API Endpoints**:
```
POST   /pii/detect                   Detect PII
POST   /pii/redact                   Redact PII
POST   /safety/check                 Check content safety
POST   /guardrails                   Create guardrail
GET    /guardrails                   List guardrails
POST   /guardrails/execute           Execute guardrail check
POST   /presets                      Create preset
GET    /presets                      List presets
```

**Data Model**:
```python
class PIIEntity:
    type: str        # EMAIL, PHONE, SSN, PERSON, etc.
    value: str
    start: int
    end: int
    confidence: float

class SafetyCheck:
    is_safe: bool
    safety_score: float
    categories: dict  # hate_speech, violence, etc.
    flagged_categories: List[str]
    reason: str

class Guardrail:
    guardrail_id: str
    name: str
    type: str        # pii_filter, content_filter, etc.
    config: dict
    is_active: bool
```

#### 4. Geospatial Service (Port 8005)

**Responsibility**: Signal source localization and geospatial analysis.

**Key Features**:
- TDOA (Time Difference of Arrival)
- FDOA (Frequency Difference of Arrival)
- LOB (Line of Bearing)
- LOS (Line of Sight)
- Distance and bearing calculations

**Technology Stack**:
- Framework: FastAPI (Python)
- Geospatial: PyProj, Shapely
- Math: NumPy, SciPy
- Database: PostgreSQL + PostGIS

**API Endpoints**:
```
POST   /tdoa/analyze                 TDOA analysis
POST   /fdoa/analyze                 FDOA analysis
POST   /lob/analyze                  LOB analysis
POST   /los/analyze                  LOS analysis
POST   /calculate/distance           Calculate distance
POST   /calculate/bearing            Calculate bearing
```

**Data Model**:
```python
class Station:
    id: str
    lat: float
    lng: float
    tdoa: float  # or fdoa, bearing depending on method

class LocationEstimate:
    lat: float
    lng: float
    accuracy: float
    method: str
    confidence: float
```

#### 5. Workflows Service (Port 8005)

**Responsibility**: Multi-step workflow orchestration.

**Key Features**:
- Workflow definition (nodes + edges)
- Workflow execution
- Status monitoring
- Template management

**Technology Stack**:
- Framework: FastAPI (Python)
- Orchestration: Temporal
- Database: PostgreSQL

**API Endpoints**:
```
POST   /workflows                    Create workflow
GET    /workflows                    List workflows
POST   /workflows/{workflow_id}/execute      Execute
GET    /executions/{run_id}/status   Get status
GET    /templates                    List templates
```

#### 6. Evaluation Service (Port 8006)

**Responsibility**: Model testing, red teaming, vulnerability assessment.

**Key Features**:
- Test suite management
- Red team scenario creation
- Model evaluation execution
- Vulnerability tracking
- Model comparison

**Technology Stack**:
- Framework: FastAPI (Python)
- Evaluation: Custom framework
- Database: PostgreSQL

**API Endpoints**:
```
POST   /test-suites                  Create test suite
GET    /test-suites                  List test suites
POST   /evaluations/run              Run evaluation
GET    /evaluations/{result_id}      Get results
POST   /red-team/scenarios           Create scenario
POST   /red-team/attack              Run attack
GET    /vulnerabilities              List vulnerabilities
POST   /compare                      Compare models
```

---

## Data Architecture

### Database Strategy

**PostgreSQL (Primary Metadata Store)**:
- User accounts and permissions
- Knowledge base metadata
- Agent sessions and executions
- Guardrail configurations
- Test suites and evaluation results
- Geospatial calculations (with PostGIS)

**Qdrant (Vector Database)**:
- Document embeddings
- Chunk vectors
- Similarity search
- Metadata filtering

**Neo4j (Knowledge Graph)**:
- Entity relationships
- Ontology graphs
- Complex relationship queries

**MinIO (Object Storage)**:
- Original documents
- Audit logs (WORM)
- Model artifacts
- Large files

**Redis (Cache)**:
- Session data
- Rate limiting
- Temporary data

### Data Flow

**Document Ingestion Flow**:
```
1. User uploads document via RAG Studio
2. Frontend sends to RAG Service API
3. RAG Service stores file in MinIO
4. Document chunked using LangChain
5. Chunks embedded via TEI
6. Vectors stored in Qdrant
7. Metadata stored in PostgreSQL
8. Event published to NATS (document.uploaded)
```

**Search Flow**:
```
1. User enters query in RAG Studio
2. Frontend sends to RAG Service API
3. Query embedded via TEI
4. Vector search in Qdrant
5. Results enriched with metadata from PostgreSQL
6. Results returned to frontend
7. Search logged for analytics
```

**Agent Execution Flow**:
```
1. User submits task in Agent Studio
2. Frontend creates session via Agent Orchestrator
3. Task submitted for execution
4. Agent Orchestrator calls LLM (vLLM or external)
5. Tool calls executed if needed
6. Results stored in PostgreSQL
7. Event published to NATS (execution.completed)
8. Frontend receives result via SSE
```

---

## Integration Patterns

### 1. Service-to-Service Communication

**Synchronous (REST)**:
- Used for: Request-response operations
- Example: RAG Service → Embeddings Service
- Pattern: HTTP/REST with retries

**Asynchronous (Events)**:
- Used for: Fire-and-forget, notifications
- Example: Document uploaded → Index in search
- Pattern: Publish to NATS, subscribe in consumer

### 2. Frontend-to-Backend Communication

**REST APIs**:
- Primary method for CRUD operations
- JSON request/response
- Bearer token authentication

**Server-Sent Events (SSE)**:
- Used for: Real-time updates
- Example: Agent execution progress
- One-way server → client

**WebSockets** (Future):
- Used for: Bi-directional real-time
- Example: Collaborative editing

### 3. SDK Integration Patterns

**Python SDK Example**:
```python
from sentinel_aip import SentinelAIP
from sentinel_aip.exceptions import APIError, RateLimitError

client = SentinelAIP()

try:
    result = client.rag.search("kb_123", "query")
except RateLimitError:
    # Backoff and retry
    time.sleep(2)
    result = client.rag.search("kb_123", "query")
except APIError as e:
    logger.error(f"API error: {e}")
```

**TypeScript SDK Example**:
```typescript
import { SentinelAIP, RateLimitError } from '@sentinel-aip/sdk';

const client = new SentinelAIP();

try {
  const result = await client.rag.search('kb_123', 'query');
} catch (error) {
  if (error instanceof RateLimitError) {
    await new Promise(r => setTimeout(r, 2000));
    const result = await client.rag.search('kb_123', 'query');
  } else {
    console.error('API error:', error);
  }
}
```

### 4. Event-Driven Patterns

**Event Types**:
- `document.uploaded` - New document added
- `kb.created` - Knowledge base created
- `execution.started` - Agent execution started
- `execution.completed` - Agent execution finished
- `violation.detected` - Guardrail violation
- `evaluation.completed` - Test suite finished

**Event Schema**:
```json
{
  "event_type": "document.uploaded",
  "event_id": "evt_123",
  "timestamp": "2025-11-13T12:00:00Z",
  "service": "rag-service",
  "data": {
    "kb_id": "kb_123",
    "document_id": "doc_456",
    "filename": "report.pdf",
    "chunks": 42
  },
  "metadata": {
    "user_id": "user_789",
    "trace_id": "trace_abc"
  }
}
```

---

## Security Architecture

### Authentication

**Keycloak Integration**:
- OIDC/SAML provider
- Single Sign-On (SSO)
- Multi-factor authentication (MFA)
- User federation (LDAP, AD)

**Token Flow**:
```
1. User logs in to Keycloak
2. Keycloak issues JWT token
3. Frontend stores token (secure HTTP-only cookie)
4. Frontend includes token in API requests (Bearer)
5. API Gateway validates token
6. Request forwarded to service with user context
```

### Authorization

**ABAC (Attribute-Based Access Control)**:
- Policy engine: Open Policy Agent (OPA)
- Policies defined in Rego
- Attributes: user role, resource type, operation, context

**Example Policy**:
```rego
package sentinel.authz

allow {
    input.method == "GET"
    input.path[0] == "knowledge-bases"
    input.user.role == "viewer"
}

allow {
    input.method == "POST"
    input.path[0] == "knowledge-bases"
    input.user.role == "editor"
}

allow {
    input.method == "DELETE"
    input.path[0] == "knowledge-bases"
    input.user.role == "admin"
}
```

### Network Security

**Service Mesh (Linkerd)**:
- Automatic mTLS for all service-to-service communication
- SPIFFE/SPIRE for workload identity
- Traffic encryption in transit
- Service-to-service authorization

**Network Policies**:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: rag-service-policy
spec:
  podSelector:
    matchLabels:
      app: rag-service
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: api-gateway
    ports:
    - protocol: TCP
      port: 8004
```

### Data Security

**Encryption at Rest**:
- PostgreSQL: Transparent Data Encryption (TDE)
- MinIO: Server-side encryption (SSE)
- Qdrant: Encrypted volumes

**Encryption in Transit**:
- All HTTP traffic over TLS 1.3
- mTLS between services
- Certificate management via cert-manager

**PII Protection**:
- Automatic PII detection on ingestion
- Configurable redaction policies
- Audit trail for PII access

**Secrets Management**:
- Vault for secret storage
- Dynamic secrets with TTL
- Automatic rotation
- Kubernetes integration via CSI driver

---

## Scalability & Performance

### Horizontal Scaling

**Stateless Services**:
- All backend services are stateless
- Scale with Kubernetes HPA (Horizontal Pod Autoscaler)
- Target metrics: CPU, memory, request rate

**Autoscaling Configuration**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: rag-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: rag-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

### Caching Strategy

**Multi-Layer Caching**:

1. **Browser Cache**: Static assets, API responses (Cache-Control headers)
2. **CDN Cache**: Frontend bundles, images
3. **Redis Cache**: Session data, rate limits, hot data
4. **Application Cache**: In-memory LRU caches

**Cache Invalidation**:
- Event-driven: Invalidate on update events
- TTL-based: Expire after time period
- Manual: API endpoint for cache clear

### Database Optimization

**PostgreSQL**:
- Connection pooling (PgBouncer)
- Read replicas for analytics
- Partitioning for large tables (executions, logs)
- Indexes on query patterns

**Qdrant**:
- Sharding for large vector collections
- HNSW index for fast similarity search
- Quantization for reduced memory

### Performance Targets

| Operation | P50 | P95 | P99 |
|-----------|-----|-----|-----|
| RAG Search | 300ms | 800ms | 1.5s |
| Agent Execution (no tools) | 2s | 4s | 8s |
| PII Detection | 100ms | 250ms | 500ms |
| Geospatial Analysis | 150ms | 400ms | 800ms |

---

## Deployment Architecture

### Kubernetes Deployment

**Namespaces**:
- `sentinel-system`: Core services (postgres, redis, nats)
- `sentinel-backend`: Backend services
- `sentinel-frontend`: Frontend applications
- `sentinel-ai`: AI/ML runtime (vLLM, TEI)
- `sentinel-monitoring`: Observability stack

**Resource Requests/Limits**:
```yaml
resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "500m"
```

**Deployment Strategy**:
- Rolling updates for zero downtime
- Blue-green for major versions
- Canary for gradual rollout

### Multi-Environment Strategy

**Environments**:
- **Development**: Local K3s, mock services
- **Staging**: Cloud Kubernetes, production-like
- **Production**: Multi-AZ Kubernetes, full redundancy
- **Air-Gapped**: Disconnected K3s, offline bundles

**Configuration Management**:
- Helm charts for templating
- Kustomize for environment-specific overrides
- External secrets via Vault
- ConfigMaps for non-sensitive config

---

## Technology Decisions

### Why Next.js for Frontend?

**Pros**:
- Server-side rendering (SSR) for performance
- App Router for advanced routing
- Built-in API routes
- Excellent TypeScript support
- Large ecosystem

**Alternatives Considered**:
- Create React App (less features)
- Vue.js (smaller ecosystem)
- Angular (steeper learning curve)

### Why FastAPI for Backend?

**Pros**:
- High performance (Starlette + Pydantic)
- Automatic OpenAPI generation
- Native async support
- Type hints for validation
- Easy to learn

**Alternatives Considered**:
- Flask (no async, no auto-docs)
- Django (too monolithic)
- Node.js Express (different language)

### Why PostgreSQL?

**Pros**:
- ACID compliance
- Rich query language (SQL)
- PostGIS for geospatial
- Mature ecosystem
- Excellent performance

**Alternatives Considered**:
- MySQL (weaker JSON support)
- MongoDB (eventual consistency)
- CockroachDB (more complex)

### Why Qdrant for Vectors?

**Pros**:
- Fast HNSW search
- Metadata filtering
- Easy to operate
- Open source
- Active development

**Alternatives Considered**:
- Milvus (more complex)
- Pinecone (cloud-only)
- Weaviate (different approach)

### Why NATS + Kafka?

**NATS for Control Plane**:
- Lightweight (< 1KB messages)
- Low latency
- Built-in JetStream for persistence

**Kafka for Data Plane**:
- High throughput (documents, vectors)
- Durable log
- Ecosystem (Kafka Connect, ksqlDB)

---

## Observability & Monitoring

### OpenTelemetry Integration

All services instrumented with OpenTelemetry for:
- **Distributed Tracing**: Request flows across services
- **Metrics**: Performance and business metrics
- **Logs**: Structured JSON logs

### Metrics

**Service Metrics**:
- `http_requests_total` - Request count
- `http_request_duration_seconds` - Latency
- `http_requests_errors_total` - Error count

**Business Metrics**:
- `kb_documents_total` - Documents in KBs
- `searches_total` - Search operations
- `agent_executions_total` - Agent runs
- `guardrail_violations_total` - Violations detected

### Alerts

**Critical Alerts**:
- Service down (5xx errors > 10% for 5min)
- High latency (P95 > 2s for 10min)
- Database connection pool exhausted

**Warning Alerts**:
- Disk usage > 80%
- Memory usage > 85%
- API rate limit approaching

---

## Conclusion

Sentinel AIP's architecture balances enterprise requirements (security, scalability, observability) with developer experience (comprehensive SDKs, testing, documentation). The microservices design enables independent scaling and deployment while maintaining strong service contracts through OpenAPI specifications.

The system is production-ready with:
- ✅ 6 complete frontend applications
- ✅ 8 backend microservices
- ✅ Complete SDK suite (Python, TypeScript, CLI)
- ✅ Comprehensive testing (>80% coverage)
- ✅ Production-grade security (Zero Trust)
- ✅ Full observability (OpenTelemetry)
- ✅ Multi-deployment support

**Next Steps**:
1. Deploy to staging environment
2. Run performance benchmarks
3. Security penetration testing
4. Load testing with production-like traffic
5. Disaster recovery drills

---

**Document Maintained By**: Platform Architecture Team
**Review Cycle**: Quarterly
**Last Review**: November 13, 2025


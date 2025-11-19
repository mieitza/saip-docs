# Advanced RAG Architecture for Sentinel AIP

## Overview

Sentinel AIP implements multiple RAG (Retrieval Augmented Generation) strategies to support different operational scenarios, from simple semantic search to complex multi-hop reasoning with knowledge graphs.

## RAG Strategy Matrix

| Strategy | Use Case | Latency | Accuracy | Complexity |
|----------|----------|---------|----------|------------|
| **Basic Vector** | Simple Q&A, document search | Low (< 500ms) | Medium | Low |
| **Hybrid Search** | Mixed keyword + semantic | Low (< 800ms) | Medium-High | Low |
| **Re-ranking** | Precision-critical queries | Medium (< 1.5s) | High | Medium |
| **Agentic RAG** | Multi-step reasoning, planning | High (2-10s) | Very High | High |
| **Knowledge Graph** | Relationship queries, reasoning | Medium (< 2s) | Very High | High |
| **Fusion RAG** | All strategies combined | High (3-15s) | Highest | Very High |

---

## 1. Basic Vector RAG (Baseline)

### Architecture
```
Query → Embed → Vector Search (Qdrant) → Top-K → LLM → Response
```

### Components
- **Embedder**: TEI (bge-large-en-v1.5, 1024 dims)
- **Vector Store**: Qdrant
- **Retrieval**: Cosine similarity, top-k=10
- **Re-ranking**: None

### Configuration
```yaml
strategy: basic_vector
embedder:
  model: BAAI/bge-large-en-v1.5
  dimensions: 1024
vector_store:
  type: qdrant
  collection: documents
  top_k: 10
  score_threshold: 0.7
```

### API Example
```python
POST /v1/rag/retrieve
{
  "query": "What is the status of Project Phoenix?",
  "strategy": "basic_vector",
  "top_k": 10
}
```

---

## 2. Hybrid Search RAG

### Architecture
```
Query → [Vector Search + Keyword Search] → Merge & Dedupe → Top-K → LLM
```

### Components
- **Vector Search**: Qdrant (semantic similarity)
- **Keyword Search**: Elasticsearch or Qdrant payload index (BM25)
- **Fusion**: Reciprocal Rank Fusion (RRF) or Relative Score Fusion (RSF)

### Fusion Algorithms

**Reciprocal Rank Fusion (RRF)**
```
score(doc) = Σ 1 / (k + rank_i(doc))
where rank_i = rank in result set i, k = 60 (default)
```

**Relative Score Fusion (RSF)**
```
score(doc) = Σ (score_i(doc) / max_score_i) * weight_i
```

### Configuration
```yaml
strategy: hybrid
vector_search:
  weight: 0.7
  top_k: 20
keyword_search:
  weight: 0.3
  top_k: 20
  analyzer: english
fusion:
  method: rrf  # or rsf
  k: 60
final_top_k: 10
```

### Implementation Highlights
- Parallel execution of vector and keyword searches
- Deduplication by document ID
- Configurable weights per search type
- Support for multi-field keyword search (title, content, metadata)

---

## 3. Re-ranking RAG

### Architecture
```
Query → Vector Search → Top-K (50-100) → Reranker → Top-N (5-10) → LLM
```

### Components
- **Stage 1: Retrieval**: Fast vector search (50-100 candidates)
- **Stage 2: Re-ranking**: Cross-encoder model (bge-reranker-large)
- **Stage 3: Selection**: Top-N most relevant (5-10)

### Re-ranker Models

| Model | Params | Latency | Accuracy |
|-------|--------|---------|----------|
| `bge-reranker-base` | 278M | ~50ms/doc | High |
| `bge-reranker-large` | 560M | ~100ms/doc | Very High |
| `cross-encoder/ms-marco-MiniLM-L-6-v2` | 22M | ~20ms/doc | Medium |

### Two-Stage Retrieval
1. **Fast retrieval**: Get 50-100 candidates via vector search (< 200ms)
2. **Precision re-ranking**: Score all candidates with cross-encoder (< 1s for 50 docs)
3. **Top-N selection**: Return only the 5-10 most relevant

### Configuration
```yaml
strategy: reranking
retrieval:
  method: vector  # or hybrid
  top_k: 50
reranker:
  model: BAAI/bge-reranker-large
  endpoint: http://tei-reranker:8080
  batch_size: 16
  score_threshold: 0.5
final_top_k: 5
```

### API Example
```python
POST /v1/rag/retrieve
{
  "query": "Find all incidents related to network outages in Q4 2024",
  "strategy": "reranking",
  "retrieval_k": 50,
  "rerank_k": 5
}
```

### Performance Optimization
- Batch reranking requests (16 docs/batch)
- Parallel reranking for large candidate sets
- Cache reranker model in GPU memory
- Use quantized reranker for edge deployments

---

## 4. Agentic RAG

### Architecture
```
Query → Agent (LLM) → [Plan] → Multi-Step Retrieval → [Synthesize] → Response
```

### Agent Loop
```
1. PLAN: Decompose query into sub-queries
2. RETRIEVE: Execute retrievals in parallel/sequential
3. REASON: Analyze retrieved content
4. ITERATE: Refine query if needed (max 3 iterations)
5. SYNTHESIZE: Generate final answer
```

### Use Cases
- **Multi-hop reasoning**: "Who is the CEO of the company that acquired Anthropic?"
- **Temporal queries**: "What changed between Q1 and Q2 reports?"
- **Comparative analysis**: "Compare the security posture of AWS vs Azure"
- **Complex planning**: "What are the prerequisites for deploying to production?"

### Agent Actions

| Action | Description | Example |
|--------|-------------|---------|
| `retrieve` | Semantic retrieval | "Find documents about X" |
| `filter` | Apply filters (date, source, classification) | "Only documents after 2024-01-01" |
| `expand` | Query expansion with synonyms | "Expand 'incident' to include 'outage', 'failure'" |
| `traverse` | Follow relationships in knowledge graph | "Find related entities" |
| `summarize` | Summarize intermediate results | "Summarize findings from step 1" |
| `verify` | Cross-check information | "Verify claim against source" |

### Configuration
```yaml
strategy: agentic
agent:
  model: llama-3-70b  # or gpt-4
  max_iterations: 3
  tools:
    - retrieve
    - filter
    - expand
    - traverse
    - summarize
  planning_prompt: |
    You are a research agent. Decompose the query into sub-tasks.
    Available tools: {tools}
    Query: {query}
    Plan:
retrieval:
  method: hybrid
  top_k: 20
reasoning:
  enable_chain_of_thought: true
  verify_sources: true
```

### Example Flow

**Query**: "What security vulnerabilities were discovered in our infrastructure after the Q3 audit, and what was done to mitigate them?"

**Agent Plan**:
```
Step 1: Retrieve Q3 audit report
Step 2: Extract vulnerability findings
Step 3: For each vulnerability, retrieve mitigation actions
Step 4: Verify timeline of mitigations
Step 5: Synthesize comprehensive answer
```

**Agent Execution**:
```python
# Step 1
audit_docs = retrieve(query="Q3 security audit", filters={"doc_type": "audit"})

# Step 2
vulnerabilities = extract_entities(audit_docs, entity_type="vulnerability")

# Step 3
mitigations = []
for vuln in vulnerabilities:
    mit_docs = retrieve(
        query=f"mitigation for {vuln.id}",
        filters={"related_to": vuln.id}
    )
    mitigations.extend(mit_docs)

# Step 4
timeline = build_timeline(mitigations)

# Step 5
answer = synthesize(vulnerabilities, mitigations, timeline)
```

### Observability
- Trace each agent step with OpenTelemetry
- Log intermediate results for debugging
- Track token usage per step
- Monitor iteration counts and convergence

---

## 5. Knowledge Graph RAG

### Architecture
```
Query → Entity Extraction → Graph Traversal → Subgraph → Vector Search → LLM
```

### Knowledge Graph Schema (Neo4j)

**Nodes**:
- `Document`: Original documents
- `Entity`: Extracted entities (Person, Organization, Location, Event, Concept)
- `Chunk`: Document chunks with embeddings

**Relationships**:
- `CONTAINS`: Document → Chunk
- `MENTIONS`: Chunk → Entity
- `RELATES_TO`: Entity → Entity
- `OCCURS_IN`: Event → Location
- `WORKS_FOR`: Person → Organization
- `CAUSES`: Event → Event
- `MITIGATES`: Action → Vulnerability

### Retrieval Strategies

#### 5.1 Entity-Centric Retrieval
```cypher
// Find documents mentioning related entities
MATCH (e:Entity {name: $entity_name})
MATCH (e)-[:RELATES_TO*1..2]-(related:Entity)
MATCH (chunk:Chunk)-[:MENTIONS]->(related)
RETURN chunk, related
ORDER BY chunk.relevance DESC
LIMIT 10
```

#### 5.2 Path-Based Retrieval
```cypher
// Find connection between two entities
MATCH path = (e1:Entity {name: $entity1})-[:RELATES_TO*1..3]-(e2:Entity {name: $entity2})
MATCH (chunk:Chunk)-[:MENTIONS]->(n)
WHERE n IN nodes(path)
RETURN chunk, path
```

#### 5.3 Community Detection
```cypher
// Find documents in same community
CALL gds.louvain.stream('entity-graph')
YIELD nodeId, communityId
WHERE communityId = $target_community
MATCH (e)-[:MENTIONED_IN]->(chunk:Chunk)
RETURN chunk
```

### Hybrid Graph + Vector Retrieval

**Step 1**: Extract entities from query
```python
query = "What incidents involved John Smith at AWS in 2024?"
entities = extract_entities(query)
# → ["John Smith" (Person), "AWS" (Organization), "2024" (Date)]
```

**Step 2**: Traverse graph to find related entities
```cypher
MATCH (p:Person {name: "John Smith"})-[:WORKS_FOR]->(o:Organization {name: "AWS"})
MATCH (p)-[:INVOLVED_IN]->(i:Incident)
WHERE i.date >= date("2024-01-01")
RETURN i, p, o
```

**Step 3**: Get document chunks for subgraph
```python
incident_ids = [incident.id for incident in graph_results]
chunks = get_chunks_for_entities(incident_ids)
```

**Step 4**: Augment with vector search
```python
vector_results = vector_search(query, top_k=20)
combined = merge_results(graph_results, vector_results)
```

**Step 5**: Re-rank combined results
```python
final_results = rerank(query, combined, top_k=10)
```

### Configuration
```yaml
strategy: knowledge_graph
graph:
  type: neo4j
  uri: bolt://neo4j:7687
  database: sentinel-kg
entity_extraction:
  model: dslim/bert-base-NER
  entity_types:
    - PERSON
    - ORG
    - LOC
    - DATE
    - EVENT
    - VULNERABILITY
traversal:
  max_depth: 3
  relationship_types:
    - RELATES_TO
    - WORKS_FOR
    - CAUSES
    - MITIGATES
hybrid:
  enable: true
  graph_weight: 0.6
  vector_weight: 0.4
reranking:
  enable: true
  model: bge-reranker-large
```

### Graph Construction Pipeline

```python
# 1. Ingest document
doc = Document(id="DOC-001", content="...")

# 2. Chunk document
chunks = chunk_document(doc, strategy="semantic", size=512)

# 3. Extract entities from each chunk
for chunk in chunks:
    entities = extract_entities(chunk.content)
    for entity in entities:
        # Create entity node if not exists
        graph.create_node(label=entity.type, properties={"name": entity.text})
        # Create relationship
        graph.create_relationship(chunk, entity, "MENTIONS")

# 4. Link entities (co-occurrence, semantic similarity)
for e1, e2 in entity_pairs:
    if should_link(e1, e2):
        graph.create_relationship(e1, e2, "RELATES_TO", weight=similarity(e1, e2))

# 5. Embed chunks and store in vector DB
embeddings = embed_chunks(chunks)
vector_store.upsert(chunks, embeddings)
```

---

## 6. Fusion RAG (Advanced)

### Architecture
```
Query → [Basic + Hybrid + Rerank + Agentic + KG] → Ensemble → LLM
```

### Ensemble Strategy

**Parallel Execution**:
```python
results = await asyncio.gather(
    basic_vector_search(query),
    hybrid_search(query),
    reranking_search(query),
    agentic_search(query),
    knowledge_graph_search(query),
)
```

**Fusion Methods**:
1. **Reciprocal Rank Fusion (RRF)**: Combine rankings from all strategies
2. **Score Aggregation**: Weighted sum of normalized scores
3. **Voting**: Majority vote for top-K documents
4. **LLM Judging**: Use LLM to select best results

### Configuration
```yaml
strategy: fusion
strategies:
  - name: basic_vector
    weight: 0.2
    enabled: true
  - name: hybrid
    weight: 0.2
    enabled: true
  - name: reranking
    weight: 0.3
    enabled: true
  - name: agentic
    weight: 0.15
    enabled: true
  - name: knowledge_graph
    weight: 0.15
    enabled: true
fusion:
  method: rrf  # or score_aggregation, voting, llm_judge
  final_top_k: 10
timeout: 15s  # Max time for all strategies
```

### Use Cases
- **High-stakes decisions**: Compliance, legal, safety-critical
- **Complex intelligence analysis**: Multi-source fusion, contradiction detection
- **Research**: Comprehensive literature review
- **Investigation**: Fraud detection, incident root cause analysis

---

## Comparison & Selection Guide

### When to Use Each Strategy

| Scenario | Recommended Strategy | Rationale |
|----------|---------------------|-----------|
| Simple FAQ, knowledge base lookup | Basic Vector | Fast, sufficient for well-structured content |
| Mixed technical/natural language queries | Hybrid Search | Combines keyword precision with semantic understanding |
| High-precision requirements (legal, medical) | Re-ranking | Two-stage ensures highest quality results |
| Multi-step reasoning, complex queries | Agentic RAG | Breaks down complex queries, iterative refinement |
| Entity relationships, graph queries | Knowledge Graph | Leverages structured relationships |
| Mission-critical, zero-tolerance for errors | Fusion RAG | Ensemble approach maximizes recall and precision |

### Performance Characteristics

```
Latency vs Accuracy Trade-off:

Basic Vector    ←→  Hybrid  ←→  Reranking  ←→  Agentic  ←→  KG  ←→  Fusion
(Fast, Good)        (Fast+)     (Med, High)    (Slow, Very High)    (Slowest, Best)

│────────────────────────────────────────────────────────────────│
0ms              500ms         1.5s           5s                15s
```

### Cost Characteristics

| Strategy | Vector DB Queries | LLM Calls | Reranker Calls | Graph Queries |
|----------|-------------------|-----------|----------------|---------------|
| Basic | 1 | 1 | 0 | 0 |
| Hybrid | 2 | 1 | 0 | 0 |
| Re-ranking | 1 | 1 | 1 (50 docs) | 0 |
| Agentic | 3-10 | 3-5 | 0-3 | 0 |
| KG | 2-5 | 1 | 1 | 2-5 |
| Fusion | 5-10 | 2-3 | 2-3 | 2-5 |

---

## Implementation Architecture

### Service Structure

```
services/rag/
├── app/
│   ├── main.py                    # FastAPI app
│   ├── config.py                  # Configuration
│   ├── strategies/                # RAG strategy implementations
│   │   ├── base.py                # Base strategy interface
│   │   ├── basic_vector.py        # Basic vector search
│   │   ├── hybrid.py              # Hybrid search
│   │   ├── reranking.py           # Re-ranking RAG
│   │   ├── agentic.py             # Agentic RAG
│   │   ├── knowledge_graph.py     # Knowledge graph RAG
│   │   └── fusion.py              # Fusion RAG
│   ├── stores/                    # Storage adapters
│   │   ├── qdrant.py              # Qdrant vector store
│   │   ├── neo4j.py               # Neo4j graph store
│   │   └── postgres.py            # PostgreSQL metadata
│   ├── embedders/                 # Embedding services
│   │   ├── tei.py                 # TEI client
│   │   └── openai.py              # OpenAI embeddings
│   ├── rerankers/                 # Re-ranking services
│   │   ├── tei_reranker.py        # TEI reranker client
│   │   └── cross_encoder.py       # Local cross-encoder
│   ├── extractors/                # Entity extraction
│   │   ├── ner.py                 # Named entity recognition
│   │   └── relation.py            # Relationship extraction
│   └── routers/
│       ├── retrieve.py            # Retrieval endpoints
│       ├── ingest.py              # Document ingestion
│       └── graph.py               # Graph operations
├── tests/
├── Dockerfile
├── requirements.txt
└── README.md
```

### API Endpoints

```
# Retrieval
POST   /v1/rag/retrieve              # Execute retrieval strategy
POST   /v1/rag/retrieve/batch        # Batch retrieval

# Ingestion
POST   /v1/rag/ingest                # Ingest document
POST   /v1/rag/ingest/batch          # Batch ingest
DELETE /v1/rag/documents/{id}        # Delete document

# Knowledge Graph
POST   /v1/rag/graph/query           # Cypher query
POST   /v1/rag/graph/traverse        # Graph traversal
GET    /v1/rag/graph/entities/{id}   # Get entity + neighbors

# Management
GET    /v1/rag/strategies            # List available strategies
GET    /v1/rag/collections           # List collections
GET    /v1/rag/stats                 # Retrieval statistics
```

---

## Deployment

### Kubernetes Services Required

```yaml
# Qdrant (vector store)
- qdrant:
    replicas: 3
    storage: 100Gi

# Neo4j (knowledge graph)
- neo4j:
    replicas: 3
    storage: 50Gi

# TEI Embeddings
- tei-embeddings:
    replicas: 3
    model: BAAI/bge-large-en-v1.5

# TEI Reranker
- tei-reranker:
    replicas: 2
    model: BAAI/bge-reranker-large

# RAG Service
- rag-service:
    replicas: 5
    cpu: 4
    memory: 8Gi
```

### Helm Values Example

```yaml
rag:
  replicaCount: 5
  strategies:
    basic_vector: true
    hybrid: true
    reranking: true
    agentic: true
    knowledge_graph: true
    fusion: true

  qdrant:
    endpoint: http://qdrant:6333

  neo4j:
    uri: bolt://neo4j:7687

  embedder:
    endpoint: http://tei-embeddings:8080

  reranker:
    endpoint: http://tei-reranker:8080

  model_gateway:
    endpoint: http://model-gateway:8000
```

---

## Observability

### Metrics

```
# Retrieval metrics
rag_retrieve_duration_seconds{strategy, collection}
rag_retrieve_documents_returned{strategy}
rag_retrieve_errors_total{strategy, error_type}

# Reranking metrics
rag_rerank_duration_seconds{model}
rag_rerank_documents_processed{model}

# Graph metrics
rag_graph_query_duration_seconds{query_type}
rag_graph_traversal_depth{strategy}

# Agentic metrics
rag_agent_iterations{query_type}
rag_agent_tools_used{tool_name}
```

### Traces

Every retrieval is traced end-to-end:
```
rag.retrieve (2.3s)
├─ embedder.embed (150ms)
├─ qdrant.search (300ms)
├─ reranker.rerank (800ms)
│  ├─ batch_0 (400ms, 25 docs)
│  └─ batch_1 (400ms, 25 docs)
└─ response.format (50ms)
```

---

## Next Steps

1. Implement base RAG service with basic vector search
2. Add hybrid search with RRF fusion
3. Integrate TEI reranker for re-ranking RAG
4. Build agentic RAG with Temporal orchestration
5. Implement knowledge graph RAG with Neo4j
6. Create fusion RAG with ensemble logic
7. Deploy and benchmark all strategies

---

**This architecture provides enterprise-grade RAG capabilities that rival or exceed proprietary solutions, with the flexibility to deploy on-premises or in air-gapped environments.**

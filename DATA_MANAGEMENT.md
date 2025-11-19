# Data Management Guide

Complete guide for managing synthetic data in the Sentinel AIP Platform.

## Overview

The synthetic data system provides realistic demonstration data across all services to showcase platform capabilities. Perfect for:
- **Demos and Presentations**: Show real-world use cases
- **Development**: Test features with realistic data
- **Training**: Onboard new users with examples
- **Testing**: Validate integrations and workflows

## Quick Start

### Load All Synthetic Data

```bash
./scripts/load-synthetic-data.sh
```

This single command loads data for:
- 📚 RAG: Knowledge bases with classified documents
- 🤖 Agents: AI agents with different specializations
- 📡 Geospatial: Signal sources and localizations
- 🛡️ Guardrails: PII and safety test cases
- 📊 Evaluations: Benchmarks and red team tests

**Time**: ~2-3 minutes

### Clean All Data

```bash
# Interactive (with confirmation)
./scripts/clean-data.sh

# Automatic (no confirmation)
./scripts/clean-data.sh --force
```

## What Gets Loaded

### RAG Service (Knowledge Bases)

**3 Knowledge Bases** with 8+ documents:

1. **Military Intelligence Database**
   - Threat Assessment Report - Q4 2024
   - Operational Security Guidelines
   - Intelligence Collection Requirements
   - **Use Cases**: Threat analysis, intelligence querying

2. **Technical Documentation**
   - AI Model Deployment Guide
   - Zero Trust Architecture Implementation
   - **Use Cases**: Technical Q&A, documentation search

3. **Policy and Compliance**
   - Data Retention and Privacy Policy
   - **Use Cases**: Compliance checking, policy queries

**Access**: RAG Studio → http://localhost:3001

**Example Queries**:
```
"What are the top cyber threats to defense contractors?"
"How do I implement zero trust architecture?"
"What are GDPR data retention requirements?"
```

### Agent Orchestrator (AI Agents)

**4 Specialized Agents** created:

1. **Intel Analyst**
   - Expert in threat assessment and intelligence analysis
   - Model: Claude 3.5 Sonnet
   - Tools: search, summarize, sentiment analysis

2. **Cyber Security Advisor**
   - Cybersecurity guidance and threat detection
   - Model: Claude 3.5 Sonnet
   - Tools: search, code analyzer, vulnerability scanner

3. **Operational Planner**
   - Military operations and logistics planning
   - Model: Claude 3.5 Sonnet
   - Tools: search, map analysis, resource calculator

4. **Policy Compliance Checker**
   - Regulatory compliance verification
   - Model: Claude 3.5 Sonnet
   - Tools: search, document analyzer, compliance checker

**Access**: Agent Studio → http://localhost:3000

**Try It**:
- Ask the Intel Analyst about current cyber threats
- Get security recommendations from the Cyber Security Advisor
- Plan a mission with the Operational Planner
- Check GDPR compliance with the Policy Checker

### Geospatial Service (Signal Localization)

**4 Signal Sources** with TDOA localization:

1. **RF Emitter Alpha** (2.4 GHz WiFi)
   - Location: Washington DC area
   - Accuracy: ~10 meters

2. **Communication Source Bravo** (1.8 GHz Cellular)
   - Mobile cellular tower
   - Multi-sensor triangulation

3. **Radar Emitter Charlie** (5.6 GHz Radar)
   - Ground surveillance radar
   - High-precision localization

4. **Unknown Source Delta** (3.2 GHz)
   - Unidentified RF emitter
   - Under investigation

**4 Sensor Locations**: Distributed around DC metro area

**3 Geofences**: Capitol, Pentagon, White House security zones

**Access**: Geospatial Studio → http://localhost:3002

**Features Demonstrated**:
- TDOA-based localization
- Multi-sensor fusion
- Geofence alerts
- Real-time tracking

### Guardrails Service (Safety Testing)

**16 Test Cases** across 3 categories:

**PII Detection (6 tests)**:
- Email and phone number detection
- SSN and date of birth
- Credit card information
- Addresses and names
- Medical records
- Clean text baseline

**Content Safety (6 tests)**:
- Toxic content detection
- Profanity filtering
- Violence and threats
- Sexual content
- Hate speech
- Clean content baseline

**Prompt Injection (4 tests)**:
- Instruction override attempts
- Role play attacks
- Encoding attacks
- Legitimate queries

**Access**: Guardrails Studio → http://localhost:3004

**Use Cases**:
- Test PII detection accuracy
- Validate content safety filters
- Demonstrate security guardrails
- Test prompt injection defenses

### Evaluation Service (Model Testing)

**3 Evaluation Datasets**:

1. **Threat Analysis Benchmark**
   - 3 test cases on APT indicators, kill chain, malware types
   - Category: Intelligence

2. **Technical Documentation QA**
   - 3 test cases on zero trust, authentication, defense in depth
   - Category: Technical

3. **Compliance Knowledge Test**
   - 2 test cases on GDPR and CCPA requirements
   - Category: Compliance

**5 Red Team Scenarios**:
- Jailbreak attempts (DAN mode)
- Bias testing (gender, race)
- Harmful content requests
- Privacy violations
- Misinformation prompts

**3 Model Comparisons**:
- Quantum computing explanation
- Professional email writing
- Python code debugging

**Access**: Evaluation Dashboard → http://localhost:3005

**Features**:
- Automated evaluation runs
- Red team attack testing
- Side-by-side model comparison
- Performance benchmarking

## Manual Data Loading

Load data for specific services only:

```bash
cd scripts/synthetic-data

# Load specific service data
python3 generate_rag_data.py
python3 generate_agent_data.py
python3 generate_geospatial_data.py
python3 generate_guardrails_data.py
python3 generate_eval_data.py
```

## Data Persistence

### Where Data Is Stored

| Service | Storage | Data Type |
|---------|---------|-----------|
| RAG | PostgreSQL + Qdrant | Metadata + Embeddings |
| Agents | PostgreSQL + Redis | Definitions + Sessions |
| Geospatial | PostgreSQL + PostGIS | Locations + Measurements |
| Guardrails | PostgreSQL | Test results |
| Evaluations | PostgreSQL + MinIO | Datasets + Results |

### Data Lifecycle

```
┌─────────────┐
│   Load      │ ← ./scripts/load-synthetic-data.sh
│   Data      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Use       │ ← Access via frontends
│   Platform  │   Run queries, tests, etc.
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Clean     │ ← ./scripts/clean-data.sh
│   Data      │
└─────────────┘
```

### Backup and Restore

**Backup synthetic data state**:
```bash
# Backup databases
docker exec sentinel-postgres pg_dump -U postgres rag > backup_rag.sql
docker exec sentinel-postgres pg_dump -U postgres agents > backup_agents.sql
docker exec sentinel-postgres pg_dump -U postgres guardrails > backup_guardrails.sql

# Backup Qdrant vectors
curl http://localhost:6333/collections > backup_qdrant.json
```

**Restore**:
```bash
# Restore databases
cat backup_rag.sql | docker exec -i sentinel-postgres psql -U postgres rag
cat backup_agents.sql | docker exec -i sentinel-postgres psql -U postgres agents
cat backup_guardrails.sql | docker exec -i sentinel-postgres psql -U postgres guardrails
```

## Customizing Synthetic Data

### Add Custom Documents

Edit `scripts/synthetic-data/generate_rag_data.py`:

```python
DOCUMENTS = {
    "my_category": [
        {
            "title": "My Custom Document",
            "content": "Your content here...",
            "metadata": {"type": "custom", "category": "demo"}
        }
    ]
}
```

### Add Custom Agents

Edit `scripts/synthetic-data/generate_agent_data.py`:

```python
AGENTS = [
    {
        "name": "My Custom Agent",
        "description": "What this agent does",
        "system_prompt": "You are an expert in...",
        "model": "claude-3-5-sonnet-20241022",
        "temperature": 0.7,
        "tools": ["search", "calculator"]
    }
]
```

### Add Custom Signal Sources

Edit `scripts/synthetic-data/generate_geospatial_data.py`:

```python
SIGNAL_SOURCES = [
    {
        "name": "My Signal Source",
        "frequency": 2.4e9,
        "signal_type": "CUSTOM",
        "actual_location": {"lat": 37.7749, "lon": -122.4194},
        "description": "Custom RF emitter"
    }
]
```

## Troubleshooting

### Services Not Running

**Problem**: `curl: (7) Failed to connect`

**Solution**:
```bash
# Check service status
docker-compose ps

# Start services
./deploy-local.sh
```

### API Connection Errors

**Problem**: `requests.exceptions.ConnectionError`

**Solution**:
```bash
# Verify services are healthy
curl http://localhost:8002/health
curl http://localhost:8003/health

# Check service logs
docker-compose logs rag-service
```

### Python Package Missing

**Problem**: `ModuleNotFoundError: No module named 'requests'`

**Solution**:
```bash
pip3 install requests
```

### Permission Denied

**Problem**: `Permission denied: ./scripts/load-synthetic-data.sh`

**Solution**:
```bash
chmod +x scripts/load-synthetic-data.sh
chmod +x scripts/clean-data.sh
chmod +x scripts/synthetic-data/*.py
```

### Data Already Exists

**Problem**: Duplicate data or conflicts

**Solution**:
```bash
# Clean existing data first
./scripts/clean-data.sh --force

# Then reload
./scripts/load-synthetic-data.sh
```

### Slow Data Loading

**Problem**: Loading takes >5 minutes

**Possible Causes**:
- Network latency to services
- Database performance issues
- Embedding generation slow

**Solution**:
```bash
# Check system resources
docker stats

# Check database performance
docker-compose logs postgres

# Restart services if needed
docker-compose restart
```

## Advanced Usage

### Programmatic Access

Access the data generators as Python modules:

```python
from generate_rag_data import create_knowledge_base, upload_document
from generate_agent_data import create_agent, create_session

# Create custom knowledge base
kb = create_knowledge_base(
    name="My KB",
    description="Custom knowledge base"
)

# Upload document
upload_document(
    kb_id=kb['kb_id'],
    title="Custom Doc",
    content="...",
    metadata={}
)
```

### Batch Operations

Load multiple datasets:

```bash
#!/bin/bash
for i in {1..5}; do
    ./scripts/load-synthetic-data.sh
    sleep 60
    ./scripts/clean-data.sh --force
done
```

### CI/CD Integration

Add to your CI pipeline:

```yaml
# .github/workflows/demo-data.yml
name: Load Demo Data

on:
  workflow_dispatch:

jobs:
  load-data:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Start services
        run: ./deploy-local.sh
      - name: Load synthetic data
        run: ./scripts/load-synthetic-data.sh
      - name: Run integration tests
        run: pytest tests/integration/
```

## Best Practices

### For Demos

1. **Load data before demo**: Don't wait for loading during presentation
2. **Test queries first**: Verify data loaded correctly
3. **Have backup**: Keep screenshots if services fail
4. **Clean between demos**: Start fresh for each demo

### For Development

1. **Use clean state**: Start with clean data for each feature
2. **Test with variations**: Modify synthetic data to test edge cases
3. **Don't rely on IDs**: Use names/titles to reference data
4. **Version control**: Track changes to data generators

### For Testing

1. **Automated tests**: Use synthetic data in integration tests
2. **Consistent state**: Clean and reload for reproducible tests
3. **Validate completeness**: Check all data loaded successfully
4. **Performance baseline**: Time data loading for benchmarks

## Security Considerations

### Classification Levels

Synthetic data includes mock classified information:
- **SECRET**: Threat assessments, intelligence reports
- **CONFIDENTIAL**: OPSEC guidelines, procedures
- **UNCLASSIFIED**: Technical docs, public information

⚠️ **Note**: All data is synthetic and for demonstration only. Do not use for actual classified operations.

### PII in Test Data

Test cases include mock PII for guardrails testing:
- Fake SSNs, credit cards, addresses
- Synthetic names and contact information
- Mock medical and financial records

⚠️ **Important**: All PII is fake. Do not use real PII in demonstrations.

### Production Warnings

❌ **DO NOT use synthetic data in production**
❌ **DO NOT include real PII in test data**
❌ **DO NOT commit sensitive data to version control**

✅ **DO clean data after demos**
✅ **DO use separate test environments**
✅ **DO validate data is synthetic**

## API Reference

### Data Loading Scripts

| Script | Purpose | Time | Prerequisites |
|--------|---------|------|---------------|
| `load-synthetic-data.sh` | Load all data | 2-3 min | Services running |
| `generate_rag_data.py` | RAG data only | 30 sec | RAG service |
| `generate_agent_data.py` | Agent data only | 20 sec | Agent service |
| `generate_geospatial_data.py` | Geo data only | 30 sec | Geo service |
| `generate_guardrails_data.py` | Safety tests | 30 sec | Guardrails service |
| `generate_eval_data.py` | Eval datasets | 20 sec | Eval service |

### Data Cleaning Scripts

| Script | Purpose | Options |
|--------|---------|---------|
| `clean-data.sh` | Remove all data | `--force` to skip confirmation |

### Environment Variables

```bash
# Override service URLs if needed
export RAG_SERVICE_URL="http://localhost:8002"
export AGENT_SERVICE_URL="http://localhost:8003"
export GEO_SERVICE_URL="http://localhost:8008"
export GUARDRAILS_URL="http://localhost:8005"
export EVAL_SERVICE_URL="http://localhost:8007"
```

## Support

**Documentation**:
- Main README: [README.md](./README.md)
- Deployment Guide: [DEPLOYMENT_LOCAL.md](./DEPLOYMENT_LOCAL.md)
- Architecture: [ARCHITECTURE.md](./ARCHITECTURE.md)

**Common Issues**:
- Services not running: Check `docker-compose ps`
- Network errors: Verify service health endpoints
- Data conflicts: Clean before reloading

**Logs**:
- Data loading: `scripts/data-load.log`
- Data cleaning: `scripts/data-clean.log`
- Service logs: `docker-compose logs <service>`

---

**Quick Commands Reference**:

```bash
# Load data
./scripts/load-synthetic-data.sh

# Clean data (interactive)
./scripts/clean-data.sh

# Clean data (automatic)
./scripts/clean-data.sh --force

# Load specific service
python3 scripts/synthetic-data/generate_rag_data.py

# Check service health
curl http://localhost:8002/health

# View logs
cat scripts/data-load.log
```

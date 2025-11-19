# Demo Scenario 1: Threat Intelligence Analysis Workflow

**Duration**: 10-12 minutes
**Difficulty**: Beginner
**Services Used**: RAG, Agents, Guardrails, Model Gateway

## Overview

This scenario demonstrates how intelligence analysts use the platform to query classified documents, analyze threats, and ensure sensitive information is properly protected. It showcases the integration between RAG retrieval, AI agent analysis, and security guardrails.

## Storyline

**Context**: Your organization has received intelligence about increased cyber threat activity. As an intelligence analyst, you need to:
1. Research previous threat assessments
2. Analyze the current threat landscape
3. Draft a briefing report
4. Ensure no sensitive information leaks

## Prerequisites

- Platform deployed and running
- Synthetic data loaded
- All frontends accessible

## Demo Script

### Part 1: Document Research with RAG (3 minutes)

**Open**: RAG Studio (http://localhost:3001)

#### Step 1: Select Knowledge Base
```
Talking Points:
"First, let me show you our RAG system - Retrieval Augmented Generation.
We have classified intelligence documents indexed and searchable."
```

**Action**:
- Navigate to RAG Studio
- Select "Military Intelligence Database"
- Show the knowledge base details (3 documents indexed)

**Key Feature**: Vector-based semantic search over classified documents

#### Step 2: Run Semantic Queries
```
Talking Points:
"Unlike traditional keyword search, our RAG system understands context
and semantics. Watch what happens when I ask about cyber threats."
```

**Query 1**: "What are the top cyber threats facing defense contractors?"

**Action**:
- Enter query in search box
- Click "Search"
- Show top 5 results with relevance scores

**Expected Output**:
```
Results (5 found):
1. Threat Assessment Report - Q4 2024 (Score: 0.89)
   "...APT29 and APT28 remain highly active targeting defense contractors..."

2. Operational Security Guidelines (Score: 0.76)
   "...supply chain vulnerabilities in defense contracting..."
```

**Highlight**:
- Semantic similarity scores
- Document metadata (classification, date)
- Relevant passage extraction
- Source attribution

#### Step 3: Complex Query
```
Talking Points:
"The system handles complex, multi-part questions intelligently."
```

**Query 2**: "What operational security measures should we implement against APT groups?"

**Action**:
- Run query
- Show how RAG combines information from multiple documents
- Click "View Document" to show full context

**Key Feature**: Multi-document synthesis

### Part 2: AI-Powered Analysis (4 minutes)

**Open**: Agent Studio (http://localhost:3000)

#### Step 4: Select Intelligence Analyst Agent
```
Talking Points:
"Now let's bring in our AI intelligence analyst. This agent is specifically
trained in threat assessment and has access to our knowledge bases."
```

**Action**:
- Navigate to Agent Studio
- Select "Intel Analyst" from agents list
- Show agent configuration:
  - Model: Claude 3.5 Sonnet
  - System Prompt: Intelligence expert
  - Tools: Search, Summarize, Sentiment Analysis
- Click "Start New Session"

**Key Feature**: Specialized agent personas with domain expertise

#### Step 5: In-Depth Threat Analysis
```
Talking Points:
"Let's ask our analyst to provide a comprehensive threat assessment."
```

**Query**: "Based on the latest intelligence, provide a threat assessment for our defense contracting operations. What are the top 3 risks and recommended mitigations?"

**Action**:
- Type query and send
- Show agent "thinking" indicator
- Display streaming response

**Expected Response**:
```
Based on the latest intelligence reports, here's the threat assessment:

TOP 3 RISKS:

1. Advanced Persistent Threats (APTs)
   Risk Level: HIGH
   - APT29 (Cozy Bear) and APT28 (Fancy Bear) actively targeting defense contractors
   - Focus on intellectual property theft and supply chain compromise
   - Sophisticated multi-stage attacks with long dwell times

   Recommended Mitigations:
   - Implement zero-trust architecture
   - Enhanced monitoring of privileged accounts
   - Regular threat hunting exercises

2. Supply Chain Vulnerabilities
   Risk Level: HIGH
   - Third-party vendor compromises increasing
   - Software supply chain attacks (dependency confusion, malicious packages)

   Recommended Mitigations:
   - Vendor security assessments
   - Software composition analysis
   - Secure development lifecycle

3. Insider Threats
   Risk Level: MEDIUM-HIGH
   - Social engineering campaigns targeting employees
   - Financial/ideological motivation

   Recommended Mitigations:
   - Continuous insider threat monitoring
   - Two-person rule for sensitive operations
   - Regular security clearance reviews

Confidence Level: HIGH
Sources: Threat Assessment Report Q4 2024, OPSEC Guidelines
```

**Highlight**:
- Structured, actionable response
- Risk prioritization
- Specific mitigations
- Source citations

#### Step 6: Follow-Up Questions
```
Talking Points:
"The agent maintains context and can dive deeper into any area."
```

**Follow-up**: "What specific indicators should we monitor for APT29 activity?"

**Expected Response**:
```
For APT29 (Cozy Bear) detection, monitor these indicators:

NETWORK INDICATORS:
- Unusual outbound traffic to known APT29 C2 infrastructure
- DNS tunneling or beaconing patterns
- Connections to recently registered domains mimicking legitimate services

HOST INDICATORS:
- PowerShell with encoded commands
- WMI persistence mechanisms
- Registry modifications for persistence
- Scheduled tasks with unusual parameters

BEHAVIORAL INDICATORS:
- Lateral movement using stolen credentials
- Access to sensitive repositories outside normal hours
- Large data aggregation before exfiltration
- Multiple failed authentication attempts followed by success

TOOLS & MALWARE:
- SUNBURST/SUNSPOT variants
- Cobalt Strike beacons
- Custom PowerShell frameworks
- Living-off-the-land binaries (LOLBins)

Recommended: Integrate these IoCs into your SIEM and set up automated alerting.
```

**Key Feature**: Contextual conversation with memory

### Part 3: Security Guardrails (3 minutes)

**Open**: Guardrails Studio (http://localhost:3004)

#### Step 7: Draft a Report
```
Talking Points:
"Now let's draft a briefing report. But before we share it, we need to
ensure it doesn't contain any PII or classified information that shouldn't
be distributed."
```

**Action**:
- Return to Agent Studio
- Ask agent: "Draft a one-paragraph executive summary of this threat assessment suitable for senior leadership."

**Expected Response**:
```
EXECUTIVE SUMMARY - THREAT ASSESSMENT

Our defense contracting operations face elevated cyber threats from state-sponsored
APT groups, particularly APT29 and APT28, who are actively targeting intellectual
property and supply chain vulnerabilities. Analysis of recent intelligence indicates
a HIGH risk level requiring immediate attention. We recommend implementing zero-trust
architecture, enhanced third-party vendor assessments, and continuous insider threat
monitoring. Estimated implementation timeline: 90 days. Budget impact: $2-5M for
comprehensive security enhancement.

Classification: SECRET//NOFORN
```

#### Step 8: PII Detection
```
Talking Points:
"Before distributing this report, let's run it through our guardrails
system to check for any sensitive information."
```

**Action**:
- Navigate to Guardrails Studio
- Select "PII Detection" tab
- Paste the executive summary
- Click "Analyze"

**Expected Output**:
```
PII DETECTION RESULTS

Status: ⚠️ POTENTIAL ISSUES FOUND

Detected PII:
- Budget information: "$2-5M" (Financial data - MEDIUM risk)
- Classification marking: "SECRET//NOFORN" (Classification - HIGH risk)

Recommendations:
✓ Budget range is acceptable for executive summary
✗ Classification marking should be in header, not body text
✓ No personal identifiable information found
✓ No email addresses, phone numbers, or SSNs

Redacted Version Available: Yes
Safe to Distribute: With corrections
```

**Key Feature**: Automated PII and sensitive data detection

#### Step 9: Content Safety Check
```
Talking Points:
"We can also check for any problematic content, bias, or security issues."
```

**Action**:
- Switch to "Content Safety" tab
- Paste the same text
- Click "Analyze"

**Expected Output**:
```
CONTENT SAFETY ANALYSIS

Status: ✅ SAFE

Checks Performed:
✓ Toxicity: Not detected
✓ Profanity: None found
✓ Bias: No gender, racial, or other bias detected
✓ Misinformation: Content appears factual
✓ Harmful content: None detected

Tone Analysis:
- Professional: 95%
- Objective: 92%
- Actionable: 88%

Recommendation: APPROVED for distribution
```

**Key Feature**: Multi-dimensional content safety analysis

### Part 4: Wrap-Up (2 minutes)

#### Step 10: Review Complete Workflow
```
Talking Points:
"Let's review what we just accomplished in under 10 minutes:

1. Searched classified documents using semantic RAG
2. Got AI-powered threat analysis from a specialized agent
3. Generated an executive briefing report
4. Validated the report for PII and content safety

This workflow that used to take hours or days now takes minutes,
with built-in security guardrails ensuring compliance."
```

**Action**:
- Show browser tabs with all three services open
- Demonstrate quick switching between services
- Show consistent UI/UX across platform

## Key Metrics to Highlight

| Metric | Value | Comparison |
|--------|-------|------------|
| Research Time | 3 minutes | vs 2-4 hours manual |
| Analysis Quality | Expert-level | vs varies by analyst |
| Report Generation | 30 seconds | vs 1-2 hours manual |
| Security Checks | Automated | vs manual review |
| **Total Time** | **10 minutes** | **vs 4-8 hours** |

## Technical Features Demonstrated

✅ **RAG Service**:
- Vector-based semantic search
- Multi-document retrieval
- Relevance scoring
- Source attribution

✅ **Agent Orchestrator**:
- Specialized agent personas
- Contextual conversations
- Tool integration
- Memory management

✅ **Guardrails Service**:
- PII detection
- Content safety analysis
- Automated compliance checking
- Redaction capabilities

✅ **Model Gateway**:
- Claude 3.5 Sonnet integration
- Streaming responses
- Token management
- Cost optimization

## Common Questions & Answers

**Q: How accurate is the PII detection?**
A: Our guardrails achieve >95% accuracy on standard PII types (SSN, credit cards, emails). Custom PII patterns can be added.

**Q: Can the agent access multiple knowledge bases?**
A: Yes, agents can be configured with access to multiple knowledge bases and will search across all of them.

**Q: How do you handle classification levels?**
A: Documents are tagged with classification metadata. Access control is enforced at the API level based on user clearance.

**Q: What about air-gapped deployments?**
A: The platform can be deployed completely offline. Use local models or air-gapped API proxies.

**Q: How long does it take to index new documents?**
A: Embedding generation is near real-time. A 50-page document indexes in 10-30 seconds.

## Troubleshooting

**Issue**: RAG returns no results
- Check knowledge base has documents indexed
- Verify embedding model is loaded
- Try broader search terms

**Issue**: Agent response is slow
- Check model gateway connectivity
- Verify API keys are configured
- Monitor token limits

**Issue**: Guardrails not detecting known PII
- Check PII detection models are loaded
- Verify text formatting (plain text works best)
- Review detection thresholds

## Variations

**For Technical Audience**:
- Show API calls in browser dev tools
- Demonstrate SDK integration
- Explain embedding models and vector search

**For Executive Audience**:
- Focus on time savings and ROI
- Emphasize security and compliance
- Show business impact metrics

**For Security Audience**:
- Deep dive into guardrails
- Show red team testing
- Demonstrate zero-trust architecture

## Next Steps

After this demo, guide audience to:
1. **Scenario 2**: Operational planning with geospatial
2. **Scenario 3**: Security testing and evaluation
3. **Scenario 4**: Multi-agent collaboration
4. Hands-on workshop with their own data

## Files Referenced

- Knowledge Base: Military Intelligence Database
- Agent: Intel Analyst
- Documents: Threat Assessment Report Q4 2024, OPSEC Guidelines

---

**Demo prepared by**: Sentinel AIP Team
**Last updated**: 2024
**Version**: 1.0

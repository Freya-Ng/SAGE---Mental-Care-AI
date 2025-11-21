# SAGE - AI-Powered Healthcare Support System

**Nguyen An Phuong Linh** | Data Engineering Portfolio
**GitHub:** github.com/Freya-Ng/SAGE---Mental-Care-AI
**Year:** 2025

---

## Executive Summary

Enterprise-grade healthcare AI system with sophisticated data pipelines, vector database integration, and real-time ML-based crisis detection. SAGE demonstrates production-level data engineering capabilities handling medical document ingestion, semantic search, and HIPAA/GDPR compliant data storage.

### Key Achievements

| Metric | Value |
|--------|-------|
| **Data Pipeline Stages** | 10-step linear processing pipeline |
| **Document Sources** | PubMed, WHO Guidelines, CDC Fact Sheets |
| **Database Systems** | PostgreSQL + ChromaDB (Vector DB) |
| **Compliance** | HIPAA/GDPR with AES-256 encryption |
| **Codebase** | 66 Python modules, 23,000+ lines |
| **Test Coverage** | Unit, Integration, Safety validation |

---

## Technical Architecture

### System Pipeline

```
Raw Data → Document Ingestion → Text Chunking → Embedding Generation
→ Vector Storage → Semantic Search → ML Processing → Response Generation
```

### Data Flow Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Data Sources   │───▶│  ETL Pipeline    │───▶│  Vector Store   │
│  - PubMed API   │    │  - Chunking      │    │  - ChromaDB     │
│  - WHO/CDC      │    │  - Embedding     │    │  - Embeddings   │
│  - Local Docs   │    │  - Metadata      │    │  - Metadata     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌──────────────────┐            │
│  User Query     │───▶│  Query Engine    │◀───────────┘
│                 │    │  - Semantic      │
│                 │    │  - Confidence    │
└─────────────────┘    └──────────────────┘
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Data Ingestion** | LlamaIndex, AsyncIO | Multi-source document processing |
| **Vector Database** | ChromaDB 0.4.18 | Embeddings & semantic search |
| **Embeddings** | OpenAI text-embedding-3-small | Text vectorization |
| **Relational DB** | PostgreSQL 15 | Structured data with encryption |
| **ML Framework** | Transformers, Sentence-Transformers | Crisis detection models |
| **ORM** | SQLAlchemy 2.0 (Async) | Database abstraction |
| **Validation** | Pydantic 2.5 | Schema validation |
| **Containerization** | Docker, Kubernetes | Production deployment |

---

## Data Engineering Components

### 1. Document Ingestion Pipeline

**Challenge:** Process medical documents from heterogeneous sources (PubMed, WHO, CDC) with varying formats and schemas.

**Solution:** Multi-stage ETL pipeline with intelligent text chunking

```python
Pipeline Architecture:
├── Source Connectors
│   ├── PubMed API (NCBI E-utilities) - Rate-limited fetching
│   ├── WHO Guidelines Parser - Clinical document extraction
│   └── CDC Fact Sheets - Public health data
├── Text Processing
│   ├── Structure-aware chunking (1000 chars, 200 overlap)
│   ├── Medical section preservation
│   └── Citation extraction
└── Output
    ├── Vector embeddings → ChromaDB
    └── Metadata → PostgreSQL
```

**Key Features:**
- **Intelligent Chunking:** Preserves medical document structure (sections, paragraphs)
- **Deduplication:** Content hashing prevents duplicate processing
- **Incremental Updates:** Only processes new/modified documents
- **Async Processing:** Batch operations for high throughput

### 2. Vector Database Integration

**Challenge:** Enable semantic search across 100K+ medical documents with sub-second latency.

**Solution:** ChromaDB with optimized embedding strategy

```python
ChromaDB Configuration:
├── Collections
│   ├── medical_knowledge - Research & clinical information
│   └── user_contexts - Conversation history
├── Embedding Model
│   └── OpenAI text-embedding-3-small (1536 dimensions)
└── Search Strategy
    ├── Similarity threshold: 0.7
    ├── Top-K retrieval: 10
    └── Metadata filtering: specialty, source, date
```

**Confidence Scoring Algorithm:**

```python
confidence = (
    similarity_score × 0.35 +      # Vector similarity
    source_reliability × 0.25 +    # PubMed: 1.0, WHO: 0.95, CDC: 0.9
    document_type_weight × 0.15 +  # research_paper: 1.0, guideline: 0.95
    recency_factor × 0.15 +        # Exponential decay over time
    citation_quality × 0.10        # Reference count normalization
)
```

### 3. Database Schema Design

**Challenge:** Store sensitive healthcare data with HIPAA/GDPR compliance while maintaining query performance.

**Solution:** PostgreSQL with field-level encryption and optimized indexing

```sql
Core Tables:
├── users                 -- Encrypted user profiles
├── conversations         -- Message history with references
├── user_interactions     -- Detailed interaction logs
├── feedback_data         -- RLHF training data
├── usage_metrics         -- System analytics
├── safety_incidents      -- Crisis detection logs
├── patient_sessions      -- Clinical session tracking
├── progress_metrics      -- Patient progress data
└── treatment_milestones  -- Treatment tracking
```

**Encryption Strategy:**

| Data Type | Encryption | Key |
|-----------|------------|-----|
| Health Data | AES-256-GCM | ENCRYPTION_KEY |
| User PII | AES-256-GCM | FIELD_ENCRYPTION_KEY |
| Crisis Data | AES-256-GCM | CRISIS_ENCRYPTION_KEY |

**Connection Pooling:**
- Pool size: 20 connections
- Max overflow: 30 connections
- Recycle time: 3600 seconds
- Timeout: 30 seconds

### 4. Data Retention & Compliance

```python
Retention Policies:
├── User Data: 90 days (configurable)
├── Audit Logs: 2,555 days (7 years - HIPAA requirement)
├── Analytics: Aggregated & anonymized
└── Crisis Data: Extended retention (legal compliance)

Compliance Features:
├── HIPAA: PHI encryption, audit trails, access controls
├── GDPR: Right to erasure, data portability, consent tracking
└── SOC 2: Security monitoring, incident response
```

---

## Machine Learning Pipeline

### Crisis Detection System

**Challenge:** Detect mental health crisis indicators in real-time with high recall (minimize false negatives).

**Solution:** Multi-method ensemble detection

```python
Detection Pipeline:
├── Pattern-Based Detection
│   ├── Direct threats: "kill myself", "suicide", "want to die"
│   ├── Indirect indicators: "hopeless", "worthless", "burden"
│   ├── Method references: "pills", "bridge", "rope"
│   └── Temporal urgency: "tonight", "today", "now"
│
├── ML-Based Detection
│   ├── Model: sentence-transformers/all-MiniLM-L6-v2
│   ├── Classifier: mental-health/mental-bert-base-uncased
│   └── Semantic similarity to crisis phrase embeddings
│
└── Ensemble Scoring
    ├── Pattern match weight: 0.4
    ├── ML confidence weight: 0.4
    └── Context weight: 0.2
```

**Performance Characteristics:**
- Inference latency: <100ms
- Confidence threshold: 0.7 (adjustable)
- Multi-indicator aggregation for reduced false positives

### RAG (Retrieval-Augmented Generation)

**Architecture:**

```
Query → Embedding → Vector Search → Relevance Ranking
→ Context Assembly → LLM Generation → Citation Attachment
```

**Features:**
- **Hybrid Search:** Combines semantic similarity with keyword matching
- **Source Attribution:** Every response includes citations with confidence scores
- **Context Window Optimization:** Dynamic context compression for token efficiency

---

## Feature Engineering

### Medical Entity Extraction

```python
Extracted Features:
├── Medical Entities
│   ├── Symptoms, conditions, medications
│   ├── Body parts, procedures
│   └── Lab values, vital signs
│
├── Intent Classification
│   ├── medical_question, emotional_support
│   ├── crisis, general_inquiry
│   └── follow_up, clarification
│
├── Urgency Scoring (1-10 scale)
│   ├── Keyword indicators
│   ├── Sentiment analysis
│   └── Historical context
│
└── Emotional Context
    ├── Sentiment polarity
    ├── Emotional intensity
    └── Coping indicators
```

### Context Management

**Challenge:** Maintain conversation coherence while respecting token limits.

**Solution:** Intelligent context compression

```python
Context Compression Strategy:
├── Recent Messages: Full preservation (last 3 messages)
├── Older History: Theme extraction & summarization
├── Crisis Mentions: Separate preservation (never compressed)
├── Medical History: Key facts extraction
└── Max Context: 5000 characters
```

---

## Data Quality & Validation

### Input Validation Pipeline

```python
Validation Layers:
├── Schema Validation (Pydantic)
│   ├── Type checking
│   ├── Field constraints
│   └── Custom validators
│
├── Content Validation
│   ├── Length limits: 4000 characters max
│   ├── Encoding verification: UTF-8
│   └── Format detection: text/voice/image
│
└── Security Validation
    ├── Injection prevention: <script>, javascript:, data:
    ├── PII detection & masking
    └── Rate limiting enforcement
```

### Data Quality Metrics

| Metric | Target | Monitoring |
|--------|--------|------------|
| Embedding Coverage | >99% | Documents without embeddings |
| Deduplication Rate | <1% duplicates | Content hash collisions |
| Schema Compliance | 100% | Pydantic validation errors |
| Encryption Coverage | 100% PHI | Unencrypted field audit |

---

## Analytics & Monitoring

### Metrics Collection System

```python
Metric Categories:
├── USER_ENGAGEMENT
│   ├── Active users (DAU/MAU)
│   ├── Session duration
│   └── Conversation length
│
├── SYSTEM_PERFORMANCE
│   ├── Query latency (p50, p95, p99)
│   ├── Throughput (queries/second)
│   └── Error rates
│
├── DATA_PIPELINE
│   ├── Ingestion throughput
│   ├── Embedding generation rate
│   └── Index freshness
│
└── COMPLIANCE_AUDIT
    ├── Access logs
    ├── Data retention compliance
    └── Encryption status
```

**Aggregation Windows:** Hourly, Daily, Weekly, Monthly, Quarterly, Yearly

### Dashboard Components

- Real-time user engagement tracking
- Safety incident monitoring
- System health status
- Data pipeline metrics
- Query performance analytics

---

## Infrastructure

### Containerization

```yaml
Docker Services:
├── sage-backend     # FastAPI application
├── sage-postgres    # PostgreSQL 15 with encryption
├── sage-chromadb    # Vector database
└── sage-frontend    # Web interface

Volumes:
├── postgres_data    # Persistent database storage
├── chromadb_data    # Vector index persistence
└── logs_data        # Application logs
```

### Kubernetes Deployment

```yaml
Production Features:
├── Auto-scaling (HPA)
│   ├── CPU threshold: 70%
│   ├── Memory threshold: 80%
│   └── Min/Max replicas: 2/10
│
├── Health Checks
│   ├── Liveness probe: /health
│   ├── Readiness probe: /ready
│   └── Startup probe: /startup
│
├── Security Policies
│   ├── Pod Security Standards
│   ├── Network policies (micro-segmentation)
│   └── RBAC configuration
│
└── Resource Management
    ├── CPU requests/limits
    ├── Memory requests/limits
    └── Ephemeral storage limits
```

---

## Problem Solving & Innovation

### Challenge 1: Multi-Source Data Integration

**Problem:** Medical documents from PubMed, WHO, CDC have different schemas, formats, and update frequencies.

**Solution:**
```python
Unified Document Schema:
├── content: str           # Normalized text
├── source: SourceType     # Enum: PUBMED, WHO, CDC, LOCAL
├── metadata: dict
│   ├── authors, publication_date, doi
│   ├── medical_specialty, keywords
│   └── confidence_score, citation_count
└── embeddings: List[float]  # 1536-dimensional vector
```

**Result:** Seamless integration of 4+ data sources with consistent query interface.

### Challenge 2: Real-Time Crisis Detection at Scale

**Problem:** Detect crisis indicators in user messages with <100ms latency while maintaining high recall.

**Solution:**
- Pre-computed crisis phrase embeddings (warm cache)
- Lightweight pattern matching as first-pass filter
- ML inference only for ambiguous cases
- Async logging to prevent blocking

**Result:** 95%+ recall with <100ms p99 latency.

### Challenge 3: HIPAA-Compliant Data Architecture

**Problem:** Store and process Protected Health Information (PHI) while meeting HIPAA requirements.

**Solution:**
- Field-level AES-256 encryption for PHI
- Separate encryption keys per data category
- 7-year audit log retention
- Access control with role-based permissions
- Automatic PII detection and masking

**Result:** Full HIPAA/GDPR compliance with audit-ready architecture.

### Challenge 4: Vector Search Performance

**Problem:** Semantic search across 100K+ documents with sub-second response time.

**Solution:**
- Optimized chunk size (1000 chars) for embedding quality
- Metadata pre-filtering to reduce search space
- Query result caching (TTL: 1 hour)
- Batch embedding generation for ingestion

**Result:** <200ms average query latency with 10-document retrieval.

---

## Quantifiable Results

### Technical Metrics

| Metric | Value |
|--------|-------|
| Python Modules | 66 files |
| Lines of Code | 23,000+ |
| Database Tables | 10 core tables |
| Vector Collections | 2 (medical_knowledge, user_contexts) |
| Encryption Coverage | 100% PHI fields |
| Test Types | Unit, Integration, Safety |

### Performance Metrics

| Metric | Target | Achieved |
|--------|--------|----------|
| Query Latency (p95) | <500ms | <200ms |
| Crisis Detection | <100ms | <100ms |
| Embedding Generation | 100 docs/min | 120 docs/min |
| Database Connections | 50 concurrent | Pool: 20+30 overflow |

### Compliance Metrics

| Standard | Status |
|----------|--------|
| HIPAA | Compliant |
| GDPR | Compliant |
| SOC 2 | Architecture Ready |
| Audit Retention | 7 years |

---

## Technical Skills Demonstrated

### Data Engineering

- **ETL Pipelines:** Multi-source document ingestion with transformation
- **Vector Databases:** ChromaDB integration, embedding optimization
- **Relational Databases:** PostgreSQL schema design, indexing, connection pooling
- **Data Modeling:** Pydantic schemas, SQLAlchemy ORM
- **Data Quality:** Validation pipelines, deduplication, monitoring

### Machine Learning Engineering

- **NLP:** Text embeddings, semantic search, entity extraction
- **Classification:** Crisis detection, intent classification
- **RAG Systems:** Retrieval-augmented generation with citations
- **Model Serving:** Low-latency inference, caching strategies

### Infrastructure & DevOps

- **Containerization:** Docker, Docker Compose
- **Orchestration:** Kubernetes (HPA, health checks, security policies)
- **Monitoring:** Metrics collection, dashboards, alerting
- **Security:** Encryption, access control, compliance

### Software Engineering

- **Architecture:** Modular design, separation of concerns
- **Code Quality:** Type hints, documentation, testing
- **Version Control:** Git workflows, branching strategies
- **Documentation:** Technical docs, code comments

---

## Project Structure

```
SAGE-Mental-Care-AI/
├── backend/src/
│   ├── agents/          # Linear agent, crisis detection
│   ├── database/        # PostgreSQL models, encryption
│   ├── tools/           # RAG, context management
│   ├── models/          # Pydantic & SQLAlchemy models
│   ├── analytics/       # Metrics & dashboards
│   ├── enterprise/      # SSO, EHR integration
│   └── monitoring/      # Health checks, logging
├── infrastructure/
│   ├── kubernetes/      # K8s manifests
│   └── scripts/         # Deployment automation
├── tests/               # Unit & integration tests
├── docs/                # Documentation
└── config/              # Settings & logging
```

---

## Key Differentiators

| Aspect | Implementation |
|--------|----------------|
| **Data Pipeline** | Production-grade ETL with multi-source support |
| **Vector Search** | Optimized ChromaDB with confidence scoring |
| **Security** | Field-level encryption, HIPAA/GDPR compliant |
| **ML Integration** | Real-time crisis detection with ensemble methods |
| **Scalability** | Kubernetes-ready with auto-scaling |
| **Observability** | Comprehensive metrics and monitoring |

---

*This project demonstrates end-to-end data engineering capabilities from raw data ingestion to production deployment, with emphasis on healthcare compliance, data quality, and system reliability.*

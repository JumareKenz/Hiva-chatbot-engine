# HIVA Chatbot Engine

> **Production-grade, multi-tenant chatbot lifecycle management with hybrid RAG-powered Q&A for Nigerian state health insurance agencies.**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-00a393.svg)](https://fastapi.tiangolo.com)
[![SQLAlchemy 2.0](https://img.shields.io/badge/SQLAlchemy-2.0+-D71F00.svg)](https://docs.sqlalchemy.org)
[![pgvector](https://img.shields.io/badge/pgvector-enabled-green.svg)](https://github.com/pgvector/pgvector)
[![Port](https://img.shields.io/badge/port-8400-orange.svg)]()
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)

---

## Overview

HIVA Chatbot Engine is the public-facing intelligence layer of the HIVA platform. It enables state health insurance agencies (NHIA, SPHCDA, HMOs) to deploy fully managed, document-grounded AI chatbots — accessible via embeddable widgets, WhatsApp, or direct REST/WebSocket integration — without any machine learning infrastructure of their own.

Each organisation gets isolated storage, its own knowledge base, configurable LLM settings, and a dedicated API key. A 5-layer safety pipeline ensures every response is grounded in approved documents and free of hallucinations.

---

## Key Features

| Feature | Detail |
|---------|--------|
| **Multi-Tenancy** | Full org isolation — storage, keys, embeddings, and conversation history are scoped per organisation |
| **Chatbot Lifecycle** | Draft → Active → Paused → Archived workflow with immediate effect on public traffic |
| **Document Intelligence** | PDF, DOCX, TXT, CSV, HTML ingestion with semantic chunking and automated re-indexing |
| **Hybrid RAG** | pgvector cosine similarity + PostgreSQL `tsvector` BM25, fused via Reciprocal Rank Fusion |
| **5-Layer Safety Pipeline** | Query classification → Hybrid retrieval → Confidence gating → Grounded generation → Response validation |
| **Embedding Model** | `BAAI/bge-small-en-v1.5` (384-dimensional, runs in-process) |
| **3-Tier Auth** | Public (chatbot slug) / Org Admin (API key) / Platform Admin (master key) |
| **WhatsApp Integration** | Full WhatsApp Business API support — inbound webhooks, outbound replies, media handling, voice transcription |
| **Voice Support** | STT via cloud providers; voice messages handled transparently in WhatsApp flows |
| **Widget Embedding** | Pre-built embeddable JavaScript widget with configurable theme, position, and language |
| **Async Architecture** | SQLAlchemy 2.0 async ORM; Celery + Redis for background document processing |
| **Analytics & Billing** | Per-chatbot usage metrics, confidence tracking, knowledge gap analysis, plan enforcement |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   HIVA Chatbot Engine  (:8400)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────────┐  │
│  │  Public API      │  │  Org Admin API   │  │  Platform Admin API  │  │
│  │  POST /chat/{slg}│  │  POST /chatbots  │  │  POST /organizations │  │
│  │  WS   /chat/{slg}│  │  POST /documents │  │  GET  /billing/plans │  │
│  │  GET  /widget/*  │  │  GET  /analytics │  │  GET  /organizations │  │
│  └────────┬─────────┘  └────────┬─────────┘  └──────────┬───────────┘  │
│           └──────────────────────┼──────────────────────┘              │
│                                  ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                       Safety Pipeline                              │ │
│  │  [1] Query Classifier → [2] Hybrid RAG → [3] Confidence Gate      │ │
│  │  → [4] Grounded Generation → [5] Response Validator               │ │
│  └───────────────────────────────┬───────────────────────────────────┘ │
│                                  ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                       Service Layer                                │ │
│  │  RAG Engine │ Doc Processor │ LLM Client │ Analytics │ Billing    │ │
│  │             │ (Celery)      │ (Groq/GPU) │ Service   │ Service    │ │
│  └───────────────────────────────┬───────────────────────────────────┘ │
│                                  ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                       Data Layer                                   │ │
│  │  PostgreSQL (chatbot_platform schema) │ pgvector (384d embeddings) │ │
│  │  Redis (Celery broker + sessions)     │ Org DB connections (bridge) │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                   Integration Layer                                │ │
│  │  WhatsApp Business API │ Voice STT/TTS │ Admin Chat Bridge (:8001) │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
chatbot_platform/
├── app/
│   ├── api/v1/
│   │   ├── organizations.py   # Org CRUD (platform admin)
│   │   ├── chatbots.py        # Chatbot lifecycle management
│   │   ├── documents.py       # Document upload & indexing
│   │   ├── conversations.py   # Conversation history
│   │   ├── query.py           # Public chat endpoint
│   │   ├── analytics.py       # Usage analytics
│   │   ├── billing.py         # Plan management
│   │   ├── widget.py          # Embeddable widget API
│   │   ├── agency.py          # Agency admin routes
│   │   ├── agent.py           # Agent execution
│   │   ├── connections.py     # Org DB connections (bridge to :8001)
│   │   ├── languages.py       # Multilingual config
│   │   ├── voice.py           # Voice integration
│   │   └── whatsapp.py        # WhatsApp webhook & management
│   ├── core/
│   │   ├── config.py          # Pydantic settings
│   │   ├── database.py        # Async SQLAlchemy engine + pgvector init
│   │   ├── redis_client.py    # Redis pool
│   │   ├── exceptions.py      # Platform error hierarchy
│   │   └── credential_crypto.py  # HKDF + AES-256-GCM
│   ├── services/
│   │   ├── rag_engine.py      # 5-layer hybrid RAG
│   │   ├── document_processor.py  # Ingestion + chunking (Celery)
│   │   ├── embedding_service.py   # bge-small-en-v1.5
│   │   ├── llm_client.py      # Groq + RunPod abstraction
│   │   ├── conversation_manager.py
│   │   ├── analytics_service.py
│   │   ├── billing_service.py
│   │   ├── validation_service.py
│   │   ├── whatsapp_client.py
│   │   ├── whatsapp_router.py
│   │   └── whatsapp_voice.py
│   ├── models/                # SQLAlchemy ORM models
│   ├── schemas/               # Pydantic request/response schemas
│   ├── middleware/            # Auth, rate limiting, logging
│   ├── safety/                # Safety classifiers and validators
│   └── evaluation/            # Accuracy evaluation framework
├── alembic/                   # Database migrations
├── celery_app.py              # Celery worker configuration
├── dashboard/                 # Admin dashboard assets
├── tests/
├── Dockerfile
├── docker-compose.yml
└── main.py
```

---

## Quick Start

### Prerequisites

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Python | 3.11+ | Runtime |
| PostgreSQL | 14+ with pgvector | Primary database + vector store |
| Redis | 7+ | Celery broker + session cache |

### Run with Docker Compose

```bash
cd chatbot_platform

cp .env.example .env    # fill in required values
docker compose up -d    # starts api, celery worker, postgres, redis

# Verify
curl http://localhost:8400/api/v1/health
```

### Local Development

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
alembic upgrade head          # run migrations (creates pgvector extension)

# Terminal 1 — API server
uvicorn main:app --host 0.0.0.0 --port 8400 --reload

# Terminal 2 — Celery worker (document processing)
celery -A celery_app worker --loglevel=info
```

---

## Configuration

### Core

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `PORT` | No | `8400` | Service listen port |
| `DATABASE_URL` | Yes | — | PostgreSQL async URL (`postgresql+asyncpg://...?options=-csearch_path=chatbot_platform,public`) |
| `REDIS_URL` | No | `redis://redis:6379/0` | Redis URL |
| `LOG_LEVEL` | No | `INFO` | Logging level |

### LLM

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GROQ_API_KEY` | Yes | — | Groq API key |
| `GROQ_MODEL` | No | `llama-3.3-70b-versatile` | Chat model |
| `RUNPOD_API_KEY` | No | — | RunPod GPU fallback key |

### Auth & Security

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `PLATFORM_ADMIN_KEY` | Yes | — | Master key for platform admin endpoints |
| `JWT_SECRET_KEY` | Yes | — | HS256 secret for session tokens |
| `MASTER_ENCRYPTION_KEY` | Yes | — | Base64 key for org credential encryption |
| `INTERNAL_BRIDGE_SECRET` | Yes | — | Shared secret for calls to port 8001 |
| `ALLOWED_ORIGINS` | No | `http://localhost:3000` | CORS allowed origins (comma-separated) |

### WhatsApp

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `WHATSAPP_TOKEN` | Conditional | — | WhatsApp Business API bearer token |
| `WHATSAPP_PHONE_NUMBER_ID` | Conditional | — | Sending phone number ID |
| `WHATSAPP_VERIFY_TOKEN` | Conditional | — | Webhook verification token |

---

## API Reference

### Health

```
GET /api/v1/health
```

---

### Public Chat

Chat with any active chatbot by its slug:

```
POST /api/v1/query/{chatbot_slug}
Content-Type: application/json

{
  "message": "What documents do I need to enroll my family?",
  "session_id": "sess_abc123",
  "language": "en"
}
```

**Streaming (WebSocket):**

```
WS /api/v1/query/{chatbot_slug}/stream?session_id=sess_abc123
```

---

### Embeddable Widget

```html
<!-- Add to any webpage -->
<script src="https://api.hiva.chat/api/v1/widget/chatbot-slug/embed.js"></script>
```

Widget config endpoint:

```
GET /api/v1/widget/{chatbot_slug}/config
```

---

### Organisation Management (Platform Admin)

```
POST   /api/v1/organizations              Create organisation
GET    /api/v1/organizations              List all organisations
GET    /api/v1/organizations/:id          Org detail
PATCH  /api/v1/organizations/:id          Update org
DELETE /api/v1/organizations/:id          Delete org
POST   /api/v1/organizations/:id/api-key  Rotate API key
```

---

### Chatbot Lifecycle (Org Admin)

```
POST   /api/v1/chatbots           Create chatbot (Draft)
GET    /api/v1/chatbots           List chatbots
GET    /api/v1/chatbots/:id       Chatbot detail
PATCH  /api/v1/chatbots/:id       Update configuration
DELETE /api/v1/chatbots/:id       Delete chatbot
POST   /api/v1/chatbots/:id/activate   Set to Active
POST   /api/v1/chatbots/:id/pause      Set to Paused
```

---

### Document Ingestion (Org Admin)

```
POST   /api/v1/documents           Upload document (PDF/DOCX/TXT/CSV/HTML)
GET    /api/v1/documents           List documents
DELETE /api/v1/documents/:id       Remove document (re-indexes knowledge base)
GET    /api/v1/documents/:id/status Processing status
```

Documents are queued via Celery, chunked with semantic splitting, embedded with `bge-small-en-v1.5`, and stored in pgvector. BM25 index is updated in the same transaction.

---

### Analytics (Org Admin)

```
GET /api/v1/analytics/usage        Message counts, active sessions
GET /api/v1/analytics/confidence   Confidence score distribution
GET /api/v1/analytics/gaps         Unanswered / low-confidence queries
GET /api/v1/analytics/conversations Conversation history (paginated)
```

---

### WhatsApp

```
GET  /api/v1/whatsapp/{chatbot_id}/webhook   Webhook verification (Meta challenge)
POST /api/v1/whatsapp/{chatbot_id}/webhook   Inbound message handler
POST /api/v1/whatsapp/{chatbot_id}/send      Send proactive message
GET  /api/v1/whatsapp/{chatbot_id}/status    Connection status
```

---

## Safety Pipeline

Every message passes through five sequential gates before a response is sent:

1. **Query Classifier** — Detects off-topic, abusive, or out-of-scope queries. Off-topic queries are rejected with a polite refusal before any retrieval.
2. **Hybrid Retrieval** — Runs pgvector ANN search and BM25 full-text search in parallel; fuses ranked results via Reciprocal Rank Fusion.
3. **Confidence Gate** — If the maximum chunk relevance score is below the configured threshold, the system returns a "I don't know" response rather than hallucinating.
4. **Grounded Generation** — The LLM is constrained to use only the retrieved chunks. System prompt explicitly forbids citations outside the provided context.
5. **Response Validator** — Output is checked for unsupported claims, PII leakage patterns, and policy violations before delivery.

---

## Multi-Tenancy Model

```
Platform
└── Organisation (e.g. Osun NHIA)
    ├── API Key (scoped to org)
    ├── Chatbots[]
    │   ├── Knowledge Base (documents + embeddings)
    │   └── Conversations[]
    └── Billing Plan (message quota, feature flags)
```

Database isolation is enforced at the PostgreSQL schema level (`chatbot_platform` schema). All queries include an `org_id` filter enforced by the ORM models — no cross-org data leakage is possible at the application layer.

---

## Testing

```bash
pytest tests/ -v
pytest tests/unit/ -v          # unit tests only
pytest tests/integration/ -v   # requires running postgres + redis
```

---

## Deployment

This service is part of the HIVA platform, deployed via Docker Compose from the repository root.

Upstream dependencies:
- `postgres` (with pgvector extension)
- `redis`
- `admin_chat` (:8001) — for org DB connection bridge calls

Health check: `GET http://localhost:8400/api/v1/health`

---

## Related Services

| Service | Port | Repo | Description |
|---------|------|------|-------------|
| Data Plugin | 8001 | [Hiva-Data-Plugin](https://github.com/JumareKenz/Hiva-Data-Plugin) | NL→SQL analytics + DHIS2 bridge |
| HIVA Compiler | 8700 | [Hiva-compiler](https://github.com/JumareKenz/Hiva-compiler) | Clinical document → .hiv bundle pipeline |

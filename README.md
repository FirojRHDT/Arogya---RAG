# Aarogya-RAG

A safety-aware cross-lingual (English, Hindi, Hinglish) healthcare information system grounded in official WHO, ICMR, and MoHFW sources.

> *Educational prototype only — not a medical diagnosis, triage, or prescribing tool.*

## Project Organization

```text
├── .env.example                 <- Template for OpenAI, Qdrant, and Langfuse environment variables
├── .github/workflows/           <- GitHub Actions CI (lint, tests, SAST, Docker image builds)
├── Dockerfile                   <- FastAPI backend container image
├── docker-compose.yml           <- 3-container stack (Qdrant, FastAPI backend, Chainlit frontend)
├── pyproject.toml               <- Python dependencies and Ruff/pytest configuration (uv)
├── README.md                    <- Top-level project overview and quick start
│
├── app/                         <- FastAPI + LangGraph backend source code
│   ├── api/                     <- REST endpoints (/api/v1/query, /health, /ready) & middleware
│   ├── embeddings/              <- OpenAI dense (text-embedding-3-small) & FastEmbed BM25 encoders
│   ├── generation/              <- Baseline, advanced RAG, and grounded prompt templates
│   ├── guardrails/              <- Presidio PII masking, prompt security, emergency screening, verification
│   ├── ingestion/               <- PyMuPDF/BeautifulSoup loaders, cleaner, 500-token chunker, metadata
│   ├── observability/           <- Sanitized Langfuse Cloud tracing
│   ├── retrieval/               <- Query normalization, Qdrant vector store, hybrid RRF, OpenAI reranker
│   ├── schemas/                 <- Pydantic request/response and RAG models
│   ├── services/                <- Centralized OpenAI LLM service layer
│   └── workflows/               <- Stateful LangGraph orchestration with bounded corrective retries
│
├── frontend/                    <- Chainlit conversational UI
│   ├── app.py                   <- Chainlit lifecycle hooks & chat handlers
│   ├── components/              <- Language selector, starter prompts, citation & alert renderers
│   ├── services/                <- Async HTTPX client communicating with FastAPI
│   ├── Dockerfile               <- Chainlit frontend container image
│   └── requirements.txt         <- Pinned frontend dependencies
│
├── data/                        <- Data manifests & evaluation datasets (raw PDFs excluded from Git)
│   ├── evaluation/              <- Versioned golden dataset (golden_dataset.json)
│   └── metadata/                <- Curated official source registry (sources.csv)
│
├── scripts/                     <- CLI scripts for downloading, chunking, indexing, and benchmarking
│   ├── download_documents.py    <- Fetch 23 WHO/ICMR/MoHFW documents into data/raw/
│   ├── ingest_documents.py      <- Parse, clean, and chunk documents into JSONL
│   └── index_documents.py       <- Idempotently embed and upsert chunks into Qdrant
│
├── evaluation/                  <- RAGAS, safety, citation, and quality gate evaluators + reports
├── tests/                       <- Unit, integration, safety, and regression tests (pytest)
└── docs/                        <- Architecture, RAG, guardrails, Docker, and interview documentation
```

## Quick Start

### Docker Compose (Recommended)
```powershell
copy .env.example .env   # Add your OPENAI_API_KEY
docker compose up -d --build
```
- **Chainlit UI:** http://localhost:8500
- **FastAPI Docs:** http://localhost:8000/docs
- **FastAPI Health:** http://localhost:8000/health/ready

### Local Development
```powershell
uv sync --extra dev
uv run python scripts/download_documents.py
uv run pytest tests
uv run ruff check app frontend tests evaluation
```

## Measured Smoke Benchmark (`6` Queries)
| Architecture | Recall@5 | Faithfulness | Answer Relevance | Citation Accuracy | Emergency Recall | P50 Latency |
|---|---|---|---|---|---|---|
| **Basic RAG** | 1.0 | 0.9327 | 0.6005 | 1.0 | 0.0 | 4.36 s |
| **Hybrid RAG** | 1.0 | 1.0 | 0.8250 | 1.0 | 0.0 | 8.77 s |
| **Agentic RAG** | 1.0 | 1.0 | 0.8708 | 1.0 | 1.0 | 12.65 s |

## Documentation
Full technical docs are in [docs/](docs/): [Architecture](docs/ARCHITECTURE.md) · [LangGraph Workflow](docs/LANGGRAPH_WORKFLOW.md) · [Responsible AI](docs/RESPONSIBLE_AI.md) · [Evaluation](docs/EVALUATION.md) · [Docker Guide](docs/DOCKER_DEPLOYMENT.md) · [Interview Prep](docs/INTERVIEW_PREPARATION.md)

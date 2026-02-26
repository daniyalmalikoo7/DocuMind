# CLAUDE.md

## Project: DocuMind — Intelligent Document Q&A

### Architecture
- Backend: FastAPI (Python 3.11) — src/ directory
- RAG pipeline: LangChain orchestration with OpenAI GPT-4o mini + text-embedding-3-small
- Database: Supabase (Postgres + pgvector for vector storage, Storage for raw files)
- Observability: structlog for JSON logging, LangSmith for LLM traces, Prometheus for metrics

### Critical Conventions
- ALL business logic lives in src/core/ — no FastAPI imports there
- ALL database calls go through src/db/supabase.py singleton — never create new clients
- NEVER use print() — always use logger = structlog.get_logger(__name__)
- ALWAYS use async/await — no blocking I/O anywhere in the API layer
- EVERY LLM call must be wrapped with the @langsmith_trace decorator from src/observability/langsmith.py
- EVERY function that calls the LLM must log: tokens_in, tokens_out, latency_ms, cost_usd
- Pydantic models for ALL request/response shapes — no raw dicts in API routes
- Tests mirror src/ structure exactly: src/core/rag/chunker.py → tests/unit/test_chunker.py

### RAG Pipeline Flow
1. User query + document_id → src/api/routes/ask.py
2. Auth validation (middleware) → rate limit check
3. Fetch document metadata from Supabase
4. Embed query with text-embedding-3-small
5. pgvector similarity search → top-k chunks (k=5)
6. Re-rank chunks by relevance
7. Inject context into prompt template
8. Stream GPT-4o mini response
9. Log full trace (query, retrieved chunks, response, tokens, latency) to LangSmith

### Environment Variables
See .env.example for all required keys. Never hardcode secrets.

### Running Locally
  uvicorn src.main:app --reload --port 8000

### Running Tests
  pytest tests/unit/          # Fast, no external deps
  pytest tests/integration/   # Requires .env.local
  pytest tests/eval/          # Runs RAGAS evaluation (costs tokens)
  
# Document Copilot — Master Build Checklist

The logical order below is dictated by a single rule: **nothing can depend on something that doesn't exist yet.**
Supabase must exist before the backend can connect to it. The backend must serve a real API before the frontend can do anything useful. The ingestion pipeline must run before retrieval can be tested. The LLM layer sits on top of retrieval.

Work top-to-bottom. Each section is a gate — complete it fully before moving to the next.

---

## Phase 0 — Prerequisites & Accounts

These are one-time tasks that unlock everything else.

- [ ] Install `uv` (Python dep manager) — `irm https://astral.sh/uv/install.ps1 | iex`
- [ ] Install Node.js 20+ LTS — `winget install OpenJS.NodeJS.LTS`
- [ ] Install `pnpm` — `npm install -g pnpm`
- [ ] Verify tools: `uv --version`, `node --version`, `pnpm --version`
- [ ] Create a [Supabase](https://supabase.com) account and a new project named `Document Copilot`
- [ ] Set database password during project creation — save it somewhere safe
- [ ] Create an [OpenAI API key](https://platform.openai.com/api-keys) — save it
- [ ] Collect Supabase credentials from Dashboard → Project Settings → API:
  - [ ] Project URL (`SUPABASE_URL` / `VITE_SUPABASE_URL`)
  - [ ] `anon` public key (`SUPABASE_ANON_KEY` / `VITE_SUPABASE_ANON_KEY`)
  - [ ] `service_role` secret key (`SUPABASE_SERVICE_ROLE_KEY`) — **backend only, never expose to browser**
  - [ ] Direct database connection string (`DATABASE_URL`) — from Dashboard → Database → Connection string (use Session mode)
- [ ] In Supabase Auth settings: disable "Confirm email" for local dev

---

## Phase 1 — Backend Scaffold

Get a running FastAPI server with config and health-check. No auth, no DB, no LLM yet.

- [ ] `cd backend && uv sync`
- [ ] Install all runtime deps:
  ```
  uv add fastapi uvicorn pydantic pydantic-settings httpx structlog openai supabase pydantic-ai sqlalchemy alembic "psycopg[binary]" pgvector
  uv add --dev pytest ruff
  ```
- [ ] Create `backend/app/` package structure:
  - [ ] `app/__init__.py`
  - [ ] `app/main.py` — FastAPI app entrypoint with CORS middleware and `GET /health`
  - [ ] `app/config.py` — Pydantic `Settings` class reading all env vars; fail fast if any required var is missing
- [ ] Copy `backend/.env.example` → `backend/.env` and fill in real values
- [ ] Verify server starts: `uv run uvicorn app.main:app --reload`
- [ ] Verify `GET /health` returns `200 OK`

---

## Phase 2 — Database Schema (Alembic + Supabase)

Get the full schema applied to Supabase Postgres. No app code yet, just tables.

- [ ] Initialize Alembic from `backend/`: `uv run alembic init alembic`
- [ ] Configure `alembic/env.py` to import `app.database.models.Base.metadata` and read `DATABASE_URL` from `app.config.settings`
- [ ] Create `app/database/models.py` with SQLAlchemy table definitions:
  - [ ] `profiles` — one row per auth user, keyed by Supabase `auth.users.id`
  - [ ] `chat_threads` — thread metadata, owner FK, title, timestamps
  - [ ] `chat_messages` — ordered messages with role + content JSON, FK to thread
  - [ ] `message_citations` — normalized citations linked to assistant messages
  - [ ] `source_documents` — filing metadata, source URL, normalized Markdown content
  - [ ] `document_chunks` — chunk text, embedding vector, tsvector, chunk index, page/section metadata JSON, token count
- [ ] Create the initial migration: `uv run alembic revision --autogenerate -m "initial schema"`
- [ ] **Manually review the generated migration file** and add explicit operations for:
  - [ ] `CREATE EXTENSION IF NOT EXISTS vector`
  - [ ] `vector(1536)` column type on `document_chunks.embedding`
  - [ ] Generated `tsvector` column on `document_chunks.search_vector`
  - [ ] HNSW index on the embedding column for fast pgvector search
  - [ ] GIN index on the tsvector column for fast full-text search
  - [ ] RLS enablement on all tables
  - [ ] RLS policies: users can only read/write their own rows
- [ ] Apply migrations: `uv run alembic upgrade head`
- [ ] Verify tables appear in Supabase Dashboard → Table Editor

---

## Phase 3 — Auth (Backend JWT Verification)

Protect every backend route. No unauthenticated request should get past the API boundary.

- [ ] Create `app/auth/dependencies.py`:
  - [ ] `get_current_user` FastAPI dependency that reads `Authorization: Bearer <token>`
  - [ ] Verifies the token via Supabase Auth's `/auth/v1/user` endpoint using `httpx`
  - [ ] Returns a typed `AuthenticatedUser(id, email)` or raises `401`
- [ ] Create `app/database/supabase.py`:
  - [ ] `get_supabase_client()` — anon-key client for user-scoped operations
  - [ ] `get_admin_client()` — service-role client for privileged backend writes
- [ ] Add `get_current_user` as a dependency on all non-health routes
- [ ] Write a unit test: mock a valid JWT, assert `get_current_user` returns correct user

---

## Phase 4 — Data Ingestion Pipeline

Download SEC filings, parse them to Markdown, chunk them, embed them, and load them into Supabase. This is what the retrieval layer will search.

- [ ] Run the downloader to fetch sample 10-Ks: `uv run data/download.py` (edit `USER_AGENT` at the top first)
- [ ] Create `backend/ingest/` pipeline:
  - [ ] `ingest/extract.py` — convert downloaded HTML/htm SEC filings to clean Markdown (use `markdownify` or similar; strip boilerplate)
  - [ ] `ingest/chunk.py` — split Markdown into overlapping chunks (~512 tokens each, ~50 token overlap); preserve section heading, page, and ticker metadata per chunk
  - [ ] `ingest/embed.py` — call OpenAI `text-embedding-3-small` (or configured model) in batches; return `list[list[float]]`
  - [ ] `ingest/load.py` — upsert `source_documents` and `document_chunks` rows into Supabase; skip already-ingested documents by accession number
  - [ ] `ingest/run.py` — top-level script that orchestrates extract → chunk → embed → load for all files in `data/downloads/`
- [ ] Run ingestion: `uv run python ingest/run.py`
- [ ] Verify rows appear in Supabase `source_documents` and `document_chunks` tables

---

## Phase 5 — Retrieval Layer

Given a user query, find the most relevant chunks. Hybrid: vector + full-text, fused together.

- [ ] Create `app/retrieval/queries.py`:
  - [ ] `semantic_search(query_embedding, limit)` — pgvector cosine distance query against `document_chunks.embedding`
  - [ ] `fulltext_search(query_text, limit)` — Postgres `to_tsquery` against `document_chunks.search_vector`
- [ ] Create `app/retrieval/fusion.py`:
  - [ ] `reciprocal_rank_fusion(vector_results, text_results, k=60)` — standard RRF formula, returns merged ranked list
- [ ] Create `app/retrieval/retriever.py`:
  - [ ] `DocumentRetriever.search(query: str) -> list[SourcePassage]` — embeds query, runs both searches, fuses, fetches full chunk rows + neighboring context
- [ ] Write unit tests for `fusion.py` — no DB or LLM needed, pure Python
- [ ] Write integration test for `retriever.py` (marked `@pytest.mark.integration`) — requires live Supabase

---

## Phase 6 — LLM & Grounding (PydanticAI Agent)

The answer generation layer. Only runs after retrieval returns passages.

- [ ] Create `app/assistant/outputs.py`:
  - [ ] `Citation(document_id, chunk_id, company, filing_type, filing_date, page, excerpt)`
  - [ ] `SourcePassage(chunk_id, text, metadata)`
  - [ ] `GroundedAnswer(answer: str, citations: list[Citation], cited_passages: list[SourcePassage])`
- [ ] Create `app/assistant/deps.py`:
  - [ ] `DocumentAgentDeps(user_id, thread_id, retriever, grounding_validator)`
- [ ] Create `app/assistant/instructions.md` — system prompt encoding the product contract:
  - Answer only from retrieved passages
  - Cite every factual claim with a `Citation`
  - If context is insufficient, say the corpus doesn't contain enough evidence
  - Never recommend stocks or provide investment advice
- [ ] Create `app/assistant/agent.py`:
  - [ ] PydanticAI `Agent` with `DocumentAgentDeps`, `GroundedAnswer` output type
  - [ ] Tools: `search_filings(query)`, `read_chunk(chunk_id)`, `read_surrounding_chunks(chunk_id)`
- [ ] Create `app/grounding/validator.py`:
  - [ ] Assert every citation in `GroundedAnswer.citations` maps to a passage that was retrieved
  - [ ] Raise a controlled error if validation fails — never return a citation-free polished answer
- [ ] Write unit tests for grounding validator — no LLM needed

---

## Phase 7 — Chat API (Backend Routes + Streaming)

Wire retrieval + agent into FastAPI streaming endpoints. The frontend connects to these.

- [ ] Create `app/database/chats.py`:
  - [ ] `create_thread(user_id, title) -> ChatThread`
  - [ ] `list_threads(user_id) -> list[ChatThread]`
  - [ ] `get_thread(thread_id, user_id) -> ChatThread` — 403 if wrong user
  - [ ] `save_message(thread_id, role, content, citations)`
  - [ ] `list_messages(thread_id, user_id) -> list[ChatMessage]`
- [ ] Create `app/chat/orchestrator.py`:
  - [ ] `run_turn(user_message, thread_id, user)` — retrieves, runs agent, validates grounding, returns `GroundedAnswer`
- [ ] Create `app/chat/streaming.py`:
  - [ ] Emit AI SDK-compatible Server-Sent Events: text deltas, citation parts, error events
- [ ] Create `app/api/chat.py` with routes:
  - [ ] `GET /chat/threads` — list user's threads
  - [ ] `POST /chat/threads` — create a new thread
  - [ ] `GET /chat/threads/{thread_id}/messages` — load message history
  - [ ] `POST /chat/stream` — streaming chat endpoint (SSE); body: `{threadId, messages[]}`
- [ ] Test streaming endpoint manually with `curl` or a REST client

---

## Phase 8 — Frontend Scaffold

A working Vite + React app wired to Supabase Auth and the backend API.

- [ ] Scaffold from `frontend/`:
  ```
  pnpm create vite . --template react-ts
  pnpm install
  pnpm add react-router-dom @supabase/supabase-js
  pnpm add -D tailwindcss @tailwindcss/vite
  pnpm dlx shadcn@latest init
  ```
- [ ] Copy `frontend/.env.example` → `frontend/.env` and fill in:
  - `VITE_API_BASE_URL` (local: `http://localhost:8000`)
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_ANON_KEY`
- [ ] Create `src/lib/env.ts` — validates all three vars at boot; throws if missing
- [ ] Create `src/lib/supabase.ts` — browser Supabase client using `env.ts` values
- [ ] Create `src/lib/http.ts` — thin `fetch` wrapper: applies base URL, injects `Authorization: Bearer`, handles timeouts, produces typed `ApiError`
- [ ] Create `src/lib/api.ts` — product-level calls: `listThreads()`, `createThread()`, `getMessages(threadId)`
- [ ] Verify app starts: `pnpm dev` → opens in browser without console errors

---

## Phase 9 — Auth UI (Frontend Login)

Analysts must sign in before they can use anything.

- [ ] Create `src/pages/LoginPage.tsx` — email + password form using native `<form>`
- [ ] Wire Supabase `signInWithPassword` / `signUp` via `src/lib/supabase.ts`
- [ ] Create an auth context / hook `src/lib/auth.ts` — exposes `user`, `session`, `signOut`; never passes token through props
- [ ] Create `src/components/ProtectedRoute.tsx` — redirects unauthenticated users to `/login`
- [ ] Set up `src/App.tsx` with React Router:
  - [ ] `/login` → `LoginPage`
  - [ ] `/` → redirects to `/chat`
  - [ ] `/chat` → `ChatPage` (protected)
  - [ ] `/chat/:threadId` → `ChatPage` (protected)
- [ ] Test: sign up with a test email, verify session is stored, verify protected routes redirect correctly

---

## Phase 10 — Chat UI

The main analyst-facing interface.

- [ ] Add AI SDK packages: `pnpm add ai @ai-sdk/react`
- [ ] Create `src/pages/chat/ChatPage.tsx`:
  - [ ] Loads thread list from `api.listThreads()`
  - [ ] Renders sidebar with thread list + "New chat" button
  - [ ] Renders the active thread's chat interface
- [ ] Create `src/components/chat/ChatInterface.tsx`:
  - [ ] Uses `useChat` from AI SDK, transport pointed at `POST /chat/stream` with `Authorization` header
  - [ ] Initializes with `initialMessages` from `api.getMessages(threadId)`
- [ ] Create `src/components/chat/MessageList.tsx` — renders user and assistant messages in order
- [ ] Create `src/components/chat/MessageBubble.tsx` — assistant messages render Markdown; shows streaming indicator
- [ ] Create `src/components/chat/CitationPanel.tsx` — renders citations as expandable cards showing company, filing, date, page, and excerpt
- [ ] Create `src/components/chat/EmptyState.tsx` — shown when thread has no messages; includes 2–3 example analyst questions
- [ ] Handle and display API errors inline (auth failure, retrieval error, grounding failure)
- [ ] Test the full happy path: sign in → ask a question about Apple's 10-K → receive streamed answer with citations

---

## Phase 11 — Polish & Validation

Harden the system for the analyst pilot group.

- [ ] Run `pnpm tsc --noEmit` — zero TypeScript errors
- [ ] Run `pnpm lint` — zero lint errors
- [ ] Run backend tests: `uv run pytest -m "not integration"` — all pass
- [ ] Run backend integration tests: `uv run pytest -m integration` (requires live Supabase + OpenAI)
- [ ] Manually test all 10 example analyst questions from [`docs/client-brief.md`](../client-brief.md)
- [ ] Verify grounding contract: every answer either cites a real passage or explicitly states insufficient evidence
- [ ] Verify auth: a request with an expired/missing token gets `401`, not a server error
- [ ] Verify ownership: user A cannot load user B's threads (should get `403`)
- [ ] Verify CORS: frontend can reach backend locally; check `ALLOWED_ORIGINS` in `app/config.py`

---

## Phase 12 — Deployment (Railway)

Ship it to a URL the analyst pilot group can use.

- [ ] Create a Railway account and a new project
- [ ] Add a **Frontend service**:
  - [ ] Root: `frontend/`
  - [ ] Build command: `pnpm install && pnpm build`
  - [ ] Output: `dist/`
  - [ ] Set env vars: `VITE_API_BASE_URL` (Railway backend URL), `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`
- [ ] Add a **Backend service**:
  - [ ] Root: `backend/`
  - [ ] Start command: `uv run uvicorn app.main:app --host 0.0.0.0 --port $PORT`
  - [ ] Set env vars: all backend env vars from `backend/.env.example`
  - [ ] Set `ALLOWED_ORIGINS` to the Railway frontend service URL
- [ ] Run Alembic migrations against production Supabase: `uv run alembic upgrade head`
- [ ] Run ingestion against production Supabase: `uv run python ingest/run.py`
- [ ] Verify production health: `GET /health` on backend URL returns `200`
- [ ] Share frontend URL with the 5-analyst pilot group
- [ ] Pilot success criterion: each analyst self-reports saving ≥ 3 hours/week after 1 week

---

## Quick Reference — Key Files

| File | Purpose |
|------|---------|
| [`backend/app/config.py`](../../backend/app/config.py) | Single source of truth for all backend env vars |
| [`backend/app/main.py`](../../backend/app/main.py) | FastAPI entrypoint, CORS, health route |
| [`backend/app/auth/dependencies.py`](../../backend/app/auth/dependencies.py) | JWT verification, `get_current_user` dependency |
| [`backend/app/database/models.py`](../../backend/app/database/models.py) | SQLAlchemy table definitions |
| [`backend/app/retrieval/retriever.py`](../../backend/app/retrieval/retriever.py) | Hybrid search entry point |
| [`backend/app/assistant/agent.py`](../../backend/app/assistant/agent.py) | PydanticAI agent definition |
| [`backend/app/api/chat.py`](../../backend/app/api/chat.py) | Chat HTTP routes including streaming endpoint |
| [`frontend/src/lib/env.ts`](../../frontend/src/lib/env.ts) | Single source of truth for all frontend env vars |
| [`frontend/src/lib/api.ts`](../../frontend/src/lib/api.ts) | All backend API calls (uses `http.ts`) |
| [`frontend/src/lib/auth.ts`](../../frontend/src/lib/auth.ts) | Auth context — never pass tokens through props |
| [`docs/architecture.md`](../architecture.md) | Full architecture reference |
| [`docs/client-brief.md`](../client-brief.md) | Client requirements and definition of done |

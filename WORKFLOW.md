# How CodeSentinel works

CodeSentinel has two deployable parts:

| Part | Folder | Stack | Hosted on |
|---|---|---|---|
| Dashboard | `frontend/` | Next.js 15 (App Router), React 19, TanStack Query, Tailwind CSS v4, next-themes, Monaco, Recharts | Vercel (`codesentinel-sigma.vercel.app`) |
| API, webhook receiver and review worker | `backend/` | Node 24, Fastify 5, TypeScript, Drizzle ORM, BullMQ (optional), web-tree-sitter | Render (Docker web service `codesentinel-api`) |
| Database | | PostgreSQL with the `pgvector` extension (PGlite in tests and zero-dependency local runs) | Neon (hosted Postgres) |

The browser only talks to the dashboard origin. Next.js rewrites `/api/*` to the backend
(`BACKEND_INTERNAL_URL`, baked in at build time), so auth cookies stay first-party.

## Request and data flow

```mermaid
flowchart TD
  Browser[Browser] -->|pages| Next[Next.js dashboard<br/>frontend/]
  Browser -->|"/api/* (same origin)"| Next
  Next -->|rewrite to BACKEND_INTERNAL_URL| API[Fastify API<br/>backend/src/app.ts]
  GH[GitHub App] -->|"pull_request webhook<br/>X-Hub-Signature-256"| API
  API -->|verify HMAC, dedupe delivery and commit| WH[WebhookService]
  WH -->|enqueue review| Q{Queue<br/>inline or BullMQ + Redis}
  Q --> Worker[Review worker<br/>in-process or worker.ts]
  Worker --> Engine[ReviewEngine]
  Engine -->|changed symbols| TS[tree-sitter WASM]
  Engine -->|related code| IDX[RepositoryIndexer<br/>pgvector search]
  Engine -->|"bugs / security / performance / readability passes"| LLM[LLM provider<br/>mock or a hosted / local model]
  Engine -->|inline comments + summary| GW[GitHub gateway<br/>Octokit or mock fixtures]
  GW --> GH
  Engine --> DB[(PostgreSQL + pgvector)]
  IDX --> DB
  API -->|reads: stats, reviews, findings, chat| DB
```

Typical sequence for a pull request:

1. GitHub sends `pull_request.opened/synchronize` to `POST /api/webhooks/github`.
2. The raw body is checked against `GITHUB_WEBHOOK_SECRET` (HMAC-SHA256); the delivery id and the
   head commit are deduplicated (`webhook_deliveries`, unique review per commit). The API answers `202`.
3. The queue hands the review to the worker. `QUEUE_MODE=inline` runs it inside the API process (used on
   Render); `bullmq` uses Redis and the separate `worker` process (docker-compose).
4. `ReviewEngine` loads the diff, skips lock/vendored/generated/oversized files, checks the repo's monthly
   token budget, extracts changed functions with tree-sitter, retrieves related chunks from the embedding
   index, then runs the enabled passes with function calling (`report_findings`).
5. Findings are validated, deduped, ranked and capped, stored, and posted back to GitHub as inline
   `suggestion` comments plus one summary comment. Token usage and cost are recorded per pass.
6. The dashboard reads everything through the REST API; maintainers accept or dismiss findings, and anyone
   signed in can chat with a PR (answers are grounded in the findings, diff and index).

## Main components

### Backend (`backend/src`)

| Path | Responsibility |
|---|---|
| `server.ts` | Starts the API, optionally the in-process worker (`RUN_WORKER`) and demo seeding (`SEED_ON_START`). |
| `worker.ts` | Stand-alone queue consumer for the docker-compose `worker` service. |
| `container.ts` | Wires config, database, queue, LLM provider, embeddings, GitHub gateway and services together. |
| `app.ts` | Fastify setup: CORS, cookies, rate limiting, security headers, Swagger (`/docs`), error handling, routes. |
| `config/env.ts` | Zod-validated environment; invalid combinations fail at startup. |
| `routes/` | `health`, `webhooks`, `auth`, `repos`, `reviews`, `findings`, `stats`, `chat`, `users` (all under `/api`). |
| `auth/` | JWT access tokens, rotating refresh tokens with reuse detection, GitHub OAuth, dev/demo login, RBAC. |
| `github/` | Webhook signature check, webhook service, Octokit gateway and the offline mock gateway, comment formatting. |
| `review/` | Review engine, prompts, `.codesentinel.yml` parsing, acceptance tracking, crash recovery of stale reviews. |
| `parsing/` | Unified diff parsing and tree-sitter symbol extraction. |
| `indexing/`, `embeddings/` | Repository chunking and embeddings (hash-based offline, or provider-backed) stored in pgvector. |
| `llm/` | Provider abstraction, pricing table, deterministic mock provider used by default and in tests. |
| `chat/` | PR chat service. |
| `queue/` | Inline queue and BullMQ queue behind one interface. |
| `db/` | Drizzle schema, client (pg or PGlite), migrations runner and seed data. |

### Frontend (`frontend/src`)

| Path | Responsibility |
|---|---|
| `app/login` | Sign-in page: GitHub OAuth when configured, otherwise the demo login form. |
| `app/(dashboard)` | Authenticated pages: Overview (`/`), Repositories, Reviews, review detail (`/reviews/[id]`), Team (`/settings`, admin only). |
| `components/layout` | App shell (sidebar, header, auth guard) and the dark/light theme toggle. |
| `components/review` | Monaco diff viewer with inline findings, finding cards with triage, PR chat panel, reviews table. |
| `components/dashboard` | Stat cards, Recharts charts, budget meter. |
| `lib/api.ts`, `lib/auth.tsx` | Typed API client with automatic access-token refresh; auth context. |
| `app/globals.css` | Theme tokens (CSS variables) for light and dark, card depth effects and background glow. |

Theme: `next-themes` with the `class` strategy. It defaults to the OS preference, stores the choice in
`localStorage` and injects a pre-paint script, so there is no flash of the wrong theme.

## Data model

Tables (see `backend/src/db/schema.ts`, migrations in `backend/drizzle/`):

| Table | Holds |
|---|---|
| `users` | Login, name, avatar, role (`admin`, `maintainer`, `viewer`). |
| `refresh_tokens` | Hashed refresh tokens per user, with rotation family for reuse detection. |
| `installations` | GitHub App installations. |
| `repositories` | Connected repos, status, monthly token budget, index status. |
| `pull_requests` | PR metadata and head/base SHAs. |
| `reviews` | One review per PR commit: status, counts, tokens, cost, duration, model. |
| `review_files` | Per-file review status and skip reasons. |
| `findings` | Severity, category, rule id, file/line, explanation, suggested fix, confidence, triage state. |
| `code_chunks` | Repository code chunks with a `vector` embedding (HNSW, cosine). |
| `llm_usage` | Tokens and cost per LLM call and pass. |
| `chat_messages` | PR chat history. |
| `webhook_deliveries` | Processed delivery ids for idempotency. |

## External services

- **GitHub**: GitHub App (webhooks, review comments) and optional OAuth login. `GITHUB_MODE=mock` replaces it
  with local fixtures, which is what the live demo uses.
- **LLM providers**: hosted APIs or a local Ollama server, selected by `LLM_PROVIDER` (implementations in `backend/src/llm/providers/`); `mock` by default.
- **Redis**: only when `QUEUE_MODE=bullmq`.
- **Neon Postgres**: database for the hosted demo.

## Local setup

```bash
# Everything in Docker (Postgres + Redis + API + worker + seed + dashboard)
docker compose up -d --build        # dashboard http://localhost:20300, API http://localhost:20301

# Or without Docker: in-process Postgres (PGlite) and inline queue
cd backend && npm ci && PORT=20301 DATABASE_DRIVER=pglite SEED_ON_START=true npm run dev
cd frontend && npm ci && npm run dev    # http://localhost:20300, proxies /api to localhost:20301
```

Sign in with one of the seeded users listed in the README's "Demo account" section.

## Tests

```bash
cd backend  && npm run lint && npm run typecheck && npm test      # Vitest unit + integration (PGlite, no services needed)
cd frontend && npm run lint && npm run typecheck && npm test      # Vitest + Testing Library
cd frontend && npx playwright test                                # e2e against a running stack on :20300/:20301
./scripts/smoke.sh                                                # curl smoke test against a running stack
```

CI (`.github/workflows/ci.yml`) runs backend and frontend checks, then the docker-compose stack with the
smoke test and Playwright, and builds both Docker images.

## Deployment

- **Backend (Render)**: Docker web service built from `backend/Dockerfile` (root directory `backend`), free plan,
  health check `/api/health`. It auto-deploys from `main` when files under `backend/` change. It runs with
  `QUEUE_MODE=inline` and `RUN_WORKER=true` (single process), migrates on start (`AUTO_MIGRATE`) and seeds the
  demo data idempotently (`SEED_ON_START`). Free instances sleep after idle time; the first request can take
  about a minute.
- **Frontend (Vercel)**: project `codesentinel`, production alias `codesentinel-sigma.vercel.app`. The Vercel
  project's root directory is the repository root, so Git-triggered builds fail to find the Next.js app;
  production deploys are made from `frontend/` with the CLI:

  ```bash
  cd frontend
  vercel link --yes --project codesentinel
  vercel deploy --prod --yes --build-env BACKEND_INTERNAL_URL=https://codesentinel-api-th9h.onrender.com
  ```

- **Docker / Fly.io**: both apps have production Dockerfiles; see the deployment guide in the README.

## Environment variables

Names only; defaults and descriptions are in `.env.example` and `backend/src/config/env.ts`.

**Backend**

- Server: `NODE_ENV`, `HOST`, `PORT`, `LOG_LEVEL`, `LOG_PRETTY`, `FRONTEND_URL`, `CORS_ORIGINS`, `RATE_LIMIT_MAX`
- Database and queue: `DATABASE_URL`, `DATABASE_DRIVER`, `AUTO_MIGRATE`, `SEED_ON_START`, `REDIS_URL`, `QUEUE_MODE`,
  `RUN_WORKER`, `WORKER_CONCURRENCY`, `STALE_REVIEW_MINUTES`
- Auth: `JWT_SECRET`, `ACCESS_TOKEN_TTL_SECONDS`, `REFRESH_TOKEN_TTL_DAYS`, `COOKIE_SECURE`, `AUTH_DEV_LOGIN`,
  `AUTH_DEV_LOGIN_EXISTING_ONLY`, `ADMIN_GITHUB_LOGINS`
- GitHub: `GITHUB_MODE`, `GITHUB_APP_ID`, `GITHUB_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_CLIENT_ID`,
  `GITHUB_CLIENT_SECRET`, `GITHUB_OAUTH_CALLBACK_URL`, `GITHUB_API_URL`, `GITHUB_WEB_URL`
- LLM and embeddings: `LLM_PROVIDER`, `LLM_MODEL`, `LLM_TIMEOUT_MS`, `LLM_MAX_OUTPUT_TOKENS`, `OPENAI_API_KEY`,
  `OPENAI_BASE_URL`, `ANTHROPIC_API_KEY`, `ANTHROPIC_EFFORT`, `GEMINI_API_KEY`, `OLLAMA_BASE_URL`,
  `EMBEDDING_PROVIDER`, `EMBEDDING_MODEL`
- Cost limits: `DEFAULT_MONTHLY_TOKEN_BUDGET`, `MAX_FILE_CHANGED_LINES`, `MAX_REVIEW_INPUT_TOKENS`, `MAX_INDEX_FILES`

**Frontend**

- `BACKEND_INTERNAL_URL`: backend origin used by the `/api/*` rewrite (build time).

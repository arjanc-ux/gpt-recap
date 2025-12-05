# ChatGPT Wrapped — Build-ready Specification

_Last updated: December 2023_

This document is intentionally self-contained. It packages the full context a senior engineer or autonomous builder (e.g., Claude) needs to implement **ChatGPT Wrapped**: a year-end / period summary that ingests a user's ChatGPT history and produces shareable "wrapped" reports. It includes product goals, user stories, data-collection options, acceptance criteria, API contract, data model, ETL + enrichment plan, UI requirements, privacy/security requirements, deployment notes, sprint tasks, QA checklist, and sample code snippets.

Give this file directly to the implementation team or paste it into a ticketing system to kick off execution.

---

## Table of Contents
- [0. Project Summary (one-liner)](#0-project-summary-one-liner)
- [Primary user story](#primary-user-story)
- [1. Minimum Viable Product (MVP) Requirements](#1-minimum-viable-product-mvp-requirements)
- [2. High-level Architecture & Data Collection Options](#2-high-level-architecture--data-collection-options)
- [3. Data Model (Postgres schema)](#3-data-model-postgres-schema)
- [4. ETL & Enrichment Plan](#4-etl--enrichment-plan)
- [5. API Contract (OpenAPI-style summary)](#5-api-contract-openapi-style-summary)
- [6. Frontend UX & Page Walkthrough](#6-frontend-ux--page-walkthrough)
- [7. Privacy, Consent & Compliance](#7-privacy-consent--compliance)
- [8. Security Checklist & Deployment Notes](#8-security-checklist--deployment-notes)
- [9. Acceptance Criteria](#9-acceptance-criteria)
- [10. Implementation Roadmap & Tickets](#10-implementation-roadmap--tickets)
- [11. Testing & QA Plan](#11-testing--qa-plan)
- [12. Sample Code Snippets](#12-sample-code-snippets)
- [13. Deliverables for the Builder](#13-deliverables-for-the-builder)

---

## 0. Project Summary (one-liner)
Build a user-facing web application that allows users to upload their ChatGPT export (JSON/ZIP) and receive an interactive "Wrapped" report containing top prompts, topics, token usage, favorite assistants/custom GPTs, time-of-day patterns, and social-shareable visuals — with strong privacy controls and the ability to delete or export data.

### Primary user story
> **As a ChatGPT user, I want to upload my ChatGPT export and receive a personalized, privacy-safe "Wrapped" report I can share with friends, so I can reflect on my usage and highlights for a given time period.**

---

## 1. Minimum Viable Product (MVP) Requirements

### Must-haves
1. **Authentication**: Email/password sign-up & login (JWT session) with optional OAuth (Google at minimum).
2. **Onboarding guide**: Wizard that shows (a) why the export is needed, (b) how to request/export from ChatGPT, (c) upload action.
3. **Upload endpoint**: Accepts ChatGPT-exported JSON or ZIP, computes a SHA-256 hash, and stores the raw file encrypted (S3-compatible bucket).
4. **Parser**: Normalizes conversations + messages into Postgres schema defined below.
5. **Core analytics**: Top prompts, top topics (keyword clustering baseline), message counts by day/hour, total estimated tokens, most-used model/assistant, longest conversation, most-active day.
6. **UI**: Interactive report page with charts, shareable image card generator (SVG rendered to PNG), controls to delete/export data.
7. **Privacy**: Explicit consent step before upload, deletion endpoint that purges user data + cached media, audit logging.

### Nice-to-haves (post-MVP)
- Embedding-based topic clustering and fuzzy prompt deduping.
- Sentiment analysis of assistant replies.
- Shareable multi-card templates and scheduled recurring imports.
- Browser extension for continuous capture.
- Premium enrichment (LLM-powered labeling, deeper stats).

---

## 2. High-level Architecture & Data Collection Options

### Tech stack
- **Frontend**: Next.js 14 (App Router) + React + Tailwind CSS + Chart.js/Recharts.
- **Backend**: FastAPI (Python 3.11) with Pydantic v2 for schemas.
- **Queue/Workers**: Celery + Redis (can swap for RQ/BullMQ if Node backend is preferred).
- **Storage**: Postgres (RDS) for structured data; S3-compatible bucket (with SSE) for raw uploads + generated cards.
- **Auth**: JWT tokens (access/refresh) issued by FastAPI; OAuth via next-auth on the frontend hitting backend bridging endpoints.
- **Infra**: Docker Compose for local, Terraform + ECS/Fargate (or Render/Heroku) for production. Use AWS KMS for encryption keys.

### Data collection options
1. **Manual upload (MVP)**: User exports data from chat.openai.com (Settings → Data Controls → Export → receives email with link). Accept JSON bundle or zipped folder.
2. **ZIP ingestion**: Backend unzips server-side, verifies manifest, and processes each conversation JSON file.
3. **Direct JSON**: Accept `conversations.json` if user extracts the root file manually.
4. **Future extension**: Browser extension that periodically fetches data and posts to `/uploads` via API key; not MVP but architecture should allow.
5. **Recurring imports**: Cron job that checks for new files (if user grants continuous access) — flagged as premium.

All ingestion paths converge on the same ETL pipeline.

### Deployment notes
- Use multi-stage Docker builds (one for FastAPI, one for workers, one for Next.js). Share `.env` via secrets manager.
- Provision S3 bucket with lifecycle policy to purge raw uploads after 30 days unless user opts in to retain.
- Enable CloudFront (or Vercel) for frontend, API behind API Gateway / ALB.
- Observability: FastAPI logging to CloudWatch, frontend errors piped to Sentry.

---

## 3. Data Model (Postgres schema)

```mermaid
erDiagram
    users ||--o{ imports : has
    users ||--o| metrics_cache : has
    users ||--o{ deleted_records_log : creates
    imports ||--o{ conversations : contains
    conversations ||--o{ messages : contains

```

| Table | Columns |
| --- | --- |
| **users** | `id UUID PK`, `email TEXT UNIQUE`, `password_hash TEXT`, `created_at TIMESTAMPTZ`, `consent_timestamp TIMESTAMPTZ`, `preferences JSONB` |
| **imports** | `id UUID PK`, `user_id UUID FK -> users`, `filename TEXT`, `file_sha256 TEXT`, `s3_key TEXT`, `status TEXT` (queued, parsing, enriching, done, failed), `created_at TIMESTAMPTZ` |
| **conversations** | `id UUID PK`, `import_id UUID FK -> imports`, `external_chat_id TEXT`, `title TEXT`, `started_at TIMESTAMPTZ`, `ended_at TIMESTAMPTZ`, `model TEXT`, `tokens_estimated INTEGER` |
| **messages** | `id UUID PK`, `conversation_id UUID FK -> conversations`, `role TEXT` (user, assistant, system), `text TEXT`, `timestamp TIMESTAMPTZ`, `tokens_estimated INTEGER` |
| **metrics_cache** | `user_id UUID PK/FK -> users`, `period TEXT` (e.g., `2025` or `2024-Q4`), `payload JSONB`, `computed_at TIMESTAMPTZ` |
| **deleted_records_log** | `id UUID PK`, `user_id UUID FK -> users`, `action TEXT`, `timestamp TIMESTAMPTZ`, `notes TEXT` |

Indexes: `imports(user_id, created_at DESC)`, `conversations(import_id)`, `messages(conversation_id, timestamp)`, `metrics_cache(user_id, period UNIQUE)`.

---

## 4. ETL & Enrichment Plan

1. **Upload validation + storage**
   - Compute SHA-256 to dedupe identical uploads (skip reprocessing if same hash exists).
   - Store raw file in S3 with SSE (S3 managed key or KMS) under `uploads/{user_id}/{import_id}.zip`.
   - Create `imports` row with `status=queued`.

2. **Parsing job**
   - Worker downloads file, unpacks JSON.
   - Validate schema (handle both `conversations.json` and folder of JSON files).
   - For each conversation: insert `conversations` row; for each message insert `messages` row with role/timestamp.
   - Token estimation: use `tiktoken` or fallback `ceil(len(text.split()) * 1.33)`.
   - Mark import `status=parsing` → `status=enriching` when finished.

3. **Enrichment job (premium opt-in, but fallback baseline is free)**
   - Keyword-based topic clustering: TF-IDF of user prompts, KMeans on top terms.
   - Optional embeddings: call OpenAI `/embeddings` with configurable API key; store vector IDs in Redis or `topics` table if added later.
   - Named-entity extraction for PII (SpaCy) and flag prompts that contain high-risk info.
   - Fuzzy prompt dedupe: SimHash or MinHash on normalized prompts.
   - Compute metrics: totals, per-day/hour histograms, longest streak, assistant usage share.
   - Persist computed JSON into `metrics_cache`.

4. **Share card generation**
   - Render SVG templates server-side (Jinja2) -> convert to PNG via `cairosvg` or Puppeteer (headless Chrome). Store in `cards/{user_id}/{period}/card-{type}.png`.
   - Cards respect PII redaction toggle (strip names/topics flagged as sensitive).

5. **Deletion + export**
   - Deletion API invalidates metrics cache, removes S3 objects, purges DB rows in transaction, inserts `deleted_records_log`.
   - Export API streams JSON built from `metrics_cache` + conversation metadata (no full text unless requested).

---

## 5. API Contract (OpenAPI-style summary)

```
POST /api/v1/auth/signup               # email, password
POST /api/v1/auth/login                # returns access + refresh tokens
POST /api/v1/uploads                   # multipart/form-data "file"
GET  /api/v1/uploads/{upload_id}/status
GET  /api/v1/reports/{user_id}?period=YYYY
POST /api/v1/users/{user_id}/delete
POST /api/v1/users/{user_id}/export
POST /api/v1/admin/recompute           # internal (admin JWT)
WS   /api/v1/uploads/{upload_id}/events # optional websocket for progress
```

### Example schemas
- **POST /api/v1/uploads**
  - Response: `{ "upload_id": "uuid", "status": "queued" }`
- **GET /api/v1/uploads/{id}/status**
  - `{ "status": "parsing|enriching|done|failed", "progress": 0-100 }`
- **GET /api/v1/reports/{user}?period=2025**
  ```json
  {
    "summary": {
      "total_messages": 1234,
      "tokens": 45678,
      "top_prompt": "How do I build...",
      "longest_conversation_minutes": 42,
      "most_used_model": "gpt-4"
    },
    "top_prompts": [ {"prompt": "...", "count": 12} ],
    "top_topics": [ {"topic": "productivity", "score": 0.92} ],
    "time_of_day": { "hour_counts": [0,3,10,...] },
    "cards": [ {"type": "top_prompt", "image_url": "s3://..."} ]
  }
  ```
- **POST /api/v1/users/{user}/delete** → `{ "deleted": true }`
- **POST /api/v1/users/{user}/export** → streams JSON/CSV archive.

Authentication: Bearer tokens. Apply rate limits (e.g., 60 uploads/hour per user) & request validation. All admin routes require special scope claim.

---

## 6. Frontend UX & Page Walkthrough

1. **Landing / Marketing page**
   - Hero with "ChatGPT Wrapped" pitch, CTA (Sign up), privacy callout, sample cards carousel.

2. **Signup / Login**
   - Email/password, Google OAuth. Passwordless via magic link is optional backlog.

3. **Dashboard / Upload wizard**
   - Step 1: Why we need export (privacy text + consent checkbox).
   - Step 2: Visual instructions (screenshots) for exporting from ChatGPT.
   - Step 3: File uploader with drag & drop + file validation (JSON or ZIP, < 200 MB for MVP).

4. **Upload progress modal**
   - Poll `/uploads/{id}/status` every 5 seconds or subscribe to WebSocket events.
   - States: queued, parsing, enriching, done, failed (with retry CTA).

5. **Report page**
   - Hero card summarizing totals.
   - Metric tiles: total messages, tokens, hours saved, longest conversation, favorite assistant.
   - Charts: prompt frequency bar chart, weekday/time heatmap, topic bubble chart.
   - Prompt list with search + deduped prompts.
   - Share button launching modal to choose card template + redaction toggle.

6. **Settings**
   - Manage profile, toggle premium enrichment, download export, request deletion (with confirmation + 2FA email code optional).

7. **Share card templates**
   - Single image (1200x630) with Top Prompt, Top Topic, total messages, time period.
   - Multi-card pack (3–5 slides) for Instagram stories.
   - Redaction checkbox: "Redact personal data from shareable images" (on by default for new users).

Accessibility: follow WCAG AA, focus states, keyboard nav for wizard + charts.

---

## 7. Privacy, Consent & Compliance
- **Consent modal** (before upload) describing: what data is imported, retention period, deletion rights, support contact.
- **Data minimization**: keep parsed conversations + metrics; auto-delete raw uploads after 30 days (configurable).
- **Deletion API**: purges DB rows, S3 objects, cached cards; log entry in `deleted_records_log` (immutable).
- **Export button**: downloads processed metrics JSON + anonymized conversation indices.
- **Audit logs**: store consent timestamp, deletion requests, enrichment opt-in/out history.
- **PII handling**: detection pipeline flags prompts containing emails, phone numbers, etc.; redaction toggles for share cards.
- **Compliance**: align with GDPR-style rights (access, delete), publish privacy policy, designate DPO contact email.

---

## 8. Security Checklist & Deployment Notes
- TLS everywhere (HTTPS front/back).
- S3 bucket with SSE-S3 or SSE-KMS; restrict access via IAM roles.
- Postgres encryption at rest (managed RDS) + automated backups encrypted.
- Rotate API keys (OpenAI, email provider) using Secrets Manager.
- Rate limiting + WAF to deter abuse.
- Input validation + content sanitization to avoid injection.
- Secrets never logged; debug logs redacted.
- CICD: run lint + tests + security scanning (Bandit, npm audit).
- Observability: structured logs, metrics (Prometheus), alerts for worker backlog.

---

## 9. Acceptance Criteria
1. **Upload flow**: User can upload valid ChatGPT export ≤ 100 MB and receives status updates; parsed conversations appear in DB within 10 minutes.
2. **Parser correctness**: For reference sample export, 100% of messages stored with accurate timestamps, roles, text content.
3. **Metrics accuracy**: Aggregations from sample dataset match reference JSON (±1% for token estimates).
4. **Deletion**: Calling Delete removes user data from DB + S3; auditor can verify via `deleted_records_log` entry with timestamp + action.
5. **Share cards**: Generated PNGs render correctly on Twitter/X + Instagram; when redaction toggle enabled, no raw PII (names/emails) visible.
6. **Privacy**: Consent modal recorded before upload; metrics cannot be accessed without consent timestamp.

---

## 10. Implementation Roadmap & Tickets

| ID | Title | Description | Acceptance Criteria | Est. Hours | Owner | Dependencies |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | Project scaffold | Set up monorepo (FastAPI backend + Next.js frontend), CI, Docker Compose, linting. | Repos build locally, sample health checks pass. | 12 | Backend lead | — |
| T2 | User auth | Email/password auth with JWT + password hashing; basic frontend forms. | Signup/login works; tokens stored securely. | 16 | Backend + Frontend | T1 |
| T3 | Upload API + S3 storage | Multipart upload, hash dedupe, store encrypted S3 object, create import row. | Upload returns ID; S3 object visible; dedupe prevents rerun. | 18 | Backend | T1 |
| T4 | Upload wizard UI | 3-step onboarding, consent checkbox, file validation, progress modal placeholder. | Users guided through flow; invalid files rejected client-side. | 14 | Frontend | T3 |
| T5 | Parser job | Worker downloads upload, parses conversations/messages into Postgres. | Sample export ingested, messages visible in DB. | 20 | Backend (worker) | T3 |
| T6 | End-to-end test | Automated test from upload → parsed DB using sample export fixture. | CI test passes referencing fixture. | 10 | QA/Backend | T5 |
| T7 | Upload status API + polling | Endpoint + WebSocket (optional) plus frontend polling UI. | Progress updates visible; failure states surfaced. | 12 | Backend + Frontend | T3, T5 |
| T8 | Metrics computation | Compute top prompts/topics, histograms, tokens, longest conversation; store in metrics_cache. | Metrics API returns correct sample output. | 18 | Backend | T5 |
| T9 | Report UI + charts | Build interactive report page using metrics API, charts, share CTA. | Charts render sample data; responsive layout. | 20 | Frontend | T8 |
| T10 | Share card generator | SVG templates + PNG rendering, storage, API to fetch URLs. | Generated cards accessible; share modal works. | 22 | Backend + Frontend | T8 |
| T11 | Delete/export flows | Delete API with audit log + Export endpoint; frontend settings page. | Deletion removes data; export downloads JSON. | 16 | Backend | T8 |
| T12 | Redaction option | PII detection + redaction toggle integrated with card generator. | Cards hide flagged content when toggle on. | 12 | Backend | T10, T11 |
| T13 | E2E tests & load testing | Cypress (or Playwright) tests + worker load test for 100 MB file. | Tests pass; load report shared. | 14 | QA | T7–T12 |
| T14 | Embedding-based clustering | Optional premium stage using OpenAI embeddings; toggle in settings. | Topics improved; fallback to baseline if disabled. | 18 | Backend | T8 |
| T15 | Browser extension PoC | Capture new chats and push to uploads API with API key auth. | Extension records conversation, appears in UI. | 24 | Frontend | T3, T5 |
| T16 | Billing & premium gating | Stripe integration, paywall enrichment features. | Paid users can enable enrichment; billing events logged. | 20 | Full-stack | T12, T14 |

---

## 11. Testing & QA Plan
- **Unit tests**: Parser (timestamps, role mapping, malformed JSON handling), token estimator, topic clustering fallback.
- **Integration tests**: Sample export fixture → hits Upload API → waits for worker completion → validates metrics JSON equals reference.
- **Security tests**: Verify S3 permissions, rate limiting, SQL injection attempts, JWT token misuse.
- **Load tests**: Parsing job for 100 MB upload completes within SLA (≤10 min) under 3 concurrent uploads.
- **Manual QA**: UI walkthrough on Chrome/Safari/Firefox + iOS Safari; share card redaction visual check; mobile screen tests.
- **Regression**: Ensure Delete flow removes records and metrics can't be fetched after deletion.

---

## 12. Sample Code Snippets

### FastAPI upload endpoint (simplified)
```python
from fastapi import FastAPI, UploadFile, Depends
from uuid import uuid4

app = FastAPI()

@app.post("/api/v1/uploads")
async def upload(file: UploadFile, user=Depends(require_user)):
    contents = await file.read()
    file_hash = sha256(contents).hexdigest()
    import_id = uuid4()
    s3_key = store_file(user.id, import_id, contents)
    create_import(user.id, import_id, file.filename, file_hash, s3_key)
    enqueue_parse_job(import_id)
    return {"upload_id": str(import_id), "status": "queued"}
```

### Parser job pseudocode
```python
def parse_import(import_id):
    raw_path = download_from_s3(import_id)
    payload = load_export(raw_path)
    for convo in payload["conversations"]:
        conversation_row = create_conversation(import_id, convo)
        for message in convo["messages"]:
            save_message(conversation_row.id, message)
    mark_import_status(import_id, "enriching")
```

### SVG share card template (simplified)
```svg
<svg width="1200" height="630" xmlns="http://www.w3.org/2000/svg">
  <rect width="100%" height="100%" rx="24" fill="#0f172a" />
  <text x="60" y="120" fill="#e2e8f0" font-family="'Inter', sans-serif" font-size="48">
    Your ChatGPT Wrapped — 2025
  </text>
  <text x="60" y="220" fill="#38bdf8" font-size="36">Top Prompt: "..."</text>
  <text x="60" y="300" fill="#f8fafc" font-size="28">Total messages: 1,234</text>
</svg>
```

---

## 13. Deliverables for the Builder
Provide the following artifacts to Claude (or the engineering team) so they can begin implementation immediately:

1. **This specification document** (`CHATGPT_WRAPPED_SPEC.md`).
2. **Sample ChatGPT export fixture** (JSON/ZIP) — attach in your ticketing system or S3 bucket so developers can run parser tests. *(Note: include `sample_exports/sample-conversations.json` when handing off.)*
3. **Reference metrics JSON** produced from the sample export, used for acceptance tests.
4. **High-fidelity share card mockups** (Figma or exported PNG) illustrating layout, typography, and color palette.
5. **Infrastructure templates**: Docker Compose file + `.env.example` describing required env vars (S3 bucket, DB URL, Redis URL, OpenAI key, JWT secrets). If not yet created, describe expectations in the ticket.
6. **Access details**: Credentials or instructions for S3 bucket, database, and any third-party APIs (OpenAI, email provider). Use secure secret-sharing.

With the above package, an autonomous builder can spin up the environment, follow the roadmap, and deliver ChatGPT Wrapped end-to-end.

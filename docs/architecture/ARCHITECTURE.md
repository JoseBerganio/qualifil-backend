# Architecture

Status key: **Established** (decided), **Proposed** (recommended, awaiting confirmation), **Open** (undecided).

## 1. Principles

1. The backend is authoritative for business logic and data. Clients render and call.
2. Deterministic rules decide eligibility. The LLM interprets and explains, and can never change a rule result.
3. Humans keep authority over residency verification, document escalation, and selection.
4. Tenancy comes from the authenticated identity, never from request parameters.
5. Contract first: the API contract changes before or with code.
6. Modular monolith plus one internal AI service. No further splitting.
7. Send the minimum data to AI services. Documents never leave the backend network.
8. Visibility is not authority: seeing a record never implies the right to act on it.

## 2. System context

```mermaid
flowchart LR
  R[Resident app] -->|HTTPS| NX[Nginx]
  W[Web portal] -->|HTTPS| NX
  subgraph Private network
    NX --> API[Django + DRF API]
    API --> DB[(PostgreSQL 18 + pgvector)]
    API --> S3[(S3-compatible private bucket)]
    API --> RD[(Redis)]
    RD --> WK[Celery workers + Tesseract]
    WK --> DB
    WK --> S3
    API -->|minimized text only| AI[FastAPI AI service<br/>embed, rerank, interpret, explain]
  end
  AI -->|minimized prompts| LLM[Claude Haiku 5.5 API]
```

The thesis network figure separates application, database, and storage servers. Logically that separation is kept. Physically, development and the pilot may run on one machine through Docker Compose.

## 3. Backend structure

Each Django app follows the same layering:

- `views` (DRF): thin. Parse, call a service, serialize.
- `services`: use cases. Permission checks, state transitions, audit writes.
- `selectors`: reads. Every query goes through a **scoped queryset** (`for_identity(identity)`).
- `models`: data and constraints only.
- `domain`: pure Python with no ORM or network imports (state machines, rule engine, matching). Easy to unit test.

External systems sit behind adapters: `ai_client`, `storage`, `ocr`. In v0.1 only eligibility is stubbed. The OCR and AI adapters are introduced in v0.3 and v0.4.

Scoping rule: a test walks every registered route and fails if a view returns data without going through a scoped selector.

## 4. Data model

| Entity | v0.1 fields | Added later |
|---|---|---|
| LGU | `name` | |
| Barangay | `lgu_id`, `name` | |
| User | `role` (RESIDENT, BARANGAY, LGU, SUPERADMIN), `lgu_id` / `barangay_id`, `account_status`, `consent_version`, `consent_at` | |
| ResidentProfile | 1:1 user, `barangay_id`, `full_name`, `birthdate`, `address_line`, `residency_status`, `residency_remark` | Structured attributes (v0.2), duplicate flag (v0.2) |
| ResidentDocument | `profile_id`, `type`, `storage_key`, `content_type`, `size`, `uploaded_at` | `status`, `ocr_result`, `remarks` (v0.3) |
| AssistanceProgram | `lgu_id`, `name`, `description`, `status` (DRAFT, PUBLISHED, ARCHIVED) | `external_key` (v0.2), `index_status` (v0.4) |
| Application | `profile_id`, `program_id`, `status`, immutable `snapshot` (JSONB), `submitted_at` | `barangay_review`, `escalation_reason`, `version` (v0.2) |
| DistributionRecord | `application_id` (1:1), `recorded_by`, `recorded_at`, `note` | |
| AuditLog | actor, role, action, entity, previous and new state, timestamp (append-only) | |
| ProgramRule, ProgramDocumentRequirement | | v0.2 |
| DuplicateFlag | | v0.2 |
| KnowledgeChunk | | v0.4 |
| MessageThread / Message | | v0.4 |

Account status and residency status are separate. Choosing a barangay at registration does not verify residency.

## 5. State machines

Every transition goes through a guard function and writes an `AuditLog` entry.

**ResidencyStatus:** `UNVERIFIED → PENDING_REVIEW → VERIFIED | NEEDS_CORRECTION | REJECTED`. From `NEEDS_CORRECTION` the resident resubmits to `PENDING_REVIEW`.

**DocumentStatus:** `OCR_PROCESSING → AUTO_CONSISTENT | FLAGGED_FOR_REVIEW`. Then `BRGY_VERIFIED`, `NEEDS_REPLACEMENT` (resident re-uploads), or `ESCALATED → LGU_VERIFIED`.

**ApplicationStatus (v0.3.0):**

**Selection (v0.1):** LGU may select only an application in `SUBMITTED` whose resident is `VERIFIED`. Otherwise `409`. The full barangay-review guard and `version` concurrency arrive in v0.2.

## 6. Core flows

**Eligibility.** `evaluate(profile, program)` returns per-criterion `{rule_id, status, reason_code}`. A criterion is `unknown` when the attribute is empty or a required document is missing. Results are deterministic and reproducible.

**Discovery.**
1. Django sends the resident's text to the AI service `/interpret`, which returns structured intent (language, needs, sector hints). Retrieval runs on this normalized intent, which also helps Hiligaynon queries.
2. Django filters published programs for the resident's LGU in SQL.
3. Django embeds the intent via `/embed` and runs pgvector similarity (top 20).
4. `/rerank` narrows to the top 5.
5. Results are merged and ranked. Every cited program ID must exist in the retrieved set.
6. On any AI timeout or failure, fall back to structured search.

**Explanations.** Django sends the engine's per-criterion results plus the language to `/explain`. The AI service returns text **keyed by `rule_id`**. Statuses are always rendered from the engine's output, so the LLM cannot flip a verdict.

**Knowledge base.** PostgreSQL is the source of truth. `seed/programs/*.json` bootstraps development and test data (`seed_programs`, idempotent by `external_key`). On publish or update, Django generates a knowledge JSON document from the program, rules, and requirements, chunks it, embeds it through the AI service, and stores the chunks. `index_status` moves `STALE → INDEXING → CURRENT | FAILED`. An export command writes the same JSON for reproducibility.

**Document processing.** Upload goes through the API (validation, re-encoding), then to the private bucket. A `202` is returned. A Celery worker preprocesses the image, runs Tesseract, parses fields by document type, and compares them to the profile with normalized fuzzy matching. Result: `AUTO_CONSISTENT` or `FLAGGED_FOR_REVIEW` with notes.

**Submission.** Check residency, build the snapshot (profile, program rules, assessment, document references), set `SUBMITTED`. The snapshot never changes afterward.

## 7. AI service (proposed contract)

Internal, stateless, no database access, no document access, authenticated with a service token on the private network.

| Endpoint | Input | Output |
|---|---|---|
| `POST /v1/embed` | texts | vectors |
| `POST /v1/rerank` | query, candidate texts | scores |
| `POST /v1/interpret` | resident text, language hint | structured intent |
| `POST /v1/explain` | per-criterion results, language | text keyed by `rule_id` |

Django validates every response (schema, IDs exist, languages match) before using it. Models load at startup with a health endpoint. Every call from Django has a timeout and a fallback.

## 8. API conventions

- REST over JSON at `/api/v1`. OpenAPI from drf-spectacular, committed to `docs/api/`, drift checked in CI.
- Errors use a custom DRF exception handler producing `application/problem+json` with a stable `code`.
- UUID ids, UTC ISO 8601 timestamps, `UPPER_SNAKE_CASE` enums.
- Lists use `limit` / `offset` with a total.
- Application submit accepts an `Idempotency-Key`.
- Language from `Accept-Language` (`en`, `tl`, `hil`).
- Additive changes are non-breaking; breaking changes need a new version.
- Contract changes are recorded in the CHANGELOG Contract section and tagged `contract-change` in both client repos.

## 9. Deployment

Docker Compose services: v0.1: api, postgres, minio. v0.3 adds redis and worker. v0.4 adds ai-service. nginx added when HTTPS termination is needed (v0.5 at latest). The audit table is protected by a PostgreSQL trigger that rejects `UPDATE` and `DELETE`.

## 10. Decisions

| ID | Decision | Status |
|---|---|---|
| 001 | Superadmin is technical-only | Established |
| 002 | Hierarchy LGU → Barangays → Residents | Established |
| 003 | Residency verification combines self-declaration, records, documents | Established |
| 004 | Verified residency required to submit; enforced server-side | Established |
| 005 | Three repos: backend, mobile, web | Established |
| 006 | Per-repo sprint roadmaps with shared integration milestones | Established |
| 007 | Every sprint has a code study session | Established |
| 008 | Django + DRF + Django ORM + SimpleJWT | Established (tech-stack file) |
| 009 | PostgreSQL 18 + pgvector (verify build compatibility) | Established |
| 010 | REST + OpenAPI via drf-spectacular, `/api/v1`, problem+json | Proposed |
| 011 | Celery + Redis for OCR and indexing | Established |
| 012 | Web: React + TS + Vite + Tailwind + shadcn/ui. Mobile: React Native + Expo | Established |
| 013 | Claude Haiku 5.5 behind an adapter; model reviewed after evaluation | Established (model), Proposed (adapter) |
| 014 | Discovery is separate from formal eligibility | Proposed |
| 015 | Tenancy via scoped querysets, enforced by a route-scan test | Proposed |
| 016 | AI service lives in `qualifil-backend/ai-service/`; internal, stateless, no DB or documents | Proposed |
| 017 | Postgres is source of truth; JSON seed bootstraps; knowledge JSON generated on publish | Proposed |
| 018 | S3-compatible private bucket; uploads and downloads through authorized API | Proposed |
| 019 | Applications visible to barangay and LGU simultaneously; distinct authority; selection gated by barangay review | Proposed (deferred to v0.2; validate in interviews) |
| 020 | Messaging: resident↔barangay and barangay↔LGU; no resident↔LGU | Established |
| 021 | Superadmin audit view shows redacted technical metadata only | Established |
| 022 | v0.1.0 is a basic skeleton; models grow by additive migrations | Established |
| 023 | Nginx and MinIO are deployment details outside tech-stack.docx; add them there | Proposed |

## 11. Open questions

1. Is barangay clearance mandatory in practice, and what happens if a barangay never acts (audited LGU "take over review")?
2. Does `AUTO_CONSISTENT` ever suffice without a human document check?
3. Supported document types and upload limits (set in the v0.1 contract).
4. Duplicate matching indicators and protection against false flags.
5. Prompt and response log retention for evaluation.
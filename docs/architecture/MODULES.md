# Modules

## Backend apps (`backend/apps/`)

| App | Responsibility | Introduced |
|---|---|---|
| `core` | Settings helpers, error model, pagination, clock, base scoped queryset | v0.1 |
| `accounts` | Users, roles, login, tokens, password hashing, superadmin provisioning | v0.1 |
| `orgs` | LGU and Barangay | v0.1 |
| `audit` | Append-only audit log, query endpoints | v0.1 (viewer v0.5) |
| `residents` | Profile, residency state machine, registration, consent | v0.1 (attributes v0.2) |
| `duplicates` | Duplicate detection and review | v0.2 |
| `documents` | Upload, validation, storage adapter, authorized retrieval, document state | v0.1 (status machine v0.3) |
| `ocr` | Preprocessing, Tesseract, field parsers, consistency checks, Celery tasks | v0.3 (no stub) |
| `programs` | Programs, rules, requirements, publish, seed loader | v0.1 (rules v0.2) |
| `eligibility` | Pure rule engine and field catalog | stub v0.1, real v0.2 |
| `knowledge` | Knowledge JSON, chunking, indexing, vector retrieval | v0.4 |
| `discovery` | Orchestrates intent, retrieval, rerank, explanation, fallback | v0.4 (no stub) |
| `applications` | Application, snapshot, status, barangay review, concurrency version | v0.1 (review track and version v0.2) |
| `review` | Clear, escalate, select, exports | select v0.1; clear/escalate and exports v0.2 |
| `distribution` | Distribution records | v0.1 |
| `messaging` | Case-scoped threads | v0.4 |
| `dashboard` | Role-scoped summary counts | v0.5 |

Adapters in ai_client (v0.4), storage (v0.1), ocr (v0.3).

## AI service (`ai-service/`)

| Part | Responsibility |
|---|---|
| `embed` | Qwen3-Embedding-0.6B |
| `rerank` | Qwen3-Reranker-0.6B |
| `llm` | Claude Haiku 5.5 client, prompt templates for `interpret` and `explain` |
| `api` | The four endpoints, service-token auth, health and readiness |

## Dependency rules

1. Apps call each other through `services` or `selectors`, never another app's models directly.
2. `eligibility` and all state machines are pure: no ORM, network, or LLM imports.
3. `discovery` and the AI service receive eligibility results **as data** and cannot change them.
4. `audit` is write-only for other apps. Nothing edits or deletes audit rows.
5. Only `accounts` resolves identity. Other apps take the resolved identity from the request.
6. Views stay thin; business logic lives in services.
7. The AI service never touches the database or documents.

## Web modules (`qualifil-web`)

| Module | Contents |
|---|---|
| `shell` | Login, token handling, role-guarded routing, 403 page |
| `barangay` | Residency queue, resident detail, duplicate comparison, applications with Clear / Escalate |
| `lgu` | Programs, rule builder, applicant table with review state, gated selection, distribution, escalated documents, knowledge-base controls |
| `superadmin` | Account provisioning only |
| `shared` | Document viewer, messaging drawer, tables, audit viewer |
| `api` | Client generated from the OpenAPI file |

## Mobile modules (`qualifil-mobile`)

Unchanged from the first draft: `navigation`, `auth`, `residency`, `profile`, `programs`, `eligibility`, `documents`, `applications` (tracker also shows barangay review state), `discovery`, `messaging`, `i18n`, `offline-cache`, `api`.
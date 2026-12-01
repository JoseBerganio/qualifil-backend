# qualifil-backend: Implementation Roadmap

Per-sprint detail goes in `sprint/SPRINT-XX.md`. This file is the overview.

| Sprint | Theme | Unlocks for clients |
|---|---|---|
| v0.1.0 | Walking skeleton: auth, tenancy, state machines, stubs | End-to-end flow with fake eligibility, OCR, discovery |
| v0.2.0 | Rule engine, duplicates, snapshots, exports | Real eligibility breakdown, rule builder, exports |
| v0.3.0 | Async OCR and consistency pipeline | Document status, remarks, escalation |
| v0.4.0 | AI service, RAG, LLM guidance, messaging | Conversational discovery, action plans, messages |
| v0.5.0 | Hardening, dashboards, audit, benchmarks | Overview cards, audit viewer, field-test readiness |

## Integration milestones

| Milestone | After | Check |
|---|---|---|
Resident registers, gets approved, submits; LGU selects; distribution recorded, on real devices (remove "barangay clears")
| M2 | v0.2.0 | LGU builds a multi-rule program; resident sees met / unmet / unknown |
| M3 | v0.3.0 | Flagged document, correction remark, re-upload, verification loop |
| M4 | v0.4.0 | A program published in the portal is discoverable by natural-language query in all three languages |
| M5 | v0.5.0 | Field-test build; benchmarks reproducible |

---

## v0.1.0: Walking skeleton (basic)

Goal: one resident can register, get verified, submit, be selected, and be marked distributed, entirely through the API, with tenancy and audit correct from day one. Models are deliberately minimal and grow by additive migrations in later sprints.

**Checkpoint A: foundation (thin vertical slice first)**
- Repo, Docker Compose (`api`, `postgres`, `minio`), GitHub Actions (lint, tests, migration check, OpenAPI drift check).
- Django project, `core`, `accounts`, `orgs`, `audit` apps. Error model (problem+json), drf-spectacular.
- Models: LGU, Barangay, User, AuditLog.
- Argon2 hasher, SimpleJWT with rotation and blacklist, role permissions, scoped querysets.
- Audit log with the `UPDATE` / `DELETE` rejection trigger.
- **Slice proof before anything else:** register, login, one scoped read (`GET /me`), one audit entry written.
- Route-scan test (every route must use a scoped selector or be explicitly allowlisted).

**Checkpoint B: flow**
- Models: ResidentProfile, ResidentDocument, AssistanceProgram, Application, DistributionRecord.
- Registration with consent version and timestamp. Residency state machine (all five states).
- Authenticated multipart upload to the S3 adapter, content-type sniffing, size cap, random object names, role-gated download with audit.
- Program create, edit, publish (basic fields only). Published-program list for residents.
- Eligibility **stub** endpoint (fixed `met` / `unmet` / `unknown` per program, clearly marked fake).
- Application submit with the server-side residency gate and a basic snapshot (profile fields, program id and name).
- LGU select / not select (rule: status `SUBMITTED` and residency `VERIFIED`). Barangay has read-only application list.
- Distribution record endpoint. Superadmin provisioning, blocked from operational routes.

**Out of scope (moved)**
| Item | Moves to |
|---|---|
| `barangay_review` (clear / escalate), selection guard `409` reason codes | v0.2.0 |
| Application `version` concurrency, `Idempotency-Key` | v0.2.0 |
| Structured profile attributes, `ProgramRule`, `ProgramDocumentRequirement` | v0.2.0 |
| `DuplicateFlag` | v0.2.0 |
| Document `status`, `ocr_result`, remarks, Redis, Celery, Tesseract | v0.3.0 |
| `KnowledgeChunk`, pgvector, `index_status`, `external_key`, AI service | v0.4.0 |
| Messaging, Nginx, rate limiting, dashboards | v0.4.0 / v0.5.0 |

**Exit criteria**
- Unverified resident gets `403` on submit through the raw API.
- Barangay users cannot read or mutate records outside their `barangay_id`.
- LGU users cannot read or mutate records outside their `lgu_id`.
- Superadmin can provision accounts but gets `403` on resident, application, and selection routes.
- Every state transition writes an audit entry; `UPDATE` / `DELETE` on audit rows is rejected by the database.
- The full flow (register, upload, approve, submit, select, distribute) runs end to end through the API.

## v0.2.0: Rule engine, duplicates, snapshots, exports

Note: this sprint is now heavy. If it slips, split into v0.2.0 (rules, snapshots, exports) and v0.2.1 (duplicates, review track, concurrency)

- `barangay_review` (`PENDING`, `CLEARED`, `ESCALATED`; escalation requires a remark) and the selection guard with `409` reason codes.
- Application `version` check (stale version returns `409`) and `Idempotency-Key` on submit.
- Structured profile attributes (demographic, household, income, sector) added by migration.
- Field catalog and `ProgramRule` operators (`==`, `!=`, `<`, `<=`, `>`, `>=`, `IN`, `EXISTS`). Derived values (such as age) computed from birthdate.
- `ProgramDocumentRequirement`. `EligibilityEngine.evaluate()` with `met` / `unmet` / `unknown` and reason codes.
- `seed_programs` command (idempotent). Seeds come from three to five real programs gathered in interviews. Extend operators now if they need more.
- Endpoint to test a program against a resident profile (for the web rule builder).
- Non-blocking duplicate detection with review states.
- Snapshot includes program rules and the assessment.
- Applicant filters (met count, review state), CSV and JSON export.

**Exit criteria**
- Unit tests cover boundary values, missing optional fields (`unknown`), and multi-rule programs.
- Editing a threshold after submission does not change the stored snapshot.
- A name and birthdate match flags for review and still creates the account.

## v0.3.0: Async OCR and consistency pipeline

- Add Redis and the Celery worker to Compose. Add document status, ocr_result, remarks fields by migration.
- Celery workers with Tesseract (English and Filipino). Upload returns `202`.
- Preprocessing (grayscale, deskew, adaptive threshold), per-document-type field parsers.
- Name normalization (middle names, suffixes, Ñ), fuzzy matching for names and addresses.
- Confidence thresholds calibrated on a small set of consented or synthetic samples.
- `FLAGGED_FOR_REVIEW` with discrepancy notes; verify, `NEEDS_REPLACEMENT` with required remark, escalate, LGU verify.
- Clearing a barangay review is blocked while flagged documents remain.

**Exit criteria**
- Blurry, unreadable, and mismatched uploads flag automatically with notes.
- The sample set and measured extraction accuracy are recorded for the thesis.

## v0.4.0: AI service, RAG, LLM guidance, messaging

- `ai-service` (FastAPI): `/embed`, `/rerank`, `/interpret`, `/explain`, health and readiness, service-token auth. Add it to Compose.
- Measure memory and latency of both Qwen models on the target server. Record results (feeds the thesis hardware table).
- Knowledge indexing on publish: knowledge JSON, chunking, embeddings, `index_status`, re-index endpoint.
- Discovery pipeline: SQL filter, vector retrieval, rerank, validation, fallback to structured search.
- Explanations keyed by `rule_id` in English, Tagalog, Hiligaynon. Prompt-injection test cases.
- Messaging: resident↔barangay and barangay↔LGU, case-scoped.
- Labeled evaluation set per language, Hiligaynon reported separately.

**Exit criteria**
- Output cites only active programs and never contradicts the rule engine.
- Queries in all three languages return relevant programs and localized guidance.
- With the AI service stopped, discovery still works through structured search.

## v0.5.0: Hardening, dashboards, audit, benchmarks

- Rate limiting, strict CORS, HTTPS enforcement, security headers.
- Database indexes (`barangay_id`, `lgu_id`, `application_status`, vector index) and connection pooling.
- Role-scoped dashboard endpoints and a filterable audit query endpoint (superadmin sees redacted metadata).
- Retention and deletion tooling, backup and restore test.
- Benchmark harness: rule-engine precision, retrieval relevance, OCR accuracy, latency.

**Exit criteria**
- Zero unauthorized cross-tenant access in the automated suite.
- P95 under 300 ms for non-LLM endpoints under simulated load.
- Benchmarks produce reproducible logs for the thesis.
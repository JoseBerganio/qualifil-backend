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
| M1 | v0.1.0 | Resident registers, gets approved, submits; barangay clears; LGU selects; distribution recorded, on real devices |
| M2 | v0.2.0 | LGU builds a multi-rule program; resident sees met / unmet / unknown |
| M3 | v0.3.0 | Flagged document, correction remark, re-upload, verification loop |
| M4 | v0.4.0 | A program published in the portal is discoverable by natural-language query in all three languages |
| M5 | v0.5.0 | Field-test build; benchmarks reproducible |

---

## v0.1.0: Walking skeleton

Large sprint, so two internal checkpoints.

**Checkpoint A: foundation**
- Repo, Docker Compose (`api`, `postgres`, `redis`, `minio`, `nginx`), GitHub Actions (lint, tests, migration check, OpenAPI drift check).
- Django project, apps from MODULES.md, error model, drf-spectacular.
- **Endpoint inventory** in the OpenAPI file (register, login, profile, residency actions, documents, programs CRUD and publish, application submit, review clear and escalate, select, distribution, account provisioning). This is the v0.1 definition of done for client teams.
- Models: LGU, Barangay, User, ResidentProfile, AssistanceProgram, ResidentDocument, Application, DistributionRecord, AuditLog.
- Argon2 hasher, SimpleJWT with rotation and blacklist, RBAC, scoped querysets with the route-scan test.
- Audit log with the `UPDATE` / `DELETE` rejection trigger.

**Checkpoint B: flow**
- Registration with consent record. Residency state machine including `NEEDS_CORRECTION`.
- Authenticated multipart upload to the S3 adapter, re-encoding, role-gated retrieval with audit.
- Submit with the server-side residency gate and a basic snapshot.
- `barangay_review` (clear, escalate with remark), selection guard returning `409` with reason codes, application `version` checks.
- Distribution endpoints, superadmin provisioning blocked from operational routes.
- Deterministic stubs for `DiscoveryService`, `EligibilityEngine`, `OCRService`.

**Exit criteria**
- Unverified resident gets `403` on submit through the raw API.
- Barangay users cannot read or mutate records outside their `barangay_id`.
- LGU cannot select an application whose barangay review is not cleared (or resolved after escalation).
- A stale application `version` returns `409`.
- Superadmin can provision accounts but cannot approve or select.
- Every state transition writes an audit entry.
- The full flow runs end to end against stubs.

## v0.2.0: Rule engine, duplicates, snapshots, exports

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
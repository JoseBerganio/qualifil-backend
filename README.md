# qualifil-backend

Backend for **Qualifil**, a government assistance matching and document processing system. It is the authoritative source of business rules and data for both client apps.

| Repository | Role | Users |
|---|---|---|
| **qualifil-backend** (this repo) | API, domain logic, database, OCR, AI orchestration, security, audit. Also contains the `ai-service/` | Consumed by both clients |
| qualifil-mobile | Resident mobile app | Residents |
| qualifil-web | Government web portal | Barangay personnel, LGU personnel, superadmin |

**Status:** pre-v0.1.0 (planning, scope rescoped to basic skeleton).

## Stack

| Area | Choice |
|---|---|
| Framework | Python, Django, Django REST Framework, Django ORM |
| Database | PostgreSQL 18 with pgvector (pgvector installed in v0.4) |
| Auth | SimpleJWT (rotating refresh tokens with blacklist); Argon2id via Django password hashers |
| Background jobs | Celery + Redis (from v0.3) |
| OCR | Tesseract (runs in Celery workers) |
| AI | Dedicated FastAPI AI microservice: Qwen3-Embedding-0.6B, Qwen3-Reranker-0.6B, Claude Haiku 5.5 via an adapter |
| File storage | S3-compatible private bucket (MinIO in development) |
| Contract | REST + OpenAPI generated with drf-spectacular |
| Delivery | Docker + Docker Compose, GitHub Actions |

## Documentation

- `docs/architecture/OVERVIEW.md`: what Qualifil is, users, scope and boundaries
- `docs/architecture/ARCHITECTURE.md`: system design, data model, state machines, decisions
- `docs/architecture/MODULES.md`: module responsibilities and dependency rules
- `docs/security/SECURITY.md`: threats, permissions, controls
- `IMPLEMENTATION.md`: sprint roadmap (v0.1.0 to v0.5.0)
- `sprint/PROGRESS.md`, `sprint/SPRINT-XX.md`, `CHANGELOG.md` (with a **Contract** section for API changes)

## Layout

```text
qualifil-backend/
├── README.md
├── IMPLEMENTATION.md
├── CHANGELOG.md
├── docs/
│   ├── architecture/
│   ├── security/
│   └── api/               (committed OpenAPI file, drift-checked in CI)
├── sprint/
├── backend/               (Django project)
│   ├── config/            (settings, urls, celery)
│   ├── apps/<name>/       (models, services, selectors, views, serializers, tests)
│   └── adapters/          (ai_client, storage, ocr)
├── ai-service/            (FastAPI inference service), (created in v0.4)
├── seed/                  (JSON seed programs, loaded idempotently)
└── docker-compose.yml
```

## Working rules

1. Contract first: update the OpenAPI spec and the CHANGELOG Contract section before or with the code.
2. Clients never re-implement business rules.
3. Every sprint ends with testing, a code study session (what / why / how), and updated docs.
4. Setup instructions are added in v0.1.0.
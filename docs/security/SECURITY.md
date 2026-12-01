# Security

Security reduces risk. It cannot guarantee complete protection against attacks, unauthorized access, or breaches. This document records the intended controls and how they will be tested.

## 1. What we protect

Resident personal data, identification and supporting documents, eligibility and application records, staff accounts, and the integrity of selection and distribution records.

## 2. Main threats

| Threat | Primary controls |
|---|---|
| Staff reading records outside their barangay or LGU | Scoped repositories; scope resolved from auth context only; cross-tenant tests |
| Resident submitting without verified residency | Server-side state guard (not just a disabled button) |
| Superadmin acting as an operational user | Role separation; superadmin blocked from resident, application, and selection endpoints |
| Document leakage | No public static files; authenticated retrieval; encryption at rest |
| Malicious uploads | Type sniffing, size limits, re-encoding images, random storage names |
| Prompt injection via user text or OCR text | Grounding, output validation, no tool authority for the LLM |
| Resident PII sent to an external LLM | Data minimization (section 6) |
| Credential attacks | Argon2id, rate limiting, token expiry and rotation |
| Tampering with history | Append-only audit log; immutable snapshots |

## 3. Roles and permissions

"Scope" means the user's own barangay (barangay role) or LGU (LGU role).

| Action | Resident | Barangay | LGU | Superadmin |
|---|---|---|---|---|
| Register, log in, edit own profile | Own | n/a | n/a | n/a |
| View published programs | Yes | Yes | Yes | No |
| See eligibility result | Own | Scope (view only) | Applicants in scope | No |
| Upload and view own documents | Own | n/a | n/a | n/a |
| View resident documents | n/a | Scope | Only documents referenced by submitted applications in scope, plus escalated documents | No |
| Approve, reject, or request correction of residency | No | Scope | No | No |
| Verify or flag documents | No | Scope | Escalated only | No |
| Submit application | Own, only if `VERIFIED` | No | No | No |
| See submitted applications | Own | Scope | Scope | No |
| Clear or escalate application review (v0.2) | No | Scope | No | No |
| Select applicant | No | No | Scope, only when the selection guard passes | No |
| Record distribution | No | No | Scope | No |
| Manage programs, rules, knowledge base | No | No | Scope | No |
| Provision LGU and barangay accounts | No | No | No | Yes |
| View audit log | No | No | Scope | Redacted technical metadata |
| Messaging | With own barangay | With residents and LGU | With barangays | No |

Permissions are enforced in the service layer and encoded as automated tests. Simultaneous visibility never grants simultaneous authority.

## 4. Authentication and sessions

- Passwords use Django's Argon2 hasher (argon2-cffi). Minimum length enforced.
- SimpleJWT access tokens (about 15 minutes) and refresh tokens with rotation and blacklist so they can be revoked server-side.
- Mobile stores tokens in `expo-secure-store`. Web keeps the refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie and the access token in memory (needs a small custom view around SimpleJWT).
- Login throttling and generic error messages (no account enumeration).
- Staff accounts are provisioned by superadmin. No public staff sign-up.

## 5. Document security

- Documents live in a **private** S3-compatible bucket with no public access. In development, MinIO is only reachable from inside the Compose network.
- Uploads go through the API: content-based type check, size cap, image re-encoding to strip metadata, random object names.
- Downloads go through an authorized endpoint that applies the permission rules and writes an audit entry.
- Server-side encryption is enabled on the bucket (confirm support in the chosen provider). Keys and credentials come from the environment or a secrets manager.
- OCR text is stored with the document record and treated as sensitive.

## 6. AI service and LLM safety

- The AI service is reachable only from the backend, with a service token. It has no database access and never receives documents.
- The LLM never sees ID images, raw OCR text, document numbers, or contact details. Prompts contain the resident's own query, the language, and minimal profile facts when explaining rule results.
- Program facts come from LGU-approved records only. Cited program IDs must exist in the retrieved set.
- Explanations come back keyed by `rule_id`. Statuses are rendered from the rule engine, so the LLM cannot change a verdict. It also cannot call tools or change records.
- User text and OCR text are untrusted input. They are delimited in prompts and never treated as instructions.
- Every call has a timeout, and failure falls back to structured search.
- Prompt and response logs exclude PII and are kept only for evaluation.

## 7. Data privacy (Data Privacy Act of 2012)

- Registration records explicit consent and its version.
- Collect only what the eligibility rules and verification require (purpose limitation).
- Define retention and deletion for documents and OCR text, and provide a documented procedure for access and correction requests.
- Document a breach-response procedure before the field pilot.
- Test and demo environments use sample or anonymized data. Real data is used only with consent during final evaluation.
- Using an external LLM provider is a disclosure of resident data to a third party and may involve cross-border transfer. Before the field pilot, confirm the provider terms, record the arrangement, and keep prompts minimized as in section 6.

## 8. Transport and platform

- HTTPS everywhere with HSTS; strict CORS allowlist; standard security headers.
- Only Nginx is exposed. PostgreSQL, Redis, the AI service, and object storage are reachable only inside the private network.
- Secrets in environment or a secrets manager; never in the repo or images.
- Database accounts use least privilege. A PostgreSQL trigger rejects `UPDATE` and `DELETE` on the audit table.
- Dependency scanning and pinned versions in CI.
- Logs never contain tokens, passwords, or resident PII.

## 9. Audit

Every state transition, approval, selection, distribution, account provision, and document access by staff writes an audit entry: actor, role, action, entity, previous and new state, timestamp. Entries are immutable.

## 10. Security testing

- Automated cross-tenant tests for every list and detail endpoint (v0.1 onward, full suite in v0.5).
- Permission matrix tests per role.
- Residency-gate test: unverified submit returns `403` through the API directly.
- Upload tests (v0.1): wrong type, oversize, corrupted, and polyglot files.
- Prompt-injection (v0.4) test cases against discovery and explanation.
- Rate-limit and token-expiry tests.

## 11. Residual risks

Forged documents that pass consistency checks, compromised staff accounts, device theft on shared phones, and third-party LLM availability. Mitigations are human review, audit trails, short sessions, and graceful fallback.
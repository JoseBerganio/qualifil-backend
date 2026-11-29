# Qualifil Overview

## What it is

Qualifil helps residents find government assistance programs, understand whether they may qualify, prepare complete applications, and track them. Barangay and LGU personnel get organized applicant records and flagged documents, so manual review focuses on what actually needs a human.

Qualifil is a **decision-support and application-management tool**. It does not replace government authorities. Final verification and applicant selection stay with authorized personnel.

## Source of truth

The thesis scope (Section 1.4) defines **what** Qualifil does. This documentation set defines **how** it is built. Stack, architecture, modules, and security are decided here and will later be reflected back into the thesis.

## Users

| Group | Uses | Main activities |
|---|---|---|
| Residents | Mobile app | Register, manage profile, discover programs, see preliminary eligibility, upload documents, submit applications, track status, message the barangay |
| Barangay personnel | Web portal | Approve resident registrations, maintain resident records, review documents, assist with applications, **clear or escalate each application's review** |
| LGU personnel | Web portal | Manage programs, rules and knowledge base, review applicants and assessments, verify escalated documents, select applicants, record distributions |
| Superadmin | Web portal | Technical administration only: provision accounts, system configuration. Has no authority over residents, applications, or selections |

Hierarchy: **LGU → Barangays → Residents**. Access always respects these boundaries.

## Features (scope 1.4.1)

1. Program Discovery
2. Eligibility Assessment
3. Document Processing
4. Application Management
5. Resident Management
6. Barangay Application Assistance
7. Program Content Management
8. Applicant Selection
9. Communication Assistance (English, Filipino, Hiligaynon)
10. Distribution Recording

## Boundaries (delimitations)

- Programs are entered manually by LGU personnel. No sync with CSWDO or other government databases.
- Eligibility is preliminary. Approval and selection are never guaranteed.
- Document checks cover completeness, readability, and consistency only. They do not prove authenticity or catch all forgery.
- Initial use is limited to registered residents and personnel in the selected study area.
- No external identity verification, payment integration, voice or video calls, or external messaging apps.
- Security reduces risk but cannot guarantee protection against every attack.

## The resident journey

1. Register and declare barangay and personal details (with privacy consent).
2. The system checks for possible duplicates (flagged for review, never auto-rejected).
3. Upload ID and residency documents. OCR extracts text and flags inconsistencies.
4. Barangay personnel approve, request correction, or reject residency.
5. Meanwhile the resident can already browse programs and see preliminary eligibility.
6. The resident describes needs in their language. The system suggests programs.
7. Eligibility shows each criterion as **met**, **unmet**, or **unknown**, with an action plan.
8. With **verified residency**, the resident submits an application. A snapshot of the data is frozen.
9. Submitted applications become visible to the barangay and the LGU at the same time. The barangay reviews documents and clears or escalates the application. The LGU reviews assessments and selects, but only after the barangay review is cleared (or an escalated case is resolved).
10. The LGU records distribution. The resident sees status updates throughout.

## Glossary

| Term | Meaning |
|---|---|
| Met / Unmet / Unknown | Rule outcome per criterion. *Unknown* means required data is missing |
| Residency status | Whether the barangay has verified the resident lives there. Separate from account status |
| Snapshot | Immutable copy of profile, program rules, assessment, and document references at submission |
| Flagged document | A document needing human review (low OCR confidence, missing text, or mismatch) |
| RAG | Retrieval of LGU-approved program text to ground LLM answers |
| Barangay review | Per-application state: `PENDING`, `CLEARED`, or `ESCALATED`. Selection requires it to be resolved |
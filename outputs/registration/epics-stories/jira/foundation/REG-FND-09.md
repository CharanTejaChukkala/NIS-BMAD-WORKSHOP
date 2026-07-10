# STORY REG-FND-09 — Mule | Registration integration API scaffolding

**Summary:** `Mule | REG-FND-09 | Registration integration API scaffolding (no orchestration tier)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Scaffold the single registration MuleSoft application — portal-facing experience operations + backend adapters to ODS, Mayan, NIMS and the shared services — with no orchestration tier (Salesforce orchestrates).
*Layer / Team:* MuleSoft (on-prem).
*Depends on:* none — scaffolding; no story dependencies. Buildable in parallel with all other Foundation stories.
*Acceptance Criteria:*
- Given a Keycloak bearer/client token, when any operation is called, then it is validated and authorised deny-by-default; the canonical error envelope { error:{ code, message, field?, traceId } } is returned on failure.
- Given the API, then it exposes the portal experience operations and the backend integration operations (ODS/Mayan/NIMS/rules/notify/interop).
- No process/orchestration logic accretes in Mule.
*Technical Context:*
- **Experience API (~20 ops, §2.1) scaffolded here:** `GET /metadata/forms/{type}`, `GET /reference/{list}`, `POST /registrations`, `GET /registrations/{id}`, `PATCH /registrations/{id}`, `POST /registrations/{id}/submit`, `POST /registrations/{id}/documents`, `GET /documents/{docRef}`, `DELETE /registrations/{id}/documents/{docRef}`, `POST /registrations/{id}/employees:bulk` + `GET .../employees:bulk/{jobId}`, `GET /me/registrations`, `GET /cases/{caseId}/status`, `GET /me/notifications`, `GET/PUT /persons/{ref}`, `GET/PUT /employers/{ref}`, `GET /cases/{caseId}/duplicates`, `POST /persons/{ref}/self-service`, `GET /credentials/{ref}`.
- **System APIs (6 groups, ~32 ops, §2.2) scaffolded here:** `sys-ods` (persons/employers CRUD, `POST /allocate` + `:ack`, `POST /duplicate-check`, `GET/POST /reference/*`, `GET /ledger/{case_id}`), `sys-mayan` (documents CRUD + metadata), `sys-nims` (`/import`, `/export`, `/reconcile`), `sys-rules` (`POST /evaluate`), `sys-notify` (`POST /notify`), `sys-interop` (`/verify/tin`, `/verify/business-registration`).
- **Error envelope (canonical, all ops):** `{ error: { code, message, field?, traceId } }` — example codes: `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT` (duplicate allocation), `DOWNSTREAM_UNAVAILABLE`. Client's confirmed convention (TDD Part 8 MUnit suite) uses a structured `NIS-MUL-{httpStatus}-{seq}` code per failure mode (e.g. `NIS-MUL-503-001` ODS unavailable, `NIS-MUL-400-001` validation, `NIS-MUL-423-001` lock timeout) — consider adopting this shape for `code` so ops/monitoring can pattern-match by HTTP status.
- **Sovereignty response headers — CONFIRMED requirement, not yet in our envelope (client's Sovereignty Regression Test Suite, SOV-03, mandatory CI gate on every deployment):** every response from any System API touching PII-adjacent data must carry `Cache-Control: no-store, no-cache, no-transform` AND a custom `X-NIS-Sovereignty: SENSITIVE-RESPONSE` header. Add this to the Experience/System API response templates now — the client treats a missing header as a sovereignty violation and a mandatory deployment-blocking test failure, not an advisory one.
- **Layout:** `registration/mule/experience/` (one thin Experience API) + `registration/mule/system/` (one API per backend) per the Minimal source/component layout.
- **Invariants:** AD-1 (every inter-system call routes through MuleSoft) and AD-19 (no Process/orchestration tier — Salesforce owns orchestration and calls `sys-*` directly, §2.3).
*Coverage (traceability):* API-led boundary; minimal MuleSoft (no Process tier); NFR-11 (data sovereignty — response-cache-prevention headers).
*Blockers:* none.
```

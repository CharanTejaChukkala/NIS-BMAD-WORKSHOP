# STORY REG-ER-07 — Mule | Registration integration API (employer)

**Summary:** `Mule | REG-ER-07 | Registration integration API (employer) — experience ops + ODS/Mayan integration + duplicate-check`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The single (consolidated) MuleSoft integration for the employer capability — the portal-facing Experience operations plus the backend integration to the ODS and Mayan. Thin: no orchestration tier (Salesforce orchestrates).
*Layer / Team:* MuleSoft (on-premise).

*Operations (this story):*
- Experience (bearer Keycloak token): POST /registrations; GET/PATCH /registrations/{id}; POST /registrations/{id}/submit; POST/DELETE /registrations/{id}/documents; POST + GET /registrations/{id}/employees:bulk; GET /reference/{list}.
- Backend integration: ODS employer CRUD + POST /duplicate-check {businessName, ownerName} -> {verdict, candidateRef?} (NON-PII verdict only); ODS POST /allocate {caseId} (idempotent) for the Employer Number; Mayan document store/retrieve + verification flag.
- Error envelope: { error:{ code, message, field?, traceId } }.

*Depends on:* Foundation — Mule scaffolding + Keycloak token validation; ODS schema (REG-ER-09).

*Acceptance Criteria:*
- Given a Keycloak token, when any operation is called, then it is validated and authorised deny-by-default; unauthenticated/expired calls are rejected.
- Given a draft create/update or document upload, then it forwards to the ODS/Mayan; given a submit, then it creates/updates the Salesforce case and returns confirmation; a transient backend outage is accepted-and-acknowledged.
- Given duplicate-check, then only a non-PII verdict is returned to Salesforce (no PII crosses to the cloud).
- No orchestration/process logic is placed in Mule.

*Technical Context:*
- Experience ops exposed (§2.1, exact catalogue entries for this capability): `POST /registrations`, `GET /registrations/{id}`, `PATCH /registrations/{id}`, `POST /registrations/{id}/submit`, `POST /registrations/{id}/documents`, `DELETE /registrations/{id}/documents/{docRef}`, `GET /documents/{docRef}`, `POST /registrations/{id}/employees:bulk`, `GET /registrations/{id}/employees:bulk/{jobId}`, `GET /reference/{list}`.
- System API calls this story makes (§2.2):
  - `sys-ods`: `POST /employers` / `PATCH /employers/{id}` / `GET /employers/{id}` (employer master CRUD, AD-3); `POST /duplicate-check` `{businessName, ownerName}` -> `{verdict, candidateRef?}` (non-PII verdict only, REG-EXP-062); `POST /allocate {case_id}` — idempotent on `case_id` (UNIQUE in `reg_allocation_ledger`, AD-4/AD-14) for the Employer Number; `GET/POST /reference/*` for governed lookups.
  - `sys-mayan`: `POST /documents`, `GET /documents/{id}`, `PATCH /documents/{id}` (verification flag).
- Error envelope `{ error: { code, message, field?, traceId } }` IS the spine's "single canonical error envelope defined at the MuleSoft tier" (Consistency Conventions, "Dates & errors") — every op above must return it on failure.
- Per AD-19, this Mule layer is strictly Experience + System API — the issuance saga's orchestration (sign-off -> `/allocate` -> `:ack`) is driven by Salesforce calling `sys-ods` directly (§2.3), not by this story's Mule layer.
- No `sys-auth`: token validation is against Keycloak-issued tokens only (AD-18), enforced deny-by-default at this tier independently of upstream checks (AD-13).

*Coverage (traceability):* FR-04/05/07/08/14; API-led boundary; PII residency (no PII to Salesforce).
*Blockers:* none.
```

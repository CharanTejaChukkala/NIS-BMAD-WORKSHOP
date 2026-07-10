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

*Coverage (traceability):* FR-04/05/07/08/14; API-led boundary; PII residency (no PII to Salesforce).
*Blockers:* none.
```

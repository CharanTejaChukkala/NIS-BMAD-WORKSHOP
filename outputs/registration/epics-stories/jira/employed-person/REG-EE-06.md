# STORY REG-EE-06 — Mule | Registration integration API (employee)

**Summary:** `Mule | REG-EE-06 | Registration integration API (employee) — submit, duplicate-check & allocate`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The consolidated MuleSoft operations backing employed-person registration — draft/submit, documents, duplicate-check, and the allocation trigger — forwarding to the ODS/Mayan.
*Layer / Team:* MuleSoft (on-prem).
*Operations:* POST /registrations {regType:"employed"}; GET/PATCH /registrations/{id}; POST /registrations/{id}/documents; POST /registrations/{id}/submit; ODS duplicate-check {surname, firstName, dob, previousName?, motherName?} -> {verdict, candidateRef?}; ODS allocate {caseId}.
*Depends on:* Foundation (Mule scaffolding REG-FND-09; ODS REG-FND-04/06/07).
*Acceptance Criteria:*
- Given a token, then operations validate and authorise deny-by-default.
- Given a submitted employee, when duplicate-check runs on name+DOB (+former name, +mother's name), then a NON-PII verdict is returned to Salesforce.
- Given sign-off, then allocation is called (idempotent on case_id); no PII is returned to Salesforce.
*Technical Context:*
- Confirmed op set against the API catalogue (§2.1/§2.2): Experience API `POST /registrations`, `GET /registrations/{id}`, `PATCH /registrations/{id}`, `POST /registrations/{id}/documents`, `POST /registrations/{id}/submit`; System API `sys-ods POST /duplicate-check` (request: surname+first_name+date_of_birth, optional previous_name/mother_name -> non-PII `{verdict, candidateRef?}`, FR-13/REG-EXP-062); `sys-ods POST /allocate` + `POST /allocate/{case_id}:ack` (idempotent on `case_id`, AD-4/AD-14).
- Auth/authorization: bearer Keycloak token validated at the Experience API tier; deny-by-default RBAC (AD-13) — no operation trusts an upstream tier's gating.
- Error convention: single canonical error envelope defined at the MuleSoft tier, returned to all callers (spine Consistency Conventions).
- No Process/orchestration tier — Mule forwards to `sys-ods`/`sys-mayan` only; Salesforce (not Mule) owns the sign-off gate and calls `/allocate` directly (AD-17/AD-19).
*Coverage (traceability):* FR-13 (duplicate detection); API-led; PII residency.
*Blockers:* none.
```

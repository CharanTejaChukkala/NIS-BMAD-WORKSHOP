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
*Coverage (traceability):* FR-13 (duplicate detection); API-led; PII residency.
*Blockers:* none.
```

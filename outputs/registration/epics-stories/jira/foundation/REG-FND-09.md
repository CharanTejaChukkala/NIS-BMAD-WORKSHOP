# STORY REG-FND-09 — Mule | Registration integration API scaffolding

**Summary:** `Mule | REG-FND-09 | Registration integration API scaffolding (no orchestration tier)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Scaffold the single registration MuleSoft application — portal-facing experience operations + backend adapters to ODS, Mayan, NIMS and the shared services — with no orchestration tier (Salesforce orchestrates).
*Layer / Team:* MuleSoft (on-prem).
*Acceptance Criteria:*
- Given a Keycloak bearer/client token, when any operation is called, then it is validated and authorised deny-by-default; the canonical error envelope { error:{ code, message, field?, traceId } } is returned on failure.
- Given the API, then it exposes the portal experience operations and the backend integration operations (ODS/Mayan/NIMS/rules/notify/interop).
- No process/orchestration logic accretes in Mule.
*Coverage (traceability):* API-led boundary; minimal MuleSoft (no Process tier).
*Blockers:* none.
```

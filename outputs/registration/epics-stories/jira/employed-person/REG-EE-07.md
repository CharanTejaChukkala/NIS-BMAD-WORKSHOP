# STORY REG-EE-07 — Salesforce | Employee Registration Case + approval + late-reg routing

**Summary:** `Salesforce | REG-EE-07 | Registration_Case__c (employee) + approval + late-registration routing + duplicate flag`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The non-PII case + employee approval flow, incl. late-registration routing and duplicate flagging.
*Layer / Team:* Salesforce.
*Depends on:* Foundation (case model REG-FND-10); Mule API (REG-EE-06).
*Acceptance Criteria:*
- Given a submitted employee registration, then a Registration_Case__c (RegType=employed) is created with only non-PII fields + opaque ODS ref.
- Given an employment start > 1 year prior, then the case auto-routes to a Compliance Inspector queue (not straight to issuance); backdated-liability calculation is a Contributions concern (out of scope, flagged).
- Given a duplicate verdict, then a Duplicate_Flag__c is recorded and surfaced to the officer (reversible).
*Coverage (traceability):* FR-10, FR-13, FR-15 (late-reg routing); process in Salesforce; PII never in Salesforce.
*Blockers:* none.
```

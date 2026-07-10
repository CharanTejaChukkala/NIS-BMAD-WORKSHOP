# STORY REG-QA-01 — QA | Data-residency negative test (PII never transits Salesforce)

**Summary:** `QA | REG-QA-01 | Data-residency negative test — PII never transits Salesforce`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* An automated test that fails the build if any PII reaches Salesforce, proving the sovereignty invariant.
*Layer / Team:* QA / Security.
*Acceptance Criteria:*
- Given an end-to-end case, then a CI/network assertion confirms no PII appears in any Salesforce-bound payload, field, or log.
- Given the PII panel, then its fetch originates client-side from the on-prem gateway (never a Salesforce server-side/Apex/External-Object path).
- Introducing a server-side PII path fails the build.
*Coverage (traceability):* NFR-11, PII data-sovereignty; verifies REG-OFF-02.
*Blockers:* none.
```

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
*Technical Context:*
- Test every PII-flagged Experience API op (Interface_Data_Design.md §2.1): `POST/GET/PATCH /registrations/{id}`, `POST /registrations/{id}/documents`, `GET /documents/{docRef}`, `GET/PUT /persons/{ref}`, `GET/PUT /employers/{ref}`, `GET /cases/{caseId}/duplicates`, `GET /credentials/{ref}` — assert none of their payloads appear in any Salesforce-bound call, field, or log.
- Positive control: `POST /registrations/{id}/submit` is "no (triggers)" and `sys-ods POST /duplicate-check` returns a **non-PII verdict** only (§2.2, §6) — assert Salesforce receives only the verdict/trigger, never candidate PII.
- Assert the Salesforce object model stays PII-free per §3: `Registration_Case__c` carries only `ODS_Ref__c` (opaque pointer), `Employer_Number__c`/`NIS_Number__c` explicitly **NOT stored**; no name/DOB/TIN/address field exists on any Salesforce object.
- Officer PII panel uses the `officer-pii-panel` Keycloak client (public, PKCE, realm `nis`, §5); assert its `/persons`/`/employers` GET/PUT calls are issued client-side from the browser (ODS → MuleSoft → browser path), never via a server-side Apex callout or External Objects/OData — the exact AD-20 prohibition this test must fail the build on.
*Coverage (traceability):* NFR-11, PII data-sovereignty; verifies REG-OFF-02.
*Blockers:* none.
```

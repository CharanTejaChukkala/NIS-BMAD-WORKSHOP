# STORY REG-DOC-05 — Salesforce | Verification items, notification triggers & status data

**Summary:** `Salesforce | REG-DOC-05 | Verification items, notification triggers & case-status data`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Salesforce holds the non-PII verification-item records, fires stage notifications, and exposes case status to the timeline.
*Layer / Team:* Salesforce.
*Acceptance Criteria:*
- Given a case, then Verification_Item__c records document status (non-PII) and each stage transition triggers a notification (via Mule -> notify).
- Given the timeline API, then non-PII status/stage data is exposed to the portal.
- Given policy, then employer-notified-on-employee-number is applied per the confirmed decision (behind a flag).
*Technical Context:*
- Owns Salesforce `Verification_Item__c` (child of `Registration_Case__c`, §3): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c` — content lives in Mayan, not here.
- Stage-transition notifications call `sys-notify POST /notify` (§2.2, BM-10) via Mule (REG-DOC-04) — never a Salesforce-native email build (AD-12).
- Backs Experience API `GET /cases/{caseId}/status` (§2.1, consumed by REG-DOC-02) with `Registration_Case__c.Status__c` and related non-PII fields only — never `Employer_Number__c`/`NIS_Number__c` (those stay ODS-only per AD-20 until the case flips to Registered).
- Officer-verify half of the §6 "Document verify" sequence: sets `Verification_Item__c.Status__c=verified` on officer action; the Mule-side `sys-mayan PATCH` flag flip is REG-DOC-04's responsibility.
*Coverage (traceability):* FR-25, FR-36, FR-37, NFR-06, NFR-09 (form doc-control).
*Blockers:* SOFT-02 (employer-notify decision TBD).
```

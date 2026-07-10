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
*Coverage (traceability):* FR-25, FR-36, FR-37, NFR-06, NFR-09 (form doc-control).
*Blockers:* SOFT-02 (employer-notify decision TBD).
```

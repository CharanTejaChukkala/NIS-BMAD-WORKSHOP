# STORY REG-DOC-04 — Mule | Documents & notifications integration

**Summary:** `Mule | REG-DOC-04 | Documents (Mayan) & notifications (notify) integration`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The consolidated Mule operations for document store/retrieve (Mayan) and stage notifications (shared notify), plus the verification-flag round-trip.
*Layer / Team:* MuleSoft (on-prem).
*Interface:* POST/GET /documents (Mayan); PATCH /documents/{id} (verification flag); sys-notify POST /notify.
*Acceptance Criteria:*
- Given an upload, when stored, then Mayan returns an opaque reference; format/size enforced; the verification flag round-trips Mayan<->Salesforce with audit.
- Given a stage transition, then a notification is sent via the shared notify service with a defined fallback for invalid email.
- Documents/PII never transit Salesforce.
*Coverage (traceability):* FR-31, FR-36, NFR-06; PII residency.
*Blockers:* SOFT-02 (retention/limits TBD).
```

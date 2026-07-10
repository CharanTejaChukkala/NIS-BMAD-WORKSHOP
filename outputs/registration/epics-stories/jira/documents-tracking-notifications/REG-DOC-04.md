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
*Technical Context:*
- Adapts the Experience API document ops (§2.1: `POST /registrations/{id}/documents`, `GET /documents/{docRef}`, `DELETE /registrations/{id}/documents/{docRef}`) onto System API **sys-mayan** (§2.2): `POST /documents`, `GET /documents/{id}`, `PATCH /documents/{id}` (verification flag), `GET /documents/{id}/metadata`.
- Verification-flag round-trip (§6 "Document verify" sequence, REG-07): officer verify sets Salesforce `Verification_Item__c.Status__c=verified` (+`VerifiedBy__c`/`VerifiedAt__c`, §3); this integration then issues `sys-mayan PATCH /documents/{id}` to flip the Mayan-side flag, with an audit record (NFR-06).
- Notifications: `sys-notify POST /notify` (§2.2, BM-10, AD-12 — consume, never rebuild) on each stage transition, with the defined email-fallback behavior.
- Per AD-1/AD-20: only opaque references (`docRef`/`MayanRef__c`) cross into Salesforce; document bytes and PII stay on the sys-mayan/ODS side of MuleSoft.
*Coverage (traceability):* FR-31, FR-36, NFR-06; PII residency.
*Blockers:* SOFT-02 (retention/limits TBD).
```

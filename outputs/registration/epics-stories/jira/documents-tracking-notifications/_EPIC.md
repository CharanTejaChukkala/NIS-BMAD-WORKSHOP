# EPIC — Documents, Case Tracking & Notifications

**Summary:** `Epic | Documents, Case Tracking & Notifications — shared applicant experience`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Shared cross-journey capability (used by Employer & Employed-Person epics). Self-contained context below.

**Description:**
```
*Goal:* Document upload against a checklist into Mayan with storage rules, the applicant case-status timeline, and automated stage notifications with email fallback.
*Interfaces:* POST /registrations/{id}/documents -> Mayan {docRef}; GET /documents/{docRef}; GET /cases/{caseId}/status (timeline); GET /me/notifications. sys-notify POST /notify.
*Data:* Salesforce Verification_Item__c (DocType, Status, MayanRef, VerifiedBy/At) — non-PII; documents (PII) in Mayan; case status non-PII.
*Forms & documents (NIS):* uploads support the required-document lists (birth certificate, TIN certificate, business registration/incorporation, ID) attached to R400F1 R1 / R400F4 R0 / R400F4A R0.
*UX:* P-18 case tracking, P-19 notifications, shared document-upload component (used in P-11/P-14). State model + WCAG 2.1 AA as in the Employer epic.
*Blockers:* SOFT — exact document size/retention limits and the employer-notify-on-employee-number decision TBD.
```

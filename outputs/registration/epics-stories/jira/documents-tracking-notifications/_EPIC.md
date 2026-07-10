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

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components

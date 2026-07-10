# STORY REG-DOC-UX1 — UX | Tracking, notifications & document-upload — screen & state design

**Summary:** `UX | REG-DOC-UX1 | Tracking, notifications & document-upload — screen & state design`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the shared document-upload component, the case-status timeline, and the notifications view with all states.
*Layer / Team:* UX / Design.
*Screens:* P-18 case tracking, P-19 notifications, document-upload component (P-11/P-14).
*Acceptance Criteria:*
- Timeline (received -> documents verified -> approved -> number issued) designed with empty/loading/error states.
- Document component: upload, checklist status, per-file error states designed.
- Notifications: list/empty/loading and "more info needed" designed; WCAG 2.1 AA.
*States (designed):* Load, Empty, OK, FErr, SysErr.
*Technical Context:*
- Timeline (P-18) states/stages are designed against Experience API `GET /cases/{caseId}/status` (Interface_Data_Design.md §2.1) and its underlying stages (received/documents verified/approved/number issued, mapped from `Registration_Case__c.Status__c`, §3) — realized in REG-DOC-02.
- Document-upload component states (per-file error, checklist status) are designed against `POST/DELETE /registrations/{id}/documents` (§2.1, backed by `sys-mayan`, §2.2) and the checklist's `Verification_Item__c.Status__c` (missing|uploaded|verified, §3) — realized in REG-DOC-01.
- Notifications view states (list/empty/loading/"more info needed") are designed against `GET /me/notifications` (§2.1), whose content originates from `sys-notify POST /notify` (§2.2, BM-10) — realized in REG-DOC-03.
- This is a design-only story — no API calls are made here; it fixes the states/error handling that the build stories above implement against these endpoints.
*Coverage (traceability):* UX for FR-25/31/36.
*Blockers:* NIS brand.
```

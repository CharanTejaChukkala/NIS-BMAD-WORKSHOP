# STORY REG-DOC-03 — React | Notifications view

**Summary:** `React | REG-DOC-03 | Applicant notifications view`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The in-portal list of notifications/messages for the applicant.
*Layer / Team:* React (public portal).
*Screen:* P-19. *Interface:* GET /me/notifications.
*Depends on:* REG-DOC-UX1; Mule (REG-DOC-04).
*Acceptance Criteria:*
- Given notifications, then stage notices and "more info needed" appear in a list with empty/loading states, mirroring toasts shown during the flow.
*States:* Load, Empty, OK.
*Technical Context:*
- Backed by Experience API `GET /me/notifications` (Interface_Data_Design.md §2.1, no PII).
- Notification content originates upstream from `sys-notify POST /notify` (§2.2, BM-10) fired on Salesforce stage transitions (REG-DOC-05) and on document-generation dispatch (REG-DOC-09); this story only renders the resulting list — it does not call sys-notify directly.
*Coverage (traceability):* FR-36 (stage notifications).
*Blockers:* none.
```

# STORY REG-DOC-02 — React | Applicant case-status timeline

**Summary:** `React | REG-DOC-02 | Applicant case-status timeline`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The applicant sees their case progress through stages.
*Layer / Team:* React (public portal).
*Screen:* P-18. *Interface:* GET /cases/{caseId}/status.
*Depends on:* REG-DOC-UX1; Salesforce status data (REG-DOC-05).
*Acceptance Criteria:*
- Given a case, then a timeline shows received -> documents verified -> approved -> number issued, plus "more info needed".
- Empty/loading/error states handled.
*States:* Load, Empty, OK, SysErr.
*Coverage (traceability):* FR-25 (live case status); touchpoints T-ER3/T-EE.
*Blockers:* none.
```

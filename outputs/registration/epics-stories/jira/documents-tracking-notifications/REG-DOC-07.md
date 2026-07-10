# STORY REG-DOC-07 — React | Portal help, assisted-digital & legal/error pages

**Summary:** `React | REG-DOC-07 | Portal help, assisted-digital info & legal/error pages`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The support surface around the journeys: help & assisted-digital info, the legal pages, and the generic error / session-expired pages.
*Layer / Team:* React (public portal).
*Screens:* P-22 (help / assisted-digital info / Privacy Policy & Terms / error & session-expired).
*Depends on:* REG-DOC-UX2 (design).
*Acceptance Criteria:*
- Given the help page, then office locations and the offline/in-person fallback are shown (assisted-digital info).
- Given the legal pages, then the approved Privacy Policy & Terms are displayed (content is a go-live dependency — BLK-01).
- Given a system error or an expired session, then a clear error / session-expired page is shown with a recovery path.
*States:* OK, SysErr, Modal(session).
*Coverage (traceability):* NFR-01 (assisted-digital); screen P-22.
*Blockers:* BLK-01 (Privacy Policy & Terms text — go-live).
```

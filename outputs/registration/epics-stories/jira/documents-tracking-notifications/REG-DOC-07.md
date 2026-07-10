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
*Technical Context:*
- The generic system-error state renders the single canonical error envelope defined at the MuleSoft tier and returned to every Experience API caller (ARCHITECTURE-SPINE.md, "Dates & errors" convention) — not a page-specific error format.
- The session-expired state corresponds to Keycloak `portal`-client token expiry (Interface_Data_Design.md §5), with the same sign-out/session-termination behavior referenced by REG-OPS-01 (see REG-DOC-06's Sign-out affordance).
- Help, assisted-digital info, and legal (Privacy/Terms) pages are static/CMS content — no Experience API or System API (`sys-*`) calls originate in this story (Interface_Data_Design.md §2).
*Coverage (traceability):* NFR-01 (assisted-digital); screen P-22.
*Blockers:* BLK-01 (Privacy Policy & Terms text — go-live).
```

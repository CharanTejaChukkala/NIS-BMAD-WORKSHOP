# STORY REG-DOC-06 — React | Portal shell — landing, registration-type select & dashboard

**Summary:** `React | REG-DOC-06 | Portal shell — landing, registration-type select & dashboard`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The shared portal shell that all journeys enter through: the landing page, the registration-type select, and the authenticated applicant dashboard. INCLUDES the React application scaffold itself — the first React story to build (project setup, routing, auth integration shell, design tokens, shared components: error-summary, toast, banner, modal, stepper).
*Layer / Team:* React (public portal).
*Screens:* P-01 landing, P-06 registration-type select, P-05 dashboard.
*Depends on:* REG-DOC-UX2 (design); Foundation (Keycloak REG-FND-01).
*Acceptance Criteria:*
- Given the landing page, then the applicant can choose Sign in or Register and see "what you'll need".
- Given P-06, then the applicant selects a registration type (Employer | Employed person | Self-employed | Voluntary Contributor) which routes to the correct journey wizard; the Voluntary-Contributor option appears ONLY to signed-in existing NIS-number holders (never on the new-user path).
- Given an authenticated applicant, then the dashboard (P-05) lists their registrations with status and a resume-draft action.
- Given the authenticated shell, then a clearly visible Sign out action is present on every screen (behaviour per REG-OPS-01: terminates the Keycloak session).
- Given an abandoned draft, then it expires per the retention policy (draft PII is not kept indefinitely — period TBC with NIS, SOFT-02); the applicant is warned before expiry via notification.
*States:* Load, Empty (no registrations), OK, SysErr.
*Technical Context:*
- Dashboard (P-05) consumes Experience API `GET /me/registrations` (Interface_Data_Design.md §2.1) — "minimal" PII, list + status only.
- Registration-type select (P-06) is the entry point into `POST /registrations` (§2.1), which creates the case and an ODS draft ref for whichever of the four journey types is chosen.
- Drafts live in the ODS from the moment of capture (AD-20), so the "abandoned draft expires" rule operates on ODS `reg_person`/`reg_employer` records in `draft` status — not a React-local or Salesforce store.
- No sys-mayan/sys-notify/sys-interop calls originate in this story; it is the shell surrounding them.
*Coverage (traceability):* FR-03 (VC placement); screens P-01/05/06.
*Blockers:* none.
```

# STORY REG-DOC-UX2 — UX | Portal shell, help & assisted-digital screens — design

**Summary:** `UX | REG-DOC-UX2 | Portal shell, help & assisted-digital screens — design & states`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the shared portal-shell, AUTH, and support screens that sit around the journeys. The auth screens are OURS (NIS-branded React) — Keycloak is backend-only and hosts no pages.
*Layer / Team:* UX / Design.
*Screens:* P-01 landing, P-03 sign in, P-04 password reset, P-05 applicant dashboard, P-06 registration-type select, P-22 help / assisted-digital info / privacy-terms / error & session-expired. (P-02 create account is owned by REG-FND-UX1.)
*Auth-screen fields to design:* P-03: e-mail, password, forgot-password link. P-04: e-mail -> reset link -> new password + confirm. (P-02 create-account fields + bot challenge are designed in REG-FND-UX1, so the Foundation React story REG-FND-03 is self-contained.)
*Acceptance Criteria:*
- Landing, dashboard, and the registration-type select (Employer | Employed | Self-employed | Voluntary Contributor) are designed with their states (Load/Empty/OK/SysErr).
- Help/assisted-digital, legal (Privacy/Terms), and error/session-expired pages are designed.
- Assisted-digital info (office locations, offline fallback) is designed for low-bandwidth; WCAG 2.1 AA.
- The authenticated shell design includes a visible Sign out affordance and the session-expiry warning pattern (per REG-OPS-01).
- A target browser/device support matrix is defined (with NIS input: expected office-workstation browsers + common Guyanese mobile devices) and recorded for QA.
*States (designed):* Load, Empty, OK, SysErr, Modal(session).
*Technical Context:*
- Dashboard (P-05) and registration-type select (P-06) states are designed against Experience API `GET /me/registrations` and `POST /registrations` (Interface_Data_Design.md §2.1) — realized in REG-DOC-06.
- Help/legal/error/session-expired (P-22) states are designed against the canonical error envelope defined at the MuleSoft tier (ARCHITECTURE-SPINE.md "Dates & errors" convention) and Keycloak `portal`-client session expiry (§5) — realized in REG-DOC-07.
- Auth screens (P-03/04 here; P-02 in REG-FND-UX1) are NIS-branded React pages fronting the Keycloak `portal` client (Auth Code + PKCE, §5); no Experience API PII endpoints are called at sign-up — identity/PII capture happens in the registration wizard, not here.
- Design-only story — no API calls are made here; it fixes the states that the build stories above implement against these endpoints.
*Coverage (traceability):* UX for P-01/05/06/22; NFR-01 (assisted-digital).
*Blockers:* SOFT-01 (NIS brand).
```

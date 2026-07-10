# STORY REG-DOC-UX2 — UX | Portal shell, help & assisted-digital screens — design

**Summary:** `UX | REG-DOC-UX2 | Portal shell, help & assisted-digital screens — design & states`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the shared portal-shell, AUTH, and support screens that sit around the journeys. The auth screens are OURS (NIS-branded React) — Keycloak is backend-only and hosts no pages.
*Layer / Team:* UX / Design.
*Screens:* P-01 landing, P-02 create account, P-03 sign in, P-04 password reset, P-05 applicant dashboard, P-06 registration-type select, P-22 help / assisted-digital info / privacy-terms / error & session-expired.
*Auth-screen fields to design:* P-02: full name, e-mail, password + confirm (with strength/policy feedback), accept-terms, bot challenge — minimal by design (identity/PII lives in the wizard, not signup). P-03: e-mail, password, forgot-password link. P-04: e-mail -> reset link -> new password + confirm.
*Acceptance Criteria:*
- Landing, dashboard, and the registration-type select (Employer | Employed | Self-employed | Voluntary Contributor) are designed with their states (Load/Empty/OK/SysErr).
- Help/assisted-digital, legal (Privacy/Terms), and error/session-expired pages are designed.
- Assisted-digital info (office locations, offline fallback) is designed for low-bandwidth; WCAG 2.1 AA.
- The authenticated shell design includes a visible Sign out affordance and the session-expiry warning pattern (per REG-OPS-01).
- A target browser/device support matrix is defined (with NIS input: expected office-workstation browsers + common Guyanese mobile devices) and recorded for QA.
*States (designed):* Load, Empty, OK, SysErr, Modal(session).
*Coverage (traceability):* UX for P-01/05/06/22; NFR-01 (assisted-digital).
*Blockers:* SOFT-01 (NIS brand).
```

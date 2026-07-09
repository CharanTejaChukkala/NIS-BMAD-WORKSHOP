# STORY REG-ER-01 — React | Employer account creation & sign-in via Keycloak

**Summary:** `React | REG-ER-01 | Employer account creation & sign-in via Keycloak`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer creates an account and signs in through the shared Keycloak SSO from the React public portal, so they can start and resume a registration.
*Layer / Team:* React (public portal); integrates Keycloak-hosted auth pages.
*Screens:* P-01 landing, P-02 create account, P-03 sign in, P-04 password reset, P-05 dashboard.

*Interface (this story):* OIDC Authorization-Code + PKCE against Keycloak (client `portal`). After login the SPA holds a short-lived bearer token (role + office claims) used on all Experience API calls. No password stored by the app.

*Depends on:* Foundation — Keycloak realm & clients; bot-mitigation control (both are separate stories).

*Acceptance Criteria:*
- Given the portal, when the employer creates an account, then a Keycloak PKCE flow completes and a bot challenge must pass.
- Given valid credentials, when they sign in, then they land on the dashboard (P-05) showing their registrations and status.
- Given an expired session, when it lapses, then re-authentication is prompted via a modal and any in-progress draft is preserved.
- Given invalid credentials, then the Keycloak error is shown on the hosted page.

*States:* OK, FErr, SysErr, Modal(session-expiry). (Definitions in the Epic.)
*Coverage (traceability):* FR-01 (bot mitigation), FR-02 (Keycloak SSO); employer touchpoint T-ER1.
*Blockers:* none.
```

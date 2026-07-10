# STORY REG-ER-01 — React | Employer account creation & sign-in via Keycloak

**Summary:** `React | REG-ER-01 | Employer account creation & sign-in via Keycloak`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer creates an account and signs in on OUR OWN React screens (NIS-branded). Keycloak is the identity store + token issuer ONLY — it hosts no screens; our signup screen creates the user via the Mule-fronted Keycloak registration API, and login exchanges credentials for a Keycloak-issued token.
*Layer / Team:* React (public portal) + Mule (auth endpoints) + Keycloak (backend).
*Screens (ours):* P-01 landing, P-02 create account, P-03 sign in, P-04 password reset, P-05 dashboard.

*Fields:*
- P-02 Create account: full name; e-mail address (username); password; confirm password; accept-terms checkbox; bot challenge (CAPTCHA/risk). NOTE: identity/PII (DOB, mother's maiden name, NIS number, etc.) is captured in the registration WIZARD (P-07+/P-13+), NOT at signup — do not replicate the legacy portal's heavy signup form.
- P-03 Sign in: e-mail; password; "forgot password" link.
- P-04 Password reset: e-mail -> reset link -> new password + confirm.

*Interface (this story):* signup -> Experience API -> Keycloak registration/Admin API (never browser->Admin-API direct); login -> Keycloak token issuance (grant pattern per dev-lead decision; Keycloak verifies every credential and issues every token); the SPA then holds a short-lived bearer token (role + office claims) for all API calls. Password policy (length/complexity/lockout) is Keycloak realm config (SOFT-02).

*Depends on:* Foundation — Keycloak realm & clients (REG-FND-01); bot mitigation (REG-FND-03); UX design (REG-DOC-UX2 auth screens).

*Acceptance Criteria:*
- Given P-02, when the employer submits full name, e-mail, password + confirm and passes the bot challenge, then the account is created in Keycloak (via the Mule-fronted API) and they can sign in; the app itself never stores or verifies the password.
- Given P-03 with valid credentials, then a Keycloak-issued token is obtained and they land on the dashboard (P-05) showing their registrations and status.
- Given P-04, then a reset e-mail flow completes and the new password works.
- Given invalid input (bad e-mail format, weak password, mismatch), then inline field errors + error summary appear (standard validation pattern — no popup).
- Given an expired session, then re-authentication is prompted via a modal and any in-progress draft is preserved.

*States:* OK, FErr, SysErr, Modal(session-expiry). (Definitions in the Epic.)

*Technical Context:*
- Signup/login do NOT go through `/registrations` Experience-API ops — per Interface_Data_Design.md §1/§5, React (`portal` client, public, OIDC Auth Code + PKCE) calls Mule, which fronts the Keycloak `nis` realm: registration/Admin API for signup (browser never hits the Admin API directly, AD-18) and the token endpoint for login/refresh.
- Dashboard (P-05) is served by Experience API `GET /me/registrations` (§2.1, "minimal" PII) — not a data-model concern for this story since employer master fields aren't captured until REG-ER-02/09.
- Keycloak role granted: `employer_admin` (realm role list, §5); token claims carry `roles` + `office`/`territory`, consumed later for ODS row access (AD-13) and Salesforce territory routing (AD-7) — not persisted by this story, just issued.
- Session-expiry re-auth uses the same Keycloak token endpoint; no new API surface beyond what's listed above.

*Coverage (traceability):* FR-01 (bot mitigation), FR-02 (Keycloak SSO); employer touchpoint T-ER1.
*Blockers:* none.
```

# STORY REG-EE-01 — React | Employee account creation & sign-in

**Summary:** `React | REG-EE-01 | Employee account creation & sign-in via Keycloak`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employed person creates an account and signs in on OUR OWN React screens. Keycloak is the identity store + token issuer ONLY (no hosted screens); signup creates the user via the Mule-fronted Keycloak registration API.
*Layer / Team:* React (public portal) + Mule (auth endpoints) + Keycloak (backend).
*Screens (ours):* P-02 create account, P-03 sign in, P-04 password reset, P-05 dashboard.
*Fields:*
- P-02 Create account: full name; e-mail (username); password; confirm password; accept-terms; bot challenge. Identity/PII (DOB, mother's maiden name, etc.) is captured in the registration wizard (P-13), NOT at signup.
- P-03 Sign in: e-mail; password. P-04 Reset: e-mail -> link -> new password + confirm.
*Depends on:* Foundation (Keycloak REG-FND-01; bot mitigation REG-FND-03); UX design (REG-DOC-UX2 auth screens).
*Acceptance Criteria:*
- Given P-02, when they submit the fields and pass the bot challenge, then the account is created in Keycloak (via the Mule-fronted API); the app never stores/verifies a password.
- Given P-03 valid credentials, then a Keycloak-issued token is obtained and they reach the dashboard; session expiry (modal) preserves the draft.
- Given invalid input, then inline field errors + error summary appear (standard pattern).
*States:* OK, FErr, SysErr, Modal(session).
*Technical Context:*
- Keycloak (AD-18): realm `nis`, client `portal` (public, OIDC Authorization Code + PKCE). Signup calls the Mule-fronted Keycloak registration/Admin API (never direct browser->Admin-API); login exchanges credentials for tokens via the portal's auth integration; Keycloak issues every token and verifies every credential — no NIS component stores a password of record.
- Role claim: `applicant` (Keycloak realm role). Token carries roles + `office`/`territory` claims, enforced deny-by-default at every tier (AD-13).
- No dedicated Experience-API signup/login op in the §2.1 catalogue — auth is a direct React<->Keycloak integration (Mule only validates tokens, AD-18/AD-19); `GET /me/registrations` (§2.1) is the first Experience API call after login, landing on the P-05 dashboard.
*Coverage (traceability):* FR-01, FR-02; touchpoint T-EE1.
*Blockers:* none.
```

# STORY REG-OPS-01 — Security | Logout & session policy across all surfaces

**Summary:** `Security | REG-OPS-01 | Explicit logout & session policy (portal, officer console, PII panel)`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Give every surface an explicit, visible sign-out that terminates the Keycloak SSO session, and enforce the idle/absolute session policy. Critical because officer machines are shared office workstations — a lingering session is a PII exposure.
*Layer / Team:* Security + React + Salesforce.
*Screens:* logout affordance in the portal header (all P-screens once authenticated) and the officer console header (all O-screens); the embedded PII panel rides the officer session and must clear with it.
*Interface:* OIDC RP-initiated logout (Keycloak end_session_endpoint); Salesforce SSO single-logout back to Keycloak; local token/state cleared on both surfaces.
*Depends on:* Foundation REG-FND-01 (Keycloak realm/clients).
*Acceptance Criteria:*
- Given an authenticated user on the portal or the officer console, then a clearly visible Sign out action exists on every authenticated screen.
- Given Sign out, when clicked, then the KEYCLOAK session is terminated (not only local tokens); returning to any app requires fresh login; the PII panel immediately loses access.
- Given idle beyond the configured timeout, then a warning is shown, and on expiry the session ends with the in-progress draft preserved (autosave); an absolute session maximum is also enforced.
- Given a second user on the same machine after logout/expiry, then no prior session, token, or cached PII is accessible (back-button included).
*States:* OK, Modal (expiry warning / confirm), SysErr.
*Technical Context:*
- Keycloak realm `nis` (§5, AD-18): clients `portal` (public, Auth Code + PKCE), `officer-pii-panel` (public, PKCE), `officer-console` (Salesforce SSO — OIDC/SAML), `mule` (confidential, token validation), `svc-sys-*` (confidential, client-credentials).
- Logout is OIDC RP-initiated logout against Keycloak's `end_session_endpoint`; Salesforce SSO single-logout must also round-trip to Keycloak via the `officer-console` client.
- Token claims carry role + `office`/`territory` (§5); deny-by-default enforcement at every tier (AD-13) means React, MuleSoft, Salesforce, and the ODS must each independently enforce expiry/logout — no tier may assume another already terminated the session.
- AD-20: the officer-pii-panel holds PII only transiently in browser memory (never a Salesforce field/cache/log), so logout/idle-expiry must positively clear that in-memory state, not merely revoke tokens.
- Session/token lifetimes, refresh, and logout are realm-configured (AD-18) — exact idle/absolute timeout values are not fixed in the architecture docs (tracked as SOFT-02).
*Coverage (traceability):* NFR-02 (security), NFR-11 (PII exposure on shared machines); closes the logout gap.
*Blockers:* SOFT-02 (timeout values TBC with NIS).
```

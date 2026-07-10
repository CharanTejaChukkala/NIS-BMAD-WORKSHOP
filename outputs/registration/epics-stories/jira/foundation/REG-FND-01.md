# STORY REG-FND-01 — Security | Keycloak realm, clients, roles & SSO

**Summary:** `Security | REG-FND-01 | Keycloak realm, clients, roles & SSO`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Provision the single Keycloak identity provider for all surfaces and services — as the identity store + token issuer ONLY. Keycloak hosts NO user-facing screens: signup/login/reset UI is our own React (see REG-ER-01/REG-EE-01); Keycloak is integrated via its registration/Admin API (Mule-fronted) and token endpoints.
*Layer / Team:* Security / Platform.
*Scope:* realm `nis`; clients (portal, officer-pii-panel, officer-console SSO, mule confidential, svc-sys-* client-credentials); ~12 roles (applicant, employer_admin, records_clerk/officer/supervisor, inspector, senior_inspector_gt, chief_inspector, office_manager, general_manager, compliance_inspector, sys_admin); token role + office claims; realm-configured password policy (length/complexity/lockout), token lifetimes, refresh, logout; registration/Admin API access for the Mule-fronted signup (never browser-direct).
*Acceptance Criteria:*
- Given our signup screen, when a user is created via the Mule-fronted Keycloak registration/Admin API, then the account exists in Keycloak and can authenticate.
- Given our login screen, when valid credentials are presented, then Keycloak verifies them and issues a short-lived token carrying role + office claims (Keycloak issues EVERY token; no other component verifies a password).
- Given the officer console, then it obtains SSO via OIDC/SAML federation.
- Given service-to-service calls, then they use the client-credentials grant.
- Password policy/lockout is enforced by realm config (values SOFT-02).
*Technical Context:*
- **Realm:** `nis` (single realm, AD-18).
- **Clients:** `portal` (public, Auth Code + PKCE), `officer-pii-panel` (public, PKCE), `officer-console` (confidential, SSO via OIDC/SAML), `mule` (confidential, validates tokens), `svc-sys-*` (confidential, client-credentials grant for service-to-service) — §5.
- **Roles (12):** `applicant`, `employer_admin`, `records_clerk`, `records_officer`, `records_supervisor`, `inspector`, `senior_inspector_gt`, `chief_inspector`, `office_manager`, `general_manager`, `compliance_inspector`, `sys_admin` — §5, feeds `reg_accessmatrix` (AD-13).
- **Token claims:** role(s) + `office`/`territory` — drives Salesforce territory sharing and ODS row access.
- **Signup path:** React signup screen → Mule-fronted Keycloak registration/Admin API (never browser→Admin-API directly) — AD-18; portal screens carry over legacy `REG-FRM-6`/`REG-FRM-8` field intent (username/e-mail/password), but auth itself is Keycloak-verified, not app-verified.
*Coverage (traceability):* FR-02 (shared SSO), Keycloak IdP.
*Blockers:* none.
```

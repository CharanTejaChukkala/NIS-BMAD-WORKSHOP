# EPIC — Platform & Operations (session, environments, monitoring, admin, resilience)

**Summary:** `Epic | Platform & Operations — session security, environments/CI-CD, monitoring, admin & resilience`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> The "everyone assumed someone else owned it" epic — closes the operational gaps a build discovers in
> month 3 if not owned from kickoff. Self-contained context below; devs/testers need nothing outside Jira.

**Description:**
```
*Goal:* Make the platform operable, secure and recoverable: explicit logout & session policy on both surfaces, environments & CI/CD with the on-prem<->cloud connectivity prerequisites, monitoring/alerting for the async machinery (saga, CSV, reconciliation), an audit-log viewer, user/role administration, and ODS backup/DR.

*Platform (context):* React public portal + Salesforce officer console (SSO) + Keycloak (single IdP, on-prem) + on-prem MuleSoft + PostgreSQL ODS (all PII + number minting) + Mayan (documents) + legacy NIMS (CSV-only, coexisting). PII never stored in / transits / renders through Salesforce (Guyana data-sovereignty). Officer machines are often SHARED office workstations — session hygiene is a real risk, not a nicety.

===================== SESSION & SIGN-OUT MODEL =====================
- Keycloak is the single session authority. Logout must terminate the KEYCLOAK SSO session (OIDC RP-initiated logout / end_session_endpoint), not just clear local tokens — otherwise the next user on a shared machine inherits the session.
- Surfaces: React portal (applicant), Salesforce console (officer, SSO-federated), embedded on-prem PII panel (rides the officer's Keycloak session).
- Policy to implement (config values TBC with NIS): idle timeout (portal ~20min, officer console ~15min suggested), absolute session max (e.g. 8h), warning before expiry, draft preserved on expiry/logout.

===================== ENVIRONMENTS & CONNECTIVITY =====================
- Environments: DEV -> TEST/SIT -> UAT -> PROD across ALL platforms in step (React hosting, Mule on-prem runtimes, ODS instances, Mayan, Keycloak realms, Salesforce sandboxes -> prod org).
- Connectivity prerequisites (blockers for integration testing if late): Salesforce cloud -> on-prem Mule (allow-listing/firewall); officer browser -> on-prem Mule Experience endpoint incl. CORS for the Salesforce page origin (the PII panel's client-side fetch depends on this); NIMS CSV drop locations per environment.
- CI/CD: versioned deploys per platform (React build, Mule apps, ODS migrations via versioned SQL, Salesforce metadata, Keycloak realm config-as-code), promoted per environment.

===================== OBSERVABILITY (what must page someone) =====================
- Issuance saga: allocation stuck in PENDING_ACK past threshold.
- NIMS sync: CSV import/export job failed or missed its window; quarantined-row spike.
- Reconciliation: ORPHANED number/record detected (past settlement window).
- Auth: Keycloak down; abnormal login-failure spike.
- Standard service health/latency dashboards per component.

===================== DATA RESILIENCE =====================
- The ODS is the national registration record: automated backups, tested restore (RPO/RTO TBC with NIS), on-prem + in-country (sovereignty applies to backups too). Mayan documents likewise. Draft-PII retention/expiry policy applies (see REG-DOC-06 amendment).

===================== BLOCKERS =====================
- SOFT-02: session-timeout values, RPO/RTO, alert thresholds — config/policy values TBC with NIS.
- BLK-04 adjacent: user/role admin uses Phase-1 core roles now; full grant matrix later.
```

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [Solution_Design.md](../_attachments/Solution_Design.md) — architecture narrative / rationale
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix

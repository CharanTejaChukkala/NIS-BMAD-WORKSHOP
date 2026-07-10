# STORY REG-OPS-02 — DevOps | Environments, CI/CD & cross-zone connectivity

**Summary:** `DevOps | REG-OPS-02 | Environments (DEV→TEST→UAT→PROD), CI/CD & on-prem↔cloud connectivity`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Stand up the environment chain and deployment pipeline across all six platforms, including the cross-zone connectivity that the PII panel and Salesforce->Mule calls depend on. This is a PREREQUISITE for any integration testing — if it lands late, every stream stalls.
*Layer / Team:* DevOps / Platform.
*Scope:*
- Environments: DEV, TEST/SIT, UAT, PROD for React hosting, Mule on-prem runtimes, ODS PostgreSQL instances, Mayan, Keycloak realms, and Salesforce sandboxes -> prod org (aligned promotion).
- CI/CD: versioned deploys — React build artifacts; Mule application deploys; ODS schema migrations as versioned SQL; Salesforce metadata deploys; Keycloak realm config-as-code.
- Connectivity: Salesforce cloud -> on-prem Mule allow-listing/firewall; officer-browser -> on-prem Mule Experience endpoint with CORS configured for the Salesforce page origin (required by the PII panel's client-side fetch); per-environment NIMS CSV drop locations.
*Acceptance Criteria:*
- Given the four environments, then each platform has an instance per environment and a documented promotion path.
- Given a change on any platform, then it deploys through the pipeline (no manual prod edits); ODS changes run as versioned migrations.
- Given the officer console in each environment, then the embedded PII panel can fetch client-side from the corresponding on-prem endpoint (CORS/firewall proven per environment).
- Given Salesforce in each environment, then it can call the corresponding Mule System APIs.
*Technical Context:*
- Stack (ARCHITECTURE-SPINE Stack table): React current LTS (client-pinned); Salesforce current release (SSO to Keycloak); Keycloak current release (verify at Phase 0); MuleSoft Anypoint Mule 4.x on an LTS/Edge channel (on-prem; Experience API + System APIs only — AD-19); PostgreSQL 16/17/18 for the ODS (avoid 14 — EOL Nov 2026); Mayan EDMS 4.11.x. Exact patch versions are pinned to the NIS/Ksquare environment at Phase 0 (Deferred).
- Trust zones (AD-6): on-prem = {MuleSoft, ODS, Mayan, NIMS, Keycloak}; public cloud = Salesforce; public = React — all cloud↔on-prem and public↔on-prem traffic must cross only through MuleSoft.
- CORS/firewall target: officer-browser → on-prem Mule Experience API endpoint, required for the officer-pii-panel's client-side fetch (AD-20 data path ODS → MuleSoft → browser, bypassing Salesforce servers) — this is the connectivity the AC requires proven per environment.
- Component layout to promote (Structural Seed): `mule/experience` (one thin Experience API) and `mule/system` (`sys-ods`, `sys-mayan`, `sys-nims`, `sys-rules`, `sys-notify`, `sys-interop`); `ods/` schema migrations as versioned SQL; `keycloak/` realm config-as-code.
- Per-environment NIMS CSV drop locations correspond to the file-based `sys-nims` System API (AD-8, batch-only — no synchronous NIMS call in any environment).
*Coverage (traceability):* enables all integration stories; PII-panel connectivity (data-sovereignty path).
*Blockers:* NIS network/firewall change lead times (flag early).
```

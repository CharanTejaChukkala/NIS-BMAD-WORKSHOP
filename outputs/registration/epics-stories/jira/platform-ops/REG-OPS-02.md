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
*Coverage (traceability):* enables all integration stories; PII-panel connectivity (data-sovereignty path).
*Blockers:* NIS network/firewall change lead times (flag early).
```

# STORY REG-OFF-02 — React | On-prem PII panel — client-side PII view & edit

**Summary:** `React | REG-OFF-02 | On-prem PII panel — client-side PII view & edit (embedded in console)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* The embedded on-prem panel that fetches/writes PII CLIENT-SIDE from the officer's in-country browser to the ODS via Mule — never through Salesforce servers.
*Layer / Team:* React (served on-prem) embedded in the Salesforce console.
*Screens:* D-01 PII view, D-02 PII edit.
*Interface:* GET /persons/{ref} · PUT /persons/{ref} · GET /employers/{ref} · PUT /employers/{ref} — browser -> Mule (on-prem) -> ODS, with the officer's Keycloak token. NOT via Salesforce server-side/Apex/External-Objects.
*Depends on:* REG-OFF-UX1; Foundation (Mule API, Keycloak, ODS).
*Acceptance Criteria:*
- Given a case, when the panel loads, then it fetches PII client-side using the officer's token; PII never passes through Salesforce servers.
- Given an on-prem fetch failure, then the panel shows its own error while the Salesforce chrome stays usable.
- No PII is written to any Salesforce field, cache, or log.
*States:* Load, OK, SysErr(on-prem fetch).
*Technical Context:*
- Endpoints (Experience API §2.1): `GET /persons/{ref}` · `PUT /persons/{ref}` (person PII), `GET /employers/{ref}` · `PUT /employers/{ref}` (employer PII) — role-scoped, Keycloak bearer token, PII responses only to in-country officer sessions.
- AD-20 (binding, non-negotiable): the panel is the Option-A on-prem component — a web component/iframe micro-frontend that queries the ODS **client-side from the officer's in-country browser** via MuleSoft (path: browser → MuleSoft `sys-ods` → ODS → browser), presenting the officer's own Keycloak token. It must **never** be implemented as a server-side Apex callout (executes on Salesforce's foreign servers) nor via Salesforce External Objects/OData — either would route PII through Salesforce's foreign cloud, violating Guyana's data-sovereignty law. PII lives only transiently in browser memory; never written to a Salesforce field, cache, or log.
- Backing store: `sys-ods` fronts ODS `reg_person` (folds legacy `IP_MASTER`/`IP_BASIC`/`IP_BASIC2` — surname, first_name, middle_name, previous_name, alias_name, sex, date_of_birth, mother_name, mother_maiden_name, place_of_birth_code, nationality_code, marital_status_code, occupation_code, nis_number) and `reg_employer` (folds `ER_MASTER`/`ER_BASIC`/`ER_BASIC2` — name, trade_name, district_code, region_code, activity/industrial_code, sector_code, ownership_code, regno) plus child address/TIN tables.
- Keycloak client: `officer-pii-panel` (public, Auth Code + PKCE) — distinct from the `officer-console` (Salesforce SSO) client; RBAC enforced deny-by-default at the panel/API/ODS tiers independently (AD-13).
*Coverage (traceability):* PII data-sovereignty (client-side panel); touchpoint T-OFF1.
*Blockers:* none.
```

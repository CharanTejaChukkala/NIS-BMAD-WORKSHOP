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
*Coverage (traceability):* PII data-sovereignty (client-side panel); touchpoint T-OFF1.
*Blockers:* none.
```

# STORY REG-OFF-11 — Mule | On-premises PII-panel data adapter

**Summary:** `Mule | REG-OFF-11 | On-premises PII-panel data adapter (sys-ods/sys-mayan facing)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Build the on-premises MuleSoft flows that back the embedded PII panel's operations (REG-OFF-02/03, React, out of scope for THIS story — this is the Mule-side data adapter those screens call). This is the officer-epic-specific implementation of the generic Experience-API surface scaffolded in REG-FND-09.
*Layer / Team:* MuleSoft (on-prem, ENet).
*Depends on:* REG-FND-09 (Experience/System API scaffolding), REG-FND-02 (RBAC hydration matrix — this story enforces it for officer roles specifically).
*Acceptance Criteria:*
- Given an officer's authenticated browser call to `GET /persons/{ref}` (or `/employers/{ref}`, `/cases/{caseId}/duplicates`, `/documents/{docRef}`), then MuleSoft resolves the opaque ref via `sys-ods`/`sys-mayan`, applies the caller's role-based hydration set (REG-FND-02), and returns ONLY the fields that role may see — never the full record regardless of what the officer console requested.
- Given a role without hydration rights to a specific PII field, then that field is silently absent from the response (not an error) — matches the client's confirmed "deny by default, mask/omit not error" pattern.
- Given any response from this adapter, then it carries the sovereignty headers (`Cache-Control: no-store, no-cache, no-transform` + `X-NIS-Sovereignty: SENSITIVE-RESPONSE`, per REG-FND-09) — this is the highest-PII-density adapter in the system, so the header requirement is non-negotiable here specifically.
- Given the duplicate-compare screen (D-04, REG-OFF-05), then `GET /cases/{caseId}/duplicates` returns the disambiguating fields (`alias_name`, `mother_name`/`mother_maiden_name`, `place_of_birth_code`) for the candidate record via the same hydration-gated path — never a raw ODS dump.
*Technical Context:*
- **Endpoints (already named in the Officer epic context, this story implements their on-prem backend):** `GET/PUT /persons/{ref}`, `GET/PUT /employers/{ref}`, `GET /cases/{caseId}/duplicates`, `GET /documents/{docRef}` — all browser → on-prem Mule → ODS/Mayan, per AD-20 (never through Salesforce servers).
- **Hydration enforcement (confirmed pattern, `NIS FLS & Keycloak SSO/RBAC Mapping v1.0` §6, adapted):** resolve the bearer token's role claim to a hydration set (REG/CMP/AUD/etc. — adapt to our 12 Keycloak roles from REG-FND-01), then filter the ODS response field-by-field before returning. This is a MuleSoft-tier concern — Salesforce never sees these fields at all, so there is no second filtering step downstream (AD-13's independent-tier-enforcement applies here as the FIRST and only gate for this data).
- **Write path (`PUT /persons/{ref}`, `PUT /employers/{ref}`):** same hydration set governs which fields an officer may EDIT, not just view (mirrors client's Tier-2 model — a field absent from the officer's hydration set is rejected on write, not just hidden on read).
- **Document viewer (`GET /documents/{docRef}`):** proxies to `sys-mayan`; returns document content/metadata but never re-exposes PII embedded in a filename — sanitize filenames server-side if they could carry applicant PII (a risk this adapter should explicitly guard against).
*Coverage (traceability):* AD-20 (on-prem PII panel, client-side fetch); gap G-2 (hydration authorization — this is the enforcement point); NFR-11 (data sovereignty).
*Blockers:* shares BLK-04/gap G-2's NIS role-list ratification dependency (REG-FND-02/REG-CFG-02, BMAD Sprint 1) for the exact hydration set per role.
```

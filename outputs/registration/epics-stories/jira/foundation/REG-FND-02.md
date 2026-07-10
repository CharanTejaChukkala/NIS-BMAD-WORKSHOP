# STORY REG-FND-02 — Security | Deny-by-default RBAC enforcement across tiers

**Summary:** `Security | REG-FND-02 | Deny-by-default RBAC enforcement across all tiers`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Enforce the shared RBAC model independently at each tier, defaulting closed.
*Layer / Team:* Security / Platform (React, MuleSoft, Salesforce, ODS).
*Acceptance Criteria:*
- Given a Keycloak token, when a request hits any tier, then that tier authorises from the token independently and denies any field/action lacking an explicit grant.
- Given the full grant matrix is deferred (BLK-04), then Phase-1 core role-gating fails closed (nothing defaults open).
- Unauthorised access attempts are audited.
*Technical Context:*
- **Tiers enforcing RBAC independently (AD-13):** React (UI gating) · MuleSoft Experience/System APIs (operation authorization) · Salesforce (record/field sharing rules, territory/queues) · ODS `sys-ods` (row/column access).
- **Roles source:** Keycloak realm `nis`, ~12 roles (§5) carried as token claims; grants recorded in `reg_accessmatrix` (governs `reg_case` per the entity map).
- **Fail-closed rule:** any field/action without an explicit grant cell is denied (FR-38a) — the full grant matrix (FR-38, BLK-04) is deferred to Phase 2.
- **BLK-04/gap G-2 update — a confirmed DRAFT design now exists client-side** (`NIS FLS & Keycloak SSO/RBAC Mapping v1.0`), narrowing this from "no matrix" to "matrix drafted, pending NIS sign-off on the exact role list":
  - **Two-tier FLS model:** Tier 1 = Salesforce field-level security on open/process fields, granted via **permission-set groups** (never profiles), Read/Edit/— per field per role. Tier 2 = **hydration authorization** for PII fields (which live in the ODS, not Salesforce) enforced at the MuleSoft boundary — MuleSoft resolves the token to a person, reads the caller's role claim, and returns only the fields that role may hydrate (Y=may hydrate, M=masked, —=denied); responses are marked `no-store`.
  - **Confirmed hydration role set (draft, pending NIS confirmation):** REG (Registration) · CON (Contributions) · BEN (Benefits) · MED (Medical) · CMP (Compliance) · DMU · APL (Appeals) · APR (Approver) · AUD (Auditor, masked identifiers only) · IND (external individual, own record only) · EMP (external employer, own employer + employee name/NIS for schedules).
  - **Deny-by-default is explicit in the client design too:** "any field not explicitly granted is hidden; any PII field not explicitly hydrate-able for a role is rejected at MuleSoft" — matches our FR-38a fail-closed rule exactly.
  - Adapt this into our `reg_accessmatrix` shape; still pending from NIS: the definitive internal role list and exact field list per object (the client's own matrix is explicitly a "derived role set," not yet NIS-ratified) — this is the residual BLK-04.
- **Error envelope:** unauthorised calls return the canonical `{ error: { code: "FORBIDDEN"|"UNAUTHORIZED", message, traceId } }` shape from the MuleSoft tier.
- **Audit:** denied/unauthorised attempts write to `reg_audit` (who/when/what/outcome, NFR-06).
*Coverage (traceability):* FR-38a (core role-gating), deny-by-default RBAC; PII access control; gap G-2.
*Blockers:* BLK-04 (full grant matrix — Phase 2; draft exists, NIS ratification of role list still pending).
```

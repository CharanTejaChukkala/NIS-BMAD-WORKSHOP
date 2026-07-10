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
- **Error envelope:** unauthorised calls return the canonical `{ error: { code: "FORBIDDEN"|"UNAUTHORIZED", message, traceId } }` shape from the MuleSoft tier.
- **Audit:** denied/unauthorised attempts write to `reg_audit` (who/when/what/outcome, NFR-06).
*Coverage (traceability):* FR-38a (core role-gating), deny-by-default RBAC; PII access control.
*Blockers:* BLK-04 (full grant matrix — Phase 2).
```

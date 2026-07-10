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
*Coverage (traceability):* FR-38a (core role-gating), deny-by-default RBAC; PII access control.
*Blockers:* BLK-04 (full grant matrix — Phase 2).
```

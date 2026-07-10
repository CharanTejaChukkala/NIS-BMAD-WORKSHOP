# STORY REG-VI-05 — Security | Full enforced RBAC grant matrix

**Summary:** `Security | REG-VI-05 | Full enforced RBAC grant matrix`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Populate and enforce the full role x action x registration-type grant matrix, extending Phase-1 core role-gating.
*Layer / Team:* Security (+ all tiers).
*Acceptance Criteria:* every grant behaves per the matrix; still deny-by-default.
*Technical Context:*
- Keycloak realm `nis` (Interface_Data_Design.md §5): clients `portal`, `officer-pii-panel`, `officer-console` (Salesforce SSO), `mule`, `svc-sys-*`; roles `applicant`, `employer_admin`, `records_clerk`, `records_officer`, `records_supervisor`, `inspector`, `senior_inspector_gt`, `chief_inspector`, `office_manager`, `general_manager`, `compliance_inspector`, `sys_admin`. Token claims carry roles + `office`/`territory`, driving Salesforce territory and ODS row access.
- AD-13 (ARCHITECTURE-SPINE.md): RBAC is enforced independently and deny-by-default at every tier — React (UI gating), MuleSoft (API authorization), Salesforce (record/field access), ODS (data access, `reg_accessmatrix`) — no tier trusts an upstream tier to have already enforced access.
- This story extends Phase-1 core role-gating (FR-38a, already fail-closed) to the full role x action x registration-type grant matrix (FR-38); the grant cells themselves are the open blocker — "RBAC grant cells (G-2, REG-EXP-043)" (Interface_Data_Design.md §7 Open items) / BLK-04, pending from NIS.
*Coverage (traceability):* FR-38, deny-by-default RBAC.
*Blockers:* BLK-04 (grant cells from NIS).
```

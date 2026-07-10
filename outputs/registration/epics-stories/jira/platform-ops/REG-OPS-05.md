# STORY REG-OPS-05 — Security | User & role administration (officer onboarding)

**Summary:** `Security | REG-OPS-05 | User & role administration — onboard/offboard officers, assign roles & office`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The operational workflow for managing NIS staff identities: onboard an officer, assign their role(s) and office/territory, move them between offices, and offboard them — without which the 13-office role model exists but can't be administered.
*Layer / Team:* Security / Platform (Keycloak admin + Salesforce territory sync).
*Scope:* administration of the Phase-1 core roles (records_clerk, records_officer, records_supervisor, inspector, senior_inspector_gt, chief_inspector, office_manager, general_manager, compliance_inspector, sys_admin) and the office/territory claim; documented as an admin runbook + (optionally) a thin admin UI — Keycloak admin console usage is acceptable for Phase 1 if documented.
*Depends on:* Foundation REG-FND-01 (realm/roles); REG-FND-10 (territory/queues).
*Acceptance Criteria:*
- Given a new officer, then an admin can create their identity, assign role(s) and office, and the officer can immediately SSO into the console with correct queue/territory access.
- Given a transfer, then changing the office claim re-routes their queue/territory access accordingly.
- Given offboarding, then disabling the identity terminates access to console, PII panel and portal within one session-timeout; their audit history is preserved.
- Given any admin action above, then it is audited (who changed whose access, when).
*Coverage (traceability):* FR-38a (role-gating operability), NFR-08 (13-office access), NFR-06 (audit).
*Blockers:* BLK-04 adjacent (full grant matrix later — Phase 1 uses core roles).
```

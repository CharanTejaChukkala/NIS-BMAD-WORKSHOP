# PRD -- Administer & enforce RBAC and audit-access policy (P_RBAC)

**Capability (Epic):** C_RBAC -- Role-based access control & security · domain: Platform foundations · reuse tier: core

**System of record / integration:** Shared whole-of-government auth (Keycloak) (AUTH, type: external)

**Trigger:** User action — administer access

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-08 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-08 | 05_decision_log.md | 2d BM-08; EXP-010; G-11 |
| new-from-intent EXP-024/026 (audit-trail access, moved from C_ANALYTICS per S-10) | 05_decision_log.md | 2f EXP-024/026; 2d BM-11 |

## Purpose

Populate and enforce the role-based access-control matrix (closing the empty REF23_Security_Access_Matrix) and govern Internal Audit's full audit-trail access; requires the live NIMS RBAC config read out (G-11).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T20 | 3 | J7 -- Configure & govern the shared platform (System Administrator) | user | Office application | **Administer RBAC & audit-access policy** -- Administrator populates and enforces the role-based access-control matrix (closing the empty REF23 access matrix) and governs Internal Audit's full audit-trail access (moved here per S-10). |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| RBAC access-control policy (accessmatrix) | CRUD | Shared whole-of-government auth (Keycloak) (authgw) | Populated role-based access-control matrix (closes the empty REF23_Security_Access_Matrix, BM-08); also governs Internal Audit's audit-trail access (S-10). mode=to-be. |
| Audit trail / activity log (auditlog) | CR | Analytics, actuarial & fraud monitoring (analytics) | Time-stamped, user-attributed activity log; exportable for investigation. Access is governed by the RBAC policy (Internal Audit full access, EXP-024/026, per S-10); analytics reads it for anomaly detection. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-08/G-11 | policy | Every access to benefit/contribution data is governed by a populated, enforced RBAC policy; the as-is REF23 access matrix has structure only (zero populated values) — gap G-11 keeps the live-config read-out open. |
| EXP-024/026 | policy | Internal Audit has full, unrestricted preview access to audit-trail/database-activity information; logs are time-stamped, user-attributed and exportable for investigation. Access is governed as an RBAC policy (moved here from analytics per architect gate S-10). |

## Acceptance Criteria

**AC-P_RBAC-1** (ref BM-08/G-11, type: policy)
- GIVEN the administer & enforce rbac and audit-access policy process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Every access to benefit/contribution data is governed by a populated, enforced RBAC policy; the as-is REF23 access matrix has structure only (zero populated values) — gap G-11 keeps the live-config read-out open."

**AC-P_RBAC-2** (ref EXP-024/026, type: policy)
- GIVEN the administer & enforce rbac and audit-access policy process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Internal Audit has full, unrestricted preview access to audit-trail/database-activity information; logs are time-stamped, user-attributed and exportable for investigation. Access is governed as an RBAC policy (moved here from analytics per architect gate S-10)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

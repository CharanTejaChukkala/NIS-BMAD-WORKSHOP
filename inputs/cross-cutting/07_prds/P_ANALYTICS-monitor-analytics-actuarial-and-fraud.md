# PRD -- Monitor analytics, actuarial & fraud (P_ANALYTICS)

**Capability (Epic):** C_ANALYTICS -- Analytics, actuarial & fraud monitoring · domain: Platform foundations · reuse tier: core

**System of record / integration:** Analytics, actuarial & fraud monitoring (ANALYTICS, type: core)

**Trigger:** User action — monitor / review

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-11 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-11, EXP-027 | 05_decision_log.md | 2d BM-11; EXP-025/027 |

## Purpose

Continuous data-analytics/actuarial + fraud monitoring between the statutory 5-year reviews, with self-service reporting and threshold-based anomaly/fraud alerting. (Internal Audit's audit-trail access grant moved to C_RBAC per S-10; analytics still reads activity to detect anomalies.)

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T14 | 1 | J5 -- Oversee, monitor & detect anomalies (Internal Auditor) | user | Office application | **Review audit trail & monitor analytics** -- Auditor self-serves reports and reviews fraud/actuarial dashboards; the time-stamped, user-attributed audit-trail access consumed here is governed by the RBAC policy (moved to C_RBAC per architect gate S-10). |

### System-Initiated Touchpoints Emitted by This Process

| Touchpoint | Journey | Name -- Description |
|---|---|---|
| T15 | J5 -- Oversee, monitor & detect anomalies | **Anomaly / fraud alert** -- Threshold-based alert on unusual activity volume or high-privilege data change. Emitted by the analytics process. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Audit trail / activity log (auditlog) | R | Analytics, actuarial & fraud monitoring (analytics) | Time-stamped, user-attributed activity log; exportable for investigation. Access is governed by the RBAC policy (Internal Audit full access, EXP-024/026, per S-10); analytics reads it for anomaly detection. mode=to-be. |
| Contribution record (contribution) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Benefit entitlement record (benefit) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Approved entitlement, amount, schedule; single entitlement key across claim + coupon (BM-14). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). Carries s.19 benefit types (BEN-1..8). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-11/EXP-027 | routing | Raise a real-time alert to auditors on threshold-based anomalies (unusual activity volume or data change by high-privilege accounts) rather than relying on after-the-fact access control. |

## Acceptance Criteria

**AC-P_ANALYTICS-1** (ref BM-11/EXP-027, type: routing)
- GIVEN the monitor analytics, actuarial & fraud process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Raise a real-time alert to auditors on threshold-based anomalies (unusual activity volume or data change by high-privilege accounts) rather than relying on after-the-fact access control."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

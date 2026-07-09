# PRD -- Send deadline & status notifications (P_NOTIFY)

**Capability (Epic):** C_NOTIFY -- Multi-channel notifications · domain: Platform foundations · reuse tier: core

**System of record / integration:** Notification hub (SMS/mobile + email) (NOTIFY, type: core)

**Trigger:** Event / schedule — deadline or status change

**Kind:** Independent / system process (scheduled or event-driven, not directly triggered by a journey touchpoint)

**Trace:** BM-10 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-10, EXP-030/031 | 05_decision_log.md | 2d BM-10; EXP-030/031 |

## Purpose

Push SMS/mobile + email notifications of statutory deadlines, receipt confirmations, per-stage registration status and contribution reminders.

## In-Scope Journeys & Touchpoints

_No journey touchpoint triggers this process directly -- it is a back-office / system deliverable rather than a persona-facing interaction (per the graph)._

### System-Initiated Touchpoints Emitted by This Process

| Touchpoint | Journey | Name -- Description |
|---|---|---|
| T4 | J8 -- View entitlement, claim benefits & track status online | **Deadline & status notification** -- System-initiated reminder of a statutory claim/appeal deadline and receipt/status confirmation. Emitted by the notification process. |
| T8 | J2 -- Register & remit via self-service | **Contribution / compliance reminder** -- System-initiated reminder of due or overdue contributions. Emitted by the notification process. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Benefit claim / case record (claim) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Contribution record (contribution) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-10/EXP-030/031 | policy | Notify at each registration stage (received, verified, approved, NIS number issued) and ahead of statutory claim/appeal/contribution deadlines, with defined fallback if a channel is invalid. (Timing/frequency/opt-out remain an open design decision — EXP-030, deferred.) |

## Acceptance Criteria

**AC-P_NOTIFY-1** (ref BM-10/EXP-030/031, type: policy)
- GIVEN the send deadline & status notifications process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Notify at each registration stage (received, verified, approved, NIS number issued) and ahead of statutory claim/appeal/contribution deadlines, with defined fallback if a channel is invalid. (Timing/frequency/opt-out remain an open design decision — EXP-030, deferred.)"

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule BM-10/EXP-030/031: Notify at each registration stage (received, verified, approved, NIS number issued) and ahead of statutory claim/appeal/contribution deadlines, with defined fallback if a channel is invalid. (Timing/frequency/opt-out remain an open design decision — EXP-030, deferred.)

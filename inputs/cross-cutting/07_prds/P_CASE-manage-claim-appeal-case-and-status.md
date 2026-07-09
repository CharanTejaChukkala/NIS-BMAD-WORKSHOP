# PRD -- Manage claim / appeal case & status (P_CASE)

**Capability (Epic):** C_CASE -- Case management & status tracking · domain: Platform foundations · reuse tier: core

**System of record / integration:** Case & dispute management (CASE, type: core)

**Trigger:** User action — work case

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-09 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-09, EXP-003 | 05_decision_log.md | 2d BM-09; EXP-003; SIG-006/007 |

## Purpose

Single case-based tracking for the statutory claims/appeal cascade end-to-end, with queue and claimant status visibility.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T9 | 1 | J3 -- Administer records, payments & cases digitally (NIS Officer) | user | Office application | **Work case & status queue** -- Officer works the claims/appeal case queue with end-to-end status tracking, replacing paper-form handoffs. |
| T3 | 3 | J8 -- View entitlement, claim benefits & track status online (Beneficiary / Pensioner) | user | Self-service portal | **Check claim, voucher & query status** -- Claimant checks voucher status (at NIS / posted / dispatched / on hold) and any outstanding query on a claim and the document needed to resolve it. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Benefit claim / case record (claim) | CRU | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Data-correction / dispute case (disputecase) | R | Case & dispute management (casemgmt) | Tracked correction/dispute case with named authority and audit trail (BM-15; wrong NIS number, cessation, de-dup). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-09/EXP-003 | policy | Every benefit/appeal request is tracked as a single case end-to-end with visible status, targeting the multi-year stuck-case failure mode NIS self-reports (SIG-006/007). |

## Acceptance Criteria

**AC-P_CASE-1** (ref BM-09/EXP-003, type: policy)
- GIVEN the manage claim / appeal case & status process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Every benefit/appeal request is tracked as a single case end-to-end with visible status, targeting the multi-year stuck-case failure mode NIS self-reports (SIG-006/007)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

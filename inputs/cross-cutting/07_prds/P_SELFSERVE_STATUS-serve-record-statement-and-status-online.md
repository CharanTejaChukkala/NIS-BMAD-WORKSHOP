# PRD -- Serve record, statement & status online (P_SELFSERVE_STATUS)

**Capability (Epic):** C_SELFSERVICE -- Online self-service access · domain: Platform foundations · reuse tier: core

**System of record / integration:** Self-service portal (Experience Cloud) (PORTAL, type: channel)

**Trigger:** User action — view record

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-01 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-01, EXP-006/056 | 05_decision_log.md | 2d BM-01; EXP-006/009/056 |

## Purpose

Assemble and render the user's own contributions, statements and statuses in the self-service portal (contribution record for the insured contributor; entitlement and claim/voucher status for the beneficiary).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T2 | 2 | J1 -- Access my contribution record & statements online (Insured Contributor) | user | Self-service portal | **View contribution statement & gaps** -- Read-only view of posted contributions and contribution gaps for the authenticated contributor. |
| T22 | 2 | J8 -- View entitlement, claim benefits & track status online (Beneficiary / Pensioner) | user | Self-service portal | **View benefit entitlement position** -- Beneficiary sees a single real-time benefit-entitlement position across claim and coupon channels (BM-14) alongside their s.19 benefit types, without an office visit. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Contribution record (contribution) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Voucher / payment record (voucher) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Voucher/payment with non-truncating structured payee name (BM-13) and tracked status (EXP-039). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Benefit claim / case record (claim) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-01/BM-08 | policy | Users see only their own records; access is scoped to the authenticated identity and to the RBAC policy. |
| EXP-039/056 | policy | Provide self-service status visibility (voucher at NIS / posted / dispatched / on hold; outstanding query + document needed) to remove unnecessary office visits. |

## Acceptance Criteria

**AC-P_SELFSERVE_STATUS-1** (ref BM-01/BM-08, type: policy)
- GIVEN the serve record, statement & status online process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Users see only their own records; access is scoped to the authenticated identity and to the RBAC policy."

**AC-P_SELFSERVE_STATUS-2** (ref EXP-039/056, type: policy)
- GIVEN the serve record, statement & status online process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Provide self-service status visibility (voucher at NIS / posted / dispatched / on hold; outstanding query + document needed) to remove unnecessary office visits."

## Cross-Process Dependencies

- T22 (View benefit entitlement position) also triggers **P_ENTITLEMENT_VIEW -- Single entitlement view at issuance** (C_PAYDATA).

## Open Items Flagged in the Graph

_None flagged against this process._

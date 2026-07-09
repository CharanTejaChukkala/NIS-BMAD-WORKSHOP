# PRD -- Single entitlement view at issuance (P_ENTITLEMENT_VIEW)

**Capability (Epic):** C_PAYDATA -- Payment-data integrity & entitlement view · domain: Platform foundations · reuse tier: core

**System of record / integration:** NIS target core domain services (CORE, type: core)

**Trigger:** User action / system — pre-issuance check

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-14 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-14, EXP-055 | 05_decision_log.md | 2d BM-14; EXP-055 |

## Purpose

Surface a single real-time benefit-entitlement position across claim and coupon channels, checked automatically at issuance and viewable by the beneficiary. Sequenced after BM-07 unifies claim/coupon under one entitlement key.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T11 | 3 | J3 -- Administer records, payments & cases digitally (NIS Officer) | user | Office application | **Capture payee & issue payment** -- Officer captures the full, non-truncating payee/company name and issues a voucher only after a single-entitlement check. |
| T22 | 2 | J8 -- View entitlement, claim benefits & track status online (Beneficiary / Pensioner) | user | Self-service portal | **View benefit entitlement position** -- Beneficiary sees a single real-time benefit-entitlement position across claim and coupon channels (BM-14) alongside their s.19 benefit types, without an office visit. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Benefit entitlement record (benefit) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Approved entitlement, amount, schedule; single entitlement key across claim + coupon (BM-14). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). Carries s.19 benefit types (BEN-1..8). mode=to-be. |
| Voucher / payment record (voucher) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Voucher/payment with non-truncating structured payee name (BM-13) and tracked status (EXP-039). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Benefit claim / case record (claim) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-14/EXP-055 | validation | Before issuing a coupon or claim payment, check the claimant's prior use (claim vs coupon) against the single two-year entitlement cycle; block a full-value issue when only a repairs-only value remains. Depends on BM-07 unifying claim/coupon under one entitlement key. |

## Acceptance Criteria

**AC-P_ENTITLEMENT_VIEW-1** (ref BM-14/EXP-055, type: validation)
- GIVEN the single entitlement view at issuance process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Before issuing a coupon or claim payment, check the claimant's prior use (claim vs coupon) against the single two-year entitlement cycle; block a full-value issue when only a repairs-only value remains. Depends on BM-07 unifying claim/coupon under one entitlement key."

## Cross-Process Dependencies

- T11 (Capture payee & issue payment) also triggers **P_PAYEE_CAPTURE -- Capture payee & payment data** (C_PAYDATA).
- T22 (View benefit entitlement position) also triggers **P_SELFSERVE_STATUS -- Serve record, statement & status online** (C_SELFSERVICE).

## Open Items Flagged in the Graph

_None flagged against this process._

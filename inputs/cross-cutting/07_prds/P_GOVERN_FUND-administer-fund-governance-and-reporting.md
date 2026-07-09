# PRD -- Administer Fund governance & reporting (P_GOVERN_FUND)

**Capability (Epic):** C_GOV -- Fund governance & reporting · domain: Statutory & governance · reuse tier: country

**System of record / integration:** NIS target core domain services (CORE, type: core)

**Trigger:** User action — governance cycle

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** PROC-1/BR-1..14 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md | cap36-01-fulltext.txt ss.15-55, s.33/36/37 |

## Purpose

Administer statutory Fund receipts and disbursements, penalties, disclosure and the reporting/actuarial cycle. Statutory content carried verbatim from Cap. 36:01.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T16 | 1 | J6 -- Govern the Fund (NIS Board & Executive) | user | Office application | **Administer governance cycle & reporting** -- Board/Executive administer Fund receipts and disbursements and produce statutory reports. |

### System-Initiated Touchpoints Emitted by This Process

| Touchpoint | Journey | Name -- Description |
|---|---|---|
| T17 | J6 -- Govern the Fund | **Annual report / actuarial review due** -- System-initiated reminder of the s.36 annual report (by 30 June) and the s.37 5-yearly actuarial review. Emitted by the governance process. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Contribution record (contribution) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Benefit entitlement record (benefit) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Approved entitlement, amount, schedule; single entitlement key across claim + coupon (BM-14). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). Carries s.19 benefit types (BEN-1..8). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BR-1/BR-2 | policy | Fund receipts (s.33) and disbursements (s.33) are administered per statute; the Board maintains the Fund. |
| BR-3/BR-4 | calculation | Interest on overdue contributions is 1% over the commercial-bank overdraft rate (ss.43-44); the General Manager may waive it. |
| BR-5/BR-7/BR-11 | policy | False-statement offence: penalty $100,000 + 6 months (s.41(4)(c)); improper disclosure: $50,000 + 6 months (s.30); non-compliance: $30,000 + $5,000/day (s.51(3)). |
| BR-6 | policy | Recovery of overpaid/wrongly-paid benefit is limited to 3 months / 12 months per s.42(3). |
| REG-19/REG-20 | policy | An annual report is produced by 30 June (s.36) and an actuarial review of the Fund at least every 5 years (s.37). |

## Acceptance Criteria

**AC-P_GOVERN_FUND-1** (ref BR-1/BR-2, type: policy)
- GIVEN the administer fund governance & reporting process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Fund receipts (s.33) and disbursements (s.33) are administered per statute; the Board maintains the Fund."

**AC-P_GOVERN_FUND-2** (ref BR-3/BR-4, type: calculation)
- GIVEN the administer fund governance & reporting process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Interest on overdue contributions is 1% over the commercial-bank overdraft rate (ss.43-44); the General Manager may waive it."

**AC-P_GOVERN_FUND-3** (ref BR-5/BR-7/BR-11, type: policy)
- GIVEN the administer fund governance & reporting process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "False-statement offence: penalty $100,000 + 6 months (s.41(4)(c)); improper disclosure: $50,000 + 6 months (s.30); non-compliance: $30,000 + $5,000/day (s.51(3))."

**AC-P_GOVERN_FUND-4** (ref BR-6, type: policy)
- GIVEN the administer fund governance & reporting process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Recovery of overpaid/wrongly-paid benefit is limited to 3 months / 12 months per s.42(3)."

**AC-P_GOVERN_FUND-5** (ref REG-19/REG-20, type: policy)
- GIVEN the administer fund governance & reporting process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "An annual report is produced by 30 June (s.36) and an actuarial review of the Fund at least every 5 years (s.37)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

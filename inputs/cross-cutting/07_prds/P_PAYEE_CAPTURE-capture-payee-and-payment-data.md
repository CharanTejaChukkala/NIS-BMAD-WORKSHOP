# PRD -- Capture payee & payment data (P_PAYEE_CAPTURE)

**Capability (Epic):** C_PAYDATA -- Payment-data integrity & entitlement view · domain: Platform foundations · reuse tier: core

**System of record / integration:** NIS target core domain services (CORE, type: core)

**Trigger:** User action — capture payee / issue voucher

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-13 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-13, EXP-054/039 | 05_decision_log.md | 2d BM-13; EXP-054; 2f EXP-039 |

## Purpose

Capture full, non-truncating payee/company names for voucher/payment; track voucher status.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T11 | 3 | J3 -- Administer records, payments & cases digitally (NIS Officer) | user | Office application | **Capture payee & issue payment** -- Officer captures the full, non-truncating payee/company name and issues a voucher only after a single-entitlement check. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Voucher / payment record (voucher) | CRU | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Voucher/payment with non-truncating structured payee name (BM-13) and tracked status (EXP-039). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-13/EXP-054 | validation | Payee/company-name fields are structured and long enough (ISO 20022 lesson: up to 140 chars) to retain full legal names, aliases and company names without truncation — removing the bank-rejection cause. No wholesale ISO 20022 messaging adoption required. |
| EXP-039 | policy | Voucher status (at NIS / dispatched / on hold) is a tracked field visible to staff and claimants. |

## Acceptance Criteria

**AC-P_PAYEE_CAPTURE-1** (ref BM-13/EXP-054, type: validation)
- GIVEN the capture payee & payment data process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Payee/company-name fields are structured and long enough (ISO 20022 lesson: up to 140 chars) to retain full legal names, aliases and company names without truncation — removing the bank-rejection cause. No wholesale ISO 20022 messaging adoption required."

**AC-P_PAYEE_CAPTURE-2** (ref EXP-039, type: policy)
- GIVEN the capture payee & payment data process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Voucher status (at NIS / dispatched / on hold) is a tracked field visible to staff and claimants."

## Cross-Process Dependencies

- T11 (Capture payee & issue payment) also triggers **P_ENTITLEMENT_VIEW -- Single entitlement view at issuance** (C_PAYDATA).

## Open Items Flagged in the Graph

_None flagged against this process._

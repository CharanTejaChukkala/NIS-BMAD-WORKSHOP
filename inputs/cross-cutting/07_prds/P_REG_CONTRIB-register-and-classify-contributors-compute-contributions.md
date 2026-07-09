# PRD -- Register & classify contributors; compute contributions (P_REG_CONTRIB)

**Capability (Epic):** C_CONTRIB_FW -- Contribution & registration framework · domain: Statutory & governance · reuse tier: country

**System of record / integration:** NIS target core domain services (CORE, type: core)

**Trigger:** User action — register / submit schedule

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BR-21..43/DE-85 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry BR-14/21..43, FRM-1/2/4/47; change DE-85 (C-2), FRM-3 field #37 (C-1) | 05_decision_log.md | 2a; Classification Regs; DE-85; 2c C-1/C-2 |

## Purpose

Classify insurable persons, register employers/self-employed/voluntary contributors, and compute contributions against configured statutory rates/ceilings. Statutory content carried from Cap. 36:01; DE-85 adopted in its C-2 split-row form.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T6 | 2 | J2 -- Register & remit via self-service (Employer) | user | Self-service portal | **Register business (once-only verified)** -- Employer registers; TIN and Business Registration are verified electronically via the interoperability layer instead of attaching paper certificates. |
| T7 | 3 | J2 -- Register & remit via self-service (Employer) | user | Self-service portal | **Submit & classify contributions** -- Employer submits the contribution schedule; the system classifies insurable persons and computes contributions against configured rates/ceilings. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured Person master record (insured) | CRU | Master data management platform (mdm) | Canonical person master: name (extended/accented), NIS number, DOB, TIN (folded in). Reference/master entity — masters in MDM immediately (S-11). Carries legacy DE person schema in canonical form. mode=to-be. |
| Employer record (employer) | CRU | Master data management platform (mdm) | Registered business, identifiers (TIN, Business Registration), contribution obligations. Reference/master entity — masters in MDM immediately (S-11). Carries FRM-2 / legacy schema. mode=to-be. |
| Contribution record (contribution) | CR | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Contribution rates / ceilings / penalty-% reference (contribrates) | R | Master data management platform (mdm) | Canonical rate/ceiling/penalty-% reference (DE-85), adopted in its C-2 split-row form (1997: 1.79% / 1.88%); configurable via the rules engine (EXP-037/038). Reference/master entity — masters in MDM immediately (S-11). 'Various' spans open (G-19). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BR-21..25 | eligibility | Persons under 16 or 65+ are insurable for industrial benefit only (Classification Regs reg 3(3)); wage/earnings classification thresholds ($7.50 / $5.00, reg 25(4) cross-ref) apply. |
| BR-14 | eligibility | Voluntary-contributor eligibility per s.15 (BR-14). |
| DE-85/C-2/G-19 | calculation | Contribution = insurable earnings × the statutory rate for the period; the penalty-% for the 1997 period is represented as the C-2 split rows (1.79% / 1.88%) from the authoritative raw dump. ('Various' 2007/2012/2017-19 spans remain open — G-19, deferred.) |
| C-1 | validation | Employer registration field #37 'Email Address of Employer' is Optional (C-1 resolution); the conflicting Required value is dropped. |

## Acceptance Criteria

**AC-P_REG_CONTRIB-1** (ref BR-21..25, type: eligibility)
- GIVEN the register & classify contributors; compute contributions process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Persons under 16 or 65+ are insurable for industrial benefit only (Classification Regs reg 3(3)); wage/earnings classification thresholds ($7.50 / $5.00, reg 25(4) cross-ref) apply."

**AC-P_REG_CONTRIB-2** (ref BR-14, type: eligibility)
- GIVEN the register & classify contributors; compute contributions process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Voluntary-contributor eligibility per s.15 (BR-14)."

**AC-P_REG_CONTRIB-3** (ref DE-85/C-2/G-19, type: calculation)
- GIVEN the register & classify contributors; compute contributions process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Contribution = insurable earnings × the statutory rate for the period; the penalty-% for the 1997 period is represented as the C-2 split rows (1.79% / 1.88%) from the authoritative raw dump. ('Various' 2007/2012/2017-19 spans remain open — G-19, deferred.)"

**AC-P_REG_CONTRIB-4** (ref C-1, type: validation)
- GIVEN the register & classify contributors; compute contributions process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Employer registration field #37 'Email Address of Employer' is Optional (C-1 resolution); the conflicting Required value is dropped."

## Cross-Process Dependencies

- T6 (Register business (once-only verified)) also triggers **P_INTEROP_VERIFY -- Verify external registry data once-only** (C_INTEROP).

## Open Items Flagged in the Graph

- Rule DE-85/C-2/G-19: Contribution = insurable earnings × the statutory rate for the period; the penalty-% for the 1997 period is represented as the C-2 split rows (1.79% / 1.88%) from the authoritative raw dump. ('Various' 2007/2012/2017-19 spans remain open — G-19, deferred.)

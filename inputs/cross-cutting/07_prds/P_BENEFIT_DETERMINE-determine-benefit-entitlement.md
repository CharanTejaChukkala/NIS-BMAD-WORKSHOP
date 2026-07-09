# PRD -- Determine benefit entitlement (P_BENEFIT_DETERMINE)

**Capability (Epic):** C_BENEFIT_FW -- Benefit entitlement framework · domain: Statutory & governance · reuse tier: country

**System of record / integration:** NIS target core domain services (CORE, type: core)

**Trigger:** User action — submit / assess claim

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BEN-1..8/BR-61..114 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry BEN-1..8, BR-61..114, DE-95/98/99/100/102 | 05_decision_log.md | 2a; s.19; Benefit Regs pp.164-274; REF value tables |

## Purpose

Assess benefit eligibility and compute awards against the s.19 benefit-type definitions and the operative Benefit-Regulation rules and value tables. Statutory content carried verbatim from Cap. 36:01. Full row-by-row certification of DE-98/99/100 remains open (G-14, deferred).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T13 | 2 | J4 -- Determine claims & run the appeal cascade (Statutory Adjudicator) | user | Office application | **Determine benefit & adjudicate appeal** -- Adjudicator applies statutory eligibility/rate rules, decides, and runs the appeal cascade (GM → Appeal Tribunal → Commissioner) within statutory deadlines. |

### System-Initiated Touchpoints Emitted by This Process

| Touchpoint | Journey | Name -- Description |
|---|---|---|
| T12 | J4 -- Determine claims & run the appeal cascade | **Claim ready for determination** -- Validated claim with assembled contribution/medical history lands in the adjudication queue. Emitted by the benefit-determination process. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Benefit claim / case record (claim) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Benefit entitlement record (benefit) | CR | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Approved entitlement, amount, schedule; single entitlement key across claim + coupon (BM-14). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). Carries s.19 benefit types (BEN-1..8). mode=to-be. |
| Benefit / pension / survivor % value tables (benefitvalues) | R | Master data management platform (mdm) | Benefit-rate value tables (DE-95/98/99/100/102), corroborated by statute; reference/master entity — masters in MDM immediately (S-11). Full row-by-row certification of DE-98/99/100 open (G-14). mode=to-be. |
| Contribution record (contribution) | R | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BEN-1..8 | eligibility | s.19 defines the benefit types (BEN-1..8): old-age, invalidity, survivor's, sickness, maternity, funeral, industrial (injury/disablement/death), constant attendance. |
| BR-61/62/65/66 | calculation | Old-age pension: 150/750-contribution qualifying structure; rate 30%/40% + 1% per 50 contributions, cap 60%, floor 40% of min wage (BR-61/62). Invalidity: 150/250 qualifying, 30% + 1%/50, cap 60% (BR-65/66). |
| BR-69/75/78/81 | calculation | Sickness: 3-day wait, up to 26 weeks, 70% ÷ 6 (BR-75). Maternity grant: $2,000 (BR-78). Constant attendance: $200/day, up to 26 weeks (BR-81). Survivor's: widow >45/incapable/pregnant/child, $5/wk; widower >55; 6-month-marriage exclusion (BR-69). |
| DE-95/98/99/100/102/G-14 | policy | Benefit value % tables (DE-95/98/99/100/102) corroborate the statute (DE-95↔BR-70, DE-98↔BR-62/66); full row-by-row certification of DE-98/99/100 is still open (G-14, deferred). |

## Acceptance Criteria

**AC-P_BENEFIT_DETERMINE-1** (ref BEN-1..8, type: eligibility)
- GIVEN the determine benefit entitlement process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "s.19 defines the benefit types (BEN-1..8): old-age, invalidity, survivor's, sickness, maternity, funeral, industrial (injury/disablement/death), constant attendance."

**AC-P_BENEFIT_DETERMINE-2** (ref BR-61/62/65/66, type: calculation)
- GIVEN the determine benefit entitlement process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Old-age pension: 150/750-contribution qualifying structure; rate 30%/40% + 1% per 50 contributions, cap 60%, floor 40% of min wage (BR-61/62). Invalidity: 150/250 qualifying, 30% + 1%/50, cap 60% (BR-65/66)."

**AC-P_BENEFIT_DETERMINE-3** (ref BR-69/75/78/81, type: calculation)
- GIVEN the determine benefit entitlement process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Sickness: 3-day wait, up to 26 weeks, 70% ÷ 6 (BR-75). Maternity grant: $2,000 (BR-78). Constant attendance: $200/day, up to 26 weeks (BR-81). Survivor's: widow >45/incapable/pregnant/child, $5/wk; widower >55; 6-month-marriage exclusion (BR-69)."

**AC-P_BENEFIT_DETERMINE-4** (ref DE-95/98/99/100/102/G-14, type: policy)
- GIVEN the determine benefit entitlement process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Benefit value % tables (DE-95/98/99/100/102) corroborate the statute (DE-95↔BR-70, DE-98↔BR-62/66); full row-by-row certification of DE-98/99/100 is still open (G-14, deferred)."

## Cross-Process Dependencies

- T13 (Determine benefit & adjudicate appeal) also triggers **P_ADJUDICATE_APPEAL -- Adjudicate claim & run appeal cascade** (C_ADJUD).

## Open Items Flagged in the Graph

- Process description: Assess benefit eligibility and compute awards against the s.19 benefit-type definitions and the operative Benefit-Regulation rules and value tables. Statutory content carried verbatim from Cap. 36:01. Full row-by-row certification of DE-98/99/100 remains open (G-14, deferred).
- Rule DE-95/98/99/100/102/G-14: Benefit value % tables (DE-95/98/99/100/102) corroborate the statute (DE-95↔BR-70, DE-98↔BR-62/66); full row-by-row certification of DE-98/99/100 is still open (G-14, deferred).

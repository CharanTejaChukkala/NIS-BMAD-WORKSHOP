# PRD -- Adjudicate claim & run appeal cascade (P_ADJUDICATE_APPEAL)

**Capability (Epic):** C_ADJUD -- Statutory claims determination & appeals · domain: Statutory & governance · reuse tier: country

**System of record / integration:** Case & dispute management (CASE, type: core)

**Trigger:** User action — adjudicate / appeal

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** PROC-3/4/BR-44..56 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-3/4, BR-44..50, BR-56, FRM-48..51; change FRM-35 (C-4) | 05_decision_log.md | 2a BR-56; 2c C-4; Determination-of-Claims + Appeal Rules Regs |

## Purpose

Apply claim-determination deadlines and run the appeal cascade (GM → Appeal Tribunal → Commissioner), with medical certification. Contradiction C-4 is represented surfaced-not-merged: the statutory 14-day deadline (BR-56, carry) and the operative 1-month practice (FRM-35, change) are BOTH present as distinct rules.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T13 | 2 | J4 -- Determine claims & run the appeal cascade (Statutory Adjudicator) | user | Office application | **Determine benefit & adjudicate appeal** -- Adjudicator applies statutory eligibility/rate rules, decides, and runs the appeal cascade (GM → Appeal Tribunal → Commissioner) within statutory deadlines. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Benefit claim / case record (claim) | U | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Medical certification record (medicalcert) | R | Case & dispute management (casemgmt) | Med.1/Med.2 medical-certification forms and industrial-medical records (FRM-48/49, BR-101). FRM-49 form-label uncertain (G-21). mode=to-be. |
| Data-correction / dispute case (disputecase) | R | Case & dispute management (casemgmt) | Tracked correction/dispute case with named authority and audit trail (BM-15; wrong NIS number, cessation, de-dup). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BR-56/C-4 | policy | STATUTORY (letter of the law): sickness/injury/constant-attendance claims must be made not later than fourteen days (Claims and Payments Regs reg 14(1)(a)); the General Manager may extend to a maximum of 6 months for documented geographic hardship. Retained distinctly per the surfaced-not-merged guardrail. |
| FRM-35/C-4 | eligibility | OPERATIVE PRACTICE (operational guide, treated as the current as-is practice per C-4): claim must be submitted within 1 month; claimant disqualified after 6 months. Diverges from the 14-day statute above; both kept distinct, never merged — flagged as the flagship candidate for rules-as-code (BM-05). |
| BR-45/46/48/49/50 | routing | Appeal cascade deadlines: General Manager decision 14 days (BR-45); appeal to next stage within 2 months, max 4 months (BR-46); Commissioner within 3 months (BR-48). Commissioner is a President-appointed attorney of ≥10 years (BR-49); ad-hoc Commissioner per BR-50. |

## Acceptance Criteria

**AC-P_ADJUDICATE_APPEAL-1** (ref BR-56/C-4, type: policy)
- GIVEN the adjudicate claim & run appeal cascade process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "STATUTORY (letter of the law): sickness/injury/constant-attendance claims must be made not later than fourteen days (Claims and Payments Regs reg 14(1)(a)); the General Manager may extend to a maximum of 6 months for documented geographic hardship. Retained distinctly per the surfaced-not-merged guardrail."

**AC-P_ADJUDICATE_APPEAL-2** (ref FRM-35/C-4, type: eligibility)
- GIVEN the adjudicate claim & run appeal cascade process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "OPERATIVE PRACTICE (operational guide, treated as the current as-is practice per C-4): claim must be submitted within 1 month; claimant disqualified after 6 months. Diverges from the 14-day statute above; both kept distinct, never merged — flagged as the flagship candidate for rules-as-code (BM-05)."

**AC-P_ADJUDICATE_APPEAL-3** (ref BR-45/46/48/49/50, type: routing)
- GIVEN the adjudicate claim & run appeal cascade process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Appeal cascade deadlines: General Manager decision 14 days (BR-45); appeal to next stage within 2 months, max 4 months (BR-46); Commissioner within 3 months (BR-48). Commissioner is a President-appointed attorney of ≥10 years (BR-49); ad-hoc Commissioner per BR-50."

## Cross-Process Dependencies

- T13 (Determine benefit & adjudicate appeal) also triggers **P_BENEFIT_DETERMINE -- Determine benefit entitlement** (C_BENEFIT_FW).

## Open Items Flagged in the Graph

_None flagged against this process._

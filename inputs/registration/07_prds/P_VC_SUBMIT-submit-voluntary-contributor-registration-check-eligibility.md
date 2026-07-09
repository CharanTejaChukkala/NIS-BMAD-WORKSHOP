# PRD -- Submit voluntary-contributor registration & check eligibility (P_VC_SUBMIT)

**Capability (Epic):** C_VC_REG -- Voluntary-contributor registration · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — submit VC registration

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-BR-1/REG-PROC-5/REG-EXP-040 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-5, REG-BR-1 (SME-certified); new-from-intent REG-EXP-040; reuse BM-05 | 05_decision_log.md | §1 REG-PROC-5; 2a REG-BR-1; 2f REG-EXP-040; 2d-x BM-05 |

## Purpose

Register an existing NIS-number holder as a voluntary contributor on the certified VC flow (REG-PROC-5), routed to the General Manager. The VC option appears only for existing holders (REG-EXP-040). The SME-certified eligibility rule (REG-BR-1) is checked; automating the check against contribution history reuses the cross-cutting rules engine (BM-05).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-VC2 | 2 | J-VC -- Register as a Voluntary Contributor (Voluntary Contributor) | user | Self-service portal | **Submit voluntary-contributor registration** -- Existing holder submits VC registration; eligibility (≥100 paid contributions + apply within 1 year, REG-BR-1, SME-certified) is checked — automating this check against contribution history reuses the cross-cutting rules-as-code engine (BM-05, REG-EXP-031). VC registration routes directly to the General Manager per the certified VC flow (REG-PROC-5). |

## Process Steps

**Step 1: Verify VC eligibility against contribution history**

- Actor: System
- System: rulesengine
- Input: Contribution history
- Output: Eligibility result
- Rules:
  - (BM-05/REG-BR-1, eligibility) Automating the VC-eligibility check (≥100 contributions + 1-year deadline) is the registration-specific instance of cross-cutting rules-as-code (BM-05, REG-EXP-031); today it is a manual paper self-declaration on the R400F1 VC form. Whether it is automated vs manual is confirmed under REG-EXP-031.

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | RU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| NIS / Employer / VC number register (reg_identifier) | R | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical identifier register — the NIS number (generated via REG-BR-4 CHK_FOR_UPDATE), the 6-digit Employer Registration Number, and (deferred) the separate VC number. Enforces one NIS number per person for life (REG-EXP-039). VC number format is deferred (REG-EXP-032, SME). mode=to-be. |
| Registration application / case record (reg_case) | C | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-BR-1 | eligibility | (process-level) | Voluntary-contributor eligibility: at least 100 paid contributions AND application within 1 year (SME-certified 2026-07-08; corroborates cross-cutting BR-27/BR-28). |
| REG-EXP-040 | policy | (process-level) | The VC registration option appears ONLY for existing NIS-number holders and must NOT appear on the first-time/new-user flow (REG-EXP-040). |
| BM-05/REG-BR-1 | eligibility | Verify VC eligibility against contribution history | Automating the VC-eligibility check (≥100 contributions + 1-year deadline) is the registration-specific instance of cross-cutting rules-as-code (BM-05, REG-EXP-031); today it is a manual paper self-declaration on the R400F1 VC form. Whether it is automated vs manual is confirmed under REG-EXP-031. |

## Acceptance Criteria

**AC-P_VC_SUBMIT-1** (ref REG-BR-1, type: eligibility)
- GIVEN the submit voluntary-contributor registration & check eligibility process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Voluntary-contributor eligibility: at least 100 paid contributions AND application within 1 year (SME-certified 2026-07-08; corroborates cross-cutting BR-27/BR-28)."

**AC-P_VC_SUBMIT-2** (ref REG-EXP-040, type: policy)
- GIVEN the submit voluntary-contributor registration & check eligibility process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "The VC registration option appears ONLY for existing NIS-number holders and must NOT appear on the first-time/new-user flow (REG-EXP-040)."

**AC-P_VC_SUBMIT-3** (ref BM-05/REG-BR-1, type: eligibility, step: Verify VC eligibility against contribution history)
- GIVEN the submit voluntary-contributor registration & check eligibility process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Automating the VC-eligibility check (≥100 contributions + 1-year deadline) is the registration-specific instance of cross-cutting rules-as-code (BM-05, REG-EXP-031); today it is a manual paper self-declaration on the R400F1 VC form. Whether it is automated vs manual is confirmed under REG-EXP-031."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

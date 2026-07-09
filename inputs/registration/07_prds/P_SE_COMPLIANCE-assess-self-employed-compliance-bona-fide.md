# PRD -- Assess self-employed compliance (bona-fide) (P_SE_COMPLIANCE)

**Capability (Epic):** C_SELFEMP_REG -- Self-employed registration (compliance-first) · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS office application (OFFICE, type: channel)

**Trigger:** User action — compliance assessment

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-EXP-029/REG-PROC-4 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-EXP-029; carry REG-PROC-4 | 05_decision_log.md | 2f REG-EXP-029; §1 REG-PROC-4; REG-EXP-026 (deferred) |

## Purpose

Compliance Division assesses the self-employed applicant's bona-fide status on the certified flow (REG-PROC-4) before number generation (REG-EXP-029). The assessment criteria, R4A interview data, and rejection criteria still require a dedicated SME session (REG-EXP-026, deferred).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-OFF3 | 3 | J-OFF -- Review, approve & issue registration (Registration Officer / Inspector) | user | Office application | **Assess self-employed compliance (bona-fide)** -- Compliance Division assesses the self-employed applicant's bona-fide status BEFORE any NIS number is generated (REG-EXP-029), on the certified self-employed flow (REG-PROC-4). The exact compliance criteria still need SME confirmation (REG-EXP-026, deferred). |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | RU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| Registration application / case record (reg_case) | RU | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-EXP-029 | eligibility | (process-level) | A self-employed registration cannot generate a number until Compliance Division confirms bona-fide status (REG-EXP-029). The specific pass/reject criteria are deferred to SME (REG-EXP-026/028/030). |

## Acceptance Criteria

**AC-P_SE_COMPLIANCE-1** (ref REG-EXP-029, type: eligibility)
- GIVEN the assess self-employed compliance (bona-fide) process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "A self-employed registration cannot generate a number until Compliance Division confirms bona-fide status (REG-EXP-029). The specific pass/reject criteria are deferred to SME (REG-EXP-026/028/030)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Process description: Compliance Division assesses the self-employed applicant's bona-fide status on the certified flow (REG-PROC-4) before number generation (REG-EXP-029). The assessment criteria, R4A interview data, and rejection criteria still require a dedicated SME session (REG-EXP-026, deferred).
- Rule REG-EXP-029: A self-employed registration cannot generate a number until Compliance Division confirms bona-fide status (REG-EXP-029). The specific pass/reject criteria are deferred to SME (REG-EXP-026/028/030).

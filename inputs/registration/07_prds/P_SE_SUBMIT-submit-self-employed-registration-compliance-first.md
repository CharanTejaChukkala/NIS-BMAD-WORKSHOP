# PRD -- Submit self-employed registration (compliance-first) (P_SE_SUBMIT)

**Capability (Epic):** C_SELFEMP_REG -- Self-employed registration (compliance-first) · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — submit self-employed registration

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-02/REG-EXP-029/REG-EXP-060 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-EXP-029/REG-EXP-060, REG-02; carry REG-PROC-4 (+E-28/E-29 → G-7); reuse BM-12 | 05_decision_log.md | 2f REG-EXP-029/060; 2d REG-02; §1 REG-PROC-4; 2e G-7; 2d-x BM-12 |

## Purpose

Extend the certified self-employed flow (REG-PROC-4) to online submission (REG-02; digital-or-print per REG-EXP-059), capturing new landline/cell/email fields (REG-EXP-060) and sequenced so Compliance-Division assessment precedes number generation (REG-EXP-029). The C100F1A/F200F1 contributions-boundary reference (E-28/E-29) is carried forward for the contributions slice / Weaver (G-7), not resolved here.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-SE2 | 2 | J-SE -- Register as self-employed (compliance-first) (Self-Employed Person) | user | Self-service portal | **Submit self-employed registration (compliance-first)** -- Self-employed applicant submits registration (REG-02), which is modelled so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated (REG-EXP-029) — accommodating trades with no registered business. New landline/cell/email fields are captured (REG-EXP-060); forms may be submitted digitally or printed (REG-EXP-059). The C100F1A/F200F1 contributions-boundary reference (E-28/E-29, G-7) is carried forward, not resolved here. |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | CRU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| Registration document & verification flag (reg_document) | CR | NIS target core domain services (registration) (core) | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |
| Registration application / case record (reg_case) | C | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-EXP-029 | routing | (process-level) | Model the self-employed pathway so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated — accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as employer (e.g. a judge employing a housekeeper) as valid cases (REG-EXP-029). Exact compliance criteria need SME confirmation (REG-EXP-026, deferred). |
| REG-EXP-060 | validation | (process-level) | Add landline, cell-phone and email-address fields to the self-employed registration form (explicit change request, REG-EXP-060). |
| BM-12 | policy | (process-level) | Remote/hinterland and offshore self-employed applicants are served through the cross-cutting assisted-digital / offline-parity channel (BM-12; REG-EXP-027/056), not a registration-specific mechanism. |

## Acceptance Criteria

**AC-P_SE_SUBMIT-1** (ref REG-EXP-029, type: routing)
- GIVEN the submit self-employed registration (compliance-first) process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Model the self-employed pathway so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated — accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as employer (e.g. a judge employing a housekeeper) as valid cases (REG-EXP-029). Exact compliance criteria need SME confirmation (REG-EXP-026, deferred)."

**AC-P_SE_SUBMIT-2** (ref REG-EXP-060, type: validation)
- GIVEN the submit self-employed registration (compliance-first) process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Add landline, cell-phone and email-address fields to the self-employed registration form (explicit change request, REG-EXP-060)."

**AC-P_SE_SUBMIT-3** (ref BM-12, type: policy)
- GIVEN the submit self-employed registration (compliance-first) process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Remote/hinterland and offshore self-employed applicants are served through the cross-cutting assisted-digital / offline-parity channel (BM-12; REG-EXP-027/056), not a registration-specific mechanism."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule REG-EXP-029: Model the self-employed pathway so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated — accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as employer (e.g. a judge employing a housekeeper) as valid cases (REG-EXP-029). Exact compliance criteria need SME confirmation (REG-EXP-026, deferred).

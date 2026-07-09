# PRD -- Approve registration, generate number & issue certificate/card (P_REG_APPROVE)

**Capability (Epic):** C_REG_APPROVAL -- Registration approval, case-tracking & issuance · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — officer approves

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-PROC-8/REG-BR-4/REG-EXP-039/REG-09 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-8, REG-BR-4 (SME-certified); new-from-intent REG-EXP-039, REG-09; reuse BM-10 | 05_decision_log.md | §1 REG-PROC-8; 2a REG-BR-4; 2f REG-EXP-039; 2d REG-09; 2d-x BM-10 |

## Purpose

On approval through the hierarchy, generate the NIS/Employer number via the certified CHK_FOR_UPDATE algorithm (REG-BR-4), preserving one number per person for life (REG-EXP-039); generate the GM-signed R400F2/R400F6 certificate/card (REG-PROC-8) and issue it as a physical and/or digital verifiable credential (REG-09). Emits the applicant/employer notifications via the cross-cutting notification hub (BM-10).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-OFF4 | 4 | J-OFF -- Review, approve & issue registration (Registration Officer / Inspector) | user | Office application | **Approve, generate number & issue certificate/card** -- Records Officer/Supervisor approves; the system generates the NIS/Employer number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4), preserving one number per person for life (REG-EXP-039); the GM-signed R400F2/R400F6 certificate/card is generated (REG-PROC-8) and issued as a physical and/or digital credential (REG-09). Emits the applicant notifications. |

## System-Initiated Touchpoints Emitted by This Process

| Touchpoint | Journey | Name -- Description |
|---|---|---|
| T-ER4 | J-ER -- Register my business & get an Employer Number online | **Registration status & Employer-Number notification** -- System-initiated per-stage notification (received, verified, approved, number issued) and delivery of the GM-signed R400F2 certificate — as a digital certificate where adopted (REG-09). Reuses the cross-cutting notification channel (BM-10). Emitted by the approval process. |
| T-EE4 | J-EE -- Register as an employed person & get my NIS number | **Status & NIS-number-issued notification** -- System-initiated per-stage notification and NIS-number-issued confirmation; the employer may also be notified when a new employee's number is issued (REG-EXP-048). Reuses cross-cutting BM-10. Emitted by the approval process. |
| T-SE3 | J-SE -- Register as self-employed (compliance-first) | **Compliance & registration status notification** -- System-initiated notification of compliance-assessment outcome and per-stage registration status. Reuses cross-cutting BM-10. Emitted by the approval process. |
| T-VC3 | J-VC -- Register as a Voluntary Contributor | **VC eligibility / GM-decision notification** -- System-initiated notification of the eligibility outcome and the General Manager's decision. Reuses cross-cutting BM-10. Emitted by the approval process. |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | RU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| Employer registration record (reg_employer) | RU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical employer registration record folding the 6 legacy ER_* schemas (REG-DE-25..30: ER_MASTER 6 with REGNO*/NAME*/TRADE_NAME* composite indexes, ER_BASIC 38, ER_BASIC2 10, ER_OWNER 4, ER_TIN 2, ER_NOTES 4), image-verified. New Trade Name field (REG-EXP-060). Corresponds to cross-cutting canonical `employer` (BM-07) — Weaver resolves. mode=to-be. |
| NIS / Employer / VC number register (reg_identifier) | CRU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical identifier register — the NIS number (generated via REG-BR-4 CHK_FOR_UPDATE), the 6-digit Employer Registration Number, and (deferred) the separate VC number. Enforces one NIS number per person for life (REG-EXP-039). VC number format is deferred (REG-EXP-032, SME). mode=to-be. |
| NIS Social Security Card / digital certificate (reg_credential) | CR | NIS target core domain services (registration) (core) | The NIS Social Security Card (REG-FRM-5 / R400F6, existence-only) plus an optional digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Physical card field/layout is unsourced (G-1, defer — needs source). mode=to-be. |
| Registration application / case record (reg_case) | RU | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-BR-4 | derivation | (process-level) | Generate the NIS/Employer number with the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4, SME-certified). |
| REG-PROC-8 | policy | (process-level) | The R400F2 letter encloses R400F5/R400F5A and per-employee R400F4, and issues R400F6 cards; the certificate is GM-signed (REG-PROC-8). Existence of R400F5/F5A/F6 is carried; their field/layout content is unsourced (G-4). |
| REG-09 | policy | (process-level) | Issue the NIS credential as a physical card and/or a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Whether digital replaces or supplements the physical card, and its legal weight, is a policy decision (REG-EXP-045); the physical card layout is unsourced (G-1). |

## Acceptance Criteria

**AC-P_REG_APPROVE-1** (ref REG-BR-4, type: derivation)
- GIVEN the approve registration, generate number & issue certificate/card process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Generate the NIS/Employer number with the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4, SME-certified)."

**AC-P_REG_APPROVE-2** (ref REG-PROC-8, type: policy)
- GIVEN the approve registration, generate number & issue certificate/card process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "The R400F2 letter encloses R400F5/R400F5A and per-employee R400F4, and issues R400F6 cards; the certificate is GM-signed (REG-PROC-8). Existence of R400F5/F5A/F6 is carried; their field/layout content is unsourced (G-4)."

**AC-P_REG_APPROVE-3** (ref REG-09, type: policy)
- GIVEN the approve registration, generate number & issue certificate/card process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Issue the NIS credential as a physical card and/or a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Whether digital replaces or supplements the physical card, and its legal weight, is a policy decision (REG-EXP-045); the physical card layout is unsourced (G-1)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule REG-PROC-8: The R400F2 letter encloses R400F5/R400F5A and per-employee R400F4, and issues R400F6 cards; the certificate is GM-signed (REG-PROC-8). Existence of R400F5/F5A/F6 is carried; their field/layout content is unsourced (G-4).
- Rule REG-09: Issue the NIS credential as a physical card and/or a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Whether digital replaces or supplements the physical card, and its legal weight, is a policy decision (REG-EXP-045); the physical card layout is unsourced (G-1).

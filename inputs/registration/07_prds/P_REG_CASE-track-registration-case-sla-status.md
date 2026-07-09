# PRD -- Track registration case & SLA status (P_REG_CASE)

**Capability (Epic):** C_REG_APPROVAL -- Registration approval, case-tracking & issuance · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** Case & dispute management — reused from cross-cutting BM-09/BM-15 (CASE, type: core)

**Trigger:** User action — view / work case

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-04 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-04; carry REG-PROC-7; reuse BM-09 | 05_decision_log.md | 2d REG-04; §1 REG-PROC-7; REG-EXP-002/044/061 |

## Purpose

Instrument the certified approval hierarchy (REG-PROC-7) with digital case-tracking and SLA/turnaround visibility (REG-04) so an applicant or officer can see where a submitted application sits, rather than the paper file being the only record. Reuses the cross-cutting case-management platform (BM-09). The persona-specific chain designs (REG-EXP-061/062/063) inform this layer but are not composed as firm rules.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-ER3 | 3 | J-ER -- Register my business & get an Employer Number online (Employer) | user | Self-service portal | **Track application & SLA status** -- Employer sees where the submitted registration currently sits in the approval hierarchy and the turnaround status (REG-04), rather than the paper file being the only record of progress. |
| T-OFF1 | 1 | J-OFF -- Review, approve & issue registration (Registration Officer / Inspector) | user | Office application | **Work registration queue & route through the hierarchy** -- Officer works the registration case queue with end-to-end status/SLA visibility (REG-04) and routes each application through the certified approval hierarchy — Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Manager/Supervisor → Records Officer (REG-PROC-7). |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Registration application / case record (reg_case) | CRU | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-04/REG-PROC-7 | policy | (process-level) | Every registration application is tracked as a single case end-to-end with visible status through the certified approval hierarchy — Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Manager/Supervisor → Records Officer (REG-PROC-7). This instruments the chain; it does not replace the hierarchy (a policy/statutory question out of scope). |
| REG-04/REG-EXP-044 | policy | (process-level) | SLA/turnaround requirements for registration case processing (max business days, escalation on breach) are surfaced where they exist; whether SLAs exist today and who sets them is deferred to SME (REG-EXP-044). |

## Acceptance Criteria

**AC-P_REG_CASE-1** (ref REG-04/REG-PROC-7, type: policy)
- GIVEN the track registration case & sla status process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Every registration application is tracked as a single case end-to-end with visible status through the certified approval hierarchy — Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Manager/Supervisor → Records Officer (REG-PROC-7). This instruments the chain; it does not replace the hierarchy (a policy/statutory question out of scope)."

**AC-P_REG_CASE-2** (ref REG-04/REG-EXP-044, type: policy)
- GIVEN the track registration case & sla status process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "SLA/turnaround requirements for registration case processing (max business days, escalation on breach) are surfaced where they exist; whether SLAs exist today and who sets them is deferred to SME (REG-EXP-044)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule REG-04/REG-EXP-044: SLA/turnaround requirements for registration case processing (max business days, escalation on breach) are surfaced where they exist; whether SLAs exist today and who sets them is deferred to SME (REG-EXP-044).

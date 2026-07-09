# PRD -- Govern canonical master data (P_MDM_GOVERN)

**Capability (Epic):** C_MDM -- Master data management & canonical model · domain: Platform foundations · reuse tier: core

**System of record / integration:** Master data management platform (MDM, type: core)

**Trigger:** User action — govern master data

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-07 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-07 | 05_decision_log.md | 2d BM-07; EXP-007/011/012 |

## Purpose

Maintain a single governed source of truth for contribution rates and organisational reference data; fold TIN into the IP master record. Canonical/reference entities master here immediately (S-11).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T19 | 2 | J7 -- Configure & govern the shared platform (System Administrator) | user | Office application | **Govern master data & entity model** -- Administrator governs the canonical entity model — single source of truth for contribution rates and organisational reference data; TIN folded into the IP master. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Contribution rates / ceilings / penalty-% reference (contribrates) | CRUD | Master data management platform (mdm) | Canonical rate/ceiling/penalty-% reference (DE-85), adopted in its C-2 split-row form (1997: 1.79% / 1.88%); configurable via the rules engine (EXP-037/038). Reference/master entity — masters in MDM immediately (S-11). 'Various' spans open (G-19). mode=to-be. |
| Organisational reference data (orgref) | CRUD | Master data management platform (mdm) | Board, officers, divisions and the 14 regional offices + Head Office (DE-96 = 14 regional + 1 HQ per C-3; ACT-1..17). Reference/master entity — masters in MDM immediately (S-11). mode=to-be. |
| Insured Person master record (insured) | U | Master data management platform (mdm) | Canonical person master: name (extended/accented), NIS number, DOB, TIN (folded in). Reference/master entity — masters in MDM immediately (S-11). Carries legacy DE person schema in canonical form. mode=to-be. |
| Benefit / pension / survivor % value tables (benefitvalues) | RU | Master data management platform (mdm) | Benefit-rate value tables (DE-95/98/99/100/102), corroborated by statute; reference/master entity — masters in MDM immediately (S-11). Full row-by-row certification of DE-98/99/100 open (G-14). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-07 | derivation | Each reference concept (a contribution rate, the office list) has exactly one canonical, governed master; duplicate legacy representations (e.g. TB_CONTRIB vs LIST_OF_CONTRIBUTION_VALUES) reconcile to it. |
| EXP-012 | policy | TIN is a direct field on the canonical IP master record, eliminating the separate legacy linking file. |

## Acceptance Criteria

**AC-P_MDM_GOVERN-1** (ref BM-07, type: derivation)
- GIVEN the govern canonical master data process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Each reference concept (a contribution rate, the office list) has exactly one canonical, governed master; duplicate legacy representations (e.g. TB_CONTRIB vs LIST_OF_CONTRIBUTION_VALUES) reconcile to it."

**AC-P_MDM_GOVERN-2** (ref EXP-012, type: policy)
- GIVEN the govern canonical master data process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "TIN is a direct field on the canonical IP master record, eliminating the separate legacy linking file."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

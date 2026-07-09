# PRD -- Baseline current-state data-flow mapping (P_ARCH_BASELINE)

**Capability (Epic):** C_MDM -- Master data management & canonical model · domain: Platform foundations · reuse tier: core

**System of record / integration:** Master data management platform (MDM, type: core)

**Trigger:** Scheduled / discovery deliverable

**Kind:** Independent / system process (scheduled or event-driven, not directly triggered by a journey touchpoint)

**Trace:** BM-16 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-16, EXP-057/015 | 05_decision_log.md | 2d BM-16; EXP-015/057 |

## Purpose

Produce the current-state, end-to-end data-flow map (registration, contributions, benefits incl. bank interfaces and manual handoffs) and the ERD for the ~106 in-use NIMS tables as the prerequisite for target-state design.

## In-Scope Journeys & Touchpoints

_No journey touchpoint triggers this process directly -- it is a back-office / system deliverable rather than a persona-facing interaction (per the graph)._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Organisational reference data (orgref) | R | Master data management platform (mdm) | Board, officers, divisions and the 14 regional offices + Head Office (DE-96 = 14 regional + 1 HQ per C-3; ACT-1..17). Reference/master entity — masters in MDM immediately (S-11). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-16/EXP-057 | policy | A baseline (current-state) data architecture — entity catalogue, application/data matrix, data-flow and lifecycle diagrams — is a documented prerequisite before target-state data architecture is designed (TOGAF ADM Phase C). |

## Acceptance Criteria

**AC-P_ARCH_BASELINE-1** (ref BM-16/EXP-057, type: policy)
- GIVEN the baseline current-state data-flow mapping process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "A baseline (current-state) data architecture — entity catalogue, application/data matrix, data-flow and lifecycle diagrams — is a documented prerequisite before target-state data architecture is designed (TOGAF ADM Phase C)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

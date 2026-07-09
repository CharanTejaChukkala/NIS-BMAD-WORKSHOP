# PRD -- Configure & publish computable statutory rules (P_RULES_CONFIG)

**Capability (Epic):** C_RULES -- Rules-as-code / configurable statutory rules · domain: Platform foundations · reuse tier: country

**System of record / integration:** Rules-as-code engine (RULES, type: core)

**Trigger:** User action — configure rule

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-05 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-05, EXP-037/038/039 | 05_decision_log.md | 2d BM-05; 2f EXP-037..039; C-4 |

## Purpose

Maintain statutory rates, thresholds, ceilings and deadlines as computable, versioned rules alongside the legal text; every change audit-tracked. Flagship remedy for contradiction C-4.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T18 | 1 | J7 -- Configure & govern the shared platform (System Administrator) | user | Office application | **Configure computable statutory rules** -- Administrator maintains configurable rates, ceilings and deadlines as computable rules alongside the legal text, every change audit-tracked. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Codified statutory rules register (statute) | CRUD | Rules-as-code engine (rulesengine) | Computable, versioned register of statutory rates/thresholds/deadlines alongside legal text (BM-05). Holds the BR-* operative rules in machine-readable form. mode=to-be. |
| Contribution rates / ceilings / penalty-% reference (contribrates) | U | Master data management platform (mdm) | Canonical rate/ceiling/penalty-% reference (DE-85), adopted in its C-2 split-row form (1997: 1.79% / 1.88%); configurable via the rules engine (EXP-037/038). Reference/master entity — masters in MDM immediately (S-11). 'Various' spans open (G-19). mode=to-be. |
| Audit trail / activity log (auditlog) | C | Analytics, actuarial & fraud monitoring (analytics) | Time-stamped, user-attributed activity log; exportable for investigation. Access is governed by the RBAC policy (Internal Audit full access, EXP-024/026, per S-10); analytics reads it for anomaly detection. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| EXP-037/BR-3 | policy | The late-payment contribution interest rate (commercial-bank overdraft rate + 1%) is a configurable, audit-tracked value maintained by an administrator, not hardcoded. |
| EXP-038 | policy | Benefit/contribution ceilings (e.g. monthly $280,000 / weekly $64,615, unchanged since 2020) are system-configurable to accommodate future Parliament-approved changes. |
| BM-05/C-4 | derivation | Each operative statutory rate/threshold/deadline is published as a computable, versioned rule alongside its legal text so a divergence like C-4 (14-day statute vs 1-month practice) cannot pass unnoticed. |

## Acceptance Criteria

**AC-P_RULES_CONFIG-1** (ref EXP-037/BR-3, type: policy)
- GIVEN the configure & publish computable statutory rules process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "The late-payment contribution interest rate (commercial-bank overdraft rate + 1%) is a configurable, audit-tracked value maintained by an administrator, not hardcoded."

**AC-P_RULES_CONFIG-2** (ref EXP-038, type: policy)
- GIVEN the configure & publish computable statutory rules process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Benefit/contribution ceilings (e.g. monthly $280,000 / weekly $64,615, unchanged since 2020) are system-configurable to accommodate future Parliament-approved changes."

**AC-P_RULES_CONFIG-3** (ref BM-05/C-4, type: derivation)
- GIVEN the configure & publish computable statutory rules process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Each operative statutory rate/threshold/deadline is published as a computable, versioned rule alongside its legal text so a divergence like C-4 (14-day statute vs 1-month practice) cannot pass unnoticed."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

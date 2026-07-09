# PRD -- Verify external registry data once-only (P_INTEROP_VERIFY)

**Capability (Epic):** C_INTEROP -- Registry interoperability (once-only) · domain: Platform foundations · reuse tier: country

**System of record / integration:** Interoperability / API gateway (INTEROP, type: external)

**Trigger:** User action — register / verify

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-02 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-02 | 05_decision_log.md | 2d BM-02; EXP-052; SIG-002 |

## Purpose

Verify TIN (GRA) and Business Registration (Commercial Registry) electronically at the point of employer registration; also fix the internal Medical-Section cross-registration slice (SIG-002).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T6 | 2 | J2 -- Register & remit via self-service (Employer) | user | Self-service portal | **Register business (once-only verified)** -- Employer registers; TIN and Business Registration are verified electronically via the interoperability layer instead of attaching paper certificates. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Employer record (employer) | RU | Master data management platform (mdm) | Registered business, identifiers (TIN, Business Registration), contribution obligations. Reference/master entity — masters in MDM immediately (S-11). Carries FRM-2 / legacy schema. mode=to-be. |
| Insured Person master record (insured) | R | Master data management platform (mdm) | Canonical person master: name (extended/accented), NIS number, DOB, TIN (folded in). Reference/master entity — masters in MDM immediately (S-11). Carries legacy DE person schema in canonical form. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| BM-02 | validation | Verify TIN and Business Registration electronically via the interoperability layer instead of requiring an attached paper certificate (once-only data reuse). |
| BM-02/SIG-002 | routing | Internal Medical-Section cross-registration is the immediately-actionable slice, independent of the external GRA/Commercial-Registry data-sharing agreement. |

## Acceptance Criteria

**AC-P_INTEROP_VERIFY-1** (ref BM-02, type: validation)
- GIVEN the verify external registry data once-only process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Verify TIN and Business Registration electronically via the interoperability layer instead of requiring an attached paper certificate (once-only data reuse)."

**AC-P_INTEROP_VERIFY-2** (ref BM-02/SIG-002, type: routing)
- GIVEN the verify external registry data once-only process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Internal Medical-Section cross-registration is the immediately-actionable slice, independent of the external GRA/Commercial-Registry data-sharing agreement."

## Cross-Process Dependencies

- T6 (Register business (once-only verified)) also triggers **P_REG_CONTRIB -- Register & classify contributors; compute contributions** (C_CONTRIB_FW).

## Open Items Flagged in the Graph

_None flagged against this process._

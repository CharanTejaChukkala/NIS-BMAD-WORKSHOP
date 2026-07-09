# PRD -- Resolve data-correction / dispute case (P_DISPUTE)

**Capability (Epic):** C_DISPUTE -- Data correction & dispute resolution · domain: Platform foundations · reuse tier: core

**System of record / integration:** Case & dispute management (CASE, type: core)

**Trigger:** User action — correct / dispute

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** BM-15 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-15, EXP-044..047 | 05_decision_log.md | 2d BM-15; 2f EXP-044..047 |

## Purpose

Tracked, audited correction/dispute workflow with a named decision authority — wrong-NIS-number correction, employer cessation coverage, record merge/de-dup, and extended/accented name support.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T10 | 2 | J3 -- Administer records, payments & cases digitally (NIS Officer) | user | Office application | **Correct record / resolve dispute** -- Officer applies a data correction or works a dispute case (wrong NIS number, employer cessation, de-dup) with a named authority and full audit trail. |

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Data-correction / dispute case (disputecase) | CRU | Case & dispute management (casemgmt) | Tracked correction/dispute case with named authority and audit trail (BM-15; wrong NIS number, cessation, de-dup). mode=to-be. |
| Insured Person master record (insured) | U | Master data management platform (mdm) | Canonical person master: name (extended/accented), NIS number, DOB, TIN (folded in). Reference/master entity — masters in MDM immediately (S-11). Carries legacy DE person schema in canonical form. mode=to-be. |
| Contribution record (contribution) | U | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| Audit trail / activity log (auditlog) | C | Analytics, actuarial & fraud monitoring (analytics) | Time-stamped, user-attributed activity log; exportable for investigation. Access is governed by the RBAC policy (Internal Audit full access, EXP-024/026, per S-10); analytics reads it for anomaly detection. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Requirement |
|---|---|---|
| EXP-044 | validation | Support extended/accented character sets in names (tildes, accents, hyphens, multi-word); do not truncate. |
| BM-15/EXP-045/046/047 | policy | Correction/dispute cases (wrong NIS number, duplicate records, employer cessation) are tracked with a named correction authority and a full audit trail. (Who holds authority for EXP-046/047 needs an SME decision — deferred.) |

## Acceptance Criteria

**AC-P_DISPUTE-1** (ref EXP-044, type: validation)
- GIVEN the resolve data-correction / dispute case process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Support extended/accented character sets in names (tildes, accents, hyphens, multi-word); do not truncate."

**AC-P_DISPUTE-2** (ref BM-15/EXP-045/046/047, type: policy)
- GIVEN the resolve data-correction / dispute case process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Correction/dispute cases (wrong NIS number, duplicate records, employer cessation) are tracked with a named correction authority and a full audit trail. (Who holds authority for EXP-046/047 needs an SME decision — deferred.)"

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule BM-15/EXP-045/046/047: Correction/dispute cases (wrong NIS number, duplicate records, employer cessation) are tracked with a named correction authority and a full audit trail. (Who holds authority for EXP-046/047 needs an SME decision — deferred.)

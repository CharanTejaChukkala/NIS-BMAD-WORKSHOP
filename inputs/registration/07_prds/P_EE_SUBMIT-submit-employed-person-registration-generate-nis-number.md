# PRD -- Submit employed-person registration & generate NIS number (P_EE_SUBMIT)

**Capability (Epic):** C_EMPLOYEE_REG -- Employed-person registration & NIS-number issuance · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — submit employed-person registration

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-02/REG-BR-4/REG-EXP-039/REG-05 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02/REG-05/REG-08/REG-EXP-039; carry REG-PROC-3, REG-BR-4 (SME-certified) | 05_decision_log.md | 2d REG-02/REG-05/REG-08; 2f REG-EXP-039; §1 REG-PROC-3; 2a REG-BR-4 |

## Purpose

Extend the certified insured-person flow (REG-PROC-3) to a full online registration (REG-02; REG-EXP-065). Generate the NIS number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4), preserve one NIS number per person for life (REG-EXP-039), and run capture-time validation and duplicate detection (REG-05) with an extended-character / alias data model (REG-08).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-EE2 | 2 | J-EE -- Register as an employed person & get my NIS number (Employed Person) | user | Self-service portal | **Submit employed-person registration online** -- Employed person submits registration online (REG-02, REG-EXP-065). The system generates the NIS number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4) and preserves one NIS number per person for life (REG-EXP-039); real-time field validation and name+DOB duplicate detection run at capture (REG-05), with extended/accented characters, longer name fields and a searchable alias field (REG-08). |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | CRU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| NIS / Employer / VC number register (reg_identifier) | CRU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical identifier register — the NIS number (generated via REG-BR-4 CHK_FOR_UPDATE), the 6-digit Employer Registration Number, and (deferred) the separate VC number. Enforces one NIS number per person for life (REG-EXP-039). VC number format is deferred (REG-EXP-032, SME). mode=to-be. |
| Registration document & verification flag (reg_document) | CR | NIS target core domain services (registration) (core) | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |
| Registration application / case record (reg_case) | C | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-BR-4 | derivation | (process-level) | The NIS number is generated using the certified CHK_FOR_UPDATE (Luhn-style) check-digit algorithm (REG-BR-4, SME-certified, exact match to cross-cutting BR-17). |
| REG-EXP-039 | policy | (process-level) | One NIS number per person for life: a change of registration type (employed → self-employed) UPDATES the existing record's status and never issues a new number; logic must detect an existing person and branch to 'status change' (REG-EXP-039). |
| REG-05 | validation | (process-level) | Enforce field-level validation at capture — live check-digit, documented PICTURE formats (e.g. SSN CHAR X(9), DATE_OF_BIRTH DATE DD-MMM-YYYY), and automated name+DOB duplicate matching flagged before human review (REG-05). Distinct from national biometric de-dup (BM-03, deferred). |
| REG-08 | validation | (process-level) | Support full Unicode/UTF-8 and longer name fields (remove the 20-char surname / 15-char first-name truncation) and a distinct searchable alias/'call name' field (REG-08). |

## Acceptance Criteria

**AC-P_EE_SUBMIT-1** (ref REG-BR-4, type: derivation)
- GIVEN the submit employed-person registration & generate nis number process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "The NIS number is generated using the certified CHK_FOR_UPDATE (Luhn-style) check-digit algorithm (REG-BR-4, SME-certified, exact match to cross-cutting BR-17)."

**AC-P_EE_SUBMIT-2** (ref REG-EXP-039, type: policy)
- GIVEN the submit employed-person registration & generate nis number process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "One NIS number per person for life: a change of registration type (employed → self-employed) UPDATES the existing record's status and never issues a new number; logic must detect an existing person and branch to 'status change' (REG-EXP-039)."

**AC-P_EE_SUBMIT-3** (ref REG-05, type: validation)
- GIVEN the submit employed-person registration & generate nis number process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Enforce field-level validation at capture — live check-digit, documented PICTURE formats (e.g. SSN CHAR X(9), DATE_OF_BIRTH DATE DD-MMM-YYYY), and automated name+DOB duplicate matching flagged before human review (REG-05). Distinct from national biometric de-dup (BM-03, deferred)."

**AC-P_EE_SUBMIT-4** (ref REG-08, type: validation)
- GIVEN the submit employed-person registration & generate nis number process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Support full Unicode/UTF-8 and longer name fields (remove the 20-char surname / 15-char first-name truncation) and a distinct searchable alias/'call name' field (REG-08)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule REG-05: Enforce field-level validation at capture — live check-digit, documented PICTURE formats (e.g. SSN CHAR X(9), DATE_OF_BIRTH DATE DD-MMM-YYYY), and automated name+DOB duplicate matching flagged before human review (REG-05). Distinct from national biometric de-dup (BM-03, deferred).

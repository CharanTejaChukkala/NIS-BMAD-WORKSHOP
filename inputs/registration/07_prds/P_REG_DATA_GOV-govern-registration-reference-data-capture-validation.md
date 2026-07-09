# PRD -- Govern registration reference data & capture validation (P_REG_DATA_GOV)

**Capability (Epic):** C_REG_DATA -- Registration data model, capture-time validation & reference data · domain: Registration data & documents · reuse tier: core

**System of record / integration:** Master data management platform — reused from cross-cutting BM-07 (MDM, type: core)

**Trigger:** Scheduled / governance action

**Kind:** Independent (back-office / governance deliverable, no triggering touchpoint)

**Trace:** REG-05/REG-06/REG-08/BM-07 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-DE-1..30, REG-BR-3/5; new-from-standard REG-06; new-from-intent REG-05/REG-08; reuse BM-07 | 05_decision_log.md | 2a REG-DE-1..12; §1 REG-DE-13..30/REG-BR-3/5; 2d REG-05/REG-06/REG-08; 2d-x BM-07; 2e G-2/G-3 |

## Purpose

Govern the registration reference/lookup tables (REG-DE-1..11) — adopt ISO 3166 for countries and a governed, versioned reference-data model (REG-06) — and define the capture-time validation rules (REG-05) and the extended-character / alias data model (REG-08) enforced by the submission processes. Reuses the cross-cutting MDM canonical model (BM-07). Row content of the 11 tables is unsourced (G-3); the RBAC grant cells are unsourced (G-2).

## In-Scope Journeys & Touchpoints

_No triggering touchpoint for this process -- back-office/system deliverable._

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Registration reference / lookup tables (reg_refdata) | CRUD | Master data management platform — reused from cross-cutting BM-07 (mdm) | The 11 registration reference/lookup tables (REG-DE-1..11: COUNTRIES, MARITAL_STATUS, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS, ILO_INDUSTRIAL_CLASSES, etc.), existence attested only. To be governed and versioned, ISO 3166 for countries (REG-06). Row content is unsourced (G-3, defer — needs source). mode=to-be. |
| Insured-person registration record (reg_person) | R | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| Employer registration record (reg_employer) | R | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical employer registration record folding the 6 legacy ER_* schemas (REG-DE-25..30: ER_MASTER 6 with REGNO*/NAME*/TRADE_NAME* composite indexes, ER_BASIC 38, ER_BASIC2 10, ER_OWNER 4, ER_TIN 2, ER_NOTES 4), image-verified. New Trade Name field (REG-EXP-060). Corresponds to cross-cutting canonical `employer` (BM-07) — Weaver resolves. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-06 | policy | (process-level) | Adopt recognised code-list standards where they exist (ISO 3166-1 for COUNTRIES-TXT first) and move the 11 flat-.TXT lookup tables (REG-DE-1..11) to a governed, versioned reference-data model. The 10 Guyana/NIS-specific tables need their own governance model. Row content is unsourced (G-3). |
| REG-05 | validation | (process-level) | Define capture-time validation for the legacy IP_*/ER_* schemas (REG-DE-13..30): live check-digit (CHK_FOR_UPDATE), PICTURE-format enforcement, and name+DOB / business-name+owner duplicate matching at application time (REG-05). |
| REG-BR-3/REG-BR-5 | policy | (process-level) | Printed forms carry ISO reference numbers and a revision date (REG-BR-3); the asterisk-index convention documents single and composite indexes on the legacy schemas (REG-BR-5). |

## Acceptance Criteria

**AC-P_REG_DATA_GOV-1** (ref REG-06, type: policy)
- GIVEN the govern registration reference data & capture validation process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Adopt recognised code-list standards where they exist (ISO 3166-1 for COUNTRIES-TXT first) and move the 11 flat-.TXT lookup tables (REG-DE-1..11) to a governed, versioned reference-data model. The 10 Guyana/NIS-specific tables need their own governance model. Row content is unsourced (G-3)."

**AC-P_REG_DATA_GOV-2** (ref REG-05, type: validation)
- GIVEN the govern registration reference data & capture validation process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Define capture-time validation for the legacy IP_*/ER_* schemas (REG-DE-13..30): live check-digit (CHK_FOR_UPDATE), PICTURE-format enforcement, and name+DOB / business-name+owner duplicate matching at application time (REG-05)."

**AC-P_REG_DATA_GOV-3** (ref REG-BR-3/REG-BR-5, type: policy)
- GIVEN the govern registration reference data & capture validation process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Printed forms carry ISO reference numbers and a revision date (REG-BR-3); the asterisk-index convention documents single and composite indexes on the legacy schemas (REG-BR-5)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Process description: Govern the registration reference/lookup tables (REG-DE-1..11) — adopt ISO 3166 for countries and a governed, versioned reference-data model (REG-06) — and define the capture-time validation rules (REG-05) and the extended-character / alias data model (REG-08) enforced by the submission processes. Reuses the cross-cutting MDM canonical model (BM-07). Row content of the 11 tables is unsourced (G-3); the RBAC grant cells are unsourced (G-2).
- Rule REG-06: Adopt recognised code-list standards where they exist (ISO 3166-1 for COUNTRIES-TXT first) and move the 11 flat-.TXT lookup tables (REG-DE-1..11) to a governed, versioned reference-data model. The 10 Guyana/NIS-specific tables need their own governance model. Row content is unsourced (G-3).

# STORY REG-FND-04 — ODS | Canonical person & employer data model

**Summary:** `ODS | REG-FND-04 | Canonical person & employer data model (fold 18 legacy schemas)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Create the ODS PostgreSQL canonical model, folding the 18 legacy IP_*/ER_* schemas, with modern names and capture-time validation. All PII lives here (on-prem, Guyana).
*Layer / Team:* ODS / Data.
*Tables (legacy fold — see data-model note):* reg_person(+_address/_tin/_employer/_note/_selfemployed/_dependant/_change_name/_transfer) folding the 12 legacy IP_* tables; reg_employer(+basic/_basic2/_owner/_tin/_note) folding the 6 ER_* tables; reg_identifier.
*Data-model note:* the legacy IP_*/ER_* structure is the MIGRATION SOURCE and the data to PRESERVE — NOT the prescribed ODS target. The ODS canonical schema is a design deliverable that MAY normalize/improve names, types and structure, provided it preserves the data + invariants (number format, one-number-per-person, PII residency).
*Acceptance Criteria:*
- Given the schema, then it holds every legacy field field-for-field, as UTF-8 and extended-length, with a searchable alias (call-name) field.
- Given a write, then format/range validation runs at capture; draft records are allowed (status=draft).
- No PII leaves the ODS to Salesforce.
*Coverage (traceability):* FR-33 (Unicode/length), FR-34 (alias), NFR-05 (data-quality-at-capture), NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact per-field validation rules/lengths to confirm); ODS canonical schema is a design deliverable (may improve on the legacy fold).
```

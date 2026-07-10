# STORY REG-FND-05 — ODS | Governed reference data

**Summary:** `ODS | REG-FND-05 | Governed reference data (ISO 3166 + 11 legacy lookups)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Move the 11 legacy .TXT lookups into governed, versioned reference data; adopt ISO 3166 for countries.
*Layer / Team:* ODS / Data.
*Lists (the 11):* COUNTRIES, DOCUMENTS_USED_FOR_VERIFICATION, INCOMING_DOCUMENTS_TO_NIS, INTERNAL_NIS_DEPARTMENTS, MARITAL_STATUS, NIS_LOCAL_OFFICES, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS_IN_GUYANA, ILO_INDUSTRIAL_CLASSES.
*Acceptance Criteria:*
- Given a list request (GET /reference/{list}), then a versioned list is returned; COUNTRIES conforms to ISO 3166.
- Given each of the 11 lists, then it is loaded into reg_refdata with an owner and version.
- Office / occupation / sector lists are incorporated from NIS client docs.
- Non-legacy lists needed by the new forms are ALSO governed here: entity types (sole trader | partnership | incorporated | cooperative — from the Records checklist) and acceptable ID types (ID card | valid passport | driver's licence | new Government ID).
*Technical Context:*
- **Table:** `reg_refdata` (`list_code`, `code`, `value`, `version`) — REG-DE-1..11 provenance.
- **Endpoints:** `GET/POST /reference/*` (`sys-ods`, governed/versioned) and `GET /reference/{list}` (Experience API, browser-facing, non-PII) — both cite FR-32.
- **11 lists:** `COUNTRIES` (ISO 3166), `DOCUMENTS_USED_FOR_VERIFICATION`, `INCOMING_DOCUMENTS_TO_NIS`, `INTERNAL_NIS_DEPARTMENTS`, `MARITAL_STATUS`, `NIS_LOCAL_OFFICES`, `OCCUPATION_CLASSIFICATIONS`, `REGIONS_OF_GUYANA`, `SECTOR_CODES`, `WARDS_DISTRICTS_IN_GUYANA`, `ILO_INDUSTRIAL_CLASSES`.
- **Non-legacy additions governed here too:** entity types (sole trader | partnership | incorporated | cooperative) and acceptable ID types (ID card | valid passport | driver's licence | new Government ID) — same `reg_refdata` mechanism, new `list_code`s.
- **Consumer:** `GET /metadata/forms/{type}` (Experience API) draws validation/dropdown data from these lists at render time.
- **⚠ NIS_LOCAL_OFFICES count is NOT settled — client-side gap (INFRA-004, HLD v1.5):** the client's own architecture gap register says "NIS office count (13 vs. 14 vs. 15) — NIS to confirm definitive count," and their Benefits FRD separately states "14+ NIS local offices." Our epics/architecture assume 13 throughout (territory model, REG-FND-10). **Do not seed `NIS_LOCAL_OFFICES` from an assumed count** — confirm the definitive list with NIS before this list and the REG-FND-10 territory/queue model are built out; treat 13 as provisional.
*Coverage (traceability):* FR-32 (governed reference data).
*Blockers:* content of some lists to import from client docs; INFRA-004 (definitive office count/list, owner NIS).
```

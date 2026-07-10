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
*Coverage (traceability):* FR-32 (governed reference data).
*Blockers:* content of some lists to import from client docs.
```

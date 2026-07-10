# STORY REG-OFF-05 — Salesforce | Duplicate-verdict review & false-positive disambiguation

**Summary:** `Salesforce | REG-OFF-05 | Duplicate-verdict review & false-positive disambiguation`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Review a duplicate verdict and, for a genuine false positive (same name+DOB, different person), disambiguate so both get their own number.
*Layer / Team:* Salesforce (+ panel compare D-04).
*Screens:* O-05.
*Acceptance Criteria:*
- Given a verdict, then the officer can dismiss/confirm it; a confirmed duplicate blocks a new number and routes to status-change.
- Given a false positive (same name+DOB, different person — common in sugar-belt/mining areas), when the officer disambiguates using alias/mother's-maiden/place-of-birth/documents, then on a confirmed override both distinct persons proceed to their own numbers (no merge); the override + reason is audited.
*States:* Dup, OK, Modal(override confirm).
*Coverage (traceability):* FR-08, FR-13, FR-34 (alias as disambiguator), FR-12, NFR-06; touchpoint T-OFF4.
*Blockers:* none.
```

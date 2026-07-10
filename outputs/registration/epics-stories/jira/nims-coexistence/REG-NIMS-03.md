# STORY REG-NIMS-03 — Data | Legacy migration & integrity resolution

**Summary:** `Data | REG-NIMS-03 | Legacy migration & number-quality integrity resolution`
**Issue Type:** Story · **Parent (Epic):** NIMS Coexistence & Migration · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Migrate legacy records with duplicate/suspense/invalid-number resolution and enrichment of incomplete records — flagged, not silently altered.
*Layer / Team:* Data / Migration.
*Depends on:* GATE-P0 (profiling); REG-NIMS-01/02.
*Acceptance Criteria:*
- Given the profiled legacy data, when migration runs, then records migrate with duplicate/suspense/invalid resolution and enrichment, flagged rather than silently changed.
- Given migration, then a reconciliation report proves counts.
*Coverage (traceability):* NFR-10 (migration integrity); legacy number-quality (OD-8).
*Blockers:* Depends GATE-P0.
```

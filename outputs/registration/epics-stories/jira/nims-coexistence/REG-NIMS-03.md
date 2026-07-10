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
*Technical Context:*
- Legacy source: NIMS `TB_NEXT_NEWNO` control table (field `NEXT_EMPLOYEE_NO`, DE-84, `01_asis.md`) drives the check-digit algorithm (BR-17) and is the counter Phase-0 must profile (headroom/distribution, OD-8) before this migration and the AD-9 band-vs-fallback decision (ARCHITECTURE-SPINE Deferred).
- Migration flips per-record ownership NIMS→ODS on batch migration (AD-10); post-flip the record's `reg_identifier` (`identifier`, `type` [NIS|EMPLOYER], `person_id`/`employer_regno`, `prefix`, `base`, `check_digit`, `issued_at`) becomes ODS-owned and NIMS is left holding only the read-only replica.
- Duplicate/suspense/invalid-number resolution and enrichment operate against the Phase-0 profiled distribution (OD-8) and must land in the same `reg_identifier`/`reg_person`/`reg_employer` tables `sys-ods` already maintains (Interface_Data_Design.md §4) — flagged, never silently rewritten.
- The reconciliation report proving counts uses the same parity mechanism as REG-NIMS-02: `sys-ods GET /ledger/{case_id}` vs `sys-nims GET /reconcile`, with counts trusted only once ledger rows reach `RECONCILED` (AD-11).
*Coverage (traceability):* NFR-10 (migration integrity); legacy number-quality (OD-8).
*Blockers:* Depends GATE-P0.
```

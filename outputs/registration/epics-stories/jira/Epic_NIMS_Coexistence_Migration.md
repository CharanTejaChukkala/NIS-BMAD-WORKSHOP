# Jira Work Items — Epic: NIMS Coexistence & Migration

**Pattern:** matches `GNP1-531` — all detail in Description, ACs folded in, Summary leads with tech, label `NISPHASE-1`.
All stories depend on **GATE-P0** (Foundation Story REG-FND-11) for the minting model.

---

## EPIC

**Summary:** `Epic | NIMS Coexistence & Migration — retire the legacy system without corrupting the record`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Goal:* Run NIMS and the ODS in parallel safely — CSV import/export, origin-owns-until-migrated sync, ODS-ledger reconciliation with a settlement clock, migration with number-quality resolution, and a reversible cutover with no sunset before proven parity.
*Coverage:* NFR-10 | AD-8 | AD-9 | AD-10 | AD-11 | Depends: GATE-P0
```

---

## STORIES

### 1. Mule | NIMS CSV import/export & reconciliation feed
**Summary:** `Mule | REG-NIMS-01 | sys-nims CSV import/export & reconciliation feed`
**Issue Type:** Story · **Parent:** NIMS Coexistence · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The Mule integration for the CSV-only NIMS boundary — ingest NIMS extracts into the ODS, export new-system records to NIMS, and feed reconciliation.
*Layer / Team:* MuleSoft (on-prem).
*Depends on:* GATE-P0; Foundation (ODS, ledger).
*Acceptance Criteria:*
- Given a NIMS CSV drop, when /import runs, then rows are schema-validated and upserted into the ODS as NIMS-owned records; malformed rows are quarantined and reported.
- Given new-system records, when /export runs, then a CSV (with ODS-minted numbers) is produced for NIMS; exports are idempotent/traceable.
- Given the ledger, then /reconcile exposes the parity feed.
*States:* OK, FErr(row), SysErr.
*Coverage:* AD-8 | AD-10 | AD-11
*Blockers:* Depends GATE-P0
```

### 2. ODS | Origin-owns sync & reconciliation with settlement clock
**Summary:** `ODS | REG-NIMS-02 | Origin-owns sync + ledger reconciliation with settlement clock`
**Issue Type:** Story · **Parent:** NIMS Coexistence · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Enforce one authoritative writer per record until migrated, and reconcile via the allocation ledger, distinguishing lag from loss.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given coexistence, then the creating system is the sole authoritative writer; the other holds a read-only replica; batch migration flips ownership NIMS->ODS.
- Given reconciliation, then a record/number is "lagged" within the settlement window and only "orphaned" if it misses ack past the window; every number traces to an ODS (or pre-cutover NIMS) issue.
*Coverage:* AD-10 | AD-11
*Blockers:* Depends GATE-P0
```

### 3. Data | Legacy migration & integrity resolution
**Summary:** `Data | REG-NIMS-03 | Legacy migration & number-quality integrity resolution`
**Issue Type:** Story · **Parent:** NIMS Coexistence · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Migrate legacy records with duplicate/suspense/invalid-number resolution and enrichment of incomplete records — flagged, not silently altered.
*Layer / Team:* Data / Migration.
*Depends on:* GATE-P0 (profiling), REG-NIMS-01/02.
*Acceptance Criteria:*
- Given the profiled legacy data, when migration runs, then records migrate with duplicate/suspense/invalid resolution and enrichment, flagged rather than silently changed.
- Given migration, then a reconciliation report proves counts.
*Coverage:* NFR-10 | OD-8
*Blockers:* Depends GATE-P0
```

### 4. Programme | Reversible cutover control
**Summary:** `Programme | REG-NIMS-04 | Reversible cutover control (no sunset before parity)`
**Issue Type:** Story · **Parent:** NIMS Coexistence · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Govern the cutover so it is reversible until parity is proven.
*Layer / Team:* Programme / Ops.
*Acceptance Criteria:*
- Given dual-run, when cutover proceeds, then a rollback path is retained and NIMS is not decommissioned until number/record parity is proven and the settlement window has closed.
*Coverage:* AD-11
*Blockers:* Depends GATE-P0
```

# STORY REG-NIMS-01 — Mule | NIMS CSV import/export & reconciliation feed

**Summary:** `Mule | REG-NIMS-01 | sys-nims CSV import/export & reconciliation feed`
**Issue Type:** Story · **Parent (Epic):** NIMS Coexistence & Migration · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The Mule integration for the CSV-only NIMS boundary — ingest NIMS extracts into the ODS, export new-system records to NIMS, and feed reconciliation.
*Layer / Team:* MuleSoft (on-prem) — file-based System API.
*Interface:* POST /import (NIMS CSV, schema-validated); GET /export (ODS -> CSV with ODS-minted numbers); GET /reconcile (parity feed vs ledger).
*Depends on:* GATE-P0; Foundation (ODS, ledger).
*Acceptance Criteria:*
- Given a NIMS CSV drop, when /import runs, then rows are schema-validated and upserted into the ODS as NIMS-owned records; malformed rows are quarantined and reported.
- Given new-system records, when /export runs, then a CSV (with ODS-minted numbers) is produced for NIMS; exports are idempotent/traceable.
*States:* OK, FErr(row), SysErr.
*Coverage (traceability):* NIMS CSV-only integration; coexistence sync.
*Blockers:* Depends GATE-P0.
```

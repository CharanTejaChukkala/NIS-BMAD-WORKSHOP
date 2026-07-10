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
*Technical Context:*
- sys-nims ops (Interface_Data_Design.md §2.2): `POST /import` (ingest NIMS CSV → ODS, upserts existing-record updates per AD-10), `GET /export` (ODS→CSV, new ODS-minted records per AD-10), `GET /reconcile` (parity feed vs the ODS ledger, AD-11).
- AD-8 (batch-CSV-only, hard constraint): NIMS has no synchronous API — this System API is file-based with schema validation on ingest; no component may assume a real-time NIMS call.
- Nightly sequence (§6 Key interaction sequences): `/export` (ODS→CSV, new records) and `/import` (NIMS→ODS, existing-record updates) run nightly; `sys-ods GET /ledger/{case_id}` + `sys-nims GET /reconcile` together prove parity (settlement clock, AD-11) — `/reconcile` is not a standalone check, it is read against ledger state.
- `/reconcile` compares its parity feed against `reg_allocation_ledger` (`case_id` UNIQUE, `identifier`, `state` [PENDING_ACK|ISSUED|REPLICATED|RECONCILED], `requested_at`, `acked_at`) — malformed/quarantined rows on `/import` must not advance ledger state.
*Coverage (traceability):* NIMS CSV-only integration; coexistence sync.
*Blockers:* Depends GATE-P0.
```

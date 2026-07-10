# EPIC — NIMS Coexistence & Migration

**Summary:** `Epic | NIMS Coexistence & Migration — retire the legacy system without corrupting the record`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Self-contained context. NIMS integrates by MANUAL CSV ONLY (no synchronous API). All stories depend on
> GATE-P0 (Foundation REG-FND-11) for the minting model.

**Description:**
```
*Goal:* Run NIMS and the ODS in parallel safely — CSV import/export, origin-owns-until-migrated sync, ODS-ledger reconciliation with a settlement clock, migration with number-quality resolution, and a reversible cutover with no sunset before proven parity.
*Coexistence minting model (from GATE-P0):* TARGET = NIMS stops minting at cutover; ODS becomes sole minter. FALLBACK (if offices can't switch at once) = disjoint number bands, gated on Phase-0 headroom check of TB_NEXT_NEWNO.
*Interfaces:* sys-nims file-based System API — /import (NIMS CSV -> ODS), /export (ODS -> CSV for NIMS), /reconcile (parity feed vs the ODS allocation ledger).
*Data:* reg_allocation_ledger states PENDING_ACK -> ISSUED -> REPLICATED -> RECONCILED; reg_person/reg_employer carry an origin/owner flag.
*Blockers:* GATE-P0 (minting model + reference set); legacy data quality (duplicate/suspense/invalid numbers) unquantified until profiled.
```

# STORY REG-NIMS-04 — Programme | Reversible cutover control

**Summary:** `Programme | REG-NIMS-04 | Reversible cutover control (no sunset before parity)`
**Issue Type:** Story · **Parent (Epic):** NIMS Coexistence & Migration · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Govern the cutover so it is reversible until parity is proven.
*Layer / Team:* Programme / Ops.
*Depends on:* GATE-P0; REG-NIMS-01/02/03.
*Acceptance Criteria:*
- Given dual-run, when cutover proceeds, then a rollback path is retained and NIMS is not decommissioned until number/record parity is proven and the settlement window has closed.
*Technical Context:*
- AD-9 (target): at cutover NIMS stops minting new numbers and the ODS becomes sole minter unconditionally (AD-4 holds without qualification); new-registration creation moves to the Salesforce console for all offices — a narrow big-bang on the new-registration flow only. NIMS continues updating existing records and serving un-migrated legacy downstream until sunset.
- AD-9 fallback (Deferred — adopted only if Phase-0 proves the 13 offices cannot switch new-registration creation to the console at cutover): disjoint number bands + two minters, itself gated on the Phase-0 NIMS `TB_NEXT_NEWNO` (DE-84) headroom/distribution profiling check that owns the band-vs-fallback call.
- AD-11 reversibility: cutover stays reversible (rollback path retained) until parity is proven — every `reg_allocation_ledger.state` reaching `RECONCILED` across the book — and the settlement window has closed; NIMS is not decommissioned before then.
- The go/no-go gate reads the same parity feed built in REG-NIMS-01/02: `sys-ods GET /ledger/{case_id}` + `sys-nims GET /reconcile`; this story governs the cutover/rollback decision on top of that feed, it does not introduce a new interface.
*Coverage (traceability):* reversible cutover; no-sunset-before-parity.
*Blockers:* Depends GATE-P0.
```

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
*Coverage (traceability):* reversible cutover; no-sunset-before-parity.
*Blockers:* Depends GATE-P0.
```

# STORY REG-NIMS-02 — ODS | Origin-owns sync & reconciliation with settlement clock

**Summary:** `ODS | REG-NIMS-02 | Origin-owns sync + ledger reconciliation with settlement clock`
**Issue Type:** Story · **Parent (Epic):** NIMS Coexistence & Migration · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Enforce one authoritative writer per record until migrated, and reconcile via the allocation ledger, distinguishing lag from loss.
*Layer / Team:* ODS / Data.
*Depends on:* GATE-P0; REG-NIMS-01.
*Acceptance Criteria:*
- Given coexistence, then the creating system is the sole authoritative writer; the other holds a read-only replica; batch migration flips ownership NIMS -> ODS.
- Given reconciliation, then a record/number is "lagged" within the settlement window and only "orphaned" if it misses ack past the window; every number traces to an ODS (or pre-cutover NIMS) issue.
*Coverage (traceability):* origin-owns-until-migrated; settlement-clock reconciliation.
*Blockers:* Depends GATE-P0.
```

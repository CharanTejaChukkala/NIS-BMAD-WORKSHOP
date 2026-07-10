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
*Technical Context:*
- AD-10 conflict model (origin-owns-until-migrated): existing records — NIMS authoritative → CSV → ODS replica, synced via `sys-nims POST /import`; new records — ODS authoritative → CSV → NIMS replica, synced via `sys-nims GET /export`; ownership flips NIMS→ODS only on formal batch migration (REG-NIMS-03) and the non-owning side is read-only until then.
- AD-11 ledger state machine: `reg_allocation_ledger` (`case_id` UNIQUE, `identifier`, `state` [PENDING_ACK|ISSUED|REPLICATED|RECONCILED], `requested_at`, `acked_at`) is the reconciliation source of truth — `REPLICATED` marks the CSV round-trip to/from NIMS confirmed, `RECONCILED` marks the settlement-clock-cleared parity state.
- Settlement clock (AD-11): a ledger row missing ack past the defined settlement window is *orphaned* (a defect); within the window it is *lagged* (expected) — evaluated by comparing `requested_at`/`acked_at` against the window, fed by `sys-ods GET /ledger/{case_id}` + `sys-nims GET /reconcile` (§6 Key interaction sequences).
- Every issued number must trace to an ODS issue (post-cutover) or a pre-cutover NIMS issue (AD-11) — no number may exist without a corresponding ledger entry.
*Coverage (traceability):* origin-owns-until-migrated; settlement-clock reconciliation.
*Blockers:* Depends GATE-P0.
```

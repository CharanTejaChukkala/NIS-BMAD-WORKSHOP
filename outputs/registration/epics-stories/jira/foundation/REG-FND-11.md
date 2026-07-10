# STORY REG-FND-11 — Data | Phase-0 NIMS profiling & minting-model decision

**Summary:** `Data | REG-FND-11 | Phase-0 NIMS profiling & minting-model decision (GATE-P0)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Profile NIMS before committing the coexistence design and to source the minter reference set.
*Layer / Team:* Data / Programme.
*Acceptance Criteria:*
- Given access to NIMS (or extracts), then the current TB_NEXT_NEWNO value, the allocated-number distribution, and duplicate/suspense/invalid counts are reported.
- Given the profile, then the coexistence minting model is chosen (target: NIMS stops minting at cutover; fallback: disjoint number bands) and the migration is sized.
- This gate (GATE-P0) unblocks the NIMS Coexistence epic and Story REG-FND-06 (reference set).
*Technical Context:*
- **Legacy counter:** `TB_NEXT_NEWNO` — read via the `CHK_FOR_UPDATE` port; its current value seeds `reg_counter.next_base` (REG-FND-06).
- **Quality signals to report:** allocated-number distribution; and, per legacy `IP_MASTER` (REG-DE-13) flags `SUSPENSE CHAR X(1)` and `NPF CHAR X(1)`, the duplicate/suspense/invalid counts.
- **Decision output:** feeds AD-9 (target: NIMS stops minting at cutover, ODS sole minter unconditionally) vs. the Deferred fallback (disjoint number bands + two minters) — the choice is gated on this profiling.
- **Downstream dependency:** the resulting reference number-set is what REG-FND-06's minting service must reproduce byte-for-byte; this story (GATE-P0) blocks REG-FND-06's fidelity acceptance criterion and the NIMS Coexistence epic.
- **Scope narrowed:** the minting algorithm itself (8-char format, Luhn check digit, single active-series
  A→B exhaustion switch, legacy-number-type resolution model) is confirmed design — client TDD Part 6
  (PostgreSQL ODS Specification), `generate_nis_number()` / `legacy_number_map` / `global_transfer()`. This
  story is scoped to reading the **live** counter/distribution values and the type-prefix/merge edge-case
  write-up (client's own GAP-REG-003, owner NIS IT), not re-deriving the algorithm.
*Coverage (traceability):* GATE-P0; migration integrity (NFR-10); legacy number-quality (OD-8).
*Blockers:* requires NIMS access (client); NIS IT write-up of legacy number-type prefix/merge edge cases (GAP-REG-003).
```

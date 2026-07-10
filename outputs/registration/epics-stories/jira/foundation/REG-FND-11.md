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
*Coverage (traceability):* GATE-P0; migration integrity (NFR-10); legacy number-quality (OD-8).
*Blockers:* requires NIMS access (client).
```

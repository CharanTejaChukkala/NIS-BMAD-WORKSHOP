# STORY REG-FND-06 — ODS | NIS/Employer number minting service (CHK_FOR_UPDATE port)

**Summary:** `ODS | REG-FND-06 | Number minting service — CHK_FOR_UPDATE port (gapless, check-digit)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Port the legacy number algorithm exactly into the ODS as the sole minter of NIS and Employer numbers.
*Layer / Team:* ODS / Data.
*Algorithm (from records — CHK_FOR_UPDATE over TB_NEXT_NEWNO):* lock the counter row; read the base; compute a Luhn-style check digit; assign prefix A if the rightmost base digit is odd, B if even; concatenate letter + 7-digit base + check digit; increment the counter. Employer number = 6-digit.
*Acceptance Criteria:*
- Given reg_counter, when a number is allocated, then the counter is taken under SELECT ... FOR NO KEY UPDATE (not a SEQUENCE — gapless) and the check digit + A/B prefix are computed exactly per the legacy procedure.
- Given a legacy reference number-set (from Phase-0), then generated numbers match byte-for-byte.
- No component other than the ODS may compute or assign a number.
*Technical Context:*
- **Endpoint:** `POST /allocate` (`sys-ods`) — mints; idempotent on `case_id` (UNIQUE), `FOR NO KEY UPDATE` counter lock, check-digit + A/B prefix, writes ledger `PENDING_ACK` — AD-4/AD-14, REG-BR-4.
- **Data model:** `reg_counter` (single row, `next_base`) — locked `SELECT … FOR NO KEY UPDATE` under `READ COMMITTED`, deliberately **not** a `SEQUENCE` (gapless, ports legacy `TB_NEXT_NEWNO`/`CHK_FOR_UPDATE`). `reg_identifier` (`identifier` PK, `type` [NIS|EMPLOYER], `person_id`/`employer_regno`, `prefix`, `base`, `check_digit`, `issued_at`).
- **Format:** NIS number = `A`/`B` prefix (odd/even rightmost base digit) + 7-digit base + Luhn-style check digit; Employer number = separate 6-digit space, same rule (matches legacy `ER_MASTER.REGNO NUM ^^^^^^`).
- **Fidelity gate:** output must match the Phase-0 legacy reference number-set byte-for-byte (depends on REG-FND-11/GATE-P0).
- **Sole-minter rule:** AD-4/AD-9 — no component other than `sys-ods` computes or assigns a number.
*Coverage (traceability):* FR-11 (exact CHK_FOR_UPDATE fidelity), sole-minter invariant.
*Blockers:* Depends GATE-P0 (reference number-set from Phase-0 profiling).
```

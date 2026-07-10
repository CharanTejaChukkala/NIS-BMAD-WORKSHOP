# STORY REG-FND-06 — ODS | NIS/Employer number minting service (CHK_FOR_UPDATE port)

**Summary:** `ODS | REG-FND-06 | Number minting service — CHK_FOR_UPDATE port (gapless, check-digit)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Port the legacy number algorithm exactly into the ODS as the sole minter of NIS and Employer numbers.
*Layer / Team:* ODS / Data.
*Algorithm — CONFIRMED against client's TDD Part 6 (PostgreSQL ODS Specification), `generate_nis_number()`:* single **active series** (A or B) at a time, not per-number parity. Lock the active series' control row; read `next_no`; if `next_no > max_no` (9,999,999) the whole series switches (A→B or B→A), resets to 1, and raises a SysAdmin alert; otherwise assign the 7-digit base = `next_no`, compute the Luhn check digit **over the 7-digit base only** (stored separately from the displayed 8-char number, never appended to it), increment `next_no`. Employer number = separate 6-digit space, same lock-and-increment shape.
*⚠ Correction (this session):* earlier drafts of this story assumed **A=odd/B=even prefix per number** — that is WRONG. The client's confirmed algorithm (TDD Part 6) uses a single active-series exhaustion switch, not per-number parity. Build against the corrected model below.
*Acceptance Criteria:*
- Given reg_counter, when a number is allocated, then the counter is taken under `SELECT ... FOR UPDATE` (not a SEQUENCE — gapless) and the check digit is computed over the 7-digit base per the confirmed algorithm.
- Given the active series is exhausted (`next_no` > max), then allocation switches to the other series, resets to 1, and raises an alert — it does NOT compute prefix from digit parity.
- Given a legacy reference number-set (from Phase-0), then generated numbers match byte-for-byte.
- No component other than the ODS may compute or assign a number.
*Technical Context:*
- **Endpoint:** `POST /allocate` (`sys-ods`) — mints; idempotent on `case_id` (UNIQUE), row-lock counter, check-digit + active-series prefix, writes ledger `PENDING_ACK` — AD-4/AD-14, REG-BR-4.
- **Data model:** `reg_counter` — model as one row **per series** (A, B) with an `active` flag (partial-unique index enforcing exactly one active row), `next_base`, `max_base` (default 9,999,999) — locked `SELECT … FOR UPDATE`, deliberately **not** a `SEQUENCE` (gapless, ports legacy `TB_NEXT_NEWNO`/`CHK_FOR_UPDATE`). Client's confirmed isolation is `SERIALIZABLE` with caller-retry on `SQLSTATE 40001`; our `FOR UPDATE` row-lock under `READ COMMITTED` is sufficient for the single-counter-row case but consider matching the client's `SERIALIZABLE`+retry belt-and-braces given this is the highest-severity invariant in the system. `reg_identifier` (`identifier` PK, `type` [NIS|EMPLOYER], `person_id`/`employer_regno`, `prefix`, `base`, `check_digit`, `issued_at`).
- **Infra precondition (REG-CFG-06, BMAD Sprint 1):** whichever isolation/retry approach is used, the connection executing this transaction must not sit behind a transaction- or statement-mode connection pooler — REG-CFG-06 requires session-mode pooling (or a direct, unpooled connection) specifically for this code path so the lock/retry semantics aren't corrupted by mid-transaction connection multiplexing.
- **Format (corrected):** NIS number = 8-char displayed id (1-char active-series prefix + 7-digit base); Luhn check digit computed over the 7-digit base only and stored in a separate column (not concatenated into the displayed number) — matches client's `t_nis_issue` composite return type (`nis_number CHAR(8)`, `check_digit SMALLINT`, `token UUID`). Employer number = separate 6-digit space, same lock-and-increment rule (matches legacy `ER_MASTER.REGNO NUM ^^^^^^`).
- **Series-exhaustion switch:** when the active series' `next_base` exceeds `max_base`, deactivate it, activate the other series at `next_base=1`, and raise a SysAdmin alert — this is the ONLY place prefix changes; it is never derived from a digit's parity.
- **Legacy-number handling (new — GAP-REG-003, client-side, still open):** six legacy number types exist and must resolve to a permanent number rather than block minting: PERMANENT, INVALID, SUSPENSE, GLOBAL_TRANSFER, VOLUNTARY, ELECTRONIC_ERROR. Non-conforming legacy numbers should NOT populate the live counter table directly — model a `reg_legacy_number_map` (or fold into REG-FND-08) keyed by the legacy identifier, resolved via a merge operation once matched to a permanent number. The exact prefix/merge edge cases (e.g. multiple merges onto one permanent number) are still owed by NIS IT (client's GAP-REG-003) — do not hard-code an interpretation.
- **Fidelity gate:** output must match the Phase-0 legacy reference number-set byte-for-byte (depends on REG-FND-11/GATE-P0). Per REG-FND-11 (updated), the algorithm design itself is no longer the open item — only the live seed value (current `TB_NEXT_NEWNO` high-water mark) and the GAP-REG-003 edge-case write-up remain.
- **Sole-minter rule:** AD-4/AD-9 — no component other than `sys-ods` computes or assigns a number.
*Coverage (traceability):* FR-11 (exact CHK_FOR_UPDATE fidelity, corrected per client TDD Part 6), sole-minter invariant, OD-8 (legacy number quality).
*Blockers:* Depends GATE-P0 (reference number-set from Phase-0 profiling); GAP-REG-003 (client-side, legacy number-type edge-case write-up, owner NIS IT).
```

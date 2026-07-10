# STORY REG-FND-07 — ODS | Idempotent allocation & durable issuance saga

**Summary:** `ODS | REG-FND-07 | Idempotent allocation & durable issuance saga (ledger)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Make allocation idempotent per case and survive partial failure across the cloud/on-prem hop.
*Layer / Team:* ODS / Data.
*Interface:* ODS POST /allocate {caseId} -> {number}; ODS POST /allocate/{caseId}:ack. Ledger reg_allocation_ledger(case_id UNIQUE, identifier, state, requested_at, acked_at).
*Acceptance Criteria:*
- Given a UNIQUE case_id, when allocate is called, then a first call mints (PENDING_ACK) and a retry with the same case_id returns the SAME number (no second mint).
- Given Salesforce ack, then the ledger advances to ISSUED; when the ack leg fails, then the outbox re-drives to completion.
- No committed case lacks an ISSUED ledger entry, and no case has two numbers.
*Technical Context:*
- **Endpoints:** `POST /allocate` (`sys-ods`) `{caseId} -> {number}` — idempotent mint keyed on `case_id`; `POST /allocate/{case_id}:ack` — advances ledger to `ISSUED` on Salesforce ack.
- **Data model:** `reg_allocation_ledger` (`case_id` **UNIQUE** [idempotency key], `identifier`, `state` [`PENDING_ACK`|`ISSUED`|`REPLICATED`|`RECONCILED`], `requested_at`, `acked_at`) — AD-4/AD-11/AD-14; also the reconciliation source of truth consumed by the nightly NIMS parity feed (`sys-nims GET /reconcile`).
- **Saga shape:** SF sign-off → `sys-ods POST /allocate` (assertion validated AD-5, ledger `PENDING_ACK`) → number returned → SF persists + `POST /allocate/{case}:ack` → ledger `ISSUED`; unacked allocations re-drive from the ledger (durable outbox), never silently dropped or re-minted.
- **Settlement clock (AD-11):** an unacked entry is *lagged* (expected) within the settlement window and only *orphaned* (a defect) past it.
- **Cross-check against client's confirmed mint transaction (TDD Part 6 `generate_nis_number()`):** the client's design runs the mint itself as a single `SERIALIZABLE`-isolation transaction with caller-retry on `SQLSTATE 40001` (serialization failure) — i.e. their underlying counter-lock-and-mint step is synchronous and does not itself need a saga (no Salesforce cloud/on-prem async hop in their simpler model). Our saga/ledger pattern (REG-FND-06/07) is additive robustness specific to *our* AD-14 cloud↔on-prem ack hop; the mint step it wraps should still use `SERIALIZABLE`+retry internally, not just `FOR UPDATE` under `READ COMMITTED` (see REG-FND-06 update) — the ledger governs the ack lifecycle, not the mint's own concurrency safety.
*Coverage (traceability):* idempotency-on-case; durable issuance saga.
*Blockers:* none.
```

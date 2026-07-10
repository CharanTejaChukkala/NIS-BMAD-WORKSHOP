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
*Coverage (traceability):* idempotency-on-case; durable issuance saga.
*Blockers:* none.
```

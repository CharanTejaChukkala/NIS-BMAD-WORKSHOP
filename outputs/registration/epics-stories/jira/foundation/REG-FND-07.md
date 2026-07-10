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
*Coverage (traceability):* idempotency-on-case; durable issuance saga.
*Blockers:* none.
```

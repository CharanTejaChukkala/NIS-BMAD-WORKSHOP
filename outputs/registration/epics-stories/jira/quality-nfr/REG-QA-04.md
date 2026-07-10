# STORY REG-QA-04 — QA | End-to-end issuance saga & idempotency harness

**Summary:** `QA | REG-QA-04 | End-to-end issuance-saga & idempotency test harness`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* An automated harness for the cross-epic issuance transaction, proving officer-gated minting is safe under failure.
*Layer / Team:* QA.
*Acceptance Criteria:*
- Given the full path submit -> verify -> sign-off -> mint -> ack, then the harness proves: no number without a valid sign-off; exactly one number per case under retry/duplicate-request (idempotency); no orphaned number when the ack leg fails (saga re-drive); a mint-failure surfaces a retry state, never a duplicate.
*Technical Context:*
- Harness drives the exact `sys-ods` sequence (§2.2, §6, Structural Seed sequence diagram): `POST /allocate` (idempotent on `case_id` UNIQUE; `FOR NO KEY UPDATE` counter lock; check-digit + A/B prefix; writes `reg_allocation_ledger` state `PENDING_ACK`) → `POST /allocate/{case_id}:ack` (advances ledger to `ISSUED`) → `GET /ledger/{case_id}` (reconciliation read).
- No-number-without-sign-off: assert `sys-ods` rejects any `/allocate` call lacking a valid signed sign-off assertion tied to `case_id` + approver identity (AD-5) — it must not trust that Salesforce already gated.
- Idempotency: retry/duplicate `POST /allocate` for the same `case_id` must return the identical number, enforced by the ledger's UNIQUE `case_id` column (AD-4) — never a second mint.
- Saga re-drive: if the `:ack` leg fails, the ledger stays `PENDING_ACK` (never silently `ISSUED` or re-minted); the durable outbox re-drives the ack, and the case surfaces a retry state, not a duplicate (AD-14). Full ledger lifecycle: `PENDING_ACK → ISSUED → REPLICATED → RECONCILED` (§4, AD-11).
*Coverage (traceability):* officer-gated mint; sole-minter; idempotent durable saga; verifies REG-FND-06/07, REG-OFF-06/07, employer/employee issuance.
*Blockers:* none.
```

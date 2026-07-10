# STORY REG-QA-04 — QA | End-to-end issuance saga & idempotency harness

**Summary:** `QA | REG-QA-04 | End-to-end issuance-saga & idempotency test harness`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* An automated harness for the cross-epic issuance transaction, proving officer-gated minting is safe under failure.
*Layer / Team:* QA.
*Acceptance Criteria:*
- Given the full path submit -> verify -> sign-off -> mint -> ack, then the harness proves: no number without a valid sign-off; exactly one number per case under retry/duplicate-request (idempotency); no orphaned number when the ack leg fails (saga re-drive); a mint-failure surfaces a retry state, never a duplicate.
*Coverage (traceability):* officer-gated mint; sole-minter; idempotent durable saga; verifies REG-FND-06/07, REG-OFF-06/07, employer/employee issuance.
*Blockers:* none.
```

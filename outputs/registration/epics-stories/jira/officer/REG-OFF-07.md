# STORY REG-OFF-07 — Salesforce | Issuance confirmation & saga completion

**Summary:** `Salesforce | REG-OFF-07 | Issuance confirmation, saga ack & mint-failure handling`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Confirm issuance reliably via the durable saga; handle mint-failure without duplicates. Generate the notification/certificate on approval.
*Layer / Team:* Salesforce (+ Mule/ODS ledger).
*Screens:* O-07.
*Forms & documents (NIS):* on approval, generate R400F2 R0 (employer) / R400F2A R0 / R400F2A-1 R0 (self-employed) notification; Social Security Card R400F6 R0 for employees; GM-signed certificate.
*Acceptance Criteria:*
- Given sign-off triggered allocation, when the ODS returns the number, then the case flips to Registered and acks (ledger -> ISSUED).
- Given the ack leg fails, then the saga re-drives; the officer sees a pending/retry state, never a duplicate number.
- Given approval, then the notification/certificate is generated and dispatched.
*States:* OK, SysErr(mint-failed -> retry).
*Technical Context:*
- Ack call: `sys-ods POST /allocate/{case_id}:ack` — advances `reg_allocation_ledger.state` `PENDING_ACK → ISSUED` on Salesforce's receipt of the minted number (AD-14 durable saga); unacked allocations are re-driven from the ledger (durable outbox), never silently dropped or re-minted, and idempotency is guaranteed by the same UNIQUE `case_id` constraint used at `/allocate` (AD-4).
- Salesforce side: `Registration_Case__c.Status__c` flips to `Registered`; `Employer_Number__c`/`NIS_Number__c` are explicitly **NOT stored** on the Case (PII stays in ODS per AD-20) — the Case only reflects the "Registered" status; the platform-event outbox is modelled as `Allocation_Request__e` / `Allocation_State__c` (`CaseId__c`, `State__c` = PENDING_ACK|ISSUED).
- Retry/mint-failure UI must never re-invoke `/allocate` directly on retry from the officer console — retries go through the ledger-driven saga re-drive, not a fresh allocate call, to preserve the "never mint twice for one case" invariant (AD-14).
- Notification/certificate generation on approval goes via `sys-notify POST /notify`; the number itself (PII) that appears on the certificate/card must be sourced from the on-prem/ODS path, not read back from a Salesforce field (AD-20).
*Coverage (traceability):* durable saga; completes employer/employee issuance; E2E-tested in the Quality epic; touchpoint T-OFF4.
*Blockers:* BLK-02 (GM digital signature for the certificate).
```

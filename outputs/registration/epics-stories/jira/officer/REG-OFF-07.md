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
*Coverage (traceability):* durable saga; completes employer/employee issuance; E2E-tested in the Quality epic; touchpoint T-OFF4.
*Blockers:* BLK-02 (GM digital signature for the certificate).
```

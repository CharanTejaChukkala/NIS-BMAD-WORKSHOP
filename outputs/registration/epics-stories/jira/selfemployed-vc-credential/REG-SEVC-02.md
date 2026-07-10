# STORY REG-SEVC-02 — Salesforce | Self-employed compliance bona-fide assessment

**Summary:** `Salesforce | REG-SEVC-02 | Compliance bona-fide assessment BEFORE any number`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Compliance Division records a bona-fide determination before any number is minted (screen O-10).
*Layer / Team:* Salesforce.
*Acceptance Criteria:* no NIS number exists for a self-employed applicant until Compliance records bona-fide; unregistered trades (plumber, vendor) and individuals-as-employers can proceed.
*Technical Context:*
- Implements the AD-5 persona gate for self-employed (ARCHITECTURE-SPINE): the bona-fide determination on screen O-10 emits a verifiable sign-off assertion (signed, traceable, tied to `case_id` + approver identity, carried on the Keycloak-authenticated call).
- `sys-ods POST /allocate` (Interface_Data_Design §2.2) validates that assertion before minting and rejects any allocation request lacking it — it does not trust that Salesforce already gated (AD-13); the gate is enforced at the minting System API, not just in the Salesforce flow.
- Until the assertion exists, `reg_identifier`/`nis_number` on `reg_person` stays null; `Registration_Case__c.Status__c` cannot progress to Registered, and `Approver__c` records the Compliance officer once recorded.
- No PII crosses into Salesforce for this determination — the Case holds only `ODS_Ref__c` + non-PII status (AD-20); the bona-fide review of applicant PII happens via the on-prem officer PII panel, not a Salesforce field.
*Coverage (traceability):* FR-17; REG-EXP-029; touchpoint T-OFF3.
*Blockers:* none.
```

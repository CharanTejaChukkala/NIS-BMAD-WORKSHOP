# STORY REG-VI-03 — Salesforce | Full digital persona-specific approval workflow

**Summary:** `Salesforce | REG-VI-03 | Full digital persona-specific approval workflow`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Instrument the baseline sign-off into the full persona-specific approval workflow (chains, states, transitions), building on the certified REG-PROC-7 chain.
*Layer / Team:* Salesforce.
*Acceptance Criteria:* each persona's chain (employed/employer, self-employed Georgetown-5/local-3, VC->GM sole) is modelled and enforced; rejections typed; state visible.
*Technical Context:*
- Gate mechanics (ARCHITECTURE-SPINE.md AD-5): minting is gated by persona-appropriate authority — Records Supervisor sign-off (employed/employer), Compliance bona-fide determination before any number (self-employed, FR-17), GM approval (VC, FR-22). The gate emits a signed sign-off assertion tied to `case_id` + approver identity, carried on the Keycloak-authenticated call; `sys-ods POST /allocate` validates that assertion before minting and rejects any request lacking it.
- Duplicate check is an explicit gate precondition (AD-5): before sign-off, `sys-ods POST /duplicate-check` runs name+DOB (person) or business-name+owner (employer) matching → **non-PII verdict only** (FR-13, REG-EXP-062, Interface_Data_Design.md §2.2).
- Salesforce child object `Duplicate_Flag__c` (§3, non-PII): `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c` — must be resolved before the approval chain can advance to sign-off.
- Officer PII comparison happens client-side via `GET /cases/{caseId}/duplicates` (Experience API §2.1, D-04 panel) — per AD-20 the officer compares actual PII in the on-prem panel; Salesforce/the approval workflow never sees or stores the matched person's PII, only the verdict.
- Approval-chain fields on `Registration_Case__c` (§3): `Approver__c` (User), `RejectionType__c` (automated|human), `RejectionReasonCode__c`, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected). Modelled as Salesforce Approval Processes/Flows per persona (REG-PROC-7, REG-EXP-061/062/063), routed via Queues + Territory for the 13 offices (AD-7).
- On final sign-off, saga proceeds: `sys-ods POST /allocate` (assertion-gated) → number minted, ledger `PENDING_ACK` → `POST /allocate/{case_id}:ack` on Salesforce ack → ledger `ISSUED` (AD-14).
*Coverage (traceability):* FR-24; REG-EXP-061/062/063.
*Blockers:* none.
```

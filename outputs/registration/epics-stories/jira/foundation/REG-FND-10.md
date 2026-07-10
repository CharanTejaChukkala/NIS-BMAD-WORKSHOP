# STORY REG-FND-10 — Salesforce | Registration case-model scaffolding + territory/queues

**Summary:** `Salesforce | REG-FND-10 | Registration_Case__c scaffolding (non-PII) + territory/queues`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Create the non-PII Salesforce process objects and the 13-office territory/queue model.
*Layer / Team:* Salesforce.
*Depends on:* none — scaffolding; no story dependencies. Buildable in parallel with all other Foundation stories.
*Objects:* Registration_Case__c (Name, Channel__c, RegType__c, Office__c/Territory, Status__c, ODS_Ref__c opaque, Approver__c, timestamps, RejectionType__c, RejectionReasonCode__c) + Verification_Item__c + Duplicate_Flag__c + allocation saga event.
*Acceptance Criteria:*
- Given the org, then the objects exist with ONLY non-PII fields (no name/DOB/TIN/address on any object) — PII stays in the ODS.
- Given 13 offices, then they are modelled as territories + queues with role/territory sharing rules.
*Technical Context:*
- **`Registration_Case__c`** (non-PII, §3): `Name`, `Channel__c` (portal|console), `RegType__c` (employer|employed|self_employed|vc), `Office__c`/territory, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected), `ODS_Ref__c` (opaque pointer, not PII), `SLA_Due__c`, `Submitted_At__c`, `Approver__c` (User), `RejectionType__c` (automated|human), `RejectionReasonCode__c`. **Not stored:** `Employer_Number__c`/`NIS_Number__c` — these are PII and live only in ODS `reg_identifier`.
- **`Verification_Item__c`** (child): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c`.
- **`Duplicate_Flag__c`** (child): `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c`.
- **Allocation saga:** `Allocation_Request__e` (Platform Event) / `Allocation_State__c`: `CaseId__c`, `State__c` (PENDING_ACK|ISSUED), idempotency key = `case_id` (AD-14).
- **Territory/queues:** the 13 offices modelled as territories + queues, role/territory sharing rules, one org — not separate data stores (AD-7).
- **⚠ Office count not settled (INFRA-004, client HLD v1.5 gap register, shared with REG-FND-05):** client's own architecture doc flags "NIS office count (13 vs. 14 vs. 15) — NIS to confirm definitive count," and their Benefits FRD separately cites "14+ offices." Build the territory/queue model data-driven off `NIS_LOCAL_OFFICES` (REG-FND-05), not a hard-coded 13, so the count can be corrected without a re-design.
- **Field-model cross-check (client's confirmed FLS matrix, `NIS FLS & Keycloak SSO/RBAC Mapping v1.0` §5.1 `Registration_Application__c`):** their equivalent object exposes `Application_Type__c`, `Status__c`, `Office__c`, `Submission_Date__c`, `Approval_Status__c`, `Document_Reference__c` with Read/Edit per role (Reg Officer/Approver/Auditor/Ext Individual) — validates our `Registration_Case__c` shape (`RegType__c`~`Application_Type__c`, `Status__c`, `Office__c`, `Submitted_At__c`~`Submission_Date__c`, `Approver__c`). Adopt their per-field Read/Edit-per-role pattern (permission-set groups, never profiles) when building the FLS matrix for this object in REG-FND-02.
- **Invariant:** AD-20 — no name/DOB/TIN/address field on any Salesforce object.
*Coverage (traceability):* process/case SoR in Salesforce; PII never in Salesforce; multi-office access (NFR-08).
*Blockers:* INFRA-004 (definitive office count/list, owner NIS) — shared with REG-FND-05.
```

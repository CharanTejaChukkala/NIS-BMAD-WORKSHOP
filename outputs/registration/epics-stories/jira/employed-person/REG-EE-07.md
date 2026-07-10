# STORY REG-EE-07 — Salesforce | Employee Registration Case + approval + late-reg routing

**Summary:** `Salesforce | REG-EE-07 | Registration_Case__c (employee) + approval + late-registration routing + duplicate flag`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The non-PII case + employee approval flow, incl. late-registration routing and duplicate flagging.
*Layer / Team:* Salesforce.
*Depends on:* Foundation (case model REG-FND-10); Mule API (REG-EE-06).
*Acceptance Criteria:*
- Given a submitted employee registration, then a Registration_Case__c (RegType=employed) is created with only non-PII fields + opaque ODS ref.
- Given an employment start > 1 year prior, then the case auto-routes to a Compliance Inspector queue (not straight to issuance); backdated-liability calculation is a Contributions concern (out of scope, flagged).
- Given a duplicate verdict, then a Duplicate_Flag__c is recorded and surfaced to the officer (reversible).
*Technical Context:*
- Object model (non-PII only, AD-20): `Registration_Case__c` — `Name`, `Channel__c` (portal|console), `RegType__c`=employed, `Office__c`/territory, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected), `ODS_Ref__c` (opaque pointer to the ODS `reg_person` row), `SLA_Due__c`, `Submitted_At__c`, `Approver__c`, `RejectionType__c` (automated|human), `RejectionReasonCode__c`. `NIS_Number__c` is explicitly NOT stored — the number is PII and stays in the ODS.
- `Duplicate_Flag__c` (child): `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c` — populated from the `sys-ods POST /duplicate-check` non-PII verdict.
- Approval chain (REG-PROC-7/REG-EXP-061): Inspector -> Senior Inspector (GT) -> Chief Inspector/Records Supervisor, modelled as Salesforce Approval Processes/Flows; Queues + Territory per the 13 offices (AD-7), sharing rules role/territory-driven.
- Late-registration routing (employment start > 1yr prior): auto-routes to a Compliance Inspector queue instead of straight-to-issuance — a `Status__c`/queue transition only; backdated-liability calc is out of scope (Contributions capability).
- On persona sign-off, Salesforce calls `sys-ods POST /allocate` directly with the sign-off assertion (AD-5), then `POST /allocate/{case_id}:ack` on receipt (AD-14) — no Process-tier mediation (AD-19).
*Coverage (traceability):* FR-10, FR-13, FR-15 (late-reg routing); process in Salesforce; PII never in Salesforce.
*Blockers:* none.
```

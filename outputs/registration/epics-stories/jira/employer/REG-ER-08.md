# STORY REG-ER-08 — Salesforce | Employer Registration Case + approval + duplicate flag

**Summary:** `Salesforce | REG-ER-08 | Registration_Case__c (employer) + approval process + queues/territory + duplicate flag`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The non-PII Salesforce case and employer approval workflow that orchestrates the registration after submit, including duplicate flagging.
*Layer / Team:* Salesforce (process/console).

*Objects/fields (this story):* Registration_Case__c { Name(caseRef), Channel__c=portal, RegType__c=employer, Office__c/Territory, Status__c, ODS_Ref__c(opaque), Approver__c, Submitted_At__c, RejectionType__c, RejectionReasonCode__c } — NO PII. Child Duplicate_Flag__c { Verdict__c, CandidateRef__c, Resolved__c }. Employer approval process; office queues + territory + sharing rules (13 offices).

*Depends on:* Foundation — case-model scaffolding; Mule API (REG-ER-07).

*Forms & documents (NIS):* the case drives generation of Form **R400F2 R0** (Notification of Registration of Employer) on approval; Social Security Cards **R400F6 R0** are issued to the employer's registered employees.

*Acceptance Criteria:*
- Given a submitted employer registration, then a Registration_Case__c is created with only non-PII fields + an opaque ODS reference (no name/TIN/address on any object).
- Given the case, then it routes by office/territory through the employer approval process to sign-off (handled in the Officer epic).
- Given a duplicate verdict from the ODS, then a Duplicate_Flag__c is recorded and surfaced to the officer (reversible).
- Access is deny-by-default per role/territory.

*Technical Context:*
- `Registration_Case__c` fields exactly as cataloged (§3): `Name`, `Channel__c`, `RegType__c`=employer, `Office__c`/territory, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected), `ODS_Ref__c` (opaque), `SLA_Due__c`, `Submitted_At__c`, `Approver__c` (User), `RejectionType__c` (automated|human), `RejectionReasonCode__c`. `Employer_Number__c` is explicitly listed as NOT stored (PII -> ODS) — the case only flips to "Registered".
- `Duplicate_Flag__c` (child, §3): `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c` — populated from the `sys-ods POST /duplicate-check` verdict that REG-ER-07 forwards (§6 "Duplicate check" sequence); never carries the matched employer's actual data.
- `Verification_Item__c` (child, §3): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c` — one row per required document from REG-ER-04's checklist; content stays in Mayan.
- Approval process is the persona-appropriate chain for employer/employed: Inspector -> Senior Inspector (GT) -> Chief Inspector/Records Supervisor (§3, REG-PROC-7/REG-EXP-061); office queues + territory + sharing rules span the 13 offices in one Salesforce org (AD-7) — no per-office data partitioning.
- The issuance saga itself (`Allocation_Request__e` platform event / `Allocation_State__c`, `State__c` PENDING_ACK|ISSUED keyed on case id, §3/AD-14) is a separate construct triggered at sign-off, not built by this story — noted here so this story's approval process knows what it hands off to on approval.

*Coverage (traceability):* FR-04, FR-08; process orchestration in Salesforce; PII never in Salesforce; multi-office RBAC/territory.
*Blockers:* none.
```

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

*Coverage (traceability):* FR-04, FR-08; process orchestration in Salesforce; PII never in Salesforce; multi-office RBAC/territory.
*Blockers:* none.
```

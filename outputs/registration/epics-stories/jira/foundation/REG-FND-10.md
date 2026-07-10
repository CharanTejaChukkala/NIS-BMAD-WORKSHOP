# STORY REG-FND-10 — Salesforce | Registration case-model scaffolding + territory/queues

**Summary:** `Salesforce | REG-FND-10 | Registration_Case__c scaffolding (non-PII) + territory/queues`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Create the non-PII Salesforce process objects and the 13-office territory/queue model.
*Layer / Team:* Salesforce.
*Objects:* Registration_Case__c (Name, Channel__c, RegType__c, Office__c/Territory, Status__c, ODS_Ref__c opaque, Approver__c, timestamps, RejectionType__c, RejectionReasonCode__c) + Verification_Item__c + Duplicate_Flag__c + allocation saga event.
*Acceptance Criteria:*
- Given the org, then the objects exist with ONLY non-PII fields (no name/DOB/TIN/address on any object) — PII stays in the ODS.
- Given 13 offices, then they are modelled as territories + queues with role/territory sharing rules.
*Coverage (traceability):* process/case SoR in Salesforce; PII never in Salesforce; multi-office access (NFR-08).
*Blockers:* none.
```

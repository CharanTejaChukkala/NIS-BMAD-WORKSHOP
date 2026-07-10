# STORY REG-DOC-02 — React | Applicant case-status timeline

**Summary:** `React | REG-DOC-02 | Applicant case-status timeline`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The applicant sees their case progress through stages.
*Layer / Team:* React (public portal).
*Screen:* P-18. *Interface:* GET /cases/{caseId}/status.
*Depends on:* REG-DOC-UX1; Salesforce status data (REG-DOC-05).
*Acceptance Criteria:*
- Given a case, then a timeline shows received -> documents verified -> approved -> number issued, plus "more info needed".
- Empty/loading/error states handled.
*States:* Load, Empty, OK, SysErr.
*Technical Context:*
- Backed by Experience API `GET /cases/{caseId}/status` (Interface_Data_Design.md §2.1) — explicitly non-PII; sourced from Salesforce `Registration_Case__c.Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected, §3), exposed by REG-DOC-05.
- Timeline stages map: received = Submitted, documents verified = all `Verification_Item__c.Status__c=verified` (§3), approved = Approved, number issued = Registered; "more info needed" maps to `RejectionType__c`/`RejectionReasonCode__c`.
- The issued NIS/Employer number itself is never returned here — it stays in the ODS (`reg_identifier`, §4) per AD-20; the timeline only ever shows case status, not the number.
*Coverage (traceability):* FR-25 (live case status); touchpoints T-ER3/T-EE.
*Blockers:* none.
```

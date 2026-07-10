# STORY REG-OFF-08 — Salesforce | Reject / request more information

**Summary:** `Salesforce | REG-OFF-08 | Reject / request-more-info (automated vs human)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Reject or request more info with a reason, distinguishing automated from human rejection.
*Layer / Team:* Salesforce (+ notify via Mule).
*Screens:* O-08.
*Acceptance Criteria:*
- Given a case, when rejected, then an automated non-permanent rejection (system-detected duplicate) is distinct from a human rejection (incomplete/failed documents) with a reason; a confirmation modal precedes commit.
- Given a rejection, then the applicant is notified with the reason.
*States:* OK, FErr(reason), Modal.
*Technical Context:*
- Fields on `Registration_Case__c`: `Status__c` → `Rejected`, `RejectionType__c` (automated|human), `RejectionReasonCode__c` — all non-PII process metadata (AD-20); no applicant PII is carried in the rejection record beyond the case's existing `ODS_Ref__c` pointer.
- Automated rejection is driven by the non-PII duplicate verdict path (`sys-ods POST /duplicate-check` → `Duplicate_Flag__c.Verdict__c`, see REG-OFF-05); human rejection is officer-entered via the console against `RejectionReasonCode__c`.
- Applicant notification dispatches via `sys-notify POST /notify` (BM-10) with the reason code — no PII payload beyond what the notify service already addresses the applicant by (their own registered contact channel).
*Coverage (traceability):* FR-27 (distinct rejection types); touchpoint T-OFF4.
*Blockers:* none.
```

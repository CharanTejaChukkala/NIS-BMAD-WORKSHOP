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
*Coverage (traceability):* FR-27 (distinct rejection types); touchpoint T-OFF4.
*Blockers:* none.
```

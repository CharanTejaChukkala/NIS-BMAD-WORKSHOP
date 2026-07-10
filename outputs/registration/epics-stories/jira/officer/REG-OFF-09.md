# STORY REG-OFF-09 — Salesforce | Reassign / escalate (Georgetown-only step)

**Summary:** `Salesforce | REG-OFF-09 | Reassign / escalate (Senior/Chief Inspector, Georgetown-only)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Route a case to the Senior/Chief Inspector, respecting the Georgetown-only Senior Inspector step.
*Layer / Team:* Salesforce.
*Screens:* O-09.
*Acceptance Criteria:*
- Given a case needing the Senior Inspector step, then it routes to the correct role/office (Senior Inspector = Georgetown Local Office only) and the escalation is recorded with a confirmation.
*States:* OK, Modal, SysErr.
*Technical Context:*
- Routing is a Salesforce Territory/Queue reassignment on `Registration_Case__c` (`Office__c`/territory field, `Approver__c`) — one centralised org, 13 offices modelled as territories + queues with sharing rules (AD-7), never a physical file transfer between offices.
- The Georgetown-only constraint gates the `senior_inspector_gt` Keycloak role (§5) against the Georgetown Local Office territory specifically — enforce both in the Salesforce approval-process routing logic and, per AD-13 deny-by-default, re-check the role/territory claim rather than trusting the UI to only offer the escalation action to eligible users.
- Escalation record is non-PII (audit of who/when/route) — no PII crosses into this routing step; any PII the escalated reviewer needs is fetched fresh via the on-prem panel (AD-20) once they open the case.
*Coverage (traceability):* REG-PROC-7 (approval hierarchy / Georgetown-only); touchpoint T-OFF1.
*Blockers:* none.
```

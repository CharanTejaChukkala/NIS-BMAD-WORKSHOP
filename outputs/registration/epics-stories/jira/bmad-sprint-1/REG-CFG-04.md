# STORY REG-CFG-04 — Salesforce | Custom Metadata Types — registration workflow configuration tables

**Summary:** `Salesforce | REG-CFG-04 | Custom Metadata Types — registration workflow configuration tables`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Move every workflow rate/threshold/timer/status-rule that would otherwise be hardcoded into Custom Metadata Types (CMTs), so a policy change is a data update, not a deployment. Platform substrate — the SLA/status-transition/rejection-reason tables drive Registration_Case__c across every persona epic, not only officer review.
*Layer / Team:* Salesforce (Security/Config).
*Depends on:* REG-CFG-01 (the `Status__c` field this drives), REG-FND-05 (Foundation epic, governed reference data — office register lives there, not duplicated here).
*Source — CONFIRMED against client's TDD Part 2 §4 / TDD Part 7 §9 (state machine), still [PROVISIONAL] on exact seed values pending NIS confirmation.*
*Acceptance Criteria:*
- Given any SLA duration, escalation timer, or status-transition rule, then it is read from a CMT at runtime — no Apex class contains a hardcoded threshold (client's binding Code Standard CS-10, adopt as our own rule).
- Given a `Status__c` change attempted outside the CMT-driven allowed-next-status table, then it is blocked (REG-CFG-01's validation rule reads this CMT).
- Given only `NIS_SystemAdmin_PS`, then that role may create/edit/delete CMT records — no other Permission Set grants CMT write access.
- Given the Phase-1 baseline chain (Records Supervisor / Inspector→Senior Inspector(GT)→Chief Inspector/Office Manager / General Manager, REG-OFF-06), then the CMT status-transition rows cover exactly that chain — extra Phase-2 states are reserved, not fabricated.
*Technical Context:*
- **`REG_SLAConfig__mdt`** — one record per persona+office-type combination: `Persona_Type__c`, `Office_Type__c` (Georgetown|Local|Any), `SLA_Hours__c`, `Escalation_Hours__c`, `Active__c`. Confirmed seed shape (values illustrative, confirm with NIS): Employed/Any=48h SLA/4h escalation; Employer/Georgetown=72h/6h; Employer/Local=72h/8h; Self-Employed same as Employer; VC/Any=48h/4h.
- **`REG_StatusTransition__mdt`** — one record per current status, `Allowed_Next_Statuses__c` (comma-separated), `Terminal__c` (checkbox). **Phase-1 seed (matches our Registration_Case__c.Status__c values from REG-FND-10 — Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected):**
  | Current Status | Allowed Next |
  |---|---|
  | Draft | Submitted |
  | Submitted | InVerification, DuplicateFlagged, Rejected |
  | DuplicateFlagged | Submitted, Rejected (per REG-OFF-05's resolve/override outcome) |
  | InVerification | Approved, Rejected (per REG-OFF-06's baseline sign-off) |
  | Approved | Registered (on ODS mint ack, REG-OFF-07) |
  | Registered | *(terminal)* |
  | Rejected | *(terminal)* |
  Client's confirmed FULL Phase-2 machine (TDD Part 7 §9, 16 states/ST-001..016 — `INSPECTOR_VERIFIED → SENIOR_INSPECTOR_APPROVED → CHIEF_INSPECTOR_APPROVED → HOM_APPROVED → OPERATIONS_MANAGER_APPROVED/GM_APPROVED → APPROVED`, plus `RETURNED_FOR_INFO`/`PENDING_DOCUMENTS`/`NIS_NUMBER_GENERATION_PENDING`/`GENERATION_FAILED`) is the confirmed target for Epic 7's REG-VI-03 (full digital persona-specific approval workflow) — **design this CMT so Phase 2 adds rows, it does not restructure the table.**
- **`REG_DocumentType__mdt`** — cross-reference to REG-FND-05; do not duplicate here, `Verification_Item__c.DocType__c` (REG-CFG-01) reads it directly.
- **`REG_OfficeRegister__mdt`** — cross-reference to REG-FND-05/REG-FND-10; office count is unconfirmed (INFRA-004) — do not seed this from an assumed 13.
- **New CMT this story owns — `REG_RejectionReasonConfig__mdt`** (not explicit in client docs but required by our `RejectionReasonCode__c` field, REG-OFF-08/REG-CFG-01): reason code, display label, whether it requires free-text elaboration, applicable persona types.
*Coverage (traceability):* CS-10-equivalent (no hardcoded config); FR-26 (SLA), FR-27 (rejection types); REG-PROC-7.
*Blockers:* SOFT-02 (exact SLA-duration values TBC with NIS).
```

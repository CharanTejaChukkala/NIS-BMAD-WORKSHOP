# STORY REG-OFF-UX1 — UX | Officer console & on-prem PII panel — screen & state design

**Summary:** `UX | REG-OFF-UX1 | Officer console & on-prem PII panel — screen, interaction & state design`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Design the officer console (non-PII chrome) and the embedded on-prem PII panel views, incl. all states — the contract for the Salesforce + React build.
*Layer / Team:* UX / Design.
*Screens:* O-01..O-09 (console); D-01..D-05 (PII panel).
*Acceptance Criteria:*
- The case screen clearly separates non-PII Salesforce chrome from the embedded on-prem PII panel (an "in-country / on-prem" affordance so staff know PII lives on-prem).
- Every applicable state designed: Load, OK, SysErr (incl. on-prem-fetch-failure in the panel), Dup, Block, Modal (sign-off confirm stating "issues a permanent number").
- WCAG 2.1 AA.
*States (designed):* Load, OK, SysErr, Dup, Block, Modal.
*Technical Context:*
- Screens map to two distinct API surfaces the design must visually separate: Salesforce chrome (O-01..O-09 — non-PII `Registration_Case__c`/`Verification_Item__c`/`Duplicate_Flag__c` state) vs. the on-prem PII panel (D-01..D-05 — `GET/PUT /persons/{ref}`, `GET/PUT /employers/{ref}`, `GET /cases/{caseId}/duplicates`, `GET /credentials/{ref}`, `GET /documents/{docRef}`).
- AD-20 is the design constraint behind the "in-country/on-prem" affordance requirement: the panel is a client-side component fetching PII directly from the officer's browser via MuleSoft to the ODS — never through Salesforce servers — so the UI must make that boundary visible (e.g. a persistent on-prem/PII badge) rather than implying a single seamless Salesforce data source.
- The sign-off confirm modal ("issues a permanent number") corresponds to the AD-5 gate before `sys-ods POST /allocate`; the Block state corresponds to missing `Verification_Item__c`/`Duplicate_Flag__c` preconditions (REG-OFF-04/05); the panel's own SysErr (on-prem-fetch-failure) must be distinguishable from Salesforce chrome SysErr so officers know which tier failed.
- Role-conditional affordances (e.g. Georgetown-only escalation, GM sign-off, Dispatch Clerk) should reflect the Keycloak roles in §5 (`records_clerk`, `records_officer`, `records_supervisor`, `inspector`, `senior_inspector_gt`, `chief_inspector`, `office_manager`, `general_manager`, `compliance_inspector`) since RBAC is enforced deny-by-default at the UI tier too (AD-13).
*Coverage (traceability):* UX for the officer journey; PII residency (client-side panel); touchpoints T-OFF1..4.
*Blockers:* NIS brand.
```

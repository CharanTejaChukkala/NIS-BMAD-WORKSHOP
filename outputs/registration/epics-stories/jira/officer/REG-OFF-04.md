# STORY REG-OFF-04 — Salesforce | Baseline manual document verification

**Summary:** `Salesforce | REG-OFF-04 | Baseline manual document verification (gate precondition)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The officer verifies each required document and records the outcome; sign-off is blocked until verification exists.
*Layer / Team:* Salesforce (+ Mayan flag via Mule; docs viewed in the panel D-03).
*Screens:* O-04.
*Acceptance Criteria:*
- Given the required-docs checklist, when the officer marks each verified/failed, then Verification_Item__c records the outcome + a Mayan flag with who/when (audit trail).
- Given an EMPLOYER case (per the legacy R400F1 "FOR OFFICIAL USE ONLY" flow, REG-PROC-6), then the officer assigns the **Compliance District, Industry Code (ILO industrial class) and Sector Code** from the governed reference lists, based on the applicant's business-activity description — these are officer-assigned classifications, never applicant-entered; recorded via the PII panel to the ODS.
- Given a case, then it cannot reach sign-off without a recorded verification outcome (and, for employers, the classification codes assigned).
*States:* OK, FErr, Block.
*Technical Context:*
- Verification outcome + audit trail live on Salesforce `Verification_Item__c` (child of `Registration_Case__c`): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c`. Content stays in Mayan, not Salesforce.
- Mayan flag write is `sys-mayan PATCH /documents/{id}` (verification flag) — invoked by the Salesforce process per the "document verify" sequence (§6): panel upload → `sys-mayan`; officer verify → `Verification_Item__c.Status=verified` + `sys-mayan PATCH`.
- Employer classification (Compliance District, Industry Code/ILO class, Sector Code): these are **PII-adjacent employer master fields**, not Salesforce fields — they map to ODS `reg_employer`/`reg_employer_basic` columns (`district_code`, `industrial_code`, `sector_code`, folded from legacy `ER_MASTER`/`ER_BASIC`) and must be recorded via the on-prem PII panel's `PUT /employers/{ref}` (client-side, AD-20) — never entered into a Salesforce field, consistent with "no PII fields anywhere" on Salesforce objects (§3).
- Sign-off gate check (blocking AC) reads `Verification_Item__c.Status__c` across all required docs before allowing the REG-OFF-06 sign-off action to proceed.
*Coverage (traceability):* FR-28a (baseline manual verification), NFR-06 (audit); touchpoint T-OFF2.
*Blockers:* none.
```

# STORY REG-CFG-05 — Salesforce | Global picklist value sets — shared enumerations across the case model

**Summary:** `Salesforce | REG-CFG-05 | Global picklist value sets — shared enumerations across the case model`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Consolidate every picklist value list that is reused across more than one field/object into Salesforce Global Value Sets, instead of independently-maintained per-field picklists — so a value added once (e.g. a new document type or rejection reason) doesn't need re-adding on every field/object that uses it. Platform substrate: `Registration_Case__c`/`Verification_Item__c`/`Duplicate_Flag__c` are shared across every persona epic, so these value sets are too.
*Layer / Team:* Salesforce (Config).
*Depends on:* REG-CFG-01 (the fields these values populate), REG-FND-05 (Foundation epic, governed reference data — the *content* of some lists, e.g. document types, is owned there; this story is about the Salesforce *picklist mechanism*, not re-defining content).
*Acceptance Criteria:*
- Given a value used by more than one field (e.g. `RegType__c` on `Registration_Case__c` also needed by reporting/dashboards, or `DocType__c` needed by both `Verification_Item__c` and any future document-related object), then it is defined ONCE as a Global Value Set and referenced by every field, not re-typed per field.
- Given a new document type or rejection reason is added, then it is added in exactly one place (the Global Value Set) and is immediately available everywhere that value set is referenced — no per-object metadata deployment needed for a value addition alone.
- Given a picklist field still needs a *subset* of the global list for its context (e.g. a Record-Type-specific subset), then Record-Type picklist value restrictions are used on top of the Global Value Set, not a separate field-local picklist.
*Technical Context:*
- **Global Value Sets to create (values sourced from REG-FND-05/REG-CFG-01/REG-OFF-08, consolidated here as the mechanism):**
  | Global Value Set | Used by | Values (illustrative — confirm exact wording with NIS) |
  |---|---|---|
  | `RegPersonaType` | `Registration_Case__c.RegType__c`, User custom field (REG-FND-01 role/office context), reporting | employer, employed, self_employed, vc |
  | `RegCaseStatus` | `Registration_Case__c.Status__c` | Draft, Submitted, InVerification, DuplicateFlagged, Approved, Registered, Rejected (Phase-1 set; Phase-2 adds the client's confirmed 16-state machine, REG-CFG-04) |
  | `RegRejectionType` | `Registration_Case__c.RejectionType__c` | automated, human |
  | `RegRejectionReasonCode` | `Registration_Case__c.RejectionReasonCode__c` | sourced from `REG_RejectionReasonConfig__mdt` (REG-CFG-04) — Global Value Set mirrors the active CMT rows |
  | `RegDocumentType` | `Verification_Item__c.DocType__c` | sourced from `REG_DocumentType__mdt` (REG-FND-05) — Global Value Set mirrors the active CMT rows |
  | `RegOfficeCode` | `Registration_Case__c.Office__c`, User's office custom field | sourced from `REG_OfficeRegister__mdt` (REG-FND-05) — **do not seed until INFRA-004's office count is confirmed** |
  | `RegDuplicateVerdict` | `Duplicate_Flag__c.Verdict__c` | none, possible |
- **Governance:** treat the CMT (REG-FND-05/REG-CFG-04) as the single source of truth for *content* that's also business-configurable (offices, doc types, rejection reasons); the Global Value Set is the Salesforce *picklist* projection of that content for fields that need standard picklist UI behavior (dependent picklists, Record-Type restriction). Keep the two in sync via a scheduled Flow or deploy-time seed script — do not let them drift independently.
- **Do NOT create a Global Value Set for anything containing or derived from PII** — this story only covers non-PII, [OPEN]-classified enumerations, consistent with AD-20.
*Coverage (traceability):* FR-27 (rejection types), FR-31 (document types), NFR-09 (governed reference data consistency); INFRA-004 (office code list, still unconfirmed).
*Blockers:* INFRA-004 (office count/list) for `RegOfficeCode` specifically; other value sets are unblocked.
```

# STORY REG-CFG-01 — Salesforce | Registration object model — fields, record types & validation rules

**Summary:** `Salesforce | REG-CFG-01 | Registration object model — fields, record types & validation rules`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Detail the field-, record-type- and validation-rule layer for the three shared non-PII process objects (extends REG-FND-10's scaffolding, Foundation epic). This is platform substrate: every persona epic (Employer, Employed-Person, Officer, Self-Employed/VC) reads/writes these objects through its own registration, review, sign-off, rejection and escalation stories.
*Layer / Team:* Salesforce.
*Depends on:* REG-FND-10 (Foundation epic, object scaffolding). Buildable in parallel with REG-CFG-02..06. **Consumed by:** REG-ER-08, REG-EE-07, REG-OFF-01..09, REG-SEVC-02/03 — those stories build persona-specific behavior on top of this shared model; they do not redefine it.
*Source — CONFIRMED against client's TDD Part 2 (Salesforce Object Model):* client's equivalent objects are PSS `IndividualApplication` / `Assessment` / `Document_Reference__c`; ours are the custom `Registration_Case__c` / `Duplicate_Flag__c` / `Verification_Item__c`. ⚠ Note the divergence: the client's confirmed design is PSS-first (Salesforce Public Sector Solutions standard objects, ADR-13) — our architecture instead uses custom objects. This story keeps our existing custom-object model and only adapts the client's field/validation-rule PATTERNS onto it; it does NOT switch us to PSS objects. Flag to the team if a PSS-alignment decision is wanted later (same class of decision as the React-vs-Experience-Cloud call already made).
*Acceptance Criteria:*
- Given `Registration_Case__c`, then it has one Record Type per persona (`REG_EmployedPerson`, `REG_Employer`, `REG_SelfEmployed`, `REG_VoluntaryContributor`) driving page layout and picklist value visibility.
- Given a case field, then every field is classified [OPEN] (non-PII) in its help text/description — no field may hold name/DOB/TIN/address/earnings (AD-20 invariant, enforced by code-review grep, not just convention).
- Given `Status__c` changes to an illegal next value (not in the CMT-driven transition table, REG-CFG-04), then a validation rule blocks the change with a clear error.
- Given `Verification_Item__c.Verified__c` is set true, then `VerifiedBy__c` must be populated (mirrors client's confirmed `VR_DOCREF_003`).
- Given `Duplicate_Flag__c.Resolved__c` is set true, then `ResolvedBy__c` must be populated (same pattern, applied to our object).
*Technical Context:*
- **`Registration_Case__c` (confirmed field set, extends REG-FND-10):** `Name` (auto-number), `Channel__c`, `RegType__c`, `Office__c`/territory, `Status__c`, `ODS_Ref__c` (opaque), `SLA_Due__c`, `Submitted_At__c`, `Approver__c`, `RejectionType__c`, `RejectionReasonCode__c`. **Record Types:** `REG_EmployedPerson` | `REG_Employer` | `REG_SelfEmployed` | `REG_VoluntaryContributor` — each drives which picklist values/fields the persona's React form and the officer console layout expose (client's confirmed pattern, TDD Part 2 §3.1, adapted).
- **`Verification_Item__c`:** `DocType__c` (picklist, values sourced from the Global Value Set in REG-CFG-05 / `REG_DocumentType__mdt` in REG-FND-05), `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque UUID, ExternalId+Unique, immutable after creation), `VerifiedBy__c` (Lookup User), `VerifiedAt__c`.
- **`Duplicate_Flag__c`:** `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c`.
- **Validation rules (adapted from client's confirmed `VR_*` pattern, TDD Part 2 §4):**
  - `VR_CASE_001_InvalidStatusTransition` — blocks any `Status__c` change not present in the CMT-driven allowed-next-status table (REG-CFG-04).
  - `VR_VERIF_001_VerifiedByRequired` — `ISCHANGED(Verified__c) && Verified__c && ISBLANK(VerifiedBy__c)` → error (matches client's `VR_DOCREF_003`).
  - `VR_DUPFLAG_001_ResolvedByRequired` — same pattern applied to `Duplicate_Flag__c.Resolved__c`/`ResolvedBy__c`.
  - `VR_MAYANREF_001_Immutable` — `MayanRef__c` cannot change once set (matches client's `VR_PTKN_001` immutability pattern, applied to the opaque DMS reference).
- **Trigger-handler pattern (client's confirmed standard, TDD Part 2 §5-6 — adopt project-wide):** every trigger file contains zero logic; it delegates to a `[Object]TriggerHandler` class implementing a shared `TriggerHandlerInterface` (`beforeInsert`/`beforeUpdate`/`afterInsert`/`afterUpdate`/`afterDelete`/`afterUndelete`); every handler uses a static recursion-prevention flag per transaction. Apply this to `Registration_CaseTrigger`.
- **Apex/naming conventions (client's confirmed binding standards, TDD Part 2 §2 — adopt project-wide, not just this story):** `REG_[Entity]__c` custom objects, `REG_[FieldName]__c` custom fields on PSS-style objects, `[Module]Svc` service classes (stateless, static methods, no DML/SOQL), `[Object]TriggerHandler`, `[Module]CalloutSvc` (the ONLY class permitted `Http.send()`), `[Module]Selector` (all SOQL, no DML), coded exceptions (`NIS-APX-nnn` format), no hardcoded thresholds — all configurable values come from CMTs (REG-CFG-04).
*Coverage (traceability):* AD-20 (no PII on Salesforce objects); FR-27 (rejection types); FR-08/13 (duplicate flag); NFR-06 (auditability).
*Blockers:* none for the object/field/VR layer itself; the exact Global Value Set contents depend on REG-CFG-05.
```

# PRD -- Submit & validate employer registration (P_ER_SUBMIT)

**Capability (Epic):** C_EMPLOYER_REG -- Employer registration & Employer-Number issuance · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — submit employer registration

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-02/REG-03/REG-BR-2 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 | 05_decision_log.md | 2d REG-02/REG-03/REG-07; 2f REG-EXP-060; §1 REG-PROC-6; 2a REG-BR-2 |

## Purpose

Extend the certified paper R400F1 flow (REG-PROC-2/6) to a full online registration transaction (REG-02), capturing the new Trade Name field (REG-EXP-060), verifying TIN and Business Registration electronically (REG-03 → BM-02), and uploading/flagging the required documents (REG-BR-2 / REG-07). Opens a registration case.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-ER2 | 2 | J-ER -- Register my business & get an Employer Number online (Employer) | user | Self-service portal | **Submit employer registration online** -- Employer completes the R400F1 R1 registration online (REG-02), with a new Trade Name field (REG-EXP-060); TIN and Business Registration/Incorporation certificate are verified electronically via the interoperability layer (REG-03 → BM-02) instead of attaching paper; required documents (REG-BR-2) are uploaded and verification-flagged (REG-07). |

## Process Steps

**Step 1: Verify TIN & Business Registration electronically**

- Actor: System
- System: interop
- Input: TIN, Business Registration number
- Output: Verified identifiers
- Rules:
  - (REG-03/BM-02, validation) Verify the TIN and Business Registration/Incorporation certificate electronically via the cross-cutting once-only interoperability layer (BM-02) at R400F1 submission, instead of attaching paper certificates. REG-03 is the registration-specific instantiation of BM-02 (folded, not a separate capability).

**Step 2: Upload & verification-flag required documents**

- Actor: Applicant
- System: core
- Input: Document scans
- Output: Verification-flagged documents
- Rules:
  - (REG-07, validation) Digital-upload-plus-verification-flag replaces the manual 'Y-flag' original-sighting practice, scored against an evidence standard (REG-07 / GPG45).

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Employer registration record (reg_employer) | CRU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical employer registration record folding the 6 legacy ER_* schemas (REG-DE-25..30: ER_MASTER 6 with REGNO*/NAME*/TRADE_NAME* composite indexes, ER_BASIC 38, ER_BASIC2 10, ER_OWNER 4, ER_TIN 2, ER_NOTES 4), image-verified. New Trade Name field (REG-EXP-060). Corresponds to cross-cutting canonical `employer` (BM-07) — Weaver resolves. mode=to-be. |
| Registration document & verification flag (reg_document) | CR | NIS target core domain services (registration) (core) | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |
| Registration application / case record (reg_case) | C | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-02 | policy | (process-level) | The self-service portal is extended from account-creation-only to completing the employer registration transaction online, so an Employer Registration Number can be requested and issued digitally rather than 100% on paper (REG-EXP-001/064). |
| REG-EXP-060 | validation | (process-level) | Add a 'Trade Name' field to the employer registration form (explicit change request, REG-EXP-060). |
| REG-BR-2 | validation | (process-level) | Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) form the administrative gate (REG-BR-2). |
| REG-03/BM-02 | validation | Verify TIN & Business Registration electronically | Verify the TIN and Business Registration/Incorporation certificate electronically via the cross-cutting once-only interoperability layer (BM-02) at R400F1 submission, instead of attaching paper certificates. REG-03 is the registration-specific instantiation of BM-02 (folded, not a separate capability). |
| REG-07 | validation | Upload & verification-flag required documents | Digital-upload-plus-verification-flag replaces the manual 'Y-flag' original-sighting practice, scored against an evidence standard (REG-07 / GPG45). |

## Acceptance Criteria

**AC-P_ER_SUBMIT-1** (ref REG-02, type: policy)
- GIVEN the submit & validate employer registration process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "The self-service portal is extended from account-creation-only to completing the employer registration transaction online, so an Employer Registration Number can be requested and issued digitally rather than 100% on paper (REG-EXP-001/064)."

**AC-P_ER_SUBMIT-2** (ref REG-EXP-060, type: validation)
- GIVEN the submit & validate employer registration process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Add a 'Trade Name' field to the employer registration form (explicit change request, REG-EXP-060)."

**AC-P_ER_SUBMIT-3** (ref REG-BR-2, type: validation)
- GIVEN the submit & validate employer registration process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) form the administrative gate (REG-BR-2)."

**AC-P_ER_SUBMIT-4** (ref REG-03/BM-02, type: validation, step: Verify TIN & Business Registration electronically)
- GIVEN the submit & validate employer registration process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Verify the TIN and Business Registration/Incorporation certificate electronically via the cross-cutting once-only interoperability layer (BM-02) at R400F1 submission, instead of attaching paper certificates. REG-03 is the registration-specific instantiation of BM-02 (folded, not a separate capability)."

**AC-P_ER_SUBMIT-5** (ref REG-07, type: validation, step: Upload & verification-flag required documents)
- GIVEN the submit & validate employer registration process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Digital-upload-plus-verification-flag replaces the manual 'Y-flag' original-sighting practice, scored against an evidence standard (REG-07 / GPG45)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

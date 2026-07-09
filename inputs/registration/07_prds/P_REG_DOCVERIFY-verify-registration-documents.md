# PRD -- Verify registration documents (P_REG_DOCVERIFY)

**Capability (Epic):** C_REG_DOCS -- Registration document verification & credentials · domain: Registration data & documents · reuse tier: core

**System of record / integration:** NIS target core domain services (registration) (CORE, type: core)

**Trigger:** User action — verify documents

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-BR-2/REG-07/REG-03 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-BR-2; new-from-standard REG-07/REG-03 (fold BM-02) | 05_decision_log.md | 2a REG-BR-2; 2d REG-07/REG-03; REG-EXP-054 |

## Purpose

Verify the required documents per registration type (REG-BR-2), replacing the manual 'Y-flag' original-sighting practice with a scored digital-upload-plus-verification-flag equivalent (REG-07 / GPG45) — photo ID treated as identity-only, birth certificate as name-verification. Third-party registry verification (TIN, Business Registration) reuses the interoperability layer (REG-03 → BM-02).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-OFF2 | 2 | J-OFF -- Review, approve & issue registration (Registration Officer / Inspector) | user | Office application | **Verify submitted documents** -- Officer verifies the required documents per registration type (REG-BR-2). The manual 'Y-flag' original-sighting practice is replaced by a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07); TIN and Business Registration are verified electronically via the interoperability layer (REG-03 → BM-02). |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Registration document & verification flag (reg_document) | CRU | NIS target core domain services (registration) (core) | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-BR-2 | validation | (process-level) | Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) are the certified administrative gate (REG-BR-2, triple-corroborated). |
| REG-07 | validation | (process-level) | Replace the manual 'Y-flag' original-sighting control with a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07 / GOV.UK GPG45); photo ID = identity-only, birth certificate = name-verification. Evidence tiers per document class need architect/SME scoping. |

## Acceptance Criteria

**AC-P_REG_DOCVERIFY-1** (ref REG-BR-2, type: validation)
- GIVEN the verify registration documents process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) are the certified administrative gate (REG-BR-2, triple-corroborated)."

**AC-P_REG_DOCVERIFY-2** (ref REG-07, type: validation)
- GIVEN the verify registration documents process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Replace the manual 'Y-flag' original-sighting control with a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07 / GOV.UK GPG45); photo ID = identity-only, birth certificate = name-verification. Evidence tiers per document class need architect/SME scoping."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

- Rule REG-07: Replace the manual 'Y-flag' original-sighting control with a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07 / GOV.UK GPG45); photo ID = identity-only, birth certificate = name-verification. Evidence tiers per document class need architect/SME scoping.

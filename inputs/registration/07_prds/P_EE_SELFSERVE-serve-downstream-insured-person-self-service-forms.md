# PRD -- Serve downstream insured-person self-service forms (P_EE_SELFSERVE)

**Capability (Epic):** C_EMPLOYEE_REG -- Employed-person registration & NIS-number issuance · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS self-service portal (REG-SYS-1, Drupal-style account module) (PORTAL, type: channel)

**Trigger:** User action — request downstream form

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-FRM-1/REG-FRM-2/REG-EXP-058 &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-FRM-1/REG-FRM-2; new-from-intent REG-02 (REG-EXP-058) | 05_decision_log.md | 2a REG-FRM-1/REG-FRM-2; 2d REG-02; REG-EXP-058 |

## Purpose

Place the downstream forms an insured person needs over time on the self-service portal — replacement card R400F13 (REG-FRM-1) and change of name/address R400F23A (REG-FRM-2) — as an extension of the existing portal (REG-02, REG-EXP-058).

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-EE3 | 3 | J-EE -- Register as an employed person & get my NIS number (Employed Person) | user | Self-service portal | **Access downstream self-service forms** -- Registered insured person self-serves the downstream forms they may need over time — replacement card R400F13 (REG-FRM-1) and change of name/address R400F23A (REG-FRM-2) — placed on the portal (REG-02, REG-EXP-058). |

## Process Steps

_This process carries no explicit step sub-nodes in the graph; its process-level description and rules (below) constitute the single unit of work._

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | RU | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| NIS Social Security Card / digital certificate (reg_credential) | R | NIS target core domain services (registration) (core) | The NIS Social Security Card (REG-FRM-5 / R400F6, existence-only) plus an optional digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Physical card field/layout is unsourced (G-1, defer — needs source). mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-FRM-1/REG-FRM-2/REG-EXP-058 | policy | (process-level) | R400F13 (replacement card) and R400F23A (change of name/address) are offered as self-service forms on the insured person's portal, understood as extending REG-SYS-1 rather than building a new channel (REG-EXP-058). |

## Acceptance Criteria

**AC-P_EE_SELFSERVE-1** (ref REG-FRM-1/REG-FRM-2/REG-EXP-058, type: policy)
- GIVEN the serve downstream insured-person self-service forms process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "R400F13 (replacement card) and R400F23A (change of name/address) are offered as self-service forms on the insured person's portal, understood as extending REG-SYS-1 rather than building a new channel (REG-EXP-058)."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

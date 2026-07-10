# Business Requirements Document -- Refunds & Appeals

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — refunds-appeals (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `refunds-appeals` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field, or of the architect's disposition text in `06_structure_proposal.md`. Where the source content itself references an open item -- an unresolved contradiction, a deferred rule, a dropped/re-tagged item, a gap held for a scoped re-run -- that is carried through verbatim as a flag for stakeholders. It is not a new finding added here, and nothing is filled in on the Projector's own initiative: an unresolved value stays unresolved, an excluded item stays absent.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content, GATE: APPROVED 2026-07-09, all 84 rows disposed; a 21-item auto-carry batch approved at a 25% sample; 63 item-by-item rows filled) and (b) a source `{file, locator}` (the certified as-is fact or sourced benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

**Standing scope note.** Per the standing engagement decision, the Projector produces the interactive map and this BRD only for this run. `07_backlog.md` and `07_prds/` are **not** generated for `refunds-appeals`.

## 1. Purpose & Title

The refunds-appeals to-be structure: how an insured person, employer, bereaved next-of-kin or aggrieved claimant obtains a refund of contributions, claims an Undrawn Benefit, or appeals a General Manager decision to the Appeal Tribunal -- with the certified as-is deadline/calculation/eligibility rules carried forward and the 22 approved enhancements composed as new capability.

## 2. Executive Summary

*(Reproduced from `06_tobe.json` `meta.lede`, verbatim.)*

A composed to-be graph for the refunds-appeals capability. Content is APPLIED from the human-approved decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09, all 84 rows disposed; 21-item auto-carry batch approved at a 25% sample; 63 item-by-item rows filled): the 21 `tier:auto` nodes are carried; 26 of the 29 `tier:review` as-is nodes are carried (12 preserving their NEEDS SME CERTIFICATION flag -- R-2, BR-1/2/3/4/5/10/11/14/15/16/18); the 22 approved enhancements (BE-1..BE-22) are added as `mode=enhancement` with dual provenance (as-is/gap citation + sourced benchmark). Composed as a to-be rule, NOT an as-is fact: INT-4 (dual-employer date-reconciliation) as new-from-intent entitlement logic tied to BR-2. Deliberately NOT built as rules -- represented as explicit, flagged open items, never guessed: **G-A** (the legislated but un-operationalised 5th refund category -- elderly-new-entrant refund -- carried as a **HIGH-PRIORITY / fatal-error-risk open gap** on the refund-category structure, distinct from the four built categories P-1..P-4 / BR-2..BR-5; defer -- needs SME AND needs source); **INT-6** (spousal exception to the $750,000 letter-of-administration threshold) as a flagged open question on BR-15, NOT built into the rule; **C-2** (CR-66 field count 9 vs 15) -- BR-6/F-3 built on D3's 9-field account but flagged not-confirmed-exhaustive, Weaver reconciliation pending. Not composed as fully-specified nodes: **F-4** (C-19(B) form) and **F-8** (Refund form.pdf) appear as known-gap placeholders (defer -- needs source), with F-4's dependent edges E-2/E-3 inheriting the deferral. **Excluded entirely: F-7** (NOTICE_OF_DISALLOWANCE_VC.pdf) -- dropped from refunds-appeals and re-tagged to registration at the registry level; it is **NOT built into this graph**. Every node's rule/content traces to a decision-log id and a source `{file, locator}` (dual provenance, `mode=to-be`) in each node's `prov` block. The STRUCTURE -- refund/UB/appeal journeys, touchpoint ordering, and where the shared intake/case/notification/records capabilities sit -- is the Composer's PROPOSAL, disposed at the architect gate (`06_structure_proposal.md`).

> **Editorial note (Projector, not part of the graph text above):** the architect gate has since recorded **`GATE: APPROVED (2026-07-09)`** on `06_structure_proposal.md`, disposing structural items S-0 through S-8 (all **A -- approve**, unchanged), which is why the Projector is running. The paragraph above is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

*(Reproduced from `06_tobe.json` `meta.takeaway`, verbatim, with paragraph breaks added for readability.)*

Refunds-appeals is modelled as **five journeys**: three claimant-facing life events -- **Apply for a refund of contributions** (four certified categories on one intake→verify→Finance→Records→notify spine), **Claim an Undrawn Benefit** (the bereavement/estate benefit whose form F-1 closes the `benefits.B-26` placeholder -- flagged for the Weaver), and **Lodge & escalate an appeal against a GM decision** (Notice of Appeal AT4 → Appeal Tribunal → Commissioner AC-1 → courts → CCJ) -- plus the internal **Conduct the Appeal Tribunal hearing & decide** journey and the shared internal **Process, verify, approve, notify & disburse** spine.

Certified as-is rules are carried as process rules (**12 flagged NEEDS SME CERTIFICATION**: the 5-yr refund deadline R-2/BR-1, the four refund-amount rules BR-2/3/4/5, non-entitlement BR-10, the 2-month appeal deadline BR-11, and the Undrawn Benefit entitlement/threshold/calc rules BR-14/15/16/18).

Load-bearing open items surfaced, not resolved: **G-A** -- the legislated elderly-new-entrant refund (cross-cutting BR-33 / Contributions Regs reg. 11) absent from this capability's operational docs, held as a **HIGH-PRIORITY fatal-error-risk gap**; **INT-6** spousal exception to BR-15; **C-2** CR-66 field count.

The 22 enhancements are woven in: end-to-end digital refund intake (BE-1), self-service CR-66/AT4/AC-1 (BE-2/9/10), a canonical forms register (BE-3), auto-generated refund and tribunal letters (BE-4/5), cross-employer date-reconciliation (BE-6, operationalising INT-4), elderly-entrant misuse flag (BE-7, contingent on G-A closure), risk-tiered spousal-relationship verification (BE-8), appeal auto-routing/tracking/status (BE-11/12/13), medical-referral capture (BE-14), panel-composition capture (BE-15), human-certified speech-to-text hearing capture (BE-16, stakeholder high priority), claim-transfer audit trail (BE-17), fixed appeal taxonomy + reporting (BE-18), DMS with retention (BE-19), OCR+human-cert of the four unreadable scans (BE-20), unified Keycloak identity (BE-21) and WCAG 2.2 AA (BE-22).

**Structural stance (S-0, `06_structure_proposal.md`, architect-approved).** Refunds-appeals is modelled as **three claimant-facing life-event journeys** (`J-REFUND`, `J-UB`, `J-APPEAL`) plus **two internal/adjudication journeys** (`J-TRIB` -- conduct the Appeal Tribunal hearing; `J-OFF` -- the shared process/verify/approve/notify/disburse spine). The three claimant journeys do **not** each re-model intake, case routing, correspondence or records -- those are **four shared-spine capabilities** (`C_INTAKE`, `C_CASE`, `C_NOTIFY`, `C_RECORDS`) they invoke, mirroring the benefits slice's shared-spine pattern.

## 4. Capability Portfolio (Epics)

Seven capabilities organize the refunds-appeals line of business into three domains.

### 4.1 Refund / appeal line of business

| ID | Capability | Reuse tier | Description | Trace |
|---|---|---|---|---|
| C_REFUND | Refund of contributions adjudication | core | Determine and pay refunds of contributions under Cap. 36:01 (R-1) and Reg. 5(4) (R-2). Carries the **four certified operational categories** -- Cat.1 dual-employer overlap (P-1/BR-2), Cat.2 over-60 (P-2/BR-3), Cat.3 secondary/part-time employer share (P-3/BR-4), Cat.4 over-60 employer differential (P-4/BR-5) -- the 5-year deadline (BR-1), evidence gate (BR-7), CR-66 field set (BR-6/F-3, C-2 flagged), and non-entitlement determination (P-5/BR-10). INT-4 is composed as a new-from-intent entitlement-logic rule on BR-2. C-1 is resolved: the count is FOUR (the "two categories" text was a D3 drafting error). **G-A -- the legislated elderly-new-entrant refund (5th basis) -- is a HIGH-PRIORITY open gap, NOT built as a rule.** | R-1/R-2/P-1..P-5/BR-1..BR-7/BR-10/F-3/INT-4/G-A |
| C_UB | Undrawn Benefit adjudication | core | Determine and pay the Undrawn Benefit (B-1) -- the balance owed on a deceased insured person's account -- via Form B700F1 UB R0 (F-1). Carries the definition (BR-13), entitlement (BR-14), documentary requirement incl. the $750,000 letter-of-administration threshold (BR-15), calculation convention 26 days/mo, 6 days/wk (BR-16), GM approval + Benefits recording (BR-17), and the Old-Age-Grant example generalisation (BR-18, inferred). **INT-6 (spousal exception to the threshold) is NOT built** -- open, defer -- needs SME. **F-1/B-1 close `benefits.B-26` -- flagged for the Weaver's cross-capability resolution.** | B-1/BR-13..BR-18/F-1/P-7/INT-6 |
| C_APPEAL | Appeal lodgement, Tribunal hearing & escalation | core | Handle appeals against General Manager decisions (P-6) via the Notice of Appeal AT4 (F-2/BR-12) within the 2-month deadline (BR-11), the Appeal Tribunal (A-13, existence-only here -- Weaver resolves the canonical Tribunal), the AC-1 second-tier appeal and the statutory escalation chain to the courts/CCJ. Adds online AT4/AC-1 (BE-9/10), auto-routing (BE-11), tracked workflows (BE-12), appellant status (BE-13), medical-referral capture (BE-14), panel composition (BE-15), human-certified hearing capture (BE-16), fixed taxonomy + reporting (BE-18) and claim-transfer audit trail (BE-17). The as-is Tribunal decision format is a known gap (G-D7). | P-6/BR-11/BR-12/F-2/A-13/BE-9..18/G-D7 |

### 4.2 Shared refund/appeal spine

| ID | Capability | Reuse tier | Description | Trace |
|---|---|---|---|---|
| C_INTAKE | Digital intake, self-service forms & identity | core | The shared digital-first intake channel invoked by refund, Undrawn Benefit and appeal claims: online submission (BE-1), self-service CR-66 (BE-2), online AT4 with auto-generated reference (BE-9) and published AC-1 (BE-10), applicant/appellant authentication via the unified Guyana-wide Keycloak identity (BE-21, never a bespoke NIS login -- standing engagement decision), and WCAG 2.2 AA accessibility (BE-22) for a claimant base skewing over-60 / bereaved / appellant. Paper/in-person intake at the Compliance Section is retained. | BE-1/BE-2/BE-9/BE-10/BE-21/BE-22/F-1/F-2/F-3 |
| C_CASE | Case management, routing, status & reporting | core | Route each refund/UB/appeal case through the certified memo routing chain and signature order (BR-8), with system-tracked short-term (BE-11) and long-term (BE-12) appeal workflows, appellant/applicant self-service status (BE-13), fixed appeal-category taxonomy at intake with auto monthly reporting (BE-18), and a full audit trail on any claim transfer between benefit types following a Tribunal decision (BE-17). Replaces the manual, untracked routing NIS runs today. | BR-8/BE-11/BE-12/BE-13/BE-17/BE-18 |
| C_NOTIFY | Notification & correspondence generation | core | Generate and dispatch the refund entitlement letter (BR-9/F-5), the non-entitlement letter citing Reg. 5(4) (P-5/BR-10/F-6), the Undrawn Benefit decision notice and the Appeal Tribunal outcome letter (BE-5) -- auto-generated from templates and sent by e-mail as the primary channel (BE-4), capturing the applicant's e-mail at intake, replacing today's manual preparation and posting/collection. | BR-9/F-5/F-6/P-5/BR-10/BE-4/BE-5 |

### 4.3 Refund/appeal data & governance

| ID | Capability | Reuse tier | Description | Trace |
|---|---|---|---|---|
| C_RECORDS | Records, document management, retention & forms register | core | Govern the capability's documents and forms: a single canonical, versioned digital forms register for refund/appeal instruments (BE-3 -- structural fix for the F-8 duplication and the class of problem C-2 represents, though it does NOT resolve C-2's field count); a Document Management System with rule-based retention incl. 1970s-80s records and the 5→7-year appeal-record retention move (BE-19); and an OCR-plus-human-certification pipeline for the four unreadable scans D7/D8/D9/D10 (BE-20), turning the standing extraction gaps into scoped remediation. **Note: F-7 (D9) is NOT a refunds-appeals artifact -- dropped and re-tagged to registration at the registry level.** | BE-3/BE-19/BE-20/BE-17 |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| applicant | Insured Person / Refund Applicant | External · Refund claimant | Recover contributions I (or my employer) over-paid -- dual-employer overlap, post-60 deductions, secondary/part-time employer share -- without carrying paper between the Compliance office and Finance, and see where my refund stands | Yes |
| employer | Employer (Principal / Secondary) | External · Refund payee (employer-share) | Receive the employer-share refund I am owed (Cat.3 secondary/part-time; Cat.4 over-60 differential) with the entitlement verified against the contribution schedule rather than a manual reconciliation | Yes |
| ubclaimant | Undrawn Benefit Claimant (Next-of-kin / Personal Rep) | External · Claimant (death-triggered) | Claim the Undrawn Benefit owed on a deceased insured person's account -- as the person who bore the funeral cost, or as personal representative / administrator / legatee / creditor -- without a $750,000 letter of administration where my relationship is already verifiable | Yes |
| appellant | Appellant / Representative | External · Appellant | Appeal a General Manager decision to the Appeal Tribunal (and escalate to the Commissioner / courts if needed) within the deadline, submit the Notice of Appeal online, and track where my appeal has reached | Yes |
| tribunal | Appeal Tribunal | External · Independent statutory adjudicator | Hear and decide appeals against General Manager decisions, sitting with the correct rotating panel, capturing the hearing accurately, and issuing a recorded decision -- independently of NIS management | Yes |
| nisofficer | NIS Processing & Approval Hierarchy | Internal · Verification, approval & disbursement | Verify refund/UB eligibility and evidence, route each case through the Compliance → Finance → Records chain in the correct signature order, obtain GM approval, authorize payment, and generate the required correspondence | No |

**Note on persona choices (S-1, architect-approved).** Four external personas are split (Refund Applicant A-1, Employer A-2 as a distinct payee for Cat.3/Cat.4, Undrawn Benefit Claimant A-14/B-1, Appellant A-12) because each initiates a genuinely different instrument. **The Appeal Tribunal (A-13) is its own persona**, not folded into the internal hierarchy, because it is an *independent statutory adjudicator* deciding appeals *against* the GM -- folding it into `nisofficer` would misrepresent its independence. The internal hierarchy (GM A-3, Compliance Section A-4, Inspector A-5, Senior/Chief Inspector A-6/A-7, Head Clerk A-8, Clerical Officer A-9, Head Office Manager A-10, Finance Controller A-11) is collapsed into **one** `nisofficer` persona, roles preserved as step actors / rule text -- the same precedent as benefits' single `benefitsofficer` and registration's `regofficer`. The GM's approval authority (BR-17) stays an explicit rule, not lost to the fold.

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Trace |
|---|---|---|---|---|
| J-REFUND | applicant | Apply for a refund of contributions | A refund-of-contributions application (CR-66) submitted, the entitlement determined against one of the four certified categories (or refused with the Reg. 5(4) 5-year window cited), and the refund paid to the correct payee -- with the legislated-but-un-operationalised 5th (elderly-new-entrant) basis held as a **HIGH-PRIORITY open gap, never silently refused** | P-1..P-5; R-2/BR-1..BR-7/BR-10; F-3; INT-4; G-A; BE-1/2/3/4/6/7 |
| J-UB | ubclaimant | Claim an Undrawn Benefit | An Undrawn Benefit claim (Form B700F1 UB R0) submitted by the entitled payee, entitlement and documentary requirements applied, benefit calculated on the 26-day/6-day convention, GM-approved and paid -- with the **spousal exception to the $750,000 threshold held as an open question, not built** | P-7; B-1; BR-13..BR-18; F-1; INT-6; BE-8 |
| J-APPEAL | appellant | Lodge & escalate an appeal against a GM decision | A Notice of Appeal (AT4) lodged within the 2-month statutory deadline, routed to the Appeal Tribunal, and where needed escalated (AC-1 to the Commissioner → Supreme Court → Court of Appeal → CCJ) as a single tracked case, with the appellant able to see the stage reached | P-6; BR-11/BR-12; F-2; A-13; BE-9/10/11/12/13/17/18 |
| J-TRIB | tribunal | Conduct the Appeal Tribunal hearing & decide | The Tribunal convenes with the correct rotating panel, hears the appeal (physical/virtual) with a human-certified transcript, records the decision and any medical-appeal referral outcome, and classifies the case for reporting | A-13; BR-12; BE-14/15/16/18; G-D7 |
| J-OFF | nisofficer | Process, verify, approve, notify & disburse | Each refund / Undrawn Benefit / appeal case worked through the certified routing chain in the correct signature order, eligibility and evidence verified (incl. cross-employer date reconciliation), GM-approved, paid by Finance, adjusted in Records, and the required correspondence generated and dispatched | BR-8/BR-9; F-5/F-6; BR-17; P-5/BR-10; BE-4/5/6/17 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`). Per the architect's approval, the touchpoint orderings within each journey (S-3) are **Composer inferences** -- the certified as-is is paper-and-in-person and states no digital sequence -- carried as such, not asserted as fact.

## 7. Touchpoints by Journey

| Journey | Seq | Touchpoint | Channel | Notes |
|---|---|---|---|---|
| J-REFUND | 1 | Sign in & start a refund application (CR-66) (T-REF1) | Self-service portal | Keycloak auth (BE-21); CR-66 published as a validated self-service form (BE-2); paper/in-person intake retained |
| J-REFUND | 2 | Submit application, evidence & run entitlement check (T-REF2) | Self-service portal | Category determination across the four certified categories; INT-4/BE-6 cross-employer date reconciliation before a Cat.1 grant; **G-A surfaced as a HIGH-PRIORITY open gap on this touchpoint -- a claimant asserting the 5th basis must be escalated, never silently refused** |
| J-REFUND | 3 | Track refund status (T-REF3) | Self-service portal | BE-1 digital processing + BE-13 status pattern -- the claimant-visible half of the lifecycle the certified as-is has no node for |
| J-REFUND | 4 | Refund decision & payment notification (T-REF4) | Email + letter | Entitlement letter (BR-9/F-5) or non-entitlement letter citing Reg. 5(4) (P-5/BR-10/F-6), auto-generated (BE-4) |
| J-UB | 1 | Start an Undrawn Benefit claim (B700F1) (T-UB1) | Self-service portal | F-1 closes the benefits capability's B-26 placeholder -- cross-linked for the Weaver, not merged |
| J-UB | 2 | Submit Undrawn Benefit documents & evidence (T-UB2) | Self-service portal | Funeral-cost proof (BR-14) and, above $750,000, letter of administration (BR-15) -- both NEEDS SME CERTIFICATION; BE-8 risk-tiered pattern only; **the spousal EXCEPTION (INT-6) is UNRESOLVED and NOT built** |
| J-UB | 3 | Undrawn Benefit decision & payment notification (T-UB3) | Email + letter | 26-days/month, 6-days/week convention (BR-16); GM approval (BR-17); auto notification (BE-4) |
| J-APPEAL | 1 | Lodge a Notice of Appeal (AT4) within 2 months (T-AP1) | Self-service portal | AT4/F-2 online (BE-9) within the 2-month deadline (BR-11, NEEDS SME CERTIFICATION); Keycloak (BE-21); WCAG (BE-22) |
| J-APPEAL | 2 | Escalate (AC-1 → courts) & track the escalation path (T-AP2) | Self-service portal | AC-1 published online (BE-10); auto-routing (BE-11); long-term tracked workflow (BE-12) |
| J-APPEAL | 3 | Self-service appeal status lookup (T-AP3) | Self-service portal | BE-13, addressing the total absence of public appeal-process detail today (EXT-4) |
| J-APPEAL | 4 | Tribunal outcome notification (T-AP4) | Email + letter | Auto-generated outcome letter (BE-5) -- no digital template exists today (INT-14) |
| J-TRIB | 1 | Convene hearing & record panel composition (T-TR1) | Office / hearing | Rotating NIS-side panel captured as structured case metadata (BE-15) |
| J-TRIB | 2 | Conduct hearing with human-certified speech-to-text capture (T-TR2) | Office / hearing | BE-16, stakeholder-flagged HIGH PRIORITY (INT-12), replacing handwritten note-taking |
| J-TRIB | 3 | Record decision, medical referral & classify (T-TR3) | Case management | Fixed appeal taxonomy (BE-18); medical-referral outcomes (BE-14); **decision format itself is a known gap (G-D7, D7 unreadable) -- record structure proposed, not asserted** |
| J-OFF | 1 | Work case queue & route through the signature chain (T-OF1) | Office application | BR-8 memo routing chain, now with case-management visibility (BE-1) and audit trail (BE-17) |
| J-OFF | 2 | Verify eligibility, evidence & reconcile employer dates (T-OF2) | Office application | BR-7/R-2/BR-1 evidence + deadline check; INT-4/BE-6 dual-employer reconciliation; BE-7 misuse flag **contingent on G-A closure** |
| J-OFF | 3 | Approve (GM), authorize payment & adjust Records (T-OF3) | Office application | GM approval (A-3); Finance authorization (A-11); Records adjustment; UB payment follows GM approval (BR-17) |
| J-OF | 4 | Generate & dispatch correspondence (T-OF4) | Office application | Refund/non-entitlement/tribunal-outcome letters auto-generated and dispatched (BE-4/BE-5) |

## 8. Systems Landscape

| ID | System | Type | Notes |
|---|---|---|---|
| portal | NIS refunds-appeals self-service portal (BE-1/BE-2/BE-9/BE-10 digital intake -- enhancement) | channel | -- |
| officeapp | NIS Compliance Section / local-office in-person intake (as-is paper intake) | channel | Retained alongside the digital channel |
| core | NIS target refunds-appeals core domain services | core | -- |
| casemgmt | Refund/appeal case management, routing, status & reporting (BE-11/12/13/18) + Tribunal hearing record | core | -- |
| notify | Notification hub (email/SMS/letter) -- refund, UB & tribunal-outcome correspondence (BE-4/BE-5, GOV.UK Notify pattern) | core | -- |
| rulesengine | Entitlement / date-reconciliation rules engine (INT-4/BE-6 cross-employer matching; BE-7 misuse flag) | core | Candidate reuse of a shared rules engine, **resolved by the Weaver** |
| payments | Finance refund / Undrawn Benefit payment gateway (cheque & EFT) | core | -- |
| interop | Interoperability / data-exchange layer (contribution ledger; civil registry for BE-8 spousal verification; medical register) | external | -- |
| dms | Document management system, retention & canonical forms register (BE-3/BE-19/BE-20) | core | -- |
| authgw | Unified Guyana Keycloak identity & staff access (BE-21) | external | Reuse of the Guyana-wide identity, not a bespoke NIS login |
| legacy | NIS legacy / NIMS records (as-is system of record for refunds/appeals/UB) | legacy | -- |
| mdm | Master data -- insured-person / employer registry (NIS number) | external | Cross-capability boundary, **resolved by the Weaver** |

## 9. Data Entities & Mastering Strategy

### 9.1 Entities & mastering

| ID | Entity | Master system | Description |
|---|---|---|---|
| ra_refund_claim | Refund of contributions application (CR-66) | casemgmt | A refund-of-contributions application and its determination across the four certified categories (P-1..P-4/BR-2..BR-5). Carries the CR-66 field set (BR-6/F-3) whose count is **NOT confirmed exhaustive (C-2, Weaver reconciliation pending)**. mode=to-be. |
| ra_ub_claim | Undrawn Benefit claim (B700F1 UB R0) | casemgmt | An Undrawn Benefit claim (F-1/B-1) and its determination (BR-13..BR-18). **Closes the benefits capability's B-26 placeholder -- flagged for the Weaver's cross-capability resolution by official code.** mode=to-be. |
| ra_appeal | Appeal case (Notice of Appeal AT4) | casemgmt | An appeal against a GM decision (P-6/F-2), its 2-month deadline (BR-11), escalation stages (Tribunal → Commissioner AC-1 → courts → CCJ, BE-10) and classification (BE-18). mode=to-be. |
| ra_person | Insured person / applicant / claimant reference | mdm | Reference to the insured person/applicant/claimant (A-1). **Cross-capability boundary** -- corresponds to the cross-cutting/registration canonical insured person; the Weaver resolves the shared entity by official code (NIS number). NOT resolved here. mode=to-be. |
| ra_employer | Employer reference (principal / secondary) | mdm | Reference to an employer (A-2) -- the payee for Cat.3/Cat.4 employer-share refunds and one of the two employers reconciled in the INT-4/BE-6 dual-employer date check. **Cross-capability boundary** -- the Weaver resolves the canonical Employer by official code. mode=to-be. |
| ra_contribution | Contribution / wage-schedule reference | interop | Reference to the contribution schedule/wage history the refund entitlement is computed against. **Belongs to the contributions slice -- a cross-capability boundary the Weaver resolves; NOT owned here.** mode=to-be. |
| ra_refund_payment | Refund / Undrawn Benefit payment | payments | The refund payment (to insured person or employer per category payee rule) or Undrawn Benefit payment, authorized by the Finance Controller (A-11) after GM approval (BR-17). mode=to-be. |
| ra_correspondence | Generated correspondence (refund / non-refund / tribunal letters) | notify | Auto-generated letters: refund entitlement (BR-9/F-5), non-entitlement citing Reg. 5(4) (P-5/BR-10/F-6), UB decision notice, and Appeal Tribunal outcome (BE-5) -- dispatched by email primary (BE-4). mode=to-be. |
| ra_document | Evidence & scanned records | dms | Documentary evidence and records: refund evidence (payslip/job letter, BR-7), UB letter of administration ($750,000, BR-15), medical-appeal referral records (BE-14), and the four unreadable scans (D7/D8/D9/D10) routed through OCR+human-certification (BE-20). mode=to-be. |
| ra_tribunal_decision | Appeal Tribunal decision record | casemgmt | The recorded Appeal Tribunal decision, panel composition (BE-15), human-certified hearing transcript (BE-16) and outcome. **The as-is decision FORMAT is a known gap (G-D7, D7 unreadable) -- the record structure is proposed, not asserted.** mode=to-be. |
| ra_form_register | Canonical forms register | dms | The single canonical, versioned digital forms register for refund/appeal instruments (BE-3). Prevents the F-8 duplication class of problem -- does **NOT** resolve C-2's field count (Weaver). mode=to-be. |
| ra_parameter | Governed rule parameters (deadlines, thresholds, rates) | rulesengine | Versioned/effective-dated rule parameters read by the entitlement engine, never hard-coded: the 5-yr Reg. 5(4) refund deadline (R-2/BR-1), the 2-month appeal deadline (BR-11), the 5.6%/8.4%/1.5% refund rates (BR-2..BR-5), the $750,000 letter-of-administration threshold (BR-15) and the 26/6-day UB convention (BR-16). **Holds the G-A 5th refund basis and the INT-6 spousal exception as EXPLICIT OPEN parameters pending SME -- never guessed.** mode=to-be. |

### 9.2 Cross-capability boundaries (carried forward to the Weaver)

Three entities are explicitly flagged in the graph as boundaries this capability does **not** resolve on its own:

| Entity | Boundary | What refunds-appeals carries; what is deferred |
|---|---|---|
| ra_person | Insured person / applicant / claimant reference | Carried as a reference to A-1 (§1 batch). Corresponds to the cross-cutting/registration canonical `insured` person -- resolved against the shared entity **by official code (NIS number)** only when the **Weaver** stitches the master graph. |
| ra_employer | Employer reference (principal / secondary) | Carried as a reference to A-2, feeding the INT-4/BE-6 dual-employer date reconciliation. **Cross-capability boundary** -- the Weaver resolves the canonical Employer by official code. |
| ra_contribution | Contribution / wage-schedule reference | Carried as the basis for BR-2..BR-5 category calculations. **Belongs to the contributions slice** -- explicitly not owned within refunds-appeals; carried forward for the Weaver. |

### 9.3 The Undrawn Benefit → `benefits.B-26` cross-link (careful-citation call, S-8)

**`B-1`/`F-1`/`ra_ub_claim` are built as full refunds-appeals to-be nodes AND flagged for the Weaver to cross-link `benefits.B-26`**, with explicit citation to D1 (full form transcribed) + D6. F-1's structure was fully transcribed in this capability and **closes the benefits capability's B-26 placeholder** -- a downstream capability (`benefits`) depends on this content being correct, so the citation is made load-bearing and the Weaver cross-link is explicit, **not merged**. Per the architect's disposition (S-8b), the eligibility/threshold/calculation rules underneath it (BR-14/15/16/18) **stay NEEDS SME CERTIFICATION** in this capability regardless of the benefits dependency -- the benefits slice may rely on the *structure* (F-1), but the *rules* remain SME-gated here, not assumed settled by virtue of another capability needing them.

**Action for the Weaver:** when stitching the master graph, resolve `refunds-appeals.ra_ub_claim` / `B-1` / `F-1` against `benefits.B-26` (Undrawn Benefit, currently a `defer -- needs source` placeholder in the benefits BRD, §11.4) as the same canonical entity by official code -- do not treat them as independently-modelled duplicates.

## 10. Refunds-Appeals Business Rule Themes

The graph carries typed rules across the eight processes, spanning `eligibility`, `calculation`, and `policy` types. The most load-bearing groupings:

- **Refund eligibility/calculation (P_REFUND_CLAIM, C_REFUND):** R-2/BR-1 (5-year deadline), BR-2/3/4/5 (the four category calculations), BR-10/P-5 (non-entitlement), BR-6/F-3 (CR-66 field set, C-2 flagged), INT-4 (dual-employer date reconciliation, new-from-intent), and **G-A** (open, not built).
- **Undrawn Benefit eligibility/calculation (P_UB_CLAIM, C_UB):** BR-13 (definition), BR-14 (entitlement), BR-15 ($750,000 threshold, INT-6 spousal exception open), BR-16 (26/6-day convention), BR-17 (GM approval), BR-18 (Old-Age-Grant generalisation, inferred).
- **Appeal eligibility/policy (P_APPEAL/P_TRIBUNAL, C_APPEAL):** P-6 (statutory appeal), BR-11 (2-month deadline), BR-12/F-2 (AT4 content spec), A-13 (Tribunal existence-only), plus BE-9..18 policy enhancements and G-D7 (open, decision-format gap).
- **Shared-spine policy (C_INTAKE/C_CASE/C_NOTIFY/C_RECORDS):** BR-8 (routing/signature chain), BR-9/F-5/F-6 (correspondence content), BE-1/2/3/4/5/9/10/11/12/13/17/18/19/20/21/22.

**NEEDS SME CERTIFICATION.** **12 distinct certified rules** are flagged and carried forward, each with `cert: "NEEDS SME CERTIFICATION"` and a `[NEEDS SME CERTIFICATION]` text prefix; none treated as production-final:

| Ref | Rule |
|---|---|
| R-2 / BR-1 | Refund deadline -- 5-year window per Regulation 5(4) (consolidated as one rule) |
| BR-2 | Cat.1 refund = entire 5.6% employee-share for dual-employer overlap |
| BR-3 | Cat.2 refund = entire 5.6% employee-share for post-60 deductions |
| BR-4 | Cat.3 refund = entire 8.4% employer-share (secondary/part-time employer) |
| BR-5 | Cat.4 refund = 8.4%−1.5% differential, employer-payee |
| BR-10 | Non-entitlement determination for out-of-window applications |
| BR-11 | Appeal filing deadline -- 2 months after the GM decision |
| BR-14 | Undrawn Benefit entitlement (funeral-cost payer / personal representative) |
| BR-15 | Undrawn Benefit documentary requirement -- $750,000 letter-of-administration threshold |
| BR-16 | Undrawn Benefit calculation convention -- 26 days/month, 6 days/week |
| BR-18 | Undrawn Benefit -- Old Age Grant generalisation (inferred, SME to confirm or downgrade to example-only) |

(BR-1 and R-2 are one consolidated rule ID pair, matching the graph's own `meta.takeaway` count of 12 distinct certified rules across R-2/BR-1/2/3/4/5/10/11/14/15/16/18.)

## 11. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System |
|---|---|---|---|---|
| P_REFUND_CLAIM | Apply for & determine a refund of contributions | C_REFUND | journey | core |
| P_UB_CLAIM | Claim & determine an Undrawn Benefit | C_UB | journey | core |
| P_APPEAL | Lodge & route an appeal against a GM decision | C_APPEAL | journey | core |
| P_TRIBUNAL | Conduct the Appeal Tribunal hearing & record the decision | C_APPEAL | journey | casemgmt |
| P_INTAKE | Digital self-service intake & identity | C_INTAKE | journey | portal |
| P_ROUTING | Case management, routing, status & reporting | C_CASE | journey | casemgmt |
| P_NOTIFY | Generate & dispatch correspondence | C_NOTIFY | journey | notify |
| P_RECORDS | Records, document management, retention & forms register | C_RECORDS | independent | dms |

Per standing scope, this projection produces the interactive map and this BRD only -- no PRDs or backlog are generated for `refunds-appeals`. Full per-process rule text, step detail and provenance are rendered in the interactive map (`07_map.html`) and are fully present in `06_tobe.json`.

## 12. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open/dropped items **already asserted inside the to-be graph's own node text** (the `06_tobe.json` `deferred` block, individual `rule.open` properties, and node `desc` fields) or in the architect's disposition notes on `06_structure_proposal.md`. Resolution is upstream (a scoped Excavator/Auditor re-run, a Compliance SME interview, or Weaver reconciliation) -- never a Projector patch. Nothing below is resolved, guessed, or filled in by this BRD.

### 12.1 G-A -- HIGH-PRIORITY, fatal-error-risk open gap (lead item)

| Field | Value |
|---|---|
| ID | **G-A** |
| Priority | **HIGH -- fatal-error risk** |
| Disposition | **defer -- needs SME AND defer -- needs source** |
| Item | Legislated elderly-new-entrant refund (5th refund basis) NOT operationalised in this capability's docs |
| Detail | The Contributions Regulations reg. 11 (cross-cutting BR-33, GATE-APPROVED) grants a refund basis -- an insured person who reaches age 60 within one year of first becoming insured; contributions paid between 59 and 60 refunded when the 50-contribution old-age-grant threshold is not met -- that is **ABSENT** from D3's four operational categories (P-1..P-4/BR-2..BR-5). Per the pipeline's own guardrail, *"a missing eligibility rule is the fatal error"*: a claimant with a valid statutory entitlement could be turned away. |
| How it is represented | An explicit `open`-flagged **NON-BUILT** rule inside `P_REFUND_CLAIM`, structurally **distinct from the four built category rules** (BR-2..BR-5) -- not a variant of them, not merged into them. Also the **first entry** in the JSON `deferred` block and called out in `meta.lede`/`meta.takeaway`, on capability `C_REFUND`, and on touchpoints T-REF2 and T-OF2. **NO rule or value is asserted anywhere** -- the graph shows the gap exists; it does not guess at a threshold, form, or window. |
| Operational consequence built around it | A claimant asserting the 5th basis must be **escalated, never auto-refused** (explicit instruction on `P_REFUND_CLAIM`/T-REF2). BE-7 (an automated misuse risk-flag for elderly-new-entrant cases) is **downstream of G-A's closure, not a substitute for building the rule** -- BE-7 presumes the refund basis is operationalised first. |
| Re-enters at | Librarian/Excavator scoped re-run (INT-19, Session 17 MoM, is the lead corroboration but does **not** close the gap -- no field-level rule, no application window, no form) + a Compliance SME interview; then the Arbiter. |

**This is the single highest-priority open item in this capability** -- distinct in kind from the routine SME-certification flags (§10) and from the other deferred items below, because it is a *possibly-missing statutory entitlement*, not a value pending confirmation on an otherwise-built rule.

### 12.2 F-7 -- excluded entirely, not built, re-tagged to registration

| Field | Value |
|---|---|
| ID | **F-7** |
| Priority | excluded |
| Disposition | **drop + re-tag to registration** |
| Item | Notice of Disallowance (Voluntary Contributor) -- `NOTICE_OF_DISALLOWANCE_VC.pdf` (D9) |
| Detail | MIS-SCOPED: three independent pointers (VC filename; sibling copy under Registration/Voluntary Contributor Requirements/ alongside FORM_R400F1_VC_R0; explicit reference in "Voluntray contributor onboarding.docx") put this in **registration** (VC onboarding), **not** refunds-appeals. |
| How it is represented | **F-7 is absent from this graph entirely -- not a node, not an edge, not a touchpoint, not a rule reference.** It appears only as an `excluded` entry in the `deferred` block and in the `C_RECORDS` capability description's registry note. It is **not** referenced anywhere in this BRD as if it were built, processed, or partially modelled in refunds-appeals. |
| Re-enters at | Librarian/Weaver registry re-tag to registration -- capabilities do not reach into each other; content still unreadable (also defer -- needs source for OCR once re-homed). |

### 12.3 Other unresolved open items carried in the graph

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| INT-6 | Spousal exception to the $750,000 letter-of-administration threshold (Undrawn Benefit) | defer -- needs SME | Flagged open question on BR-15 (`P_UB_CLAIM`/`C_UB`); **NOT built into the rule** -- BR-15 states the threshold with no exception. BE-8 benchmarks the risk-tiered pattern only, not the specific carve-out. | SME certifying BR-15 -- confirm whether it is current operative rule (re-enters as as-is) or a to-be enhancement |
| C-2 | CR-66 field count 9 (D3/F-3/BR-6) vs 15 (cross-cutting FRM-45); code format `C100F66CR RO` vs `C100F66 CR R0` | defer -- needs source, then Weaver | BR-6/F-3 built on D3's 9-field account but flagged **not-confirmed-exhaustive**; standalone CR-66 not located (G-CR66). Cross-capability reconciliation is the **Weaver's** job by official code -- **not merged here**. | Excavator re-run (G-CR66), then Weaver reconciliation vs FRM-45 |
| F-4 | C-19(B) Over/Under/Non-Payment Form | defer -- needs source | Fields never transcribed; D3 says "(see attached specimen)" but no specimen delivered; plausible match is unreadable D8. Represented as a known-gap placeholder, **not** a fully-specified form. Its 2 dependent edges inherit the deferral: **E-2** (P-1 --requiresForm--> F-4) and **E-3** (A-5 --completes--> F-4). | Excavator re-run once D8/specimen OCR'd (with G-D8) |
| F-8 | Refund form (generic, unconfirmed) -- `Refund form.pdf` (D10) | defer -- needs source | 5 filename matches with differing modified timestamps and no exposed size -- sameness **NOT confirmable** from metadata; all copies unreadable scans. Represented as a placeholder; **do not assert identity** with the cross-cutting/benefits copies. BE-3 (forms register) prevents recurrence but does not resolve this. | Excavator re-run: OCR refunds-appeals copy first, then confirm/deny identity |
| G-D7 | Report on decision of Appeal Tribunal.pdf unreadable (scanned, no text layer) | defer -- needs source | Only capability-native source that would attest the Tribunal's actual decision format; keeps A-13 existence-only and the `P_TRIBUNAL` decision-record structure a proposal, not a fact. | IT/OCR follow-up (BE-20), then Excavator re-run |
| G-D8 | Template of statement for missing or underpaid contributions.pdf unreadable | defer -- needs source | Plausible specimen for the C-19(B) form (F-4). If confirmed, upgrades F-4 from described-only to transcribed. | OCR follow-up (BE-20), then re-run to close F-4 + E-2/E-3 |
| G-CR66 | Standalone CR-66 (C100F66CR R0) form/template not located | defer -- needs source | The form's own layout was never located; only D3's a-i prose exists. Feeds Contradiction C-2. | Locate/OCR standalone CR-66, then Weaver reconciles 9 vs 15 field count vs FRM-45 |
| G-C19B | C-19(B) over/under/non-payment form specimen not located | defer -- needs source | Field-by-field layout is a gap; D3 references a specimen never delivered. Same closure as F-4/G-D8. | Excavator re-run together with F-4 |

### 12.4 Cross-capability items not resolved here

- **`ra_person`, `ra_employer`, `ra_contribution`** (§9.2) -- all three explicitly carried forward for the **Weaver** rather than settled within `refunds-appeals`.
- **The Undrawn Benefit → `benefits.B-26` cross-link** (§9.3) -- built here, cross-linked for the Weaver, not merged.
- **A-13 (Appeal Tribunal)** -- carried existence-only in this capability (D7 unreadable); the Weaver resolves the one canonical Appeal Tribunal by official code, corroborated (not merged) by cross-cutting ACT-20/BR-47.

## 13. Structural Choices Disposed at the Architect Gate

Every structural choice in `06_structure_proposal.md` (S-0 through S-8) was disposed **A -- approve, unchanged** on 2026-07-09. The load-bearing ones, reflected throughout this BRD:

- **S-0** -- refunds-appeals modelled as three claimant-facing life-event journeys over a shared internal spine (two internal journeys, four shared-spine capabilities) (§3, §4).
- **S-1b/S-1c** -- the Appeal Tribunal (A-13) kept as its own independent persona; the internal hierarchy (A-3..A-11) collapsed into one `nisofficer` persona, roles preserved in rule text (§5).
- **S-2a** -- **all four refund categories in one journey** (`J-REFUND`), not split by category or by employee/employer payee -- the employer-split alternative (`J-EMP-REFUND`) was considered and **not taken** (§4.1, §6).
- **S-2b** -- Undrawn Benefit kept as its own journey (`J-UB`), not folded into the refund journey, because it is a distinct death-triggered estate benefit and the anchor for the `benefits.B-26` cross-link (§6, §9.3).
- **S-2c** -- appeal lodgement/escalation (`J-APPEAL`) kept **separate** from the Tribunal hearing (`J-TRIB`) -- different personas and different enhancement sets (§6).
- **S-3** -- touchpoint ordering within each journey is Composer inference (not a stated as-is fact), explicitly labelled as such and left open to revision (§7).
- **S-4/S-7** -- the three line-of-business capabilities plus four shared-spine capabilities (C_INTAKE, C_CASE, C_NOTIFY, C_RECORDS) follow directly from S-0 (§4).
- **S-6/S-6b/S-6c/S-6d** -- all twelve data entities master in target-state platforms; `ra_person`/`ra_employer`/`ra_contribution` flagged as cross-capability boundaries for the Weaver; `ra_parameter` explicitly holds G-A/INT-6/C-2 as unresolved open parameters, never guessed (§9).
- **S-7d** -- **G-A structured as an explicit, prominently-flagged, NOT-BUILT open gap**, distinct from the four built category rules -- applied exactly as approved (§12.1).
- **S-7g** -- **F-7 entirely absent** from the graph, recorded only as `excluded` with a registry re-tag note -- applied exactly as approved (§12.2).
- **S-8a/S-8b** -- the Undrawn Benefit → `benefits.B-26` cross-link is built with load-bearing citation, and the underlying UB rules (BR-14/15/16/18) stay NEEDS SME CERTIFICATION regardless of the downstream dependency (§9.3).

## 14. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `new-from-intent`, `new-from-standard`); `file`/`locator` cite the certified as-is fact or sourced benchmark the content traces to. Full per-node provenance for every persona, journey, touchpoint, capability, process and data entity is in `06_tobe.json` (also rendered in the interactive map, `07_map.html`).

**applicant -- Insured Person / Refund Applicant**

| Decision | Source file | Locator |
|---|---|---|
| carry A-1 Insured Person/Applicant/Claimant (§1 batch) | 05_decision_log.md | §1 A-1 |
| as-is source | 02_certified.md | A-1 (D1, D3) |
| new-from-standard BE-1 digital refund intake (§2f, APPROVED) | 04_enhancements.md | BE-1 (GOV.UK Forms / Service Standard) |

**employer -- Employer (Principal / Secondary)**

| Decision | Source file | Locator |
|---|---|---|
| carry A-2 Employer (§1 batch) | 05_decision_log.md | §1 A-2 |
| as-is source | 02_certified.md | A-2 (D3, D4) |

**ubclaimant -- Undrawn Benefit Claimant (Next-of-kin / Personal Rep)**

| Decision | Source file | Locator |
|---|---|---|
| carry A-14 claim-capacity enum, B-1 Undrawn Benefit entity (§1 batch + §2a) | 05_decision_log.md | §1 A-14; 2a B-1 |
| as-is source | 02_certified.md | A-14 (D1 Q12); B-1 (D1, D6) |
| new-from-standard BE-8 risk-tiered spousal-relationship verification (§2f, APPROVED) | 04_enhancements.md | BE-8 (OECD Once-Only Principle) -- pattern only; INT-6 open |

**appellant -- Appellant / Representative**

| Decision | Source file | Locator |
|---|---|---|
| carry A-12 Appellant/Representative (§1 batch) | 05_decision_log.md | §1 A-12 |
| as-is source | 02_certified.md | A-12 (D2) |
| new-from-standard BE-9 online AT4, BE-13 appellant status lookup (§2f, APPROVED) | 04_enhancements.md | BE-9 (GOV.UK Forms); BE-13 (US SSA appeal status) |

**tribunal -- Appeal Tribunal**

| Decision | Source file | Locator |
|---|---|---|
| carry A-13 Appeal Tribunal -- existence-only here (D7 unreadable); Weaver resolves the canonical Tribunal by code (§2a) | 05_decision_log.md | 2a A-13 |
| as-is source (existence-only) | 02_certified.md | A-13 (D7 title only; corroborated cross-cutting ACT-20/BR-47, not merged) |
| new-from-standard BE-15 panel-composition capture, BE-16 speech-to-text hearing capture (§2f, APPROVED) | 04_enhancements.md | BE-15 (case-management practice); BE-16 (Judiciary/HMCTS DARTS) |

**nisofficer -- NIS Processing & Approval Hierarchy**

| Decision | Source file | Locator |
|---|---|---|
| carry A-3 GM, A-4 Compliance Section, A-5 Inspector, A-6 Senior Inspector, A-7 Chief Inspector, A-8 Head Clerk, A-9 Clerical Officer, A-10 Head Office Manager, A-11 Finance Controller (§1 batch) -- collapsed into one internal persona; roles preserved as rule/step actors | 05_decision_log.md | §1 A-3..A-11 |
| as-is source | 02_certified.md | A-3..A-11 (D1..D4) |

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/refunds-appeals/07_map.html` were generated mechanically from `outputs/refunds-appeals/06_tobe.json` (architect-approved, `GATE: APPROVED (2026-07-09)` on `06_structure_proposal.md`; `06_tobe.json` validated via `tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 6 personas / 5 journeys / 18 touchpoints / 7 capabilities / 8 processes). Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this run.

Please review specifically for:

1. **G-A reads as the lead, HIGH-PRIORITY, fatal-error-risk open item** (§12.1) -- distinct in kind and prominence from the routine SME-certification flags and from every other deferred item, and NOT presented as a variant of, or resolved within, the four built refund categories.
2. **F-7 stays entirely absent** (§12.2) -- confirm it is nowhere in this BRD described as built, processed, or partially modelled in refunds-appeals; it appears only as an excluded/re-tagged item routed to registration.
3. **The Undrawn Benefit → `benefits.B-26` cross-link is visible and correctly framed for the Weaver** (§9.3) -- built here with load-bearing citation, flagged for cross-capability resolution, not silently merged or silently ignored.
4. **INT-6, C-2, F-4, F-8 all still read as open/unresolved** (§12.3) -- none silently resolved, none given an asserted value.
5. **All 12 NEEDS SME CERTIFICATION flags are preserved** (§10) -- spot-check against `06_tobe.json` to confirm the flag reads through unchanged on R-2/BR-1, BR-2, BR-3, BR-4, BR-5, BR-10, BR-11, BR-14, BR-15, BR-16, BR-18.
6. **Capability/process/persona portfolio framing accuracy** at capability/portfolio altitude (§4-§11) against `06_tobe.json` and the architect's approved structure (§13).
7. That no content beyond the graph has been introduced, and that every editorial note in this document is clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption (map + BRD, per standing scope), or return with corrections -- any correction to graph *content* routes back through the decision log and a scoped Excavator/Arbiter re-run, never a hand-edit here.

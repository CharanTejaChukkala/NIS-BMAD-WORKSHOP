# Business Requirements Document -- Compliance

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — compliance (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `compliance` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field, or of the architect's disposition text in `06_structure_proposal.md`. Where the source content itself references an open item -- an unresolved contradiction, a deferred rule, an inferred placeholder, a gap held for a scoped re-run -- that is carried through verbatim as a flag for stakeholders. It is not a new finding added here, and nothing is filled in on the Projector's own initiative: an unresolved value stays unresolved, an unbuilt procedure stays absent.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content, GATE: APPROVED 2026-07-09, all 109 rows disposed; 48-item auto-carry batch approved at a 25% sample; 61 item-by-item rows filled) and (b) a source `{file, locator}` (the certified as-is fact or sourced benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

**Standing scope note.** Per the standing engagement decision, the Projector produces the interactive map and this BRD only for this run. `07_backlog.md` and `07_prds/` are **not** generated for `compliance`.

## 1. Purpose & Title

The compliance to-be structure: how an employer, self-employed person or employed/over-60 person applies for a Compliance Certificate or a Non-Liability determination, how NIS investigates, verifies, approves/disapproves and issues it, how non-compliance is monitored and escalated to prosecution, and how a third party verifies a certificate -- with the certified as-is eligibility/fee/validity/grounds rules carried forward and the 17 approved enhancements composed as genuinely new capability.

## 2. Executive Summary

*(Reproduced from `06_tobe.json` `meta.lede`, verbatim.)*

A composed to-be graph for the compliance capability. Content is APPLIED from the human-approved decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09, all 109 rows disposed; 48-item auto-carry batch approved at a 25% sample; 61 item-by-item rows filled): the 48 `tier:auto` nodes are carried; the 25 high-stakes as-is BusinessRules are carried, each preserving its NEEDS SME CERTIFICATION flag; the 17 approved enhancements (ENH-C-01..17, mix of new-from-intent and new-from-standard) are added as `mode=enhancement` with dual provenance (as-is/corpus-silence citation + sourced benchmark URL). Deliberately NOT built as resolved facts: **C-1** (disapproval-letter signatory) -- BR-23 and BR-27 are held OPEN and no signatory is asserted on F-7 (defer -- needs SME); **C-2** (application-form revision metadata) -- F-1/F-2 are carried but their official-code revision suffix/date is held UNRESOLVED (defer -- needs SME); **G-7** (Student.docx/D12) -- the 14-template Non-Liability family (F-9) is carried but D12's specific membership is flagged OPEN, not asserted either way (defer -- needs SME); **P-2** (Non-Liability Determination SOP) is an inferred placeholder (attested:false) with no fully-specified procedure -- no SOP exists in the corpus (defer -- needs source). GAP-debt: disapproval grounds (a)/(f) and the D1 Board-agreement reference touch the debt-management capability -- carried forward as a flag for the Weaver, never merged. Every node's rule/content traces to a decision-log id and a source `{file, locator}` (dual provenance, `mode=to-be`) in each node's `prov` block. The STRUCTURE -- the certificate/non-liability/adjudication/enforcement/verification journeys, touchpoint ordering, and capability boundaries -- is the Composer's PROPOSAL, disposed at the architect gate (`06_structure_proposal.md`).

> **Editorial note (Projector, not part of the graph text above):** the architect gate has since recorded **`GATE: APPROVED (2026-07-09)`** on `06_structure_proposal.md`, disposing structural items S-0 through S-8 (all **A -- approve, as proposed**, unchanged), which is why the Projector is running. The paragraph above is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

*(Reproduced from `06_tobe.json` `meta.takeaway`, verbatim, with paragraph breaks added for readability.)*

Compliance is modelled as **five journeys**: two external applicant-facing **determination journeys** -- **Apply for a Compliance Certificate** (Temporary / Standard / Trusted Traders) and **Apply for a Non-Liability determination** -- sharing an internal **Investigate, verify, approve & issue** adjudication spine, plus a **Monitor & enforce compliance** journey (presumptive-debt notice through Notice-to-Produce, prosecution, plaint, summons and hearing) and a third-party **Verify a certificate** journey.

Seven capabilities: Certificate determination (`C_CERT`), Non-Liability determination (`C_NL`), the shared Adjudication/issuance spine (`C_ADJUD`), Enforcement (`C_ENF`), Cross-module eligibility & inactivity gating (`C_ELIG`, a debt-management boundary for the Weaver), Verification & live status (`C_VERIFY`), and Documents/signatures/data governance (`C_GOV`). The certified as-is rules are carried as process rules (25 flagged NEEDS SME CERTIFICATION: BR-4/5/7/11/12/14/15/16/17/18/31/32/33/34/36..46).

Load-bearing open items surfaced, not resolved: **C-1** disapproval signatory (BR-23/BR-27 held open, no signatory on F-7), **C-2** F-1/F-2 revision key, **G-7** D12 membership, **P-2/G-5** the missing Non-Liability SOP, and the **GAP-debt** cross-capability boundary.

The 17 enhancements are woven in: signatory-agnostic no-hard-stop approval matrix (ENH-C-01), real-time cross-module debt/court check (ENH-C-02), purpose-built employed-person non-liability form (ENH-C-03), inactivity-period declaration workflow (ENH-C-04), end-to-end lifecycle case tracking (ENH-C-05), enforcement-escalation tracker (ENH-C-06), automated monthly compliance notice (ENH-C-07), digital signatures under Guyana's ECT Act 12 of 2023 with Keycloak signer auth (ENH-C-08), ISO 9001:2015 documented-information formalization (ENH-C-09), form control-numbering for the 14 templates (ENH-C-10), version-controlled document register (ENH-C-11), self-service verification portal (ENH-C-12), continuous compliance-status monitoring (ENH-C-13), OCR-then-human-certification pipeline for D4-D7 (ENH-C-14), Trusted Traders service-proportionality review (ENH-C-15), compliance-appeals case-referral link (ENH-C-16), and automated payment reconciliation (ENH-C-17).

**Structural stance (S-0, `06_structure_proposal.md`, architect-approved 2026-07-09).** Compliance is modelled as **two external applicant-facing determination journeys** (`J-CERT`, `J-NL`) sharing one internal **Investigate/verify/approve/issue** adjudication journey (`J-ADJ`), plus a **Monitor & enforce** journey (`J-ENF`) and a third-party **Verify a certificate** journey (`J-VERIFY`). The three certificate categories (Temporary/Standard/Trusted Traders) are **one journey with a category-determination step and category-specific rules** (S-2a), not three branch journeys, because the certified as-is treats all three under one process (P-1) and explicitly states Standard intake mirrors Temporary (BR-19) and Trusted Traders mirrors Standard (BR-35) -- the differences are eligibility/fee/validity *rules*, not different journeys.

## 4. Capability Portfolio (Epics)

Seven capabilities organize the compliance line of business into three domains, each tagged with a **reuse tier** as recorded on the node (`core` throughout).

### 4.1 Determination capabilities (line of business)

| ID | Capability | Reuse tier | Description | Trace | Process |
|---|---|---|---|---|---|
| C_CERT | Compliance Certificate determination (Temporary / Standard / Trusted Traders) | core | Determine and issue the three Compliance Certificate categories under Cap. 36:01 (R-1) and the National Insurance Regulations (R-2). Carries certified category eligibility, fee, validity and deadline rules (BR-1/2/3/4/5/7/8/14..18/19/33/34/35) -- the fee/validity/eligibility rules NEEDS SME CERTIFICATION. F-1/F-2 application-form revision keys are held **UNRESOLVED (Contradiction C-2)**. Includes a service-proportionality review of the near-zero-usage Trusted Traders product (ENH-C-15). | BR-1..5/7/8/14..19/33..35; F-1/F-2/F-3/F-4/F-6/F-8; R-1/R-2 | P_CERT_APPLY |
| C_NL | Non-Liability determination | core | Determine and issue Non-Liability Certification Letters (F-9, 14 templates) under the certified non-liability grounds (BR-36..46, all NEEDS SME CERTIFICATION) and structural rules (BR-47 GLO/L reference, BR-48 addressing/Chief-Inspector signature). Introduces a dedicated employed-person application form (ENH-C-03). OPEN ITEMS: the determination SOP (P-2) is **INFERRED** -- no procedure exists in the corpus (defer -- needs source, G-5); D12 (Student.docx) membership in the family is **UNRESOLVED** (mislabeling confirmed, defer -- needs SME, G-7); the 14 templates carry no C100F## control number (as-is characteristic G-6), remedied by ENH-C-10. | P-2 (inferred); BR-36..48; F-9; ENH-C-03/10 | P_NL_DETERMINE |

### 4.2 Shared compliance spine

| ID | Capability | Reuse tier | Description | Trace | Process |
|---|---|---|---|---|---|
| C_ADJUD | Investigation, verification, approval & issuance (shared adjudication spine) | core | The shared adjudication spine both certificate and non-liability applications invoke: investigation assignment (BR-20/BR-26), inspection & report (F-5, BR-8/21), monitoring/audit (BR-6/9/13), NIMS verification (BR-22), approval/disapproval through a configurable no-hard-stop matrix (ENH-C-01, signatory-agnostic re C-1), printing/signing/dispatch/logging (BR-24/25/28/29/35), and end-to-end lifecycle case tracking replacing the DE-2/DE-3 ledgers (ENH-C-05). Also exposes a structured compliance-investigation record referable to Appeals (ENH-C-16, cross-capability). **OPEN: BR-23/BR-27 signatory held (C-1); F-7 signatory held.** | BR-6/8..13/20..30/35; F-5/F-7; ENH-C-01/05/16 | P_ADJUDICATE |
| C_ENF | Compliance monitoring & enforcement | core | Monitor non-payment and escalate to prosecution: the presumptive-debt monthly compliance notice (ENH-C-07), and the Notice-to-Produce -> Notice-to-Prosecute -> plaint -> summons -> hearing/warrant escalation captured as one linked digital case with court dates and inspector court-visit reports (ENH-C-06). Grounded in the certified disapproval grounds (BR-31) and the offence/prosecution basis (BR-32), both NEEDS SME CERTIFICATION. **GAP-debt: grounds (a)/(f) touch Debt-Management** -- carried forward for the Weaver. | BR-31/32; R-2; ENH-C-06/07 | P_ENFORCE |
| C_ELIG | Cross-module eligibility & inactivity gating | core | The real-time cross-module eligibility service that gates Standard issuance on no-outstanding-debt (Debt Management Unit) and no-court-matter status (ENH-C-02, corroborated by SIG-C-02), and the inactivity-period declaration workflow that excludes a blocked period from both debt computation and eligibility (ENH-C-04). Carries the certified indebtedness rule (BR-12, NEEDS SME CERTIFICATION). **CROSS-CAPABILITY BOUNDARY with debt-management** (A-14 National Insurance Board, disapproval grounds (a)/(f)) -- carried forward for the Weaver, NOT resolved here. | BR-12; A-14; ENH-C-02/04 | P_ELIG_CHECK |
| C_VERIFY | Certificate verification & live status | core | Third-party self-service verification of a certificate's authenticity and current validity via QR / verification-number lookup against a live registry (ENH-C-12), plus continuous/near-real-time compliance-status monitoring scoped against NIMS and its real-time compliance screen (DE-1) rather than a static validity snapshot (ENH-C-13). Closes the as-is gap where a certificate had no independent external check beyond internal filing (BR-29). | DE-1/BR-25/29; ENH-C-12/13 | P_VERIFY |

### 4.3 Compliance data & governance

| ID | Capability | Reuse tier | Description | Trace | Process |
|---|---|---|---|---|---|
| C_GOV | Compliance documents, signatures & data governance | core | Govern the compliance document/data model and controls: a version-controlled document register (ENH-C-11, prevents C-2-style metadata drift **without adjudicating C-2**); C100F## control numbers + revision metadata for the 14 Non-Liability templates, closing the code:null characteristic and de-risking D12-style misfiling (ENH-C-10); digital signatures under Guyana's ECT Act 12 of 2023 with signer auth via the unified Keycloak identity, subject to the Legal Advisor ruling (ENH-C-08); ISO 9001:2015 documented-information formalization of the written compliance procedure (ENH-C-09, gives P-1/P-2 an auditable SOP format); and an OCR-then-human-certification pipeline scoped to bring the unreadable scans D4-D7 into a future certified pass (ENH-C-14, gaps G-1..G-4). Holds the certified data entities DE-1/DE-2/DE-3. | DE-1/2/3; ENH-C-08/09/10/11/14 | P_DOC_GOV |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| applicant | Applicant (Employer / Self-Employed / Employed or Over-60 person) | External · Certificate & non-liability applicant | Obtain the Compliance Certificate I need for a tender or business, or a Non-Liability letter proving I am not liable for NIS remittances, without carrying paper between offices and while seeing where my application stands | Yes |
| verifier | Third-party verifier (Tender Board / counterparty) | External · Relies on a certificate | Confirm that a Compliance Certificate presented to me is authentic and currently valid, without phoning NIS | Yes |
| complianceofficer | Compliance Officer / Inspector hierarchy | Internal · Investigation, adjudication, issuance & enforcement | Investigate applicants, verify compliance on NIMS, approve or disapprove and issue certificates through an approval chain that never hard-stops, and escalate non-compliance to prosecution -- with the whole case tracked | No |

**Note on persona collapse (S-1c, architect-approved).** The internal hierarchy (Clerk A-3, Cashier A-4, Inspector/Senior Inspector A-5, Chief Inspector/Office Manager/Local Office Supervisor A-6, Head Office/Area Manager A-7, AGM-Ops A-8, Chief Mgmt Auditor A-9, General Manager A-10, District Inspector A-11, Office Supervisor A-12, Chief Inspector A-15) is collapsed into one `complianceofficer` persona, with role granularity preserved in process/step/rule text rather than as separate personas -- the same precedent set and approved in benefits' single `benefitsofficer` and registration's `regofficer`.

**A-14 note.** A-14 (National Insurance Board) is **not** made a persona -- per the graph's own note, it is a cross-capability (debt) touchpoint referenced in `comp_employer`/`C_ELIG` and carried forward for the Weaver.

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Data scope (derived from triggered processes; see §8.3) | Trace |
|---|---|---|---|---|---|---|
| J-CERT | Applicant | Apply for & receive a Compliance Certificate (Temporary / Standard / Trusted Traders) | A Compliance Certificate application submitted with fee, the applicable category determined by the Inspector, eligibility assessed against the certified rules, and the certificate issued or disapproved with status visibility | T-CERT1..4 | comp_application, comp_certificate, comp_employer, comp_docregister | P-1; BR-1..5/7/8/14..19/33..35; F-1..F-4/F-6/F-8; ENH-C-03/05/17 |
| J-NL | Applicant | Apply for & receive a Non-Liability determination | A Non-Liability application submitted with employment/status evidence, the applicable non-liability ground determined, and a Non-Liability Certification Letter (valid 3 months, signed by the Chief Inspector) issued -- via a dedicated employed-person form rather than the reused self-employed form | T-NL1..3 | comp_application, comp_nonliability, comp_employer | P-2 (inferred); BR-36..48; F-9; ENH-C-03 |
| J-ADJ | Compliance Officer | Investigate, verify, approve/disapprove & issue | Applications assigned for investigation, the Inspector's report completed, compliance verified on NIMS and against cross-module debt/court status, the decision approved or disapproved through a no-hard-stop hierarchy, and the certificate printed, signed, dispatched and logged -- tracked end-to-end as one case | T-ADJ1..4 | comp_application, comp_certificate, comp_investigation, comp_disapproval, comp_screen | P-1; BR-6/8/9/10/11/13/20/21/22/24/25/26/28/29/30/35; F-5/F-7; ENH-C-01/05/16 |
| J-ENF | Compliance Officer | Monitor & enforce compliance (notice -> prosecution) | A presumptive-debt monthly compliance notice auto-generated for the unpaid month; failure to produce records escalated through Notice to Produce, Notice to Prosecute, a plaint at the magisterial court, a bailiff-served summons and a hearing (possible arrest warrant), with court dates and inspector court-visit reports captured on one linked case | T-ENF1..3 | comp_disapproval, comp_employer | BR-31/32; R-2; EXP-C-06/07; ENH-C-06/07 |
| J-VERIFY | Verifier | Verify a certificate's authenticity & current status | A third party confirms a Standard / Temporary / Trusted Traders certificate is authentic and sees its live compliance status via a QR / verification-number lookup, instead of relying only on the paper document | T-VER1..2 | comp_certificate | BR-25/29; DE-1; ENH-C-12/13 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`). The "Data scope" column is derived (§8.3), not a graph field in its own right: it takes each journey's own touchpoints, follows the processes they `trigger`, and unions those processes' `data` edges.

## 7. Systems Landscape

| ID | System | Type |
|---|---|---|
| nims | NIMS (National Insurance Management System) -- existing system of record; hosts the real-time compliance screen (DE-1) | legacy |
| portal | Compliance self-service portal (online application & non-liability intake) -- enhancement | channel |
| officeapp | NIS local-office / branch compliance intake (as-is in-person) | channel |
| core | NIS target compliance core domain services | core |
| casemgmt | Compliance case management + end-to-end lifecycle & enforcement tracking (ENH-C-05/06) | core |
| notify | Notification hub (SMS/email) -- monthly compliance notice & decision notifications (ENH-C-07) | core |
| payments | Cashier / fee payment & reconciliation (ENH-C-17) | core |
| interop | Interoperability / data-exchange layer (Debt Management Unit, Courts -- ENH-C-02) -- cross-capability, **resolved by the Weaver** | external |
| rulesengine | Eligibility / inactivity rules engine (ENH-C-02/04) -- candidate reuse of a shared cross-cutting rules engine, **resolved by the Weaver** | core |
| verifyportal | Public certificate-verification portal (QR / verification-number lookup + live status -- ENH-C-12/13) | channel |
| docregister | Controlled document register & e-signature service (ENH-C-08/10/11) | core |
| authgw | Unified Guyana Keycloak identity (applicant + signer auth -- ENH-C-08) -- reuse of the whole-of-government identity, **resolved by the Weaver** | external |
| mdm | Master data management (canonical Employer / applicant, NIS Board) -- cross-capability, **resolved by the Weaver** | core |

Note the graph's own language for `interop`, `rulesengine`, `authgw` and `mdm`: each is a candidate/cross-capability reuse of a shared or whole-of-government platform, with the actual reuse decision explicitly left to the **Weaver** -- this BRD preserves that distinction rather than treating compliance's platform reuse as settled.

## 8. Data Entities & Mastering Strategy

### 8.1 Entities & mastering

| ID | Entity | Master system | Description |
|---|---|---|---|
| comp_application | Compliance / non-liability application case record | casemgmt | The application tracked as a case through intake, fee, investigation, verification, decision and issuance. Holds C100F72 R1 (F-1, Employers) and C100F72A R1 (F-2, Self-Employed) plus the new dedicated employed-person non-liability form (ENH-C-03). **NOTE: F-1/F-2's official-code revision suffix/date is held UNRESOLVED (Contradiction C-2)** -- no revision asserted. Extended with end-to-end lifecycle tracking (ENH-C-05). mode=to-be. |
| comp_certificate | Compliance Certificate record & register | casemgmt | Register of issued Compliance Certificates: Acknowledgement Slip C100F83 R1 (F-3), Temporary C100F88 R0 (F-4), Standard C100F87 R0 (F-6) and Trusted Traders C100F89 R0 (F-8), keyed on the certificate/verification number for third-party lookup (ENH-C-12) and live-status display (ENH-C-13). Folds the manual Compliance Certificate Dispatch Ledger (DE-2). mode=to-be. |
| comp_nonliability | Non-Liability determination & letter record | core | The Non-Liability Certification Letter family (F-9, 14 templates), keyed on the GLO/L/YY/MM/NNNN case reference (BR-47), valid 3 months (BR-36), signed by the Chief Inspector (BR-48). The 14 templates carry no C100F## control number (as-is characteristic G-6), remedied to-be by ENH-C-10. **OPEN: D12 (Student.docx) membership in the family is UNRESOLVED** (mislabeling confirmed, reclassification defer -- needs SME, G-7) -- neither included nor excluded here. mode=to-be. |
| comp_investigation | Inspector's investigation & visit record | core | The Inspector's Report / Daily Record of Visit C100F2 INSP R0 (F-5) and the ledger for visits to Temporary-Certificate holders (DE-3, folded). Structured so a compliance-investigation record can be referred to an Appeals case (ENH-C-16, cross-capability -- Weaver). mode=to-be. |
| comp_disapproval | Disapproval & enforcement case record | casemgmt | The Disapproval of Compliance Certificate letter C100F78 R0 (F-7) and its downstream enforcement case (Notice to Produce -> Prosecute -> plaint -> summons -> hearing/warrant, ENH-C-06), grounded in disapproval grounds (a)-(i) (BR-31) and the offence/prosecution basis (BR-32). **OPEN: the F-7 signatory (BR-23/BR-27) is held UNRESOLVED (Contradiction C-1)** -- no signatory asserted. Grounds (a)/(f) touch debt-management (GAP-debt) -- Weaver boundary. mode=to-be. |
| comp_screen | NIMS compliance screen / status | nims | The NIMS real-time compliance screen (DE-1) used for NIMS verification during adjudication (BR-21/BR-22) and as the basis for continuous compliance-status monitoring (ENH-C-13). mode=to-be. |
| comp_eligibility | Cross-module eligibility & inactivity facts | interop | The debt/court status facts (from the Debt Management Unit and Courts, ENH-C-02) and declared/verified inactivity periods (ENH-C-04) that gate Standard-certificate eligibility (BR-12). **CROSS-CAPABILITY BOUNDARY with debt-management**: the canonical debt/court/Board entities (A-14) are resolved by the Weaver, NOT here. mode=to-be. |
| comp_docregister | Controlled compliance document register | docregister | Version-controlled register of every compliance form's code, revision number and effective date (ENH-C-11), the C100F## numbers assigned to the 14 Non-Liability templates (ENH-C-10), and the ISO 9001:2015 documented-information records (ENH-C-09). Prevents C-2-style drift **without** adjudicating C-2 (the current F-1/F-2 revision remains an SME/document-owner call). mode=to-be. |
| comp_employer | Employer / applicant reference (cross-capability boundary) | mdm | Reference to the Employer (A-1) / Self-Employed (A-2) / employed-person applicant a compliance application is filed by. **CROSS-CAPABILITY BOUNDARY**: the canonical Employer entity (and the National Insurance Board, A-14, referenced in the D1 Board-agreement) is resolved by the Weaver by official code across the registration/contributions/debt slices -- NOT resolved within compliance. mode=to-be. |

### 8.2 The two cross-capability boundaries (carried forward to the Weaver)

| Entity | Boundary | What compliance carries; what is deferred |
|---|---|---|
| comp_employer | Employer / applicant reference | Carried as a reference to A-1/A-2 (§1 batch). Corresponds to the canonical Employer / NIS Board (A-14) -- resolved against the shared entity **by official code** only when the **Weaver** stitches the master graph. |
| comp_eligibility | Cross-module eligibility & inactivity facts | Carried as the debt/court status facts read (`R`) at Standard-certificate eligibility gating (BR-12). Explicitly marked a **cross-capability boundary with debt-management** (A-14, GAP-debt), not resolved within compliance -- carried forward for the Weaver, the same precedent as benefits' `ben_contribution`. |

### 8.3 Per-journey data scope (derived)

See §6 for the full table. Since no process data edge in the compliance graph carries a `journeys` qualifier, each journey's reach is simply the union of the `data` edges on every process its own touchpoints trigger.

## 9. Compliance Business Rule Themes

The graph carries **39 typed rules** across the 7 processes (some nested inside process steps), distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| policy | 29 | ENH-C-01 (no-hard-stop approval matrix) |
| eligibility | 6 | BR-4/BR-7 (Temporary qualifying conditions) |
| process | 4 | BR-20/BR-10/BR-26 (investigation assignment) |

**NEEDS SME CERTIFICATION.** 12 process-level rule nodes in `06_tobe.json` carry an explicit `cert: "NEEDS SME CERTIFICATION"` property (several nodes bundle a group of related as-is rule IDs, e.g. `BR-14/BR-16/BR-17`, `BR-37..42`, `BR-43..46`); `06_tobe.md`'s own reconciliation counts these as **25 distinct high-stakes rule IDs** carrying the flag forward: BR-4, 5, 7, 11, 12, 14, 15, 16, 17, 18, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46. Placement: 10 in `P_CERT_APPLY` (category eligibility/fee/validity), 11 in `P_NL_DETERMINE` (non-liability grounds + validity), 1 in `P_ADJUDICATE` (BR-11 follow-up deadline), 1 in `P_ELIG_CHECK` (BR-12 indebtedness), 2 in `P_ENFORCE` (BR-31 grounds, BR-32 prosecution basis).

## 10. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System |
|---|---|---|---|---|
| P_CERT_APPLY | Apply for & determine a Compliance Certificate | C_CERT -- Compliance Certificate determination | journey | core |
| P_NL_DETERMINE | Non-Liability determination & letter issuance | C_NL -- Non-Liability determination | journey | core |
| P_ADJUDICATE | Investigate, verify, approve/disapprove & issue | C_ADJUD -- shared adjudication spine | journey | casemgmt |
| P_ENFORCE | Monitor & enforce compliance (notice -> prosecution) | C_ENF -- Compliance monitoring & enforcement | journey | casemgmt |
| P_ELIG_CHECK | Cross-module eligibility & inactivity gating | C_ELIG -- Cross-module eligibility & inactivity gating | journey | rulesengine |
| P_VERIFY | Verify a certificate & expose live status | C_VERIFY -- Certificate verification & live status | journey | verifyportal |
| P_DOC_GOV | Document control, signatures & data governance | C_GOV -- Compliance documents, signatures & data governance | independent | docregister |

Per standing scope, this projection produces the interactive map and this BRD only -- no PRDs or backlog are generated for `compliance`. Full per-process rule text, step detail and provenance are rendered in the interactive map (`07_map.html`) and are fully present in `06_tobe.json`.

## 11. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open/inferred items **already asserted inside the to-be graph's own node text** (the `06_tobe.json` `deferred` block, individual `rule.open` properties, and node `desc` fields) or in the architect's disposition notes on `06_structure_proposal.md`. Resolution is upstream (a scoped Excavator/SME re-run, or a stakeholder conversation while drafting downstream artifacts) -- never a Projector patch. Nothing below is resolved, guessed, or filled in by this BRD.

### 11.1 The two open contradictions (kept unresolved, per S-8a)

| ID | Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|---|
| C-1 | Disapproval-letter signatory (D3 p.11 "Head Office Manager/Area Manager/Office Manager/Local Office Supervisor" vs D3 App. VII p.22 "General Manager") | defer -- needs SME | BR-23 and BR-27 held **OPEN** as an `open`-flagged rule on `P_ADJUDICATE` (and `comp_disapproval`); **no signatory is asserted** on F-7. ENH-C-01's approval matrix is deliberately signatory-agnostic -- it absorbs whichever role C-1 resolves to and explicitly does **not** resolve C-1. | SME adjudication of who signs C100F78 R0 (and whether the specimen "General Manager" is legacy or current) |
| C-2 | Application-form revision metadata (C100F72/C100F72A: R0/Oct-2019 vs R1 vs R1/Oct-2022) | defer -- needs SME | F-1/F-2 are **carried** in `comp_application` and `P_CERT_APPLY`, but their official-code **revision suffix/date is held UNRESOLVED** -- neither value is asserted. ENH-C-11's document register prevents future drift **without** adjudicating the present conflict. | Document-owner/SME confirmation of the current revision |

### 11.2 The two open gaps (kept unresolved, per S-8a/S-8b)

| ID | Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|---|
| G-7 / D12 | Student.docx (D12, GLO/L/26/06/1400) mislabeled among the 14 non-liability templates | defer -- needs SME | The F-9 family is **carried** (`comp_nonliability`), but **D12's specific membership is flagged OPEN** on `P_NL_DETERMINE` -- not asserted either way (misfiled / distinct student-employee category / imprecise folder name). D12 underpins only the structural rules BR-36/47/48, no substantive ground BR-37..46. | SME reclassification; if a distinct category, a follow-on Librarian/Excavator loop |
| P-2 / G-5 | Non-Liability Determination & Letter Issuance SOP (no procedure exists anywhere in the corpus) | defer -- needs source | `P_NL_DETERMINE` is built as an **INFERRED placeholder** (`attested:false`) -- its process node carries the certified *grounds and output* rules (BR-36..48) but its `open` flag states the procedure is not fully specified. **No procedural steps are asserted as certified fact.** | Scoped Excavator/Auditor re-run (Session 14 §4 first-hand walkthrough by Chief Inspector T. McAlmond + Carter/RASD's promised written procedure) or an SME interview |

### 11.3 Other deferred items (needs-source / cross-capability, carried in the graph's `deferred` block)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| G-1..G-4 | D4-D7 unreadable scanned PDFs (standalone Disapproval & Temporary-Certificate specimen variants) | defer -- needs source | Not built as content anywhere; ENH-C-14 benchmarks the OCR-then-human-certification pipeline **pattern only** for a future certified pass. | Excavator re-run once a text-extractable copy / exported pages are supplied for OCR + human field certification |
| GAP-debt | Disapproval grounds (a)/(f) + the D1 Board-agreement reference the debt-management capability (A-14 National Insurance Board) | carry -- informational (to Weaver) | Flagged on BR-31 (`P_ENFORCE`), `C_ELIG`/`P_ELIG_CHECK`, `comp_eligibility` and `comp_employer` as a cross-capability boundary -- carried forward for the Weaver, **never merged**. | Weaver canonical cross-capability entity resolution (one Employer / NIS Board / debt entity) |

**Count of deferred/unresolved items held open (not composed as resolved fact): 6** -- C-1, C-2, G-7/D12, P-2/G-5, G-1..G-4 (as one group), GAP-debt -- plus BR-23/BR-27 held open specifically under C-1, per `06_tobe.md`'s own reconciliation.

### 11.4 Cross-capability boundaries not resolved here (see §8.2)

`comp_employer` (canonical Employer / NIS Board A-14, resolved by official code across registration/contributions/debt) and `comp_eligibility` (debt/court dependency, resolved against the debt-management slice's canonical ledger) are both explicitly carried forward for the **Weaver** rather than settled within `compliance`.

## 12. Structural Choices Disposed at the Architect Gate

Every structural choice in `06_structure_proposal.md` (S-0 through S-8) was disposed **A -- approve, as proposed, unchanged** on 2026-07-09. The load-bearing ones, reflected throughout this BRD:

- **S-0 / S-2a** -- compliance modelled as **two applicant-facing determination journeys** (`J-CERT`, `J-NL`) on a **shared adjudication spine** (`J-ADJ`/`C_ADJUD`), with Temporary/Standard/Trusted Traders as **one** certificate journey with a category-determination step and category-specific rules, not three branch journeys (§3, §4.1, §6).
- **S-1c** -- the internal hierarchy (A-3 through A-12, A-15) collapsed into one `complianceofficer` persona, roles preserved in process/step/rule text (§5).
- **S-2b/S-2d/S-2e** -- Non-Liability (`J-NL`), Enforcement (`J-ENF`) and third-party Verification (`J-VERIFY`) each kept as their own journeys given distinct applicant intent, output, case model, or persona/channel (§3, §6).
- **S-3** -- touchpoint ordering within each journey is Composer **inference** (the certified as-is is paper-and-in-person and states no digital sequence), explicitly labelled as such and left open to revision.
- **S-4a/S-4b/S-4c** -- two line-of-business capabilities (`C_CERT`, `C_NL`) plus five shared-spine/governance capabilities (`C_ADJUD`, `C_ENF`, `C_ELIG`, `C_VERIFY`, `C_GOV`); `C_ELIG` explicitly flagged a cross-capability boundary with debt-management, resolved by the Weaver (§4).
- **S-6b/S-6c** -- data entities master in target-state platforms (`casemgmt`/`core`/`nims`/`interop`/`docregister`/`mdm`), consistent with how benefits was already mastered; `comp_employer` and `comp_eligibility` flagged as the two cross-capability boundaries the Weaver resolves (§7, §8.1, §8.2).
- **S-7d/S-7e** -- `P_NL_DETERMINE` built as an inferred placeholder (P-2/G-5, certified grounds only, no asserted procedure); the C-1 signatory (BR-23/BR-27) held as an `open`-flagged rule on `P_ADJUDICATE`, no signatory edge asserted on F-7 (§9, §11.1, §11.2).
- **S-8a/b/c** -- the two open contradictions (C-1, C-2), the two open gaps (G-7/D12, P-2/G-5), the D4-D7 scan gaps (G-1..G-4) and the GAP-debt cross-capability flag are all kept **open**, per §11 above -- none resolved or blocked on at the structure gate.

## 13. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `new-from-intent`, `new-from-standard`); `file`/`locator` cite the certified as-is fact or sourced benchmark the content traces to. Full persona-level provenance follows (all three personas); full per-node provenance for every touchpoint, process, capability and data entity is in `06_tobe.json` (reproduced in `06_tobe.md`'s dual-provenance table).

**applicant -- Applicant (Employer / Self-Employed / Employed or Over-60 person)**

| Decision | Source file | Locator |
|---|---|---|
| carry A-1 Employer, A-2 Self-Employed Person (§1 batch) | 02_certified.md | A-1 (D1); A-2 (D2) |
| new-from-intent ENH-C-03 employed-person non-liability applicant class & dedicated form | 04_enhancements.md | ENH-C-03 (GOV.UK Service Standard pts 2 & 4; EXP-C-03) |

**verifier -- Third-party verifier (Tender Board / counterparty)**

| Decision | Source file | Locator |
|---|---|---|
| carry A-13 National Procurement and Tender Board Administration (§1 batch) | 02_certified.md | A-13 (D3 p.11) |
| new-from-standard ENH-C-12 self-service verification portal | 04_enhancements.md | ENH-C-12 (Hawaii DoT QR; Ireland Revenue eTC verification) |

**complianceofficer -- Compliance Officer / Inspector hierarchy**

| Decision | Source file | Locator |
|---|---|---|
| carry A-3 Clerk, A-4 Cashier, A-5 Inspector/Senior Inspector, A-6 Chief Inspector/Office Manager/Local Office Supervisor, A-7 Head Office/Area Manager, A-8 AGM-Ops, A-9 Chief Mgmt Auditor, A-10 General Manager, A-11 District Inspector, A-12 Office Supervisor (Lethem), A-15 Chief Inspector non-liability signatory (§1 batch) | 02_certified.md | A-3..A-12, A-15 (D3 pp.4-12, p.22, D8-D21) |
| new-from-intent ENH-C-01 no-hard-stop approval matrix (does NOT resolve C-1); A-14 National Insurance Board is a cross-capability (debt) touchpoint carried forward for the Weaver, not resolved here | 04_enhancements.md | ENH-C-01 (GOV.UK Delegated authority; EXP-C-01); A-14 (D1 FOR OFFICIAL USE) |

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/compliance/07_map.html` were generated mechanically from `outputs/compliance/06_tobe.json` (architect-approved, `GATE: APPROVED (2026-07-09)` on `06_structure_proposal.md`; `06_tobe.json` validated via `tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 3 personas / 5 journeys / 16 touchpoints / 7 capabilities / 7 processes). Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this run.

Please review specifically for:

1. **The two open contradictions stay open** (§11.1) -- confirm C-1 (disapproval signatory, BR-23/BR-27 held) and C-2 (F-1/F-2 revision key) both read as unresolved flags, with no signatory or revision silently asserted, anywhere this BRD or the map surfaces them.
2. **The two open gaps stay open** (§11.2) -- confirm G-7/D12 (Student.docx membership) reads as neither included nor excluded, and P-2/G-5 (Non-Liability SOP) reads as an inferred placeholder with no procedure asserted, not a fully-specified process.
3. **NEEDS SME CERTIFICATION flags are all preserved** (§9) -- spot-check a sample of the 25 high-stakes rule IDs (e.g. BR-12 indebtedness, BR-31/32 disapproval grounds/prosecution basis, BR-36..46 non-liability grounds) against `06_tobe.json` to confirm the flag reads through unchanged.
4. **Capability/process/persona portfolio framing accuracy** at capability/portfolio altitude (§4-§10) against `06_tobe.json` and the architect's approved structure (§12).
5. **Cross-capability boundaries** (§8.2, §11.4) -- confirm `comp_employer` and `comp_eligibility`, and the GAP-debt flag (grounds (a)/(f), A-14), are presented as carried-forward-to-the-Weaver, not resolved within compliance.
6. That no content beyond the graph has been introduced, and that every editorial note in this document is clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption (map + BRD, per standing scope), or return with corrections -- any correction to graph *content* routes back through the decision log and a scoped Excavator/Arbiter re-run, never a hand-edit here.

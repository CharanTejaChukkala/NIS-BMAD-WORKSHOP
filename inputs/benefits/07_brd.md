# Business Requirements Document -- Benefits

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — benefits (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `benefits` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field, or of the architect's disposition text in `06_structure_proposal.md`. Where the source content itself references an open item -- an unresolved contradiction, a deferred rule, a dropped enhancement, a gap held for a scoped re-run -- that is carried through verbatim as a flag for stakeholders. It is not a new finding added here, and nothing is filled in on the Projector's own initiative: an unresolved value stays unresolved, a dropped enhancement stays absent.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content, GATE: APPROVED 2026-07-09, all 174 rows disposed) and (b) a source `{file, locator}` (the certified as-is fact or sourced benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

**Standing scope note.** Per the standing engagement decision, the Projector produces the interactive map and this BRD only for this run. `07_backlog.md` and `07_prds/` are **not** generated for `benefits`.

## 1. Purpose & Title

The benefits to-be structure: how an insured person, survivor, self-employed person, pensioner or care provider claims and is paid a benefit across the three NIS branches (Long-Term, Short-Term, Industrial) plus CARICOM totalisation -- with the certified as-is eligibility/calculation/deadline rules carried forward and the 14 approved enhancements composed as genuinely new capability.

## 2. Executive Summary

*(Reproduced from `06_tobe.json` `meta.lede`, verbatim.)*

A composed to-be graph for the benefits capability. Content is APPLIED from the human-approved decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09, all 174 rows disposed; 90-item auto-carry batch approved at a 20% sample; 84 item-by-item rows filled): the 90 `tier:auto` nodes are carried; the 40 `tier:review` as-is high-stakes rules are carried, each preserving its NEEDS SME CERTIFICATION flag; the 14 approved enhancements (BM-01,02,05,06,07,08,09,11,13,14,15,16,17,18) are added as `mode=enhancement` with dual provenance (as-is/corpus-silence citation + sourced benchmark). Deliberately NOT built as resolved rules: BR-14 (Survivors' widower age, defer -- needs SME, Contradiction C-3) and the open Contradictions C-1 (insurable-earnings ceiling) and C-2 (OAP rate floor) -- each is represented as an explicit open item flagged unresolved, never a guessed value; BR-3 carries only its calc STRUCTURE with the floor value flagged unresolved pending SME (C-2). Not composed: the 4 review-for-source items (B-26, F-4, BR-41, P-11) and 18 gap-ledger rows (defer -- needs source) appear as known-gap flags, not fully-specified nodes; GAP-19/BR-55 is dropped; enhancements BM-03/04/10/12 are dropped entirely. BR-50 is de-duplicated against BR-29 (single node). Every node's rule/content traces to a decision-log id and a source `{file, locator}` (dual provenance, `mode=to-be`) in each node's `prov` block. The STRUCTURE -- claim journeys by benefit branch, touchpoint ordering, capability boundaries, how branch claims share the eligibility/medical/adjudication/payment/governance spine -- is the Composer's PROPOSAL, disposed at the architect gate (`06_structure_proposal.md`).

> **Editorial note (Projector, not part of the graph text above):** the architect gate has since recorded **`GATE: APPROVED (2026-07-09)`** on `06_structure_proposal.md`, disposing structural items S-0 through S-8 (all **A -- approve**, unchanged), which is why the Projector is running. The paragraph above is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

*(Reproduced from `06_tobe.json` `meta.takeaway`, verbatim, with paragraph breaks added for readability.)*

Benefits is modelled as **eight journeys**: five claimant/survivor-facing **claim journeys by benefit branch** -- **Long-Term** (Old Age, Invalidity), **Survivors/Death/Funeral**, **Short-Term** (Sickness, Maternity, Medical/Dental/Spectacle Care), **Industrial** (Injury, Injury Medical Care, Disablement, Constant Attendance, Provisional Assessment) and **CARICOM totalisation** -- plus **Receive & manage payment** (pensioner), **Provider onboarding & medical evidence**, and the internal **Adjudicate, approve & authorize payment** journey.

Each branch claim reuses a shared spine of **Eligibility & benefit calculation**, **Medical evidence & provider management**, **Adjudication / appeals / status**, **Disbursement**, and **data / parameter / access governance** rather than re-modelling them per branch. The certified as-is rules are carried as process rules (the graph's own reconciliation in `06_tobe.md` counts **38 distinct high-stakes rule IDs** carrying the NEEDS SME CERTIFICATION flag forward, held across **28 rule nodes** in `06_tobe.json` -- several nodes bundle a pair of related as-is rule IDs, e.g. BR-1/BR-2 -- incl. the human-corrected BR-26 disablement rounding = multiple of 10).

Load-bearing open items surfaced, not resolved: **C-1** ceiling, **C-2** OAP floor (feeds BR-3), **C-3**/BR-14 widower age. The 14 enhancements are woven in: digital-first claim submission (BM-01), status tracking/notifications (BM-02), automated eligibility/contribution checks (BM-07), electronic medical-evidence exchange (BM-08), CARICOM data exchange (BM-09), EFT/mobile disbursement default (BM-13), practitioner verification (BM-14), provider onboarding (BM-15), rules-as-code parameter engine (BM-16, explicitly NOT resolving C-1/C-2), function-based staff access (BM-17), longitudinal claim history (BM-18), unified Keycloak claimant auth (BM-05), appeals path (BM-06) and accessibility remediation (BM-11).

**Structural stance (S-0, `06_structure_proposal.md`, architect-approved).** Benefits is modelled as **five claim journeys by benefit branch** (Long-Term, Survivors/Death/Funeral, Short-Term, Industrial, CARICOM) plus **three supporting journeys** (Receive & manage payment; Provider onboarding & medical evidence; internal Adjudicate/approve). The five branch claims do **not** each re-model eligibility, medical evidence, adjudication, payment or governance -- those are **five shared-spine capabilities** (`C_ELIG`, `C_MEDEVID`, `C_ADJUD`, `C_PAY`, `C_GOV`) the branches invoke, mirroring how the certified as-is already shares encashment (P-7), vetting (P-10) and the `BN_*` data model across benefit types.

## 4. Capability Portfolio (Epics)

Ten capabilities organize the benefits line of business into three domains, each tagged with a **reuse tier** as recorded on the node (`core` throughout -- every benefits capability is a core service, either branch-specific statutory adjudication or a reusable spine service).

### 4.1 Benefit branch adjudication (line of business)

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_LTB | Long-Term benefit adjudication (Old Age, Invalidity) | core | Determine and pay Old Age Pension/Grant (B-1/B-2) and Invalidity Pension/Grant (B-3/B-4) under Cap. 36:01 (R-1) and the Benefit Regulations 1969 (R-2). Carries certified eligibility (BR-1/2/8/9/11) and calculation (BR-3/4/5/10) rules; BR-3's OAP floor is flagged **UNRESOLVED (Contradiction C-2)**. All calc/eligibility rules NEEDS SME CERTIFICATION. | B-1..4/R-1/R-2/BR-1..11 | P_LTB_CLAIM |
| C_SURV | Survivors, Death & Funeral benefit adjudication | core | Determine and pay Survivors' Pension/Grant (B-5/B-6), Industrial Death Benefit (B-7) and Funeral Benefit (B-8). Keeps the Survivors (B-5) vs Industrial-Death (B-7) rule attribution distinct (BR-19 → B-5; BR-20/BR-21 → B-7, GM annuity approval A-7). BR-14 (widower minimum age) is **UNRESOLVED and NOT built (Contradiction C-3)**. | B-5..8/BR-12..24 | P_SURV_CLAIM |
| C_STB | Short-Term benefit adjudication (Sickness, Maternity, Care) | core | Determine and pay Sickness Benefit (B-11), Sickness Medical Care (B-12), Maternity Benefit/Grant (B-16/B-17) and grouped Medical/Dental/Spectacle Care (B-18..B-23). Carries certified eligibility/rate/duration/deadline rules; BR-50 de-duplicated into BR-29. The regrouped/batch process (BR-41/P-11) is **NOT built (defer -- needs source)**. | B-11/12/16..23/BR-29..50 | P_STB_CLAIM |
| C_IND | Industrial benefit adjudication (Injury, Med Care, Disablement, Constant Attendance) | core | Determine and pay Injury Benefit (B-13), Injury Medical Care (B-14), Disablement Pension/Grant (B-9/B-10), Constant Attendance (B-15) and Provisional Assessment (B-24). Self-employed persons excluded (BR-34). Carries the Disablement rules BR-25/26/27 (BR-26 rounding = multiple of 10, human-corrected). All eligibility/calc rules NEEDS SME CERTIFICATION. | B-9/10/13/14/15/24/BR-25..51 | P_IND_CLAIM |
| C_CARICOM | CARICOM totalisation benefit adjudication | core | Decide CARICOM Partial Pension (Disablement) claims (B-25) via the CA1400F5 Action Sheet (F-10) calculation (BR-28), with electronic data exchange with reciprocating CARICOM schemes (BM-09) replacing the manual paper exchange and un-integrated CARICOM desk. | B-25/F-10/BR-28/BM-09 | P_CARICOM |

### 4.2 Shared benefit spine

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_ELIG | Eligibility determination & benefit calculation | core | The shared, automated eligibility/contribution-count check (BM-07) and benefit-calculation engine invoked by every branch claim, replacing manual NI-Clerk verification (BR-52/P-10). Rate/threshold/ceiling values are read from the governed parameter register (BM-16), which explicitly does **not** resolve Contradictions C-1 (ceiling) or C-2 (OAP floor). | BM-07/BM-16/BR-52 | P_ELIG_CALC |
| C_MEDEVID | Medical evidence & provider management | core | Electronic exchange of medical evidence (BM-08), real-time practitioner-registration verification at upload (BM-14), Medical Board disablement assessment (BR-25/26/27), and self-service institutional group-claim provider onboarding + periodic compliance renewal (BM-15). | F-7/F-8/BR-25..27/BM-08/BM-14/BM-15 | P_MED_EVIDENCE, P_PROVIDER_ONBOARD |
| C_ADJUD | Claim adjudication, approval, appeals & status | core | Route claims through the internal approval hierarchy (Benefits Officer A-5, NI Clerk A-8, Medical Board A-6, General Manager A-7), approve and authorize payment, expose claimant-visible status/notifications (BM-02), and provide a documented grievance/appeal path for contested discretionary decisions (BM-06). | A-5/A-6/A-7/A-8/BM-02/BM-06 | P_ADJUDICATE, P_APPEAL |
| C_PAY | Benefit disbursement & payment management | core | Disburse benefits with direct bank/mobile transfer as the default (BM-13), extending the EFT Bulk Import channel (BR-54), while carrying the certified Pension Order Book/Life Certificate (BR-7), voucher encashment (P-7) and Nomination of Person to Act (BR-53/P-8). Undrawn Benefit (B-26) is **NOT built (defer -- needs source)**. | BR-7/BR-53/BR-54/P-7/P-8/P-12/DE-14/BM-13 | P_PAY |

### 4.3 Benefit data & governance

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_GOV | Benefit data, parameters, case history & staff access | core | Govern the benefit data model (legacy `BN_*` schema DE-1..DE-13 and EFT file DE-14), the versioned/effective-dated rate/threshold/ceiling parameter register (BM-16), diagnosis/case-linked longitudinal claim history (BM-18), function/attribute-based staff access control (BM-17) and claimant auth via unified Keycloak (BM-05). C-1 and C-2 are held **UNRESOLVED** as parameters pending SME, never guessed. | DE-1..14/BM-16/BM-17/BM-18/BM-05 | P_DATA_GOV, P_ACCESS_GOV |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| claimant | Insured Person / Claimant | External · Claimant | Claim the benefit I am entitled to (Old Age, Invalidity, Sickness, Maternity, Injury, etc.) without carrying paper between offices, and see where my claim stands | Yes |
| employer | Employer | External · Claim contributor | Complete my part of an employee's claim (Statement of Earnings SB1, Notice of Accident IB1) electronically instead of on paper | Yes |
| selfemployed | Self-Employed Person | External · Claimant | Claim short-term / medical-care benefits with my declared income and contribution record verified against the ledger rather than manually against receipts | Yes |
| survivor | Survivor / Dependant | External · Claimant (death-triggered) | Claim the Survivors' Pension/Grant, Industrial Death Benefit or Funeral Benefit I am entitled to after the death of an insured person | Yes |
| pensioner | Pensioner / Nominee | External · Payee | Receive my pension by bank/mobile transfer by default, renew my Life Certificate without an unnecessary office visit, and nominate someone to act when I cannot attend | Yes |
| provider | Medical Practitioner / Care Provider | External · Evidence & institutional provider | Submit medical certificates electronically, have my registration verified automatically, and onboard/renew my institution as a group-claim provider without undocumented manual paperwork | Yes |
| benefitsofficer | Benefits Officer / Medical Board / General Manager | Internal · Adjudication & approval hierarchy | Adjudicate, verify eligibility, assess medical evidence, approve and authorize benefit payments with case visibility and a defined appeals path | No |

**Note on persona collapse (S-1d, architect-approved).** The internal hierarchy (Benefits Officer A-5, NI Clerk A-8, Medical Board/Adviser A-6, General Manager A-7) is collapsed into one `benefitsofficer` persona, with specific statutory roles preserved as step actors and rule text (e.g. the General Manager's BR-21 annuity-substitution power remains an explicit rule edge, not lost to the fold) -- the same precedent set and approved in registration's `regofficer` persona. A-6 (Medical) legitimately appears in **two** personas -- as external certifier under `provider` and as the internal Medical Board under `benefitsofficer` -- since those are genuinely different capacities.

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Data scope (derived from triggered processes; see §8.3) | Trace |
|---|---|---|---|---|---|---|
| J-LTB | Claimant | Claim a Long-Term benefit (Old Age / Invalidity) | Old Age (OAP/OAG) or Invalidity (INP/ING) claim submitted, eligibility and rate determined against certified rules, decision and pension/grant payment issued with status visibility | T-LTB1..4 | ben_person, ben_benefit, ben_claim, ben_contribution, ben_parameter, ben_payment | P-1/P-2; BR-1..11; BM-01/BM-07 |
| J-SURV | Survivor / Dependant | Claim a death-triggered benefit (Survivors / Industrial Death / Funeral) | Survivors' Pension/Grant (B-5/B-6), Industrial Death Benefit (B-7) and/or Funeral Benefit (B-8) claim submitted and decided, with the Survivors vs Industrial-Death rule attribution kept distinct | T-SURV1..3 | ben_person, ben_beneficiary, ben_benefit, ben_claim, ben_contribution, ben_parameter | B-5/B-6/B-7/B-8; BR-12..24 |
| J-STB | Claimant | Claim a Short-Term benefit (Sickness / Maternity / Care) | Sickness (SIB), Sickness Medical Care, Maternity (MAB/MAG) or grouped Medical/Dental/Spectacle Care claim submitted with electronic medical certificate and employer statement, decided and paid | T-STB1..3 | ben_person, ben_benefit, ben_claim, ben_carecoupon, ben_contribution, ben_disablement, ben_medevidence, ben_provider | P-3/P-11; BR-29..50; BM-01/BM-08 |
| J-IND | Claimant | Claim an Industrial benefit (Injury / Med Care / Disablement / Constant Attendance) | Injury (INB), Injury Medical Care (IMC), Disablement (DSP/DSG), Constant Attendance (CAB) or Provisional Assessment claim submitted, Medical Board assessment obtained where required, decided and paid | T-IND1..4 | ben_person, ben_benefit, ben_claim, ben_disablement, ben_medevidence, ben_provider | P-4/P-5/P-6; BR-25..46/51; BM-01/BM-08 |
| J-CARICOM | Claimant | Claim under the CARICOM totalisation agreement (Disablement) | CARICOM Partial Pension (Disablement) claim decided via the Action Sheet calculation, with data exchanged electronically with the partner scheme instead of on paper | T-CAR1..3 | ben_person, ben_claim, ben_disablement | P-9; B-25; BR-28; F-10; BM-09 |
| J-PAY | Pensioner / Nominee | Receive & manage my benefit payment | Benefit disbursed by EFT/bank/mobile as the default method, Life Certificate renewed, and a Person Nominated to Act appointed where the pensioner cannot attend | T-PAY1..3 | ben_person, ben_payment | BR-7/BR-53/BR-54; P-7/P-8/P-12; DE-14; BM-13 |
| J-PROV | Medical Practitioner / Care Provider | Onboard as a provider & submit medical evidence | Medical practitioner/institution onboarded with a system-issued code and periodic compliance renewal, and medical evidence submitted electronically with practitioner registration verified in real time | T-PROV1..3 | ben_disablement, ben_medevidence, ben_provider | F-4/F-7/F-8; BM-08/BM-14/BM-15 |
| J-OFF | Benefits Officer / Medical Board / General Manager | Adjudicate, approve & authorize benefit payment | Claims routed through the approval hierarchy, eligibility/contribution counts verified, medical evidence and disablement percentage assessed, payments approved and authorized, and appeals handled | T-OFF1..4 | ben_appeal, ben_claim, ben_contribution, ben_disablement, ben_medevidence, ben_parameter, ben_payment, ben_provider | P-10; BR-52; A-5/A-7/A-8; BM-02/BM-06/BM-07 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`). The "Data scope" column is derived (§8.3), not a graph field in its own right: it takes each journey's own touchpoints, follows the processes they `trigger`, and unions those processes' `data` edges (no `journeys` qualifiers are present anywhere in the benefits graph, so no edge is journey-scoped -- every entity a shared process reads/writes is reachable from every journey that triggers it).

## 7. Systems Landscape

| ID | System | Type | Mastered data entities |
|---|---|---|---|
| portal | NIS benefits self-service portal (BM-01 digital claim channel -- enhancement) | channel | -- |
| officeapp | NIS local-office / branch claim application (as-is in-person intake) | channel | -- |
| benefitslegacy | NIS legacy Benefits Division system (Progress/4GL, `BN_*` tables) -- source of DE-1..DE-13 | legacy | -- |
| core | NIS target benefits core domain services | core | ben_disablement, ben_carecoupon, ben_medevidence, ben_provider |
| rulesengine | Rules-as-code eligibility & parameter engine (BM-07/BM-16) -- candidate reuse of a shared cross-cutting rules engine, **resolved by the Weaver** | core | ben_parameter |
| interop | Interoperability / data-exchange layer (contribution ledger, CARICOM schemes BM-09, medical-practitioner register BM-14) | external | -- |
| casemgmt | Claim & appeal case management + status tracking (BM-02/BM-06) | core | ben_claim, ben_appeal |
| notify | Notification hub (SMS/mobile + email) -- claim-status notifications (BM-02) | core | -- |
| payments | Benefit disbursement / EFT & bank-lodgement gateway (S-3 EFT channel, BM-13) | core | ben_payment |
| authgw | Unified Guyana Keycloak identity & staff RBAC (BM-05/BM-17) -- reuse of the whole-of-government identity, **resolved by the Weaver** | external | -- |
| mdm | Master data management (insured person, employer, beneficiary, benefit register) -- candidate reuse of the cross-cutting MDM, **resolved by the Weaver** | core | ben_person, ben_benefit, ben_beneficiary, ben_contribution |

Note the graph's own language for `rulesengine`, `authgw` and `mdm`: each is a **candidate** reuse of a cross-cutting/whole-of-government platform, with the actual reuse decision left to the Weaver -- unlike registration, where the equivalent systems are recorded as already-confirmed reuse. This BRD preserves that distinction rather than treating benefits' platform reuse as settled.

## 8. Data Entities & Mastering Strategy

### 8.1 Entities & mastering

| ID | Entity | Master system | Description |
|---|---|---|---|
| ben_person | Insured person / claimant reference | mdm (candidate cross-cutting reuse) | Reference to the insured person/claimant (A-1) a benefit claim is filed by/for. **Cross-capability boundary** -- corresponds to the cross-cutting/registration canonical `insured` person; the Weaver resolves the shared entity by official code (NIS number). mode=to-be. |
| ben_benefit | Benefit-type definition & code register | mdm | Register of the 25 certified benefit types and codes (OAP/OAG, INP/ING, SUP/SUG, DTP, FUG, DSP/DSG, SIB, Sickness Med Care, INB, IMC, CAB, MAB/MAG, MCC/MCP/SCC/SCP/DCC/DCP, PAS, CARICOM Partial Pension), governed by Cap. 36:01 (R-1) / Benefit Regulations 1969 (R-2). B-26 (Undrawn Benefit) is **NOT included** (deferred needs source). mode=to-be. |
| ben_claim | Benefit claim / case record | casemgmt | The benefit claim tracked as a case through intake, eligibility, adjudication, approval and payment. Folds legacy `BN_MASTER`/`BN_DETAIL_L`/`BN_DETAIL_G`/`BN_GROUP_CLAIM`/`BN_CLAIM`/`BN_LTB`/`BN_STB` tracking tables. Extended with diagnosis/case-linked longitudinal history (BM-18). mode=to-be. |
| ben_beneficiary | Beneficiary / survivor / dependant record | mdm | Survivor/dependant beneficiary record (widow, widower, orphan, child) -- folds legacy `BN_SURVIVOR` (DE-4). Supports Survivors' (B-5/B-6) and Industrial Death (B-7) entitlement determination. mode=to-be. |
| ben_disablement | Disablement & Medical-Board assessment record | core | Disablement claim & assessment-period record -- folds legacy `BN_DISABLEMENT`/`BN_DISABLEMENT_PERIOD` (DE-5). Holds the Medical-Board percentage assessment (BR-25/26/27) and CARICOM assessment (BR-28). mode=to-be. |
| ben_carecoupon | Medical / Spectacle / Dental care claim & coupon detail | core | Grouped-care claim and coupon detail -- folds legacy `BN_SPECTACLE_CARE_DETAILS` (DE-6). Supports MCC/MCP/SCC/SCP/DCC/DCP claims. Reimbursement rate tables remain **deferred needs source (GAP-11)**. mode=to-be. |
| ben_medevidence | Medical evidence, certificate & practitioner record | core | Electronic medical evidence -- digital SB6/SB6A1 (F-4, deferred field body), MED.11 (F-7), MED.12 (F-8) -- plus the certifying-practitioner record verified against an authoritative register (BM-14). Folds legacy `BN_DOCTOR`/`BN_MED_BOARD_N`/`BN_MED_NOTES` (existence-only, within DE-13). mode=to-be. |
| ben_provider | Institutional group-claim provider register | core | Register of institutional group-claim providers with system-generated unique institution codes, onboarding status and compliance-renewal state (BM-15). **Corpus-silent in the as-is** (no legacy schema) -- a genuinely new entity. mode=to-be. |
| ben_payment | Benefit payment: voucher / cheque / EFT lifecycle | payments | Benefit payment lifecycle -- folds legacy `BN_CHEQUES` family (DE-11), `BN_BANK`/`BN_LODG_INFO` (DE-12) and the EFT Bulk Import file (DE-14, BR-54). Direct bank/mobile transfer is the default (BM-13). mode=to-be. |
| ben_appeal | Appeal / grievance record | casemgmt | Appeal/grievance record for contested benefit decisions -- folds legacy `BN_APPEAL` (DE-10). Instrumented as the documented, staged, trackable appeal path (BM-06). mode=to-be. |
| ben_parameter | Benefit rate / threshold / ceiling parameter register | rulesengine (candidate cross-cutting reuse) | Versioned, effective-dated register of benefit rates, thresholds, grant amounts and ceilings (BM-16), read by the eligibility/calculation engine instead of hard-coded values. **HOLDS AS UNRESOLVED, pending SME: the insurable-earnings ceiling (Contradiction C-1) and the OAP rate floor (Contradiction C-2).** mode=to-be. |
| ben_contribution | Contribution / wage-history basis | mdm | Contribution and wage history used as the basis for eligibility/rate calculation -- folds legacy `BN_LTB_WAGES`/`BN_STB_WAGES` (DE-8/DE-9). **Cross-capability boundary with the contributions slice** -- carried forward for the Weaver to resolve against the canonical contributions ledger, NOT resolved within benefits (like registration's G-7). mode=to-be. |

### 8.2 The two cross-capability boundaries (carried forward to the Weaver)

Two entities are explicitly flagged in the graph as boundaries this capability does **not** resolve on its own:

| Entity | Boundary | What benefits carries; what is deferred |
|---|---|---|
| ben_person | Insured person / claimant reference | Carried as a reference to A-1 (§1 batch). Corresponds to the cross-cutting/registration canonical `insured` person -- resolved against the shared entity **by official code (NIS number)** only when the **Weaver** stitches the master graph. |
| ben_contribution | Contribution / wage-history basis | Carried as the legacy `BN_LTB_WAGES`/`BN_STB_WAGES` schema and read (`R`) by every eligibility/calculation touchpoint. Explicitly marked a **cross-capability boundary with the contributions slice**, not resolved within benefits -- carried forward for the Weaver, the same precedent as registration's G-7. |

### 8.3 Per-journey data scope (derived)

See §6 for the full table. Since no process data edge in the benefits graph carries a `journeys` qualifier, each journey's reach is simply the union of the `data` edges on every process its own touchpoints trigger -- no journey-specific exclusion applies (contrast with registration's REG-COR-1 or cross-cutting's COR-1, where scoped edges exclude certain journeys from certain entities).

## 9. Benefits Business Rule Themes

The graph carries **54 typed rules** across the 13 processes (some nested inside process steps), distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| policy | 22 | BM-08 (electronic medical-evidence exchange) |
| eligibility | 19 | BR-1/BR-2 (OAP/OAG eligibility) |
| calculation | 10 | BR-3 (OAP rate structure, floor UNRESOLVED) |
| validation | 2 | BM-14 (practitioner-registration verification) |
| routing | 1 | A-5/A-6/A-7/BR-21 (approval hierarchy) |

**NEEDS SME CERTIFICATION.** 28 process-level rule nodes in `06_tobe.json` carry an explicit `cert: "NEEDS SME CERTIFICATION"` property (several nodes bundle a pair of related as-is rule IDs, e.g. `BR-1/BR-2`, `BR-4/BR-5`, `BR-26/BR-27`); `06_tobe.md`'s own reconciliation counts these as **38 distinct high-stakes rule IDs** carrying the flag forward (the 40 `tier: review` certified rows, minus BR-14 which is not built/deferred, minus BR-50 which is de-duplicated into BR-29). Among the 38, **BR-3** additionally carries an UNRESOLVED-floor flag (Contradiction C-2), and **BR-26** carries the human-corrected value (disablement percentage rounds to the nearest multiple of **10**, not 5, per the 2026-07-09 human correction agreed by both D2 and D4 p.46).

> **Editorial note (Projector), corrected 2026-07-09:** an earlier draft of `06_tobe.json` `meta.takeaway` described this population as "39" flagged NEEDS SME CERTIFICATION, inconsistent with `06_tobe.md`'s own reconciliation of **38**. The upstream text has since been corrected to 38, matching the count above.

## 10. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System |
|---|---|---|---|---|
| P_LTB_CLAIM | Claim & determine a Long-Term benefit (Old Age / Invalidity) | C_LTB -- Long-Term benefit adjudication | journey | core |
| P_SURV_CLAIM | Claim & determine a death-triggered benefit | C_SURV -- Survivors, Death & Funeral benefit adjudication | journey | core |
| P_STB_CLAIM | Claim & determine a Short-Term benefit (Sickness / Maternity / Care) | C_STB -- Short-Term benefit adjudication | journey | core |
| P_IND_CLAIM | Claim & determine an Industrial benefit | C_IND -- Industrial benefit adjudication | journey | core |
| P_CARICOM | Decide a CARICOM totalisation (Disablement) claim | C_CARICOM -- CARICOM totalisation benefit adjudication | journey | core |
| P_ELIG_CALC | Automated eligibility & benefit calculation | C_ELIG -- Eligibility determination & benefit calculation | journey | rulesengine |
| P_MED_EVIDENCE | Submit & assess medical evidence; verify practitioners | C_MEDEVID -- Medical evidence & provider management | journey | core |
| P_PROVIDER_ONBOARD | Onboard & renew institutional group-claim providers | C_MEDEVID -- Medical evidence & provider management | journey | core |
| P_ADJUDICATE | Adjudicate, approve & authorize benefit payment | C_ADJUD -- Claim adjudication, approval, appeals & status | journey | casemgmt |
| P_APPEAL | Handle a benefit-decision grievance / appeal | C_ADJUD -- Claim adjudication, approval, appeals & status | journey | casemgmt |
| P_PAY | Disburse benefit & manage payment | C_PAY -- Benefit disbursement & payment management | journey | payments |
| P_DATA_GOV | Govern benefit data, parameters & case history | C_GOV -- Benefit data, parameters, case history & staff access | independent | mdm |
| P_ACCESS_GOV | Govern staff access & claimant identity | C_GOV -- Benefit data, parameters, case history & staff access | independent | authgw |

Per standing scope, this projection produces the interactive map and this BRD only -- no PRDs or backlog are generated for `benefits`. Full per-process rule text, step detail and provenance are rendered in the interactive map (`07_map.html`) and are fully present in `06_tobe.json`.

## 11. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open/dropped items **already asserted inside the to-be graph's own node text** (the `06_tobe.json` `deferred` block, individual `rule.open` properties, and node `desc` fields) or in the architect's disposition notes on `06_structure_proposal.md`. Resolution is upstream (a scoped Excavator/SME re-run, or a stakeholder conversation while drafting downstream artifacts) -- never a Projector patch. Nothing below is resolved, guessed, or filled in by this BRD.

### 11.1 The three open contradictions (kept unresolved, per S-8a)

| ID | Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|---|
| C-1 | Insurable-earnings ceiling (D4 states 220,000/month vs. an external source at 280,000) | defer -- needs SME | Held UNRESOLVED in `ben_parameter`, and on capability `C_ELIG` and process `P_DATA_GOV` (BM-16 -- explicitly architecture-only, asserts neither value) | SME confirmation of the currently effective ceiling |
| C-2 / BR-3 floor | OAP rate floor ("50% of Public Service Minimum Wage", D4-only after D6 exclusion, marked "subject to change") | defer -- needs SME | BR-3 is built as calc **STRUCTURE only** on `P_LTB_CLAIM`/`C_LTB` (40% of relevant wage + 1%/50 contributions above 750, ceiling 60% AWIE); the floor value itself carries `open: "C-2 — OAP rate floor UNRESOLVED, pending SME"` and is never asserted as an operative number | SME confirmation of the operative floor value |
| C-3 / BR-14 | Survivors' Pension widower minimum age (D4 p.12 says "over 45"; D2 says "over 55") | defer -- needs SME | An explicit `open` rule on `P_SURV_CLAIM`/`C_SURV`: "OPEN -- NOT BUILT ... NO value is asserted here." Every other Survivors rule is built; only the widower age is held open. EXP-45's "45+" is noted as intent-only and does **not** resolve it. | Scoped Excavator/SME re-run |

### 11.2 The CARICOM-scope gap (architect note, `06_structure_proposal.md`)

The architect's disposition of S-8 records a finding that is **kept open, not resolved**, rather than blocking the structure gate: **only the CARICOM Disablement (Partial Pension) benefit is modelled in J-CARICOM/P_CARICOM/C_CARICOM** -- **14 of the 15 CARICOM Action-Sheet forms were unread** during certification (GAP-01/S-2d). The graph's own `deferred` block folds this into its `GAP-01..GAP-18` bucket ("14 CARICOM forms, P300F3 variants, form bodies, rate/code tables ... deferred needs source"). The architect's own words (2026-07-09): *"the CARICOM-scope gap (only Disablement modeled, 14/15 Action-Sheet forms unread, per GAP-01/S-2d) ... [is] kept as [an] open gap, not resolved now. Decision: verify these with stakeholders when drafting the BRD from this graph, rather than blocking the structure gate on them today."* This BRD carries that verification flag forward rather than treating CARICOM totalisation as fully scoped -- stakeholders should confirm whether the other 14 CARICOM benefit types need to be modelled in a future iteration.

### 11.3 Dropped enhancements (per §2G, "ignored for now" -- product lead)

| ID | Item | Disposition | Where it is represented |
|---|---|---|---|
| BM-03 | Digital/biometric life-certificate renewal | drop -- ignored for now | Noted on touchpoint T-PAY2 as dropped; not built. Revisit if the life-certificate pain point is pursued. |
| BM-04 | "Notify once" death-triggered multi-benefit initiation | drop -- ignored for now | Not built anywhere in the graph. Revisit if Survivors/Death/Funeral initiation is rescoped. |
| BM-10 | Publish NIS-side turnaround targets | drop -- ignored for now | Not built. Revisit as a policy/transparency question. |
| BM-12 | Reuse civil-registration data (avoid repeat document submission) | drop -- ignored for now | Not built (in tension with EXP-51). Revisit if that tension is resolved. |

### 11.4 Other deferred items (needs-source / dropped, carried in the graph's `deferred` block)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| B-26 | Undrawn Benefit (voucher re-issue to nominee) | defer -- needs source | Open item on `P_PAY`/`C_PAY`; not built. The real source `Application_for_Undrawn_Benefit.pdf` was not read; D8 states no undrawn-benefit rule. | Reading that source document |
| F-4 | SB6 / SB6A1 Medical Certificate field body | defer -- needs source | Role referenced on `P_MED_EVIDENCE`; the form's role is described (D4 p.19-21) but its field body was never transcribed. Fields not built. | Pulling and transcribing the form body |
| BR-41 / P-11 | Regrouped/batch short-term claim processing (SCC/SCP/DCC/DCP/MCC/MCP/IMC) | defer -- needs source | Open item on `P_STB_CLAIM`/`C_STB`; rests solely on D3, unrelocatable this pass. Indirectly corroborated by `DE-7` (`BN_GROUP_CLAIM`) but not built as a rule. | Relocating D3 (or its June-29 duplicate) |
| GAP-01..GAP-18 | 18 open gap-ledger rows (14 CARICOM forms per §11.2 above, P300F3 variants, form bodies, rate/code tables, `BenefitsList.xlsx`, unextracted D4 Disablement/Industrial-Death sections, ~20 further `BN_*` tables, quarantined S-2 Bank-of-Guyana rate source, etc.) | defer -- needs source | Flagged in adjacent node descriptions where relevant: GAP-11 in `ben_carecoupon`; GAP-16/GAP-17 in `P_DATA_GOV`; GAP-07/GAP-15 in `P_PROVIDER_ONBOARD`. Not built as content anywhere. | Scoped Librarian/Excavator re-run |
| GAP-19 / BR-55 | D6 benefit-code abbreviation cross-check table | **drop** | Excluded entirely -- redundant, since the benefit codes are independently attested by D1/D2. | n/a -- dropped |

### 11.5 Cross-capability boundaries not resolved here (see §8.2)

`ben_person` (canonical insured/claimant, resolved against registration's `insured` by NIS number) and `ben_contribution` (contribution/wage-history basis, resolved against the contributions slice's canonical ledger) are both explicitly carried forward for the **Weaver** rather than settled within `benefits`.

## 12. Structural Choices Disposed at the Architect Gate

Every structural choice in `06_structure_proposal.md` (S-0 through S-8) was disposed **A -- approve, unchanged** on 2026-07-09. The load-bearing ones, reflected throughout this BRD:

- **S-0** -- benefits modelled as five branch claim journeys over a five-capability shared spine (§3, §4).
- **S-1d** -- the internal hierarchy collapsed into one `benefitsofficer` persona, roles preserved in rule text (§5).
- **S-2c** -- Survivors + Industrial-Death + Funeral folded into one death-triggered journey (J-SURV), with the BR-19→B-5 / BR-20+21→B-7 rule attribution correction (§4.1, §6).
- **S-2d** -- CARICOM totalisation kept as its own journey (J-CARICOM), not folded into Industrial Disablement, because of its distinct cross-border data exchange, its own Action Sheet and calculation, and a partner-scheme actor -- but see the CARICOM-scope gap the architect flagged as still open (§11.2).
- **S-3** -- touchpoint ordering within each journey is Composer inference (not a stated as-is fact), explicitly labelled as such and left open to revision.
- **S-4/S-7** -- the shared-spine capability/process set (C_ELIG, C_MEDEVID, C_ADJUD, C_PAY, C_GOV) follows directly from S-0.
- **S-6/S-6b** -- all twelve data entities master in the target-state platforms being designed by this project (mdm/casemgmt/core/payments/rulesengine/authgw), not the legacy `benefitslegacy` system, consistent with how registration was already mastered (§7, §8.1).
- **S-8a/b/c** -- the three open contradictions, the gap-ledger rows and the dropped enhancements are all kept **open**, per §11 above -- none resolved or blocked on at the structure gate.

## 13. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `new-from-intent`, `new-from-standard`); `file`/`locator` cite the certified as-is fact or sourced benchmark the content traces to. Full persona-level provenance follows (all seven personas); full per-node provenance for every touchpoint, process, capability and data entity is in `06_tobe.json` (reproduced in `06_tobe.md`'s dual-provenance tables).

**claimant -- Insured Person / Claimant**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-1 Insured Person/Claimant) | 02_certified.md | A-1 (D4 p.3) |
| new-from-intent BM-01 digital claim channel (§2G, APPROVED) | 04_enhancements.md | BM-01 (GOV.UK Service Standard pts 3-4) |

**employer -- Employer**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-2 Employer) | 02_certified.md | A-2 (D4 p.20-22) |
| new-from-intent BM-08 electronic medical/employer evidence exchange (§2G, APPROVED) | 04_enhancements.md | BM-08 (UK digital fit note) |

**selfemployed -- Self-Employed Person**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-3 Self-Employed Person; BR-52 self-employed vetting) | 02_certified.md | A-3 (D10); BR-52 (D10) |
| new-from-intent BM-07 automated eligibility/contribution check (§2G, APPROVED) | 04_enhancements.md | BM-07 (GovStack/OpenSPP DPI) |

**survivor -- Survivor / Dependant**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-12 Survivor/Dependant) | 02_certified.md | A-12 (D4 p.11-13) |
| carry §2A/2B Survivors + Industrial-Death + Funeral rules (BR-12..24) | 05_decision_log.md | 2A BR-12/13/15/17/22; 2B BR-16/18/19/20/21 |

**pensioner -- Pensioner / Nominee**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-9 Pensioner, A-10 Person Nominated to Act; BR-7/BR-53; P-7/P-8) | 02_certified.md | A-9/A-10 (D8); BR-7 (D4 p.5); BR-53 (D8) |
| new-from-intent BM-13 EFT/mobile disbursement default (§2G, APPROVED) | 04_enhancements.md | BM-13 (ISSA ICT Guidelines; UNDP DPI) |

**provider -- Medical Practitioner / Care Provider**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-6 Medical Adviser/Board/Referee) | 02_certified.md | A-6 (D9) |
| new-from-intent BM-08 e-medical-evidence, BM-14 practitioner verification, BM-15 provider onboarding (§2G, APPROVED) | 04_enhancements.md | BM-08 (UK fit note); BM-14 (UK GMC register); BM-15 (CAQH ProView) |

**benefitsofficer -- Benefits Officer / Medical Board / General Manager**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch A-5 Benefits Officer, A-7 General Manager, A-8 NI Clerk; A-6 Medical Board) | 02_certified.md | A-5 (D1); A-7 (D4 p.15,51-53); A-8 (D10); A-6 (D9) |
| new-from-standard BM-06 appeals path, BM-17 function-based access (§2G, APPROVED) | 04_enhancements.md | BM-06 (US SSA appeals); BM-17 (NIST RBAC) |

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/benefits/07_map.html` were generated mechanically from `outputs/benefits/06_tobe.json` (architect-approved, `GATE: APPROVED 2026-07-09` on `06_structure_proposal.md`; `06_tobe.json` validated via `tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 7 personas / 8 journeys / 27 touchpoints / 10 capabilities / 13 processes). Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this run.

Please review specifically for:

1. **The three open contradictions stay open** (§11.1) -- confirm C-1 (ceiling), C-2/BR-3 (OAP floor) and C-3/BR-14 (widower age) all read as unresolved flags, not as silently-asserted values, anywhere this BRD or the map surfaces them.
2. **The CARICOM-scope gap is carried forward, not buried** (§11.2) -- confirm the architect's own finding (only Disablement modelled; 14/15 Action-Sheet forms unread) is visible here for the stakeholder conversation the architect deferred it to, rather than looking resolved by the existence of J-CARICOM.
3. **The four dropped enhancements stay absent** (§11.3) -- confirm BM-03/04/10/12 are not, anywhere in this BRD, described as built or in-scope, only as dropped-with-a-revisit-note.
4. **NEEDS SME CERTIFICATION flags are all preserved** (§9) -- spot-check a sample of the 38 high-stakes rule IDs (e.g. BR-3, BR-14 [not built], BR-26 [human-corrected]) against `06_tobe.json` to confirm the flag reads through unchanged.
5. **Capability/process/persona portfolio framing accuracy** at capability/portfolio altitude (§4-§10) against `06_tobe.json` and the architect's approved structure (§12).
6. **Cross-capability boundaries** (§8.2, §11.5) -- confirm `ben_person` and `ben_contribution` are presented as carried-forward-to-the-Weaver, not resolved within benefits.
7. That no content beyond the graph has been introduced, and that every editorial note in this document is clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption (map + BRD, per standing scope), or return with corrections -- any correction to graph *content* routes back through the decision log and a scoped Excavator/Arbiter re-run, never a hand-edit here.

# Business Requirements Document -- Contributions

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — contributions (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `contributions` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field, or of the architect's disposition text in `06_structure_proposal.md`. Where the source content itself references an open item -- an unresolved model, a disputed value, a dropped/deferred item, a gap held for a scoped re-run -- that is carried through verbatim as a flag for stakeholders. It is not a new finding added here, and nothing is filled in on the Projector's own initiative: an unresolved value stays unresolved, a dropped item stays absent.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content, GATE: APPROVED 2026-07-09, all 69 rows disposed -- 24-item auto-carry batch approved at a 33% sample; 45 item-by-item rows filled) and (b) a source `{file, locator}` (the certified as-is fact or sourced benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

**Standing scope note.** Per the standing engagement decision, the Projector produces the interactive map and this BRD only for this run. `07_backlog.md` and `07_prds/` are **not** generated for `contributions`.

## 1. Purpose & Title

The contributions to-be structure: how an employer and a self-employed person declare, submit, and pay National Insurance contributions, and how NIS reconciles, posts, and pursues them -- with the certified as-is rate/ceiling/deadline/reconciliation rules carried forward and the 17 approved enhancements composed as new capability. The disputed late-payment interest MODEL (BR-4) and the 4-way insurable-earnings ceiling confusion are surfaced as OPEN items, never silently resolved.

## 2. Executive Summary

*(Reproduced from `06_tobe.json` `meta.lede`, verbatim.)*

A composed to-be graph for the contributions capability. Content is APPLIED from the human-approved decision log (05_decision_log.md, GATE: APPROVED 2026-07-09, all 69 rows disposed; 24-item auto-carry batch approved at a 33% sample; 45 item-by-item rows filled): the 24 tier:auto nodes are carried; 10 of the 15 tier:review as-is nodes are carried (S-1, DE-14, DE-17, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7, BR-10), 7 of them preserving a NEEDS SME CERTIFICATION flag (DE-14, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7); the quarantined BR-9 is REPLACED by the corrected residual BR-9' (56 distinct effective-dated periods, ceiling moving far more often than the standard rates); the 17 approved enhancements (BM-01, 03-18) are added as mode=enhancement with dual provenance (as-is/corpus-gap citation + sourced benchmark). Deliberately NOT built as resolved: BR-4 (late-payment interest/penalty MODEL, defer — needs SME) — the 1.63% figure is attested but flat-1.63% vs "interest = 1% above the Bank of Guyana overdraft rate" (EXP-33) is unresolved, so NO rate/model is composed and BM-08 must not hard-code one; and the CEILING 4-way value confusion ($280,000 as-is BR-7/DE-14, $220,000 Benefits booklet, $220,000 intent EXP-49, $256,800 public FAQ SIG-01) — only BR-7's certified as-is $280,000/month eff. 01-JAN-2020 is carried as this capability's fact, with the 4-way dispute flagged UNRESOLVED for the Weaver (XREF-1/C-2/CEILING-4WAY). Not composed (dropped, capability-boundary): A-5 (Bank/lodgement recipient), DE-15 (TB_NEXT_NEWNO → Registration), DE-16 (electronic bank lodgement file → Benefits), P-3 (bank lodgement of pension payments → Benefits), and enhancement BM-02 (travels with DE-16 to Benefits) — each recorded in the deferred block with a re-enter route. Not fully specified (defer — needs source/SME): GAP-1 (Sage Accpac CSV), GAP-2-D7 (CS3 CSV data dictionary), GAP-6 (statutory clause text), GAP-7 (CS3 box-8 roll-up formula) appear as known-gap flags, not fabricated nodes. GAP-5 (form C100F1A CS R0 cross-capability duplicate with registration) carries the contributions-side fact and is flagged for the Weaver, NOT merged. Every node's rule/content traces to a decision-log id and a source {file, locator} (dual provenance, mode=to-be) in its prov block. The STRUCTURE — three journeys (employer, self-employed, internal officer), touchpoint ordering, and the six capability boundaries (four transactional + two shared-spine governance) — is the Composer's PROPOSAL, disposed at the architect gate (06_structure_proposal.md).

> **Editorial note (Projector, not part of the graph text above):** the architect gate has since recorded **`GATE: APPROVED (2026-07-09)`** on `06_structure_proposal.md`, disposing structural items S-0 through S-8 (all **A -- approve**, unchanged), which is why the Projector is running. The paragraph above is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

*(Reproduced from `06_tobe.json` `meta.takeaway`, verbatim, with paragraph breaks added for readability.)*

Contributions is modelled as **three journeys**: two external declare-and-pay journeys — **Employer contribution-schedule submission** (CS3, monthly/weekly/fortnightly) and **Self-employed income declaration & monthly contribution** (C100F1A) — plus the internal **Reconcile, post & pursue contributions** officer journey.

These invoke **six capabilities**: four transactional (**C_EMP** employer collection, **C_SE** self-employed collection, **C_RECON** reconciliation/posting/GL, **C_ARREARS** late-payment interest & arrears) and two shared-spine governance capabilities (**C_PARAM** rate/ceiling/penalty parameter governance, **C_DATA** data/interface/access/service governance) rather than re-modelling parameters and data plumbing per journey.

The certified as-is rules are carried as process rules (7 flagged NEEDS SME CERTIFICATION — DE-14, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7 — plus BR-10 and the corrected BR-9'). Two load-bearing OPEN items are surfaced not resolved: **BR-4** late-payment interest MODEL (deferred to SME — no rate/model built; blocks BM-08 hard-coding) and the **CEILING 4-way** value confusion (only the as-is $280,000 carried; the dispute is the Weaver's).

The 17 enhancements are woven in: structured real-time payroll interface (BM-01), API GL feed replacing the Sage batch (BM-03), unified Keycloak auth reuse (BM-04), real-time SE/VC eligibility checks (BM-05), legal e-signature (BM-06), versioned effective-dated parameter governance NOT resolving the ceiling (BM-07), fairness-gated interest engine NOT hard-coding a rate (BM-08), notification-as-a-service (BM-09), arrears case-management (BM-10), system-enforced segregation of duties (BM-11), governed integration bus (BM-12), real-time payment confirmation/digital receipt (BM-13), WCAG 2.2 AA (BM-14), reliability SLA (BM-15), multi-step save-and-return digital forms (BM-16), a canonical field-level data dictionary deliverable (BM-17), and compliance-culture reminder campaigns (BM-18).

**Structural stance (S-0, `06_structure_proposal.md`, architect-approved).** Contributions is modelled as **two external journeys** (Employer schedule submission J-EMP, Self-employed declaration/payment J-SE) plus **one internal journey** (Reconcile/post/pursue J-OFF), on a shared parameter/data spine. The four transactional capabilities invoke two shared-spine governance capabilities (`C_PARAM`, `C_DATA`) rather than each re-modelling parameter lookup and data plumbing -- mirroring how the benefits slice used shared `C_ELIG`/`C_GOV` spines rather than per-branch copies. The decision log carries **no `new-from-intent` disposition**, so the 50 EXP intent items -- including the whole Voluntary-Contributor onboarding journey (EXP-20..27) and the detailed arrears/DMU governance (EXP-31..36) -- are **not built as nodes**.

## 4. Capability Portfolio (Epics)

Six capabilities organize the contributions line of business into three domains, each tagged with a **reuse tier** as recorded on the node (`core` throughout).

### 4.1 Contribution collection (line of business)

| ID | Capability | Reuse tier | Description | Trace |
|---|---|---|---|---|
| C_EMP | Employer contribution-schedule collection | core | Collect employer monthly/weekly/fortnightly contribution schedules (CS3, F-1) under the NIS & Social Security Regulations (R-1 -- statutory clause text a DEFERRED gap, GAP-6). Carries certified rate rules (BR-1 employed 8.40%+5.60%, BR-2 special 1.50%), the 15th-day deadline/surcharge (BR-5), the certified ceiling (BR-7), effective-dated parameter handling (BR-9'), and submission media (BR-8). All rate/deadline/ceiling rules NEEDS SME CERTIFICATION. Digitised via BM-01/BM-16. | P-1/F-1/R-1/BR-1/BR-2/BR-5/BR-7/BR-8/BR-9' |
| C_SE | Self-employed contribution & income declaration | core | Collect self-employed annual income declarations and monthly contributions (C100F1A CS R0, F-2) under the Self-employed Regulations (R-2 -- clause text DEFERRED, GAP-6). Carries the certified self-employed rate (BR-3 12.50% from 01-JUN-2013), the 14-day-after-year-end deadline (BR-6), the certified ceiling (BR-7), and clerk certification (BR-10). BR-3/BR-6/BR-7 NEEDS SME CERTIFICATION. Digitised via BM-05/BM-16/BM-18. NOTE: F-2 is a cross-capability duplicate with registration (GAP-5) -- flagged for the Weaver, not merged. | P-2/F-2/R-2/BR-3/BR-6/BR-7/BR-10 |

### 4.2 Contribution processing & compliance (shared back office)

| ID | Capability | Domain (as recorded) | Reuse tier | Description | Trace |
|---|---|---|---|---|---|
| C_RECON | Contribution reconciliation, posting & finance/GL integration | Contribution processing (shared) | core | Reconcile confirmed remittances, post to individual contribution accounts, and feed the finance/GL ledger. Carries the reconciliation data model (DE-6/DE-7/DE-8) and individual-account summary (DE-9 IP_CONT_SUM), and clerk certification (BR-10). Enhanced with system-enforced segregation of duties (BM-11), an API-based GL feed replacing the unlocatable Sage batch (BM-03; GAP-1 known gap), and a governed integration bus (BM-12). | DE-6/DE-7/DE-8/DE-9/BR-10 |
| C_ARREARS | Late-payment interest & arrears / debt management | Compliance & collections (shared) | core | Detect late/non-payment and manage arrears. Carries the certified 15th-day surcharge trigger (BR-5). **OPEN -- NOT resolved:** the late-payment interest MODEL (BR-4) is DEFERRED to SME (flat 1.63% vs. "interest = 1% above the Bank of Guyana overdraft rate", EXP-33). No interest rate or model is composed. Enhanced with a fairness-gated interest engine (BM-08, un-parameterised until BR-4 is ruled), notification-as-a-service (BM-09), and arrears case management (BM-10). | BR-5; BR-4 (OPEN/deferred) |

### 4.3 Contribution data & governance (shared spine)

| ID | Capability | Reuse tier | Description | Trace |
|---|---|---|---|---|
| C_PARAM | Rate / ceiling / penalty parameter governance | core | Govern the effective-dated contribution rate/ceiling/penalty parameters. Carries the TB_CONTRIB table structure (DE-11) and the historical 56-row rate/ceiling table values (DE-14, NEEDS SME CERTIFICATION), plus the corrected residual BR-9' (56 distinct effective-dated periods; the ceiling changes far more frequently than the standard rates). Carries the certified as-is ceiling BR-7 ($280,000/mth eff. 01-JAN-2020). **OPEN -- NOT resolved here:** the CEILING 4-way value confusion ($280,000 as-is / $220,000 booklet / $220,000 intent EXP-49 / $256,800 FAQ SIG-01) is the Weaver's job (XREF-1/C-2/CEILING-4WAY). Enhanced with versioned effective-dated master-data governance (BM-07 -- a mechanism only, taking NO ceiling-value position). | DE-11/DE-14/BR-7/BR-9'; CEILING-4WAY (OPEN) |
| C_DATA | Contribution data, interfaces, access & service governance | core | Govern contribution data interfaces, identity/access, and service quality. Carries the electronic-submission data file (DE-17, layout inferred -- GAP-2-D7 known gap) and the legacy contribution-records system (S-1, name "NIMS" inferred/unverified). Enhanced with a canonical field-level data dictionary deliverable (BM-17, addressing GAP-2-D7/GAP-1), unified Keycloak identity & access reuse (BM-04), WCAG 2.2 AA accessibility (BM-14), and a published reliability/SLA standard (BM-15). | DE-17/S-1; GAP-2-D7 (open) |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| employer | Employer / Business | External · Contribution remitter | Submit my monthly/weekly/fortnightly contribution schedule (CS3) and pay by the 15th without re-keying my employee list each period, with a real-time receipt instead of a physical office trip | Yes |
| selfemployed | Self-Employed Person | External · Contribution remitter | Declare my annual income and pay my monthly 12.5% contribution online, with my identity and record verified against the ledger rather than certified by hand at a counter | Yes |
| contribofficer | Contributions / Records & Payments Officer | Internal · Certification, reconciliation, posting & arrears | Certify self-employed contributions, reconcile and post remittances to individual accounts with maker-checker controls, feed the finance ledger, and manage late-payment interest and arrears cases | No |

**Note on persona collapse (S-1b, architect-approved).** **N.I. Clerk (A-3)** and **Records & Payments Department (A-4)** are collapsed into the single internal `contribofficer` persona, with specific roles kept in step actors and rule text rather than proliferated as separate personas -- the same precedent as benefits' single `benefitsofficer` and registration's `regofficer`. **No Voluntary-Contributor persona and no Compliance/DMU persona are built** (S-1c): both are intent-only (EXP journeys C, D) and no `new-from-intent` disposition exists to ground them -- building them would invent nodes the decision log did not approve.

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Data scope (derived from triggered processes; see §8.3) | Trace |
|---|---|---|---|---|---|---|
| J-EMP | Employer | Submit & pay an employer contribution schedule (CS3) | Monthly/weekly/fortnightly CS3 schedule submitted against the certified rates and ceiling, contribution total computed, payment made with a real-time receipt, and late/arrears notices raised on failure | T-EMP1..4 | con_schedule, con_wageequiv, con_calendar, con_parameter, con_employer, con_payment, con_schedulefile | P-1/F-1; BR-1/BR-2/BR-5/BR-7/BR-8/BR-9'; BM-01/BM-16/BM-13/BM-09/BM-06 |
| J-SE | Self-Employed Person | Declare income & pay a self-employed contribution (C100F1A) | Annual income statement filed within 14 days of year-end and the monthly 12.5% contribution declared, certified and paid, with the record verified against the ledger | T-SE1..4 | con_account, con_parameter, con_contributor, con_payment | P-2/F-2; BR-3/BR-6/BR-7/BR-10; BM-05/BM-16/BM-13/BM-18/BM-06 |
| J-OFF | Contributions / Records & Payments Officer | Reconcile, post & pursue contributions | Confirmed remittances reconciled and posted to individual contribution accounts under maker-checker controls, the finance/GL ledger fed, and late-payment interest and arrears cases managed | T-OFF1..3 | con_recon, con_payment, con_account, con_schedule | BR-10; DE-6/7/8/9; BM-03/BM-08/BM-10/BM-11/BM-12 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`).

**On touchpoint ordering (S-3, architect-approved).** The certified as-is is paper-and-in-person and states no digital sequence. The account-before-submit ordering, the placement of the pay-then-notify step, and the officer step order are Composer **inferences**, flagged as such in `06_structure_proposal.md` and accepted at the architect gate.

## 7. Systems Landscape

| ID | System | Type | Mastered data entities |
|---|---|---|---|
| portal | NIS contributions self-service portal (BM-01/BM-16 digital submission -- enhancement) | channel | -- |
| esched | Legacy Electronic Schedule Submission channel (esched -- as-is; aging stack per SIG-02; fixed-width DE-17) | legacy | -- |
| contriblegacy | Legacy contribution-records system (S-1; name "NIMS" inferred/unverified) -- source of DE-1..DE-13 | legacy | -- |
| core | NIS target contributions core domain services | core | con_schedule, con_wageequiv, con_recon, con_calendar |
| rulesengine | Rate/ceiling/penalty parameter engine (BM-07) -- candidate reuse of a shared cross-cutting rules engine, **resolved by the Weaver** | core | con_parameter |
| interop | Governed data-exchange layer / integration bus (BM-12) across legacy system, ODS and finance; publishes the field-level data dictionary (BM-17) | core | con_schedulefile |
| casemgmt | Arrears & compliance case management + SLA/audit (BM-10) | core | -- |
| notify | Notification hub (email/SMS/in-app) -- reminders & demand notices (BM-09) | core | -- |
| payments | Contribution payment & digital-receipt gateway (BM-13 real-time confirmation) | core | con_payment |
| authgw | Unified Guyana Keycloak identity & staff access (BM-04) -- reuse of the whole-of-government identity, **resolved by the Weaver** | external | -- |
| finance | Finance / Sage ACCPAC general ledger (API feed BM-03; interface file unlocatable -- GAP-1) | external | -- |
| mdm | Master data (employer / contributor reference) -- canonical entities **resolved by the Weaver** | core | con_account, con_employer, con_contributor |

Note the graph's own language for `rulesengine`, `authgw` and `mdm`: each is a **candidate** reuse of a cross-cutting/whole-of-government platform, with the actual reuse decision left to the Weaver -- the same distinction preserved in the benefits and registration BRDs.

## 8. Data Entities & Mastering Strategy

### 8.1 Entities & mastering

| ID | Entity | Master system | Description |
|---|---|---|---|
| con_schedule | Contribution schedule (CS3) | core | Aggregate of the certified CS3 schedule tables -- CN_SCHED_DETL (DE-1), CN_SCHED_ERRORS (DE-2), CN_SCHED_FORTNIGHT/MTH/WK_DETAIL (DE-3), CN_SCHED_FORTNIGHT/MTH/WK_HEAD (DE-4). Holds the submitted employer schedule and per-line detail/errors. mode=to-be. |
| con_wageequiv | Wage equivalence reference | core | Aggregate of CN_WAGE_EQUIV (DE-5) and TB_WAGE_EQUIV (DE-13) -- wage-equivalence reference used in contribution computation. mode=to-be. |
| con_payment | Contribution payment history | payments | Aggregate of ER_PMT_HIST (DE-6) and OTH_PMT_HIST (DE-10) -- employer and other payment history. Today batch/history only; BM-13 adds real-time confirmation. mode=to-be. |
| con_recon | Employer reconciliation | core | Aggregate of ER_RECON_STAT (DE-7) and ER_RECON_SUM (DE-8) -- reconciliation status and summary. BM-11 adds maker-checker/approver-ID control fields absent in the as-is schema. mode=to-be. |
| con_account | Individual contribution account summary | mdm | IP_CONT_SUM (DE-9) -- the insured person's individual contribution summary, posted to during reconciliation. **Cross-capability:** the insured-person identity corresponds to the registration/cross-cutting canonical person; the Weaver resolves it by NIS number. mode=to-be. |
| con_calendar | Contribution calendar reference | core | Aggregate of TB_MONTH_WEEKS / TB_WEEKS_IN_MONTH / TB_WEEK_DATES (DE-12) -- the calendar reference for weekly/monthly/fortnightly period computation. mode=to-be. |
| con_parameter | Rate/ceiling/penalty parameter table | rulesengine | TB_CONTRIB table structure (DE-11) + the 56-row historical rate/ceiling/penalty values (DE-14). NEEDS SME CERTIFICATION on the values. Carries the certified as-is ceiling ($280,000/mth eff. 01-JAN-2020, BR-7) as the SOLE built value. **OPEN (Weaver):** the 4-way ceiling confusion ($280k/$220k/$220k/$256.8k, XREF-1/C-2/CEILING-4WAY) is NOT resolved. Governed under versioned effective-dating (BM-07). mode=to-be. |
| con_schedulefile | Contribution-schedule electronic-submission file | interop | DE-17 -- the CS3 electronic-submission data file (D7). Existence and structure verified; field boundaries INFERRED (no data dictionary -- GAP-2-D7, defer -- needs source). BM-17 proposes publishing a canonical field-level data dictionary; BM-01 replaces the fixed-width file with a structured interface. mode=to-be. |
| con_employer | Employer reference | mdm | Reference to the employer/business (A-1) a contribution schedule is filed by. **Cross-capability:** corresponds to the registration/cross-cutting canonical Employer -- the Weaver resolves the shared entity by official code. mode=to-be. |
| con_contributor | Self-employed / insured contributor reference | mdm | Reference to the self-employed person / insured contributor (A-2) filing an income declaration and contribution. **Cross-capability:** corresponds to the registration/cross-cutting canonical person; the Weaver resolves by NIS number. Note the C100F1A CS R0 form is a cross-capability duplicate (GAP-5). mode=to-be. |

### 8.2 The three cross-capability boundaries (carried forward to the Weaver)

Three entities are explicitly flagged in the graph (S-6c) as boundaries this capability does **not** resolve on its own:

| Entity | Boundary | What contributions carries; what is deferred |
|---|---|---|
| con_account | Individual contribution account summary | Carried as IP_CONT_SUM (DE-9). Corresponds to the registration/cross-cutting canonical insured person -- resolved by the **Weaver** by NIS number, same pattern as benefits' `ben_person`. |
| con_employer | Employer reference | Carried as a reference to A-1 (§1 batch). Corresponds to the registration/cross-cutting canonical Employer -- resolved by the **Weaver** by official code. |
| con_contributor | Self-employed / insured contributor reference | Carried as a reference to A-2 (§1 batch). Corresponds to the registration/cross-cutting canonical person, resolved by the **Weaver** by NIS number. Additionally flagged for GAP-5 (form duplicate) resolution at the same gate. |

### 8.3 Per-journey data scope (derived)

See §6 for the full table. As in benefits and registration, no process `data` edge in the contributions graph carries a `journeys` qualifier, so each journey's reach is the union of the `data` edges on every process its own touchpoints trigger. J-EMP's touchpoints (T-EMP1..3) all trigger `P_EMP_SCHED`; T-EMP4 is system-emitted (no trigger of its own). J-SE's touchpoints (T-SE1..3) all trigger `P_SE_CONTRIB`; T-SE4 is likewise system-emitted. J-OFF's touchpoints trigger `P_RECON` (T-OFF1/T-OFF2) and `P_ARREARS` (T-OFF3).

## 9. Contributions Business Rule Themes

The graph carries **31 typed rules** across the 6 processes (22 at process level, 9 nested inside process steps), distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| policy | 14 | BR-9' effective-dated parameter policy; BM-07/BM-08/BM-09/BM-10/BM-11 mechanism-only enhancements |
| calculation | 3 | BR-1/BR-2 (employer rate); BR-3 (self-employed rate) |
| deadline | 3 | BR-5 (15th-of-following-month); BR-6 (14-day-after-year-end) |
| control | 3 | BR-10 (clerk certification); BM-11 (segregation of duties) |
| threshold | 2 | BR-7 (insurable-earnings ceiling, built on P_EMP_SCHED and again on P_PARAM_GOV) |
| integration | 2 | BM-03/GAP-1 (API GL feed vs. unlocatable Sage batch) |
| open | 4 | GAP-7 (CS3 box-8 formula); BR-4 (interest MODEL); EXP-48 (possible second rate band); GAP-2-D7 (CS3 field dictionary) |

**NEEDS SME CERTIFICATION.** **7 distinct rule IDs** carry the flag -- **DE-14, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7** -- held across **8 rule-node occurrences** in `06_tobe.json` (BR-5 appears on both `P_EMP_SCHED` and `P_ARREARS`; BR-7 appears on both `P_EMP_SCHED` and `P_PARAM_GOV`, each occurrence independently flagged `cert: "NEEDS SME CERTIFICATION"`). **BR-4** would be an 8th SME-flagged item but is **deferred, not built as certified content** -- its certification obligation folds into the SME model-ruling deferral described in §11.1, so it does **not** appear in the count of built NEEDS-SME-CERTIFICATION rules.

## 10. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System |
|---|---|---|---|---|
| P_EMP_SCHED | Submit & pay an employer contribution schedule | C_EMP -- Employer contribution-schedule collection | journey | core |
| P_SE_CONTRIB | Declare income & pay a self-employed contribution | C_SE -- Self-employed contribution & income declaration | journey | core |
| P_RECON | Reconcile, post & feed the ledger | C_RECON -- Contribution reconciliation, posting & finance/GL integration | journey | core |
| P_ARREARS | Detect late/non-payment & manage arrears | C_ARREARS -- Late-payment interest & arrears / debt management | journey | casemgmt |
| P_PARAM_GOV | Govern effective-dated rate/ceiling/penalty parameters | C_PARAM -- Rate / ceiling / penalty parameter governance | independent | rulesengine |
| P_DATA_GOV | Govern data interfaces, access & service quality | C_DATA -- Contribution data, interfaces, access & service governance | independent | interop |

Per standing scope, this projection produces the interactive map and this BRD only -- no PRDs or backlog are generated for `contributions`. Full per-process rule text, step detail and provenance are rendered in the interactive map (`07_map.html`) and are fully present in `06_tobe.json`.

## 11. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open/dropped items **already asserted inside the to-be graph's own node text** (the `06_tobe.json` `deferred` block, individual `rule.open` properties, and node `desc` fields) or in the architect's disposition notes on `06_structure_proposal.md`. Resolution is upstream (a scoped Excavator/SME re-run, or the Weaver's global reconciliation) -- never a Projector patch. Nothing below is resolved, guessed, or filled in by this BRD.

### 11.1 BR-4 -- late-payment interest/penalty MODEL (kept unresolved, per S-8a)

| Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|
| BR-4 | defer -- needs SME | An explicit `open` rule on `P_ARREARS`/`C_ARREARS`: "Late-payment interest/penalty MODEL is UNRESOLVED. The figure 1.63% is attested in the as-is rate table (D3), BUT the underlying model is in dispute: as-is flat 1.63% vs. intent 'interest = 1% above the Bank of Guyana overdraft rate' (EXP-33; the Finance Controller could not confirm the rate on record). NO interest rate or model is composed into this graph." `BM-08`'s automated interest engine is built as a **mechanism only** (configurable grace period, fairness/vulnerability screen) and is explicitly instructed that it **must not** hard-code a rate/model until BR-4 is ruled. | SME ruling on the interest MODEL before any value is certified |

**BR-4's built figure stays at zero.** No rate is applied anywhere in the graph -- not on `P_ARREARS`, not on `T-EMP4`/`T-OFF3` (which explicitly say "NO interest rate applied (BR-4 deferred)" / "interest model NOT configured (BR-4)"), and not inside `BM-08`.

### 11.2 The insurable-earnings ceiling 4-way confusion (kept unresolved, per S-8b)

| Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|
| XREF-1 / C-2 / CEILING-4WAY | carry BR-7 (as-is value) -- informational, flag Weaver | Held on `con_parameter` and capability/process `C_PARAM`/`P_PARAM_GOV`: **only BR-7's certified as-is value -- $280,000/month, $64,615/week, effective 01-JAN-2020 -- is built.** The rule text states explicitly: "OPEN (Weaver): the 4-way ceiling confusion ($220,000 booklet / $220,000 intent EXP-49 / $256,800 FAQ SIG-01) is NOT resolved here." The same $280,000-only-built / three-others-open framing repeats on `P_EMP_SCHED`'s threshold rule. | Weaver global reconciliation gate (cross-capability, since the other three figures originate in the Benefits Payable Booklet, an intent document, and a public FAQ) |

**Only one value is ever built: $280,000/month (BR-7, eff. 01-JAN-2020).** The other three figures ($220,000 Benefits booklet, $220,000 intent EXP-49, $256,800 public FAQ SIG-01) exist **only as citations inside the open flag** -- none is asserted as an operative ceiling anywhere in this graph.

### 11.3 BR-9 -> BR-9' -- the corrected residual, not the original

| Item | Disposition | Where it is represented |
|---|---|---|
| BR-9' | change -- corrected residual replaces the quarantined BR-9 | Built on both `P_EMP_SCHED` ("a backdated/late schedule MUST use the rate/ceiling/penalty in effect for the period being paid, not the current one") and `P_PARAM_GOV` (the governance-side statement of the same fact). The rule text is explicit that this is "the corrected residual replacing quarantined BR-9" -- **56 distinct effective-dated periods** (01-JAN-1978 -> open row 01-JUL-2021-31-DEC-2026), with the ceiling changing far more frequently than the standard employer/employee rates. The **original, quarantined BR-9** (its unsupported "52 rows / move together" claim) is **not** carried anywhere in the graph -- BR-9' is the only version built. |

### 11.4 The four capability-boundary drops, plus BM-02 (kept absent, per S-8c)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| A-5 | Bank (lodgement recipient) | drop -- capability-boundary | **NOT built anywhere in this graph** -- a Benefits-disbursement source actor, not a contribution-collection actor | Benefits (Librarian re-tag) |
| DE-15 | TB_NEXT_NEWNO (next-employee-number control) | drop -- capability-boundary | **NOT built** -- Registration numbering, not folded into any `con_*` entity | Registration (Librarian re-tag, GAP-4-DE15) |
| DE-16 | Electronic bank lodgement file (O/I/R) | drop -- capability-boundary | **NOT built** -- a Benefits-disbursement file; its field-spec gap (GAP-2-D6) travels with it, unbuilt here | Benefits (Librarian re-tag, GAP-4-DE16) |
| P-3 | Bank lodgement of pension payments (O/I/R file) | drop -- capability-boundary | **NOT built** -- a Benefits-disbursement process (money out), out of scope for contribution collection | Benefits (Librarian re-tag) |
| BM-02 | ISO 20022-style tagged fields for the bank-lodgement O/I/R file | drop from contributions | **NOT built** -- travels with DE-16's re-tag to Benefits, where it would be re-proposed as a Benefits enhancement | Re-propose as a Benefits enhancement once DE-16 re-enters Benefits |

None of these five items appears as a built node, persona, touchpoint, capability, process, system or data entity anywhere in `06_tobe.json` -- they exist **only** in the `deferred` block with a re-enter route, exactly as the architect approved at S-8c.

### 11.5 GAP-5 -- cross-capability form duplicate (carried, not merged)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| GAP-5 | Form C100F1A CS R0 (Statement of Income -- Self-Employed) is a certified duplicate shared with registration | carry (contributions fact) -- flag Weaver | Contributions-side fact carried on `con_contributor`, `C_SE`, `J-SE`, `T-SE1`, `P_SE_CONTRIB`; explicitly "NOT merged" | Weaver global reconciliation (canonical entity by official code) |

### 11.6 Other deferred items (needs-source / needs-SME, carried in the graph's `deferred` block)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| GAP-7 | CS3 box-8 "Amount Payable" roll-up formula (not stated on the form) | defer -- needs SME | `open` rule on `P_EMP_SCHED`/`T-EMP2`: layout implies a sum of boxes 6.7 + 7.5 but no formula text exists; **NOT built as a rule** | Scoped SME re-run |
| GAP-1 | Sage Accpac GL-interface CSV sample file -- unlocatable | defer -- needs source | Known-gap flag on `P_RECON`/`T-OFF2`/`BM-03`; the API contract "cannot be fully specified until GAP-1 is recovered" | Librarian direct folder browse / re-run |
| GAP-2-D7 | CS3 electronic-submission file field-level data dictionary -- inferred layout | defer -- needs source | Known-gap flag on `con_schedulefile`/`P_DATA_GOV`; BM-17 proposes producing it but does not retroactively certify the inferred layout | Librarian/Excavator or SME field-spec |
| GAP-2-D6 | Bank lodgement file field boundaries -- inferred layout | defer -- needs source | **NOT in this capability** -- travels with DE-16 to Benefits | Benefits (follows DE-16 re-tag) |
| GAP-6 | R-1/R-2 statutory clause text (NIS & Social Security / Self-employed Regulations) | defer -- needs source | Flag on `C_EMP`/`C_SE` descriptions; deadlines/penalties attested from forms, not cross-verified to statute | Cross-cutting D12 during SME certification |
| EXP-48 | Possible second, lower rate band (7.8%/5.2% below GYD 50,000/month, NIS User Guide v6.3, marked CRITICAL in the discovery Gap Register) | surfaced (intent; not composed -- no `new-from-intent` disposition) | `open` item on `P_PARAM_GOV`: "NOT built -- Finance/Records must confirm whether the lower band is still active" | Finance/Records confirmation (intent -> scoped re-run if adopted) |

### 11.7 Cross-capability boundaries not resolved here (see §8.2)

`con_account`, `con_employer` and `con_contributor` are all explicitly carried forward for the **Weaver** rather than settled within `contributions` -- the same precedent as benefits' `ben_person` and registration's cross-capability entities.

## 12. Structural Choices Disposed at the Architect Gate

Every structural choice in `06_structure_proposal.md` (S-0 through S-8) was disposed **A -- approve, unchanged** on 2026-07-09. The load-bearing ones, reflected throughout this BRD:

- **S-0** -- contributions modelled as two external journeys (J-EMP, J-SE) plus one internal journey (J-OFF), on a shared parameter/data spine; no intent-derived Voluntary-Contributor or DMU journeys built (§3, §5).
- **S-1b/S-1c** -- N.I. Clerk (A-3) + Records & Payments Department (A-4) collapsed into one `contribofficer` persona; no Voluntary-Contributor or Compliance/DMU persona built (§5).
- **S-2a/S-2b** -- J-EMP folds all three submission frequencies (monthly/weekly/fortnightly) into one journey; J-SE folds the annual income statement with the monthly contribution into one journey (§6).
- **S-2c/S-2d** -- reconciliation/posting/GL/arrears modelled once as J-OFF, shared across both external journeys; arrears is a touchpoint on J-OFF (plus system-emitted notice touchpoints on J-EMP/J-SE), not its own journey (§6, §10).
- **S-3** -- touchpoint ordering within each journey is Composer inference (not a stated as-is fact), explicitly labelled as such (§6).
- **S-4a-d** -- the six-capability set (two collection, two processing/compliance, two shared-spine governance) and the `independent`-kind governance processes (§4, §10).
- **S-5** -- where each of the 17 enhancements is placed (fold vs. capability), per the mapping in §4 and §9.
- **S-6a-d** -- the 17 certified `CN_*`/`ER_*`/`IP_*`/`OTH_*`/`TB_*` schemas folded into 10 aggregate `con_*` entities; target-state mastering; three cross-capability entities flagged for the Weaver; DE-15/DE-16 **not** folded (dropped, capability-boundary) (§8).
- **S-7a-d** -- one process per external journey; `P_RECON`/`P_ARREARS` kept as separate processes; `P_PARAM_GOV`/`P_DATA_GOV` as `independent` governance; BR-9' applied on both `P_EMP_SCHED` and `P_PARAM_GOV` (§10, §11.3).
- **S-8a-f** -- BR-4 interest MODEL held open (not built); ceiling 4-way flagged for the Weaver (only BR-7 built); A-5/DE-15/DE-16/P-3 and BM-02 dropped; GAP-1/GAP-2-D7/GAP-6/GAP-7/EXP-48 held as `open` flags, never fabricated; GAP-5 carried and flagged, not merged; `contriblegacy` is the schema source but target-state systems master the domain records (§11, §8).

## 13. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `new-from-standard`, `change`); `file`/`locator` cite the certified as-is fact or sourced benchmark the content traces to. Full persona-level provenance follows (all three personas); full per-node provenance for every touchpoint, process, capability and data entity is in `06_tobe.json` and reproduced in `06_tobe.md`'s dual-provenance table.

**employer -- Employer / Business**

| Decision | Source file | Locator |
|---|---|---|
| carry A-1 Employer/Business (§1 batch, APPROVED 33% sample) | 05_decision_log.md | §1 A-1 |
| as-is source | 02_certified.md | A-1 (D1 field 1, CS3) |
| new-from-standard BM-01 structured real-time payroll interface; BM-16 multi-step digital forms; BM-13 real-time receipt | 04_enhancements.md | BM-01 (ATO Single Touch Payroll); BM-16 (GOV.UK form structure); BM-13 (GSMA Mobile Money API) |

**selfemployed -- Self-Employed Person**

| Decision | Source file | Locator |
|---|---|---|
| carry A-2 Self-Employed Person (§1 batch, APPROVED 33% sample) | 05_decision_log.md | §1 A-2 |
| as-is source | 02_certified.md | A-2 (D2 "Name of Self-employed Person", C100F1A CS R0) |
| new-from-standard BM-05 automated eligibility/status check; BM-06 e-signature; BM-18 compliance-reminder campaign | 04_enhancements.md | BM-05 (ISSA ICT Master Data Quality); BM-06 (UNCITRAL e-Signatures); BM-18 (ISSA CCC Part F) |

**contribofficer -- Contributions / Records & Payments Officer**

| Decision | Source file | Locator |
|---|---|---|
| carry A-3 N.I. Clerk (R&P Dept) + A-4 Records & Payments Department, collapsed into one internal officer persona (§1 batch, APPROVED) | 05_decision_log.md | §1 A-3, A-4 |
| as-is source | 02_certified.md | A-3 (D2 "Signature (N.I. Clerk)"); A-4 (D1 footer "R & P Dept"); BR-10 (D2 official-use block) |
| new-from-standard BM-11 segregation of duties; BM-10 arrears case-management; BM-03 API GL feed | 04_enhancements.md | BM-11 (COSO Internal Control); BM-10 (ISSA CCC Guidelines); BM-03 (Open Banking AIS/PIS) |

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/contributions/07_map.html` were generated mechanically from `outputs/contributions/06_tobe.json` (architect-approved, `GATE: APPROVED (2026-07-09)` on `06_structure_proposal.md`; `06_tobe.json` validated via `tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 3 personas / 3 journeys / 11 touchpoints / 6 capabilities / 6 processes / 12 systems / 10 data entities). Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this run.

Please review specifically for:

1. **BR-4's interest MODEL stays unresolved** (§11.1) -- confirm no interest rate or model reads as built anywhere in this BRD or the map; only the attested 1.63% figure and the disputed BoG-overdraft-rate alternative are cited, and BM-08 reads as mechanism-only.
2. **The ceiling 4-way confusion stays flagged for the Weaver** (§11.2) -- confirm only BR-7's $280,000/month (eff. 01-JAN-2020) reads as built, with the other three figures ($220,000 booklet, $220,000 intent, $256,800 FAQ) appearing solely inside the open-flag citation, never as an asserted value.
3. **BR-9' reads as the corrected residual, not the original BR-9** (§11.3) -- confirm the quarantined original is not carried anywhere and only the 56-period corrected residual appears.
4. **The four capability-boundary drops (A-5, DE-15, DE-16, P-3) plus BM-02 read as absent, not built** (§11.4) -- confirm none of the five appears as a built node anywhere in this BRD, only in the dropped/deferred table with a re-enter route.
5. **NEEDS SME CERTIFICATION flags are all preserved** (§9) -- spot-check the 7 flagged rule IDs (DE-14, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7) against `06_tobe.json` to confirm the flag reads through unchanged, and that BR-4 is correctly excluded from the built-and-certified count.
6. **Capability/process/persona portfolio framing accuracy** at capability/portfolio altitude (§4-§10) against `06_tobe.json` and the architect's approved structure (§12).
7. **Cross-capability boundaries** (§8.2, §11.7) -- confirm `con_account`, `con_employer` and `con_contributor` are presented as carried-forward-to-the-Weaver, not resolved within contributions; and GAP-5's C100F1A duplicate (§11.5) is flagged, not merged.
8. That no content beyond the graph has been introduced, and that every editorial note in this document is clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption (map + BRD, per standing scope), or return with corrections -- any correction to graph *content* routes back through the decision log and a scoped Excavator/Arbiter re-run, never a hand-edit here.

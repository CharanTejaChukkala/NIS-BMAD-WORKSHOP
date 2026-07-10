# Business Requirements Document -- Debt Management

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — debt-management (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `debt-management` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field, or of the architect's disposition text in `06_structure_proposal.md`. Where the source content itself references an open item -- an unresolved contradiction, a deferred rule, a dropped enhancement, a gap held for a scoped re-run -- that is carried through verbatim as a flag for stakeholders. It is not a new finding added here, and nothing is filled in on the Projector's own initiative: an unresolved value stays unresolved, a dropped enhancement stays absent, and a gap that was never registered in the graph stays absent from this BRD too.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content, GATE: APPROVED 2026-07-09, all 130 rows disposed) and (b) a source `{file, locator}` (the certified as-is fact or sourced benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

**Standing scope note.** Per the standing engagement decision, the Projector produces the interactive map and this BRD only for this run. `07_backlog.md` and `07_prds/` are **not** generated for `debt-management`.

## 1. Purpose & Title

The debt-management to-be structure: how a contribution debt owed by an employer or self-employed person is established, calculated, entered and approved in NIMS, monitored and escalated through the notice sequence, settled by installment agreement or interest waiver, pursued through court action, and receipted -- with the certified as-is rules carried forward and the 15 approved enhancements composed as new capability.

## 2. Executive Summary

*(Reproduced from `06_tobe.json` `meta.lede`, verbatim.)*

A composed to-be graph for the debt-management capability. Content is APPLIED from the human-approved decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09, all 130 rows disposed; 64-item auto-carry batch approved at a 25% sample; 66 item-by-item rows filled): the 64 `tier:auto` nodes are carried; the 29 `tier:review` nodes are carried, 17 of them preserving a NEEDS SME CERTIFICATION property (REG-1..4, BR-1/2/3/5/7/8/10/11/15/16/29/31/35). Deliberately NOT built as resolved values: BR-9 (the interest-rate parameter, defer -- needs SME / GAP-4, HIGH-STAKES) is held as an explicit open/unresolved parameter with no numeric value; the calc rules that depend on it (BR-2 accrual, BR-5 real-debt, BR-8 interest formula) carry their STRUCTURE but flag the Rate input UNRESOLVED. DE-14 is built with the human-corrected canonical code EQ_1031 (the D3 EQ_2031/EQ_31 variants recorded as a correction, not merged). DE-15 (Contradiction C-2, IP_1036 vs EQ_1036) is held as an open item -- no resolved code built. C-3: BR-6 (interest frozen indefinitely) carries as the certified as-is; the same-slide 3-month-freeze-then-recalc intent is surfaced as a noted tension/alternative, NOT built as a to-be rule. C-4 is a cosmetic step-lettering normalization only (BR-14 escalation A/B/C/D/E), no rule-content change. SCOPE-1/GAP-15 (the OneDrive arrears & demand notice.docx) is a logged gap only -- no content, not represented in the graph. EN-1..EN-15 are added as `mode=enhancement` with dual provenance; EN-16 (debtor self-service portal) is DROPPED. Every node's rule/content traces to a decision-log id and a source `{file, locator}` (dual provenance, `mode=to-be`). The STRUCTURE -- journeys, touchpoint ordering, capability boundaries -- is the Composer's PROPOSAL, disposed at the architect gate (`06_structure_proposal.md`).

> **Editorial note (Projector, not part of the graph text above):** the architect gate has since recorded **`GATE: APPROVED (2026-07-09)`** on `06_structure_proposal.md`, approving all structural choices in sections A through E as proposed -- including the synthesized cross-journey sequence (J-EST→J-ENTRY→J-RECOVER→{J-AGREE|J-WAIVER|J-COURT}, J-PAY anytime) and the C_GOV governance grouping -- which is why the Projector is running. The paragraph above is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

*(Reproduced from `06_tobe.json` `meta.takeaway`, verbatim, with paragraph breaks added for readability.)*

Debt-management is modelled as **eight journeys**: **Establish & calculate the debt** (Compliance→DMU handoff, presumptive report, real-debt calculation), two case-entry journeys -- **Enter & approve an employer case** and **Enter & approve a self-employed case** in NIMS -- **Monitor, categorize & escalate recovery** (the notice sequence), **Negotiate & record an installment agreement**, **Decide an interest waiver**, **Pursue court action & enforce judgment**, and **Receipt payment & clear the case**.

These group under **eight capabilities**: debt establishment & real-debt calculation (C_EST), case entry & approval (C_ENTRY), monitoring & recovery escalation (C_RECOVER), installment-agreement management (C_AGREE), interest-waiver & statutory discretion (C_WAIVER), court action & enforcement (C_COURT), payment receipting & case clearing (C_PAY), and debt data / screens / parameters & interest-rate governance (C_GOV).

Load-bearing open items surfaced, not resolved: **BR-9 / GAP-4** the interest rate (no value; BR-2/BR-5/BR-8 carry structure only), **C-2 / DE-15** the IP_1036 vs EQ_1036 screen code, and the **C-3** interest-freeze tension.

The 15 enhancements are woven in: auto-clear on settlement (EN-1), duplicate-record check at entry (EN-2), served-date field (EN-3), multichannel behavioural reminders (EN-4), structured court-date fields + Judiciary CCMS/e-Litigation interface (EN-5), auto delinquent-employer listing (EN-6), configurable grace/escalation timing (EN-7), structured audit-trailed waiver workflow (EN-8), operational arrears dashboard (EN-9), automated compliance-certificate status check (EN-10), dated/versioned interest-rate publication with NO value proposed (EN-11), partial/incremental record updates (EN-12), broken-period non-payment support (EN-13), nil-code entry (EN-14), two-category prior-arrears reporting (EN-15).

**Structural stance (`06_structure_proposal.md`, architect-approved).** Debt-management is modelled as one Compliance-facing establishment journey, two persona-parallel case-entry journeys (employer / self-employed), an internal recovery-escalation journey, three settlement/enforcement branches (agreement, waiver, court) that follow recovery, and a cross-cutting, any-time payment journey. The line-of-business vs governance split (C_EST/ENTRY/RECOVER/AGREE/COURT/PAY as lifecycle capabilities; C_WAIVER/C_GOV as governance) mirrors the benefits slice's spine/branch pattern but is stated as the Composer's own taxonomy -- debt-management's corpus does not itself declare capability boundaries.

## 4. Capability Portfolio (Epics)

Eight capabilities organize the debt-management line of business into two domains, each tagged with its **reuse tier** as recorded on the node (`core` throughout).

### 4.1 Debt lifecycle (line of business)

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_EST | Debt establishment & real-debt calculation | core | Establish debt from the Compliance→DMU handoff (PROC-1), the Presumptive Debt Report + Inspector investigation (PROC-2), and calculate the real debt = contributions + interest (PROC-3). Carries certified deadline/accrual/window rules (BR-1/2/3), the real-debt/freeze/aggregate rules (BR-5/6/7) and the interest formula (BR-8), anchored on Cap. 36:01 (REG-1), Reg. 19 (REG-2) and s.41(1) (REG-3). BR-6 carries as the certified as-is (frozen indefinitely); the 3-month-freeze intent is a NOTED TENSION (C-3), NOT built. The interest RATE (BR-9 / GAP-4) is HELD UNRESOLVED -- no value; BR-2/5/8 carry structure only. | PROC-1/2/3; BR-1..9; REG-1/2/3 | P_ESTABLISH |
| C_ENTRY | Case entry & approval in NIMS | core | Enter and approve employer (PROC-8) and self-employed (PROC-9) non-payment/underpayment cases, and approve them (PROC-11). Carries pre-entry verification (BR-24, Active-status check scoped employer-only), case-entry mechanics (BR-25), arrears auto-calc (BR-26) and approval + Demand-Notice print (BR-27). Screen code EQ_1031 (DE-14, human-corrected per C-1) is carried; the SE screen-36 code (DE-15) is an OPEN item (C-2, IP_1036 vs EQ_1036) -- not built. | PROC-8/9/11; BR-24/25/26/27; DE-1/2/14/15/18..22 | P_ENTRY_EMP, P_ENTRY_SE |
| C_RECOVER | Debt monitoring, categorization & recovery escalation | core | Monitor and categorize the debt portfolio (PROC-4, BR-12/13) and drive the recovery escalation sequence Demand→Reminder→Final Demand→visit→campaign (PROC-5, BR-14; step-lettering normalized cosmetically per C-4). Enhancements: served-date capture (EN-3), multichannel reminders (EN-4), auto delinquent-employer listing (EN-6), configurable grace/escalation timing (EN-7), operational arrears dashboard (EN-9), two-category prior-arrears reporting (EN-15). | PROC-4/5; BR-12/13/14; DE-4/5/6 | P_RECOVER |
| C_AGREE | Installment agreement management | core | Negotiate (Agreement Committee, PROC-6) and record installment agreements in NIMS (PROC-10, approved via PROC-11). Carries inactivity determination (BR-17), the two repayment options (BR-18), non-settlement→legal action (BR-19), agreement fields (BR-28) and the NP linkage formula total owed = initial owed − initial payment (BR-29, NEEDS SME CERTIFICATION). | PROC-6/10/11; BR-17/18/19/27/28/29; DE-3/7/18 | P_AGREE |
| C_COURT | Court action & enforcement | core | Pursue court action (PROC-7) where debt is unsettled: triggers (BR-20), offset block (BR-21), pre-filing investigation & in-person service (BR-30), Plaint filing via GM + fee (BR-31, SME-cert), service of Plaint/Summons (BR-32), hearing/trial/judgment/appeal (BR-33/34), and Writ of Execution enforcement (BR-35, SME-cert). Enhancement: structured court-date/visit fields + Judiciary CCMS/e-Litigation interface (EN-5). | PROC-7; BR-20/21/30..35; DE-9/10/11; EN-5 | P_COURT |
| C_PAY | Payment receipting & case clearing | core | Receipt payments (direct receipt vs Without-Prejudice Receipt, BR-22, DE-12) and assign them, recording 'other payment' where the case is not yet entered (BR-23). Enhancements: duplicate check at entry (EN-2) and automatic case clear/close once fully-covering payments post (EN-1). | BR-22/23; DE-12; EN-1/2 | P_PAY |

### 4.2 Debt governance

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_WAIVER | Interest waiver & statutory discretion | core | Decide interest waivers under s.44(4) / REG-4: the Board may waive/redetermine for non-deliberate error (BR-10); requests go to the Chairman, with a subcommittee deciding where the amount is ≤ $250,000 (BR-11). Both NEEDS SME CERTIFICATION. Enhancement: a structured, audit-trailed recommend→approve workflow (EN-8) -- the exact Board-vs-GM-in-absence chain needs SME confirmation. | BR-10/11; REG-4; EN-8 | P_WAIVER |
| C_GOV | Debt data, screens, parameters & interest-rate governance | core | Govern the debt data model (NIMS screens DE-14..DE-22, case/agreement/notice/court-instrument records), the contribution rates/ceiling parameters (BR-15/16, NEEDS SME CERTIFICATION) and the interest-rate reference. **HOLDS AS UNRESOLVED, pending SME:** the interest-RATE value (BR-9 / GAP-4, HIGH-STAKES) and the SE screen-36 code (DE-15 / C-2). Enhancements: dated/versioned interest-rate publication with NO value proposed (EN-11); admin-configurable grace/escalation timing (EN-7); automated compliance-certificate status check (EN-10). | DE-14..22; BR-9/15/16; EN-7/10/11 | P_GOV |

**Note on the C_GOV boundary (architect-approved, `06_structure_proposal.md` D8).** C_GOV is the most synthetic capability in this slice -- it exists to give the open/unresolved items (BR-9 rate, DE-15 code) and cross-capability parameters (rate register, screen register) a home, deliberately split from C_EST's *calculation* use of the rate and C_ENTRY's *use* of the screen register.

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| employer | Employer (debtor) | External · Contribution debtor | Understand what I owe, settle a non-payment/underpayment case or agree an installment plan, and avoid court action | Yes |
| selfemployed | Self-Employed Person (debtor) | External · Contribution debtor | Have my assessed-income arrears computed and recorded correctly, settle or agree a plan, and receive proper receipts | Yes |
| dmu | Debt Management Unit (Recovery Manager / Debt Analyst / Senior Debt Analyst) | Internal · Debt recovery operations | Calculate the real debt, enter and approve cases in NIMS, drive the notice/escalation sequence, and recover the debt | No |
| compliance | Compliance Department / Inspector | Internal · Debt establishment & investigation | Establish debt owed, investigate via inspector reports/impounded records, hand off to DMU, and gate compliance-certificate issuance on debt status | No |
| authority | Approval authority (Finance Controller / Chairman NI Board / Subcommittee / Agreement Committee / General Manager) | Internal · Governance & approval hierarchy | Supply the applicable interest rate, decide interest waivers within authority thresholds, and determine/approve installment agreements | No |
| court | Court process participants (Legal Advisor / Clerk of Court / Magistrate / Bailiff / Police / Defaulter-Defendant) | External + Internal · Litigation & enforcement | File and serve the Plaint, hear the case, issue judgment, and enforce it through a Writ of Execution where the debtor does not pay | Yes (mixed) |
| cashier | Cashier | Internal · Payment receipting | Receipt direct vs without-prejudice payments correctly, avoid double-recording a covered period, and have cases clear automatically on full settlement | No |

**Note on persona grouping (Section A, `06_structure_proposal.md`, architect-approved).** Four internal operational roles (Recovery Manager, Debt Analyst, Senior Debt Analyst, DMU) are collapsed into one `dmu` persona as one operational unit acting jointly across establishment, entry, recovery and court. Five governance/approval roles (Finance Controller, Chairman, Subcommittee, Agreement Committee, General Manager) are collapsed into one `authority` persona. Six court participants, including the external Defaulter/Defendant, are grouped into one `court` persona as the litigation-journey population. Employer and self-employed debtors are modelled as **two separate personas** (rather than one `debtor` persona with a path branch) -- the architect approved this as proposed, alongside the reviewable tensions the Composer flagged (Agreement Committee could sit with `dmu` instead of `authority`; the Defaulter/Defendant could sit with the debtor personas instead of `court`). The `cashier` persona (ACT-18) is carried as a `tier:review`, weakly-attested/intent-adjacent actor, not fully attested as-is.

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Data scope (derived from triggered processes; see §8.3) | Trace |
|---|---|---|---|---|---|---|
| J-EST | Compliance | Establish & calculate the debt | Debt owed by an employer/self-employed person is established from the Compliance→DMU handoff, a Presumptive Debt Report and Inspector investigation, and the real debt (contributions + interest) is calculated against the certified rules -- with the interest RATE held UNRESOLVED (BR-9) | T-EST1..3 | dm_case, dm_inspectormemo, dm_debtor, dm_parameter | PROC-1/2/3; BR-1..9; REG-1/2/3 |
| J-ENTRY-EMP | Employer | Enter & approve an employer non/under-payment case | An employer case is verified, entered into NIMS (case no. NPGLE…), arrears auto-calculated, and approved with a Demand Notice printed | T-ENTE1..3 | dm_case, dm_screen, dm_debtor, dm_notice | PROC-8/PROC-11; BR-24(emp)/25/26/27; DE-1/14/19/20/21; EN-2/12/13/14 |
| J-ENTRY-SE | Self-Employed | Enter & approve a self-employed non/under-payment case | A self-employed case is verified (no employer-status check), entered into NIMS (case no. NPGLS…), arrears auto-calculated, and approved -- the screen-36 code (DE-15) remaining an OPEN item (C-2) | T-ENTS1..3 | dm_case, dm_screen, dm_debtor, dm_notice | PROC-9/PROC-11; BR-24(SE)/25/26/27; DE-2/14/15/21/22; EN-2/12/13/14 |
| J-RECOVER | DMU | Monitor, categorize & escalate recovery | Debt is monitored and categorized, and recovery escalates Demand Notice → Reminder → Final Demand → defaulter visit → compliance campaign, with served-date-driven, multichannel reminders and an auto-generated delinquent-employer listing | T-REC1..3 | dm_case, dm_notice | PROC-4/PROC-5; BR-12/13/14; DE-4/5/6; EN-3/4/6/9/15 |
| J-AGREE | Authority | Negotiate & record an installment agreement | The Agreement Committee determines inactivity, offers full-payment or installment options, and the installment agreement is recorded in NIMS (agreement no. AGLE…) against the Promissory Note | T-AGR1..3 | dm_agreement, dm_case, dm_notice | PROC-6/PROC-10/PROC-11; BR-17/18/19/27/28/29; DE-3/7/18 |
| J-WAIVER | Authority | Decide an interest waiver | An interest-waiver request (non-deliberate error, s.44(4)) is addressed to the Chairman; a subcommittee decides where the amount is ≤ $250,000 -- recorded through a structured, audit-trailed workflow | T-WAI1 | dm_case, dm_parameter | BR-10/11; REG-4; EN-8 |
| J-COURT | Court | Pursue court action & enforce judgment | Where the debt is unsettled, NIS files a Plaint via the GM, serves Plaint/Summons, proceeds to trial before a Magistrate, and (on non-payment after judgment) enforces via a Writ of Execution -- with court dates captured as structured fields and a Judiciary-system interface evaluated | T-CRT1..5 | dm_courtinstrument, dm_case | PROC-7; BR-20/21/30..35; DE-9/10/11; EN-5 |
| J-PAY | Cashier | Receipt payment & clear the case | Payments are receipted (direct receipt vs Without-Prejudice Receipt), assigned to the correct record, checked for duplicate coverage at entry, and the case clears automatically once fully-covering payments post | T-PAY1..2 | dm_receipt, dm_case | BR-22/23; DE-12; EN-1/2 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`). The "Data scope" column is derived (§8.3), not a graph field in its own right: it takes each journey's own touchpoints, follows the processes they `trigger`, and unions those processes' `data` edges -- no journey-scoped qualifiers are present anywhere in the debt-management graph, so no data edge is journey-scoped.

**Proposed cross-journey flow (architect-approved, not an extracted fact).** `J-EST → J-ENTRY-(EMP|SE) → J-RECOVER → {J-AGREE | J-WAIVER | J-COURT}`, with J-PAY attachable at any point -- flagged by the Composer as the single most reviewable synthesis in the structure proposal (the as-is corpus narrates these as separate documents and never asserts one master end-to-end sequence), and approved as proposed at the architect gate.

## 7. Systems Landscape

| ID | System | Type |
|---|---|---|
| nims | NIMS -- National Insurance Management System (legacy 4GL; Master Menu opt 14 = Debt Management) -- SYS-1, source of DE-14..DE-22 | legacy |
| core | NIS target debt-management core domain services | core |
| casemgmt | Debt case management + status/lifecycle (EN-1 auto-clear, EN-9 arrears dashboard) | core |
| notify | Notification hub (SMS/mobile + email) -- served-date-driven reminders (EN-3/EN-4/EN-12) | core |
| rulesengine | Rules/parameter engine -- interest-rate register (EN-11, HOLDS BR-9 UNRESOLVED), configurable timing (EN-7), rates/ceiling -- **candidate reuse of a shared cross-cutting engine, resolved by the Weaver** | core |
| interop | Interoperability / data-exchange layer -- Guyana Judiciary CCMS + e-Litigation (EN-5), compliance-certificate status check (EN-10) | external |
| payments | Payment receipting & posting (direct vs Without-Prejudice receipts) | core |
| officeapp | NIS local-office / in-person channel (as-is intake, service of notices) | channel |
| mdm | Master data management (employer / self-employed debtor reference) -- **candidate cross-cutting reuse, resolved by the Weaver** | core |

Note the graph's own language for `rulesengine` and `mdm`: each is a **candidate** reuse of a cross-cutting platform, with the actual reuse decision left to the Weaver. The structure proposal also records, explicitly, that the identity/RBAC platform was **deliberately not added** to this system set, since EN-16 (the debtor self-service portal) was dropped and no debt-management decision introduces staff SSO.

## 8. Data Entities & Mastering Strategy

### 8.1 Entities & mastering

| ID | Entity | Master system | Description |
|---|---|---|---|
| dm_debtor | Debtor reference (employer / self-employed) | mdm (candidate cross-cutting reuse) | Reference to the employer (ACT-16) or self-employed person (ACT-17) a debt case is against. **Cross-capability boundary** -- the Weaver resolves the shared entity against the canonical registration/contributions Employer/Self-Employed by official code, NOT within debt-management. mode=to-be. |
| dm_case | Debt case record (non-payment / underpayment) | casemgmt | The non-payment/underpayment debt case tracked through establishment, entry, approval, recovery, agreement, court and payment. Folds the NPGLE employer case no. (DE-1), NPGLS self-employed case no. (DE-2), and the Presumptive Debt Report (DE-13). Extended with auto-clear-on-settlement (EN-1). The interest component of any amount depends on the UNRESOLVED BR-9 rate. mode=to-be. |
| dm_agreement | Installment agreement record | core | Folds the AGLE agreement no. (DE-3), the Promissory Note (DE-7) and the Non/Under Payments Agreements screen CN_4700 (DE-18). Holds agreement fields (BR-28) and the NP linkage total owed = initial owed − initial payment (BR-29, NEEDS SME CERTIFICATION). mode=to-be. |
| dm_notice | Recovery notice (Demand / Reminder / Final Demand) | core | The recovery notice sequence -- Demand Notice (DE-4), Reminder Notice (DE-5), Final Demand Notice (DE-6). No official form codes in source (GAP-13, kept as `code: —`, not invented). Extended with a captured 'notice served date' (EN-3) driving reminder timing, and multichannel delivery (EN-4). Supports broken-period generation (EN-13). mode=to-be. |
| dm_courtinstrument | Court instrument (Plaint / Summons / Writ of Execution) | core | Plaint (DE-9), Summons (DE-10), Writ of Execution (DE-11). Court-issued, not NIS-controlled numbered forms (GAP-13, `code: —`). Extended with structured court hearing-date / court-visit-report fields and a candidate Judiciary CCMS / e-Litigation interface (EN-5). mode=to-be. |
| dm_receipt | Payment receipt (direct / Without-Prejudice) | payments | Printed NIMS direct-payment receipt vs Without-Prejudice Receipt (DE-12) for payments against Non/Under-payment cases (BR-22/BR-23). Duplicate-check at entry (EN-2). mode=to-be. |
| dm_inspectormemo | Inspector's Memo | core | The Inspector's Memo (DE-8) used at pre-entry verification (registration/address match; received date = memo debt-management stamp). mode=to-be. |
| dm_screen | NIMS Debt Management screen register | nims | Registration/Business Address EQ_1031 (DE-14 -- canonical, human-corrected per C-1); Notes EQ_2036 (DE-16) / EQ_1035 (DE-17); Arrears CN_4327A (DE-19); Documents CN_4327B (DE-20); Debt Maintenance CN_7327 (DE-21); verify-no-payment EQ_1046/EQ_1051 (DE-22). **OPEN:** the SE screen-36 code (DE-15 / C-2, IP_1036 vs EQ_1036) is UNRESOLVED -- held, not built to a single value. mode=to-be. |
| dm_parameter | Debt parameter register (interest rate / rates / ceiling / timing) | rulesengine (candidate cross-cutting reuse) | Versioned, effective-dated register of contribution rates (BR-15) and insurable-earnings ceiling (BR-16, both NEEDS SME CERTIFICATION), configurable grace/escalation timing (EN-7), and the interest-rate reference. **HOLDS AS UNRESOLVED, pending SME:** the interest-RATE value (BR-9 / GAP-4, HIGH-STAKES) -- the register stores whichever value an SME certifies and asserts none today. Dated/versioned publication discipline per EN-11 (no value proposed). mode=to-be. |

### 8.2 The cross-capability boundary (carried forward to the Weaver)

| Entity | Boundary | What debt-management carries; what is deferred |
|---|---|---|
| dm_debtor | Debtor reference (employer / self-employed) | Carried as a reference to ACT-16/ACT-17 (§1 batch). Corresponds to the canonical registration/contributions Employer / Self-Employed entity -- resolved against the shared entity **by official code** only when the **Weaver** stitches the master graph. Not resolved within debt-management. |

`rulesengine` and `mdm` (the master systems behind `dm_parameter` and `dm_debtor`) are also noted in `06_structure_proposal.md` §E as **candidate** cross-cutting-reuse platforms the Weaver should reconcile against the other slices -- not resolved within this slice.

### 8.3 Per-journey data scope (derived)

See §6 for the full table. Since no process data edge in the debt-management graph carries a `journeys` qualifier, each journey's reach is simply the union of the `data` edges on every process its own touchpoints trigger. `P_GOV` (governance: `dm_parameter`, `dm_screen`) is a `kind: supporting` process not triggered by any journey touchpoint -- its data scope is cross-cutting governance, invoked across the lifecycle rather than owned by one journey, consistent with how it is presented in §4.2.

## 9. Debt-Management Business Rule Themes

The graph carries **61 typed rule objects** across the 9 processes (2 of them nested inside process steps: one in `P_ESTABLISH`'s "Calculate real debt" step, one in `P_PAY`'s "Auto-clear the case" step), distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| policy | 49 | BR-24 (pre-entry verification) |
| calculation | 8 | BR-8 (interest formula, structure only -- BR-9 rate UNRESOLVED) |
| regulation | 4 | REG-3 (Cap. 36:01 s.41(1), interest-rate basis) |

**NEEDS SME CERTIFICATION.** **17 rule/regulation nodes** in `06_tobe.json` carry an explicit `cert: "NEEDS SME CERTIFICATION"` property -- one node per rule ID, no bundling in this slice: **REG-1, REG-2, REG-3, REG-4, BR-1, BR-2, BR-3, BR-5, BR-7, BR-8, BR-10, BR-11, BR-15, BR-16, BR-29, BR-31, BR-35**. This matches `06_tobe.md`'s own reconciliation of the decision log's 29 `tier:review` nodes (17 preserve the flag; BR-6 carries as-is with its C-3 tension instead of a cert flag; BR-9 is deferred rather than cert-flagged; the remainder are `tier:review` nodes carried without the certification property).

Among the rule/regulation nodes, **11** additionally carry an explicit `open` property flagging a dependency on an unresolved item: BR-2, BR-5, BR-8, BR-9 and the nested calculation step on `P_ESTABLISH`; BR-26 on both `P_ENTRY_EMP` and `P_ENTRY_SE`; and BR-9/GAP-4 plus DE-15/C-2 on `P_GOV`. Every one of these ultimately traces back to the two open items in §11.1 (the BR-9 interest rate and the DE-15/C-2 screen code) -- no other rule content is held open in this slice.

## 10. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System |
|---|---|---|---|---|
| P_ESTABLISH | Establish & calculate the debt | C_EST -- Debt establishment & real-debt calculation | journey | core |
| P_ENTRY_EMP | Enter & approve an employer non/under-payment case | C_ENTRY -- Case entry & approval in NIMS | journey | core |
| P_ENTRY_SE | Enter & approve a self-employed non/under-payment case | C_ENTRY -- Case entry & approval in NIMS | journey | core |
| P_RECOVER | Monitor, categorize & escalate recovery | C_RECOVER -- Debt monitoring, categorization & recovery escalation | journey | core |
| P_AGREE | Negotiate & record an installment agreement | C_AGREE -- Installment agreement management | journey | core |
| P_WAIVER | Decide an interest waiver | C_WAIVER -- Interest waiver & statutory discretion | journey | core |
| P_COURT | Pursue court action & enforce judgment | C_COURT -- Court action & enforcement | journey | core |
| P_PAY | Receipt payment & clear the case | C_PAY -- Payment receipting & case clearing | journey | payments |
| P_GOV | Govern debt data, screens, parameters & the interest-rate reference | C_GOV -- Debt data, screens, parameters & interest-rate governance | supporting | core |

Per standing scope, this projection produces the interactive map and this BRD only -- no PRDs or backlog are generated for `debt-management`. Full per-process rule text, step detail and provenance are rendered in the interactive map (`07_map.html`) and are fully present in `06_tobe.json`.

## 11. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open/dropped items **already asserted inside the to-be graph's own node text** (the `06_tobe.json` `deferred` block, individual `rule.open` properties, and node `desc` fields) or in the architect's disposition notes on `06_structure_proposal.md`. Resolution is upstream (a scoped Excavator/SME re-run, or a stakeholder conversation while drafting downstream artifacts) -- never a Projector patch. Nothing below is resolved, guessed, or filled in by this BRD.

### 11.1 The two open contradictions/parameters (kept unresolved)

| ID | Item | Disposition | Where it is represented | How it re-enters |
|---|---|---|---|---|
| BR-9 / GAP-4 | Statutory interest RATE value (commercial-bank overdraft / prescribed rate, per Cap. 36:01 s.41(1); Bank-of-Guyana-derived per MoM -- no numeric %) | defer -- needs SME (**HIGH-STAKES**) | Open item on `P_ESTABLISH` and `P_GOV`, **held UNRESOLVED** in `dm_parameter`. **No numeric value is asserted anywhere in the graph.** The calc rules that depend on it -- **BR-2** (interest accrual), **BR-5** (real-debt calculation) and **BR-8** (interest formula) -- carry their calculation STRUCTURE only, each with the `Rate` input explicitly flagged `open`; `BR-26` (arrears auto-calc at case entry, on both `P_ENTRY_EMP` and `P_ENTRY_SE`) is likewise flagged as depending on the unresolved rate. | Scoped Excavator/SME re-run to obtain the certified rate |
| DE-15 / C-2 / GAP-16 | SE screen-36 code -- Contradiction C-2: D1 uses `IP_1036`, D4 uses `EQ_1036` for the same screen, a genuine prefix disagreement (not a frequency-resolvable typo) | defer -- needs SME | Open item on `P_ENTRY_SE`, `dm_screen` and `C_GOV`. **No resolved code is built** -- held pending NIMS/SME confirmation of the authoritative prefix, not guessed or merged. | NIMS/SME confirmation of the authoritative prefix |

### 11.2 The interest-freeze tension (C-3 / BR-6) -- certified as-is carried, intent surfaced not built

| ID | Item | Disposition | Where it is represented |
|---|---|---|---|
| C-3 / BR-6 | Interest-freeze duration: the certified as-is states interest is frozen **indefinitely** once the real debt is determined (BR-6); a same-slide **intent** statement proposes a 3-month freeze from the Demand-Notice served date, then recalculating and repeating after each payment | carry BR-6 as-is; intent surfaced as a noted tension, NOT built | `BR-6` is built as the certified as-is rule on `P_ESTABLISH`/`C_EST`. The 3-month-freeze intent is recorded as an explicit **TENSION/alternative** in the same rule node's text (would supersede BR-6 if adopted) -- it is **not** asserted as a to-be rule anywhere in the graph. |

This mirrors the pattern used for benefits' Contradiction C-3 (Survivors' widower age): the certified as-is is built, the conflicting forward-looking statement is surfaced for a human to-be decision, and nothing is silently resolved in either direction.

### 11.3 Dropped enhancement

| ID | Item | Disposition | Where it is represented |
|---|---|---|---|
| EN-16 | Debtor-facing self-service portal (via unified Keycloak identity) | drop -- no stakeholder ask | **NOT built; absent from the graph entirely** -- shelved (no EXP corroboration; only an absence-signal benchmark, S-5). Also explicitly cited in `06_structure_proposal.md` §E as the reason the identity/RBAC platform was not added to debt-management's system set. Revisit if a debtor self-service channel becomes a real ask; scope against the unified Keycloak identity already adopted elsewhere in the programme. |

### 11.4 Cosmetic normalization (not a rule-content change)

| ID | Item | Disposition | Where it is represented |
|---|---|---|---|
| C-4 | Recovery-escalation step lettering: the source narrates A, B, C, --, E with a reused "C" | cosmetic normalization to A/B/C/D/E | Applied on `BR-14` / `P_RECOVER` / `T-REC2`. Explicitly flagged in the node text as **no rule-content change** -- the escalation sequence and its meaning are unchanged; only the labels are normalized. |

### 11.5 Other deferred items (needs-source, carried in the graph's `deferred` block)

| ID | Item | Disposition | Where it is represented | Re-enters at |
|---|---|---|---|---|
| GAP-1 | Embedded NIMS screenshots ("Appendix N") in D2/D3/D4 not extracted | defer -- needs source | Not built; field-level NIMS layout absent from the graph | Scoped re-run with download + OCR tooling |
| **GAP-15 / SCOPE-1** | OneDrive file `arrears & demand notice.docx` (personal OneDrive, outside the SharePoint tree) | defer -- needs source (human declined a re-run now) | **NOT represented in the graph at all** -- logged as a gap only, with no content built from it anywhere | Scoped Librarian re-run if the human later elects to register the file |
| GAP-17 | Unconfirmed "amnesty on contribution interest" snippet in D1 (search snippet only) | defer -- needs source | Not built; existence unconfirmed (money-relevant) | Re-open D1 natively to confirm/deny |
| GAP-3 | D1 deck slide numbers not returned (locators cite heading text) | carry (heading-text locators sufficient) | Locators cite slide heading text throughout the graph | Native PPT re-open only if ordinal slide numbers are required |
| GAP-13 | No official form codes for Demand/Reminder/Final Demand/Promissory Note/Plaint/Summons/Writ (DE-4..DE-11) | carry (`code: —` kept, not invented) | `dm_notice` / `dm_courtinstrument` carry `code: —` as a genuine as-is characteristic | Cross-capability form-catalog match (Weaver) if later required |

**Confirmation for stakeholders:** SCOPE-1 (the OneDrive `arrears & demand notice.docx` file) is genuinely **not represented anywhere in `06_tobe.json`** -- no persona, journey, touchpoint, capability, process, data entity or rule node references its content. It exists only as the one-line `deferred[]` entry reproduced above. This BRD does not, and cannot, surface content from a file the pipeline was told not to re-fetch.

## 12. Structural Choices Disposed at the Architect Gate

Sections A through E of `06_structure_proposal.md` were disposed **APPROVED, unchanged** on 2026-07-09. The load-bearing ones, reflected throughout this BRD:

- **Section A** -- seven personas, including the `dmu` four-role collapse, the `authority` five-role collapse, the `court` six-participant collapse, employer/self-employed as two separate personas (not one `debtor` persona), and `cashier` carried as a `tier:review` weakly-attested actor (§5).
- **Section B** -- eight journeys in the proposed sequence `J-EST → J-ENTRY-(EMP|SE) → J-RECOVER → {J-AGREE | J-WAIVER | J-COURT}`, with `J-PAY` attachable at any point; all three flagged branch decisions (employer/self-employed as separate journeys; J-WAIVER as its own journey rather than folded into J-EST/J-AGREE; J-PAY as a parallel/any-time journey, not a sequential terminal step) approved as proposed (§6).
- **Section C** -- touchpoint ordering: Verify→Enter→Approve within both entry journeys (source-ordered); the notice sequence collapsed into one touchpoint (T-REC2) with the C-4 cosmetic lettering applied inside it; T-REC3 and T-PAY2 modelled as `system`-initiated touchpoints reflecting EN-3/EN-4 and EN-1 respectively (§6, §11.4).
- **Section D** -- eight capability boundaries, including the line-of-business vs governance split and the synthetic C_GOV capability holding the two open items (§4).
- **Section E** -- the system-topology proposal: `nims`/`core`/`officeapp` as baseline; `casemgmt`, `notify`, `rulesengine`, `interop`, `payments` and `mdm` as target systems, with `rulesengine` and `mdm` flagged as **candidate cross-cutting reuse for the Weaver**, and the identity/RBAC platform deliberately excluded since EN-16 was dropped (§7).
- **Section F** -- confirmation that rule *content* and its open/deferred/dropped dispositions (BR-9, DE-15/C-2, C-3/BR-6, C-4, EN-16, SCOPE-1/GAP-15) are carried, not proposed by the Composer -- all human dispositions from the decision log, reproduced verbatim in §11 above.

## 13. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `change`, `new-from-intent`, `new-from-standard`, `defer — needs SME`); `file`/`locator` cite the certified as-is fact or sourced benchmark the content traces to. Full persona-level provenance follows (all seven personas); full per-node provenance for every touchpoint, process, capability and data entity is in `06_tobe.json` (reproduced in `06_tobe.md`'s dual-provenance table).

**employer -- Employer (debtor)**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-16 (§1 batch) | 02_certified.md | ACT-16 (D3 throughout) |
| as-is source | 01_asis.md | ACT-16 (D1 slide '3. To monitor…'; D3 throughout) |

**selfemployed -- Self-Employed Person (debtor)**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-17 (§1 batch) | 02_certified.md | ACT-17 (D4 throughout) |
| as-is source | 01_asis.md | ACT-17 (D1 slide '3. To monitor…'; D4 throughout) |

**dmu -- Debt Management Unit**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-1/ACT-2/ACT-3/ACT-5 (§1 batch) | 02_certified.md | ACT-1 (D1 title); ACT-2 (D1/D5); ACT-3 (D5 1.a); ACT-5 (D1 'Responsibility…') |
| new-from-standard EN-9 arrears dashboard, EN-6 auto delinquent listing | 04_enhancements.md | EN-9 (OECD/ATO Central); EN-6 (OECD Tax Debt Maturity Model) |

**compliance -- Compliance Department / Inspector**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-4/ACT-6 (§1 batch) | 02_certified.md | ACT-4/ACT-6 (D1 'Responsibility…' / '1. Establishing Debt Owed…') |
| new-from-intent EN-10 automated compliance-certificate status check | 04_enhancements.md | EN-10 (GovStack/X-Road; E-17; S-2) |

**authority -- Approval authority**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-7/ACT-8/ACT-9/ACT-10/ACT-11 (§1 batch) | 02_certified.md | ACT-7..ACT-11 (D1 '#2 Cont…' / 'F. Enter into an Agreement…') |
| new-from-standard EN-8 structured audit-trailed waiver workflow | 04_enhancements.md | EN-8 (ISSA SQ G29; E-18 inferred/draft) |

**court -- Court process participants**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-12/13/14/15/19/20 (§1 batch) | 02_certified.md | ACT-12..ACT-15/ACT-19/ACT-20 (D5) |
| new-from-intent EN-5 Judiciary CCMS / e-Litigation interface | 04_enhancements.md | EN-5 (Guyana Judiciary CCMS + e-Litigation; E-14) |

**cashier -- Cashier**

| Decision | Source file | Locator |
|---|---|---|
| carry ACT-18 (§2a review, carry -- weakly-attested/intent-adjacent; not treated as fully attested) | 05_decision_log.md | 2a ACT-18 (carry, delegated review) |
| new-from-intent EN-1 auto-clear on settlement, EN-2 duplicate check | 04_enhancements.md | EN-1 (ISSA SQ G31; E-9); EN-2 (ISSA SQ G13; E-4/E-10) |

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/debt-management/07_map.html` were generated mechanically from `outputs/debt-management/06_tobe.json` (architect-approved, `GATE: APPROVED (2026-07-09)` on `06_structure_proposal.md`; `06_tobe.json` validated via `tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 7 personas / 8 journeys / 23 touchpoints / 8 capabilities / 9 processes). Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this run.

Please review specifically for:

1. **BR-9 (interest rate) stays unresolved, with its dependents flagged** (§9, §11.1) -- confirm no numeric rate value appears anywhere in this BRD or the map, and that BR-2, BR-5, BR-8 (and BR-26 at case entry) read as structure-only / not-fully-resolved rather than silently complete.
2. **DE-15 / C-2 (screen-36 code) stays unresolved** (§11.1) -- confirm neither `IP_1036` nor `EQ_1036` is presented as the resolved value anywhere; both remain visible as the open contradiction.
3. **C-3 / BR-6 (interest-freeze duration) reads as certified-as-is-plus-noted-tension, not a resolved to-be rule** (§11.2) -- confirm the 3-month-freeze intent is visibly a surfaced alternative, not built content.
4. **EN-16 stays dropped/absent** (§11.3) -- confirm the debtor self-service portal is not described anywhere as built or in-scope.
5. **SCOPE-1 (the OneDrive file) is confirmed absent from the graph and this BRD** (§11.5) -- no content has been backfilled from it.
6. **NEEDS SME CERTIFICATION flags are all preserved** (§9) -- spot-check a sample of the 17 flagged rule/regulation IDs (e.g. BR-1, BR-29, REG-4) against `06_tobe.json` to confirm the flag reads through unchanged.
7. **Capability/process/persona portfolio framing accuracy** at capability/portfolio altitude (§4-§10) against `06_tobe.json` and the architect's approved structure (§12).
8. **Cross-capability boundary** (§8.2) -- confirm `dm_debtor` (and the candidate-reuse systems `rulesengine`/`mdm`) are presented as carried-forward-to-the-Weaver, not resolved within debt-management.
9. That no content beyond the graph has been introduced, and that every editorial note in this document is clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption (map + BRD, per standing scope), or return with corrections -- any correction to graph *content* routes back through the decision log and a scoped Excavator/Arbiter re-run, never a hand-edit here.

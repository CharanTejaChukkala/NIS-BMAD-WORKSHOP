# 03 — Expectations (Listener) — Compliance

Two strictly separated streams, per the Listener contract: **Intent** (internal discovery
transcripts/minutes — primary) and **External signal** (NIS's own public channels only —
secondary, bounded, `tier: review`, never merged into the as-is graph). Grounded against
`outputs/compliance/02_certified.md` and `02_contradictions.md` (Auditor gate cleared: 80 nodes,
48 auto / 32 review, 0 quarantined; C-1 disapproval-signatory conflict; C-2 form-revision
metadata conflict; P-2 Non-Liability Determination confirmed to have **no SOP anywhere in the
corpus**).

`BRD`/`Blue Prints` material was excluded per the corpus-wide guardrail, including every
`NIS_Compliance_Appeals_BRD*` and `NIS_Compliance_Appeals_Module_FRD*` file found during the
SharePoint search pass (v1_0, v1_0 Reviewed-with-comments, v1.1, v1.2, and both FRD copies, in
`08 - Project Management/BRD/...`, `02 - Analysis and Design/Phase-1 Discovery Blueprint
Docs/BP_BRDs|BP_FRDs`, and `NIS - External/Blue Prints Documents for NIS Review/BRDs|FRDs`). None
of these were opened. `MAD-NIS-Repo/BMAD Output/_bmad-output/*` was likewise not opened.

---

## IMPORTANT FINDINGS — FLAGGED FOR GAP-CLOSURE / CONTRADICTION REVIEW (READ BEFORE THE TABLES)

### Finding 1 — A discovery transcript *does* describe how Non-Liability determination actually happens (P-2 gap)

`02_certified.md` confirms P-2 ("Non-Liability Determination and Letter Issuance") has **no SOP
document anywhere in the corpus** — only the 14 output letter templates exist. This Listener pass
found that **`MoM_Discovery_Session14_NIS_June12_2026.docx`** (Discovery Session 14, June 12,
2026 — agenda item 2, "Compliance module discovery – compliance certificates") contains a
first-hand, attested walkthrough of the current non-liability process from the Chief Inspector
(Compliance), Tisha McAlmond, that the Excavator's certified sources (D1–D21) never captured:

> "Non-liability compliance: issued to employed persons (currently using the self-employed
> application form; proof of insurable employment required – last payslip or job letter – plus
> ID, NIS card and valid business registration where a business name is to be included) and to
> persons over 60, who are not liable for remittances. Same $1,000 fee. A person registered as an
> employer cannot include the business name in a non-liability compliance – they must apply for
> an employer's compliance instead."
> {`MoM_Discovery_Session14_NIS_June12_2026.docx`, §4 "Compliance Certificates – Categories,
> Documents & Process"}

The same section also states the approval hierarchy for non-liability (and all compliance)
decisions runs through six possible signatories (Inspector → Senior Inspector → Chief Inspector →
Head Office Manager → Operations Manager → General Manager, "all of whom can approve/sign," with
no hard stop at any tier), and that the applicant-side triggers are: (a) a sharp rise in
non-liability applications from employed persons (oil & gas workers, non-nationals, CARICOM
persons) and (b) over-60 persons not liable for remittances.

**This is a real, citable, attested description of current non-liability practice that the
certified as-is set does not contain.** It does not itself become as-is fact here — per the
Listener/CLAUDE.md contract, this pass extracts intent and never merges into the certified graph —
but it is a strong candidate to **re-enter the pipeline at a scoped Excavator/Auditor re-run**
against this transcript (and Mr. Carter's confirmed-available "written procedure," requested as
Session 14 action item #4 but not yet supplied) to actually close gap G-5 / de-risk P-2's
`inferred` status. **Recommend routing this to the Arbiter as `defer — needs source` closure
material, not silently treating it as certified.**

### Finding 2 — The same transcript bears directly on contradiction C-1 (disapproval signatory)

`02_contradictions.md` C-1 records two conflicting signatories for the Disapproval of Compliance
Certificate inside D3 alone: "Head Office Manager/Area Manager/Office Manager/Local Office
Supervisor" (procedure text) vs. "General Manager" (Appendix VII specimen). Session 14 independently
states "six levels can participate at head office ... Inspector, Senior Inspector, Chief Inspector,
Head Office Manager, Operations Manager and General Manager (all of whom can approve/sign)" — i.e.
a discovery-session witness describes an approval/signing pool that includes *both* disputed
candidates plus more, with no single fixed authority. This does not resolve C-1 (it is `intent`,
not certified as-is, and describes "approve/sign" generally rather than the disapproval letter
specifically) — but it is directly relevant context for the SME who is asked to adjudicate C-1, and
is flagged here so it isn't lost. {`MoM_Discovery_Session14_NIS_June12_2026.docx`, §4, Decision
row #8 "Approval Hierarchy – No Hard Stops"}

### Finding 3 — Trusted Traders certificate (F-8) confirmed as effectively unused

Session 14 states plainly: "a Trusted Traders compliance certificate exists on the application
form but has been issued only once and is not currently issued." This is new, attested, and not in
D3. Not a contradiction (D3 never claims a usage frequency) — recorded here as a minor corroborating
detail for whoever scopes future enhancement/decommission decisions around F-8/BR-33/BR-34.
{`MoM_Discovery_Session14_NIS_June12_2026.docx`, §4}

---

## 1. Intent (internal discovery transcripts/minutes)

Sources used: `NIS - External/Discovery/Meeting Minutes/MoM/MoM_Discovery_Session14_NIS_June12_2026.docx`
(primary — dedicated Compliance-module discovery session), `.../MoM_Discovery_Session3_NIS_May19_2026.docx`,
and `.../MoM_Discovery_Session15_NIS_June15_2026.docx` (digital-signature status update, and the
Compliance↔Appeals cross-capability touch). All are registered `mode: intent / class: transcript /
capability: cross-cutting` in `00_source_registry.md`; extracted here for the compliance slice.
No `intent`-tagged sentences were found folded over from the as-is (D1–D21) sources themselves —
`02_certified.md` records no such routing for this capability.

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-C-01 | Digital approval workflow for Compliance Certificates must never hard-stop at an absent approver: any of the six levels (Inspector→Senior Inspector→Chief Inspector→Head Office Manager→Operations Manager→General Manager) must be able to approve/sign if the tier below is unavailable, so processing is never blocked. Local-office variants differ and must be accommodated. | Compliance Certificate — approval | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §4 / Decision #8 "Approval Hierarchy – No Hard Stops"} |
| EXP-C-02 | Standard Compliance Certificate issuance must be system-gated on two cross-module checks: no outstanding debt at DMU (Debt Management Unit) and no existing court matter with NIS — an explicit dependency between the Compliance and Debt-Management modules that the new system must enforce automatically rather than rely on manual cross-checking. | Compliance Certificate — Standard eligibility | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §4 / Decision #7 "Compliance Certificates – Rules"} |
| EXP-C-03 | A dedicated, purpose-built application form for **employed-person** non-liability applications is requested, distinct from the current practice of reusing the self-employed form (which does not reference evidence of employment). Driven by a sharp rise in non-liability applications from employed persons, including oil & gas workers, non-nationals, and CARICOM-agreement persons. NIS to take this through internal discussion (Research department / Research & Information Systems Manager) before the digital platform is built. | Non-Liability Determination — application intake | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §4 / Decision #14 "Employed-Person Compliance Form"; Action Item #12} |
| EXP-C-04 | Compliance officers need the ability to mark/block periods of inactivity (evidenced by statutory declarations for self-employed persons or employer letterhead letters, e.g. COVID closures, verified by inspector report) so that a blocked period is excluded from both debt computation **and** compliance-certificate eligibility assessment, and never surfaces as an indebted period. | Compliance Certificate — Standard eligibility | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §6 "Inactivity Periods & Statutory Declarations" / Decision #9} |
| EXP-C-05 | The full compliance-certificate lifecycle (fee payment at cashier → lodging at compliance dispatch → logged → verified → approved → printed → uplifted) should be modelled and tracked end-to-end as a case in the new system, replacing today's manual dispatch-ledger tracking. | Compliance Certificate — issuance lifecycle | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §4 / Decision #7} |
| EXP-C-06 | The Compliance escalation chain for failure to produce records — Notice to Produce Documents (referred to in-session as "C38," manually served and signed for) → internal Notice to Prosecute → plaint filed at the magisterial district court → bailiff-served summons ≥72 hours before hearing, with inspector/senior inspector present to identify the defendant → possible arrest warrant on non-appearance — should be modelled digitally, including capture of court hearing dates and inspectors' court-visit reporting between plaint and hearing. | Compliance enforcement / disapproval follow-through | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §3 "Notices, Triggers & Escalation" / Decision #6 "Escalation & Legal Enforcement"} |
| EXP-C-07 | A monthly compliance notification to the employer should be auto-generated on the first working day after the 15th of the month, for the month not paid — the "presumptive debt" trigger that Compliance owns (distinct from DMU's "real debt" Demand Notice). | Compliance — non-payment notice trigger | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, §3 / Decision #4 "Notice Triggers – Compliance vs DMU"} |
| EXP-C-08 | The legal standing / enforceability of digital signatures on NIS certificates and approvals must be determined (referred to NIS's Legal Advisor) before the new system relies on them for Compliance Certificates, Disapproval letters, or Non-Liability letters. Fallback position if the policy isn't finalised in time: remove digital signatures from certificates/approvals for the Phase 1 build. | Compliance Certificate / Disapproval / Non-Liability — signing | attested | {MoM_Discovery_Session3_NIS_May19_2026.docx, Action Item #9; MoM_Discovery_Session15_NIS_June15_2026.docx, Decision #16 "Digital Signatures"} |
| EXP-C-09 | A written compliance procedure covering the full verification/approval hierarchy is confirmed to exist informally but has not yet been supplied to the project; NIS (Nigel Carter / RASD) committed to providing it. Expectation: this procedure should be captured formally and used as the system-of-record process definition rather than left undocumented. | Compliance Certificate — approval (documentation) | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, Action Item #4 "Provide the written compliance procedure..."} |
| EXP-C-10 | *(Cross-capability touch — compliance ∩ refunds-appeals; flagged for the Weaver, not resolved here.)* Chief Inspector/Compliance is drawn into both short-term and long-term benefit-appeal investigations (earnings verification via payroll examination and employer confirmation for short-term; confirming employment/earnings/remittance for long-term). The new system should route appeal cases needing compliance verification to Compliance and capture the investigation report digitally as part of the appeal case, not as a separate manual referral. | Compliance ↔ Appeals investigation routing | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, Decision #4 "Short-Term Appeal Routing", Decision #5 "Long-Term Appeal Routing"} |

---

## 2. External signal (NIS's own public channels — secondary, bounded, `tier: review`)

Fetched from `https://www.nis.org.gy/faq` and corroborating form-catalog search results on
`nis.org.gy` only. No third-party news/blog/forum/aggregator content was used — a search result
that blended nis.org.gy PDF content with a third-party site (`592hub.com`) was **discarded
entirely** rather than risk citing unattributed third-party material (see guardrail note below).

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| SIG-C-01 | NIS's own FAQ states an employer who pays by cheque and submits a "faulty cheque" **will not** be issued a Compliance Certificate "until the cheques are cleared" — a self-published processing-delay/workaround condition tied to payment clearing, not documented anywhere in the certified as-is set (D1–D21). | (no direct intent-id; corroborates the general payment→certificate dependency underlying EXP-C-05 and BR-2/BR-15 in `02_certified.md`) | {https://www.nis.org.gy/faq} | 2026-07-09 |
| SIG-C-02 | NIS's own FAQ states a Compliance Certificate will not issue to an employer or self-employed person who has "outstanding Court matters or Non-Payment Statement and/or antecedent" — a self-published eligibility condition that matches, and externally corroborates, the debt/court-status gating already captured as intent in this pass. | EXP-C-02 | {https://www.nis.org.gy/faq} | 2026-07-09 |

**Guardrail note on a discarded search result:** a `WebSearch` query for compliance-certificate
requirements returned a synthesized answer citing `592hub.com` (a third-party guide site) alongside
genuine `nis.org.gy` PDF links, without reliably separating which claims came from which source
(specifically a claim that employers "must be remitting via the electronic schedule system" to
receive a certificate). Because this could not be confirmed as NIS's own published claim rather
than a third-party gloss, **it was dropped entirely and is not recorded above**, per the guardrail
that external signal must trace only to NIS's own official channels.

**Absence noted, not recorded as a signal:** a targeted search for "non-liability" content on
`nis.org.gy` returned no dedicated public page — NIS publishes the three Compliance Certificate
types and their eligibility criteria publicly, but nothing under a public "non-liability" heading.
This is consistent with (not proof of) the internal corpus's P-2 gap, but per the guardrail an
absence of a page is not itself a citable claim, so it is noted here in prose only, not added as a
table row.

---

## GATE — AWAITING HUMAN REVIEW

**Counts:**
- **Intent items: 10** (EXP-C-01 … EXP-C-10), all `attested`, all sourced from discovery
  meeting-minutes transcripts already registered in `00_source_registry.md` as
  `mode: intent / capability: cross-cutting` (extracted here for the compliance slice). No
  intent-mode sentences were found folded over from the as-is set by the Excavator for this
  capability.
- **External signals: 2** (SIG-C-01, SIG-C-02), both `mode: external-signal / tier: review`,
  both fetched from NIS's own public FAQ (`nis.org.gy/faq`) with capture date 2026-07-09. **No
  third-party, news, blog, forum, or aggregator material was used or cited** — one search result
  that mixed NIS and third-party (`592hub.com`) content was discarded rather than risk it.
- **3 prominent findings flagged above the tables**, not counted as expectations or signals:
  (1) a discovery transcript (`MoM_Discovery_Session14_NIS_June12_2026.docx`) contains an attested,
  first-hand description of current Non-Liability determination practice that the certified as-is
  set (D1–D21) never captured — a real candidate to close gap G-5 / de-risk P-2 via a scoped
  Excavator/Auditor re-run, **not** something this Listener pass has certified itself; (2) the same
  transcript's six-level "no hard stop" approval-hierarchy description bears on open contradiction
  C-1 (disapproval signatory) and is flagged for whoever adjudicates it; (3) Trusted Traders (F-8)
  confirmed effectively unused (issued once), a minor corroborating detail.

**Nothing in this file has been merged into the as-is graph.** External signals remain `tier:
review` for the Arbiter to examine by hand; intent items remain candidate expectations for the
Arbiter's disposition, not certified fact or to-be design. The Non-Liability SOP finding and the
C-1-relevant approval-hierarchy finding are handed off as **recommendations for a scoped
gap-closure re-run**, not as new as-is facts asserted by this stage.

**Summary.** This pass read the compliance-relevant discovery corpus (primarily Session 14's
dedicated Compliance-module discovery, plus supporting digital-signature and cross-capability
appeal-routing context from Sessions 3 and 15) and NIS's own public FAQ. It produced 10 attested
stakeholder-intent items clustered around Compliance Certificate approval/lifecycle, Non-Liability
application intake, compliance enforcement/escalation, and digital-signature legal standing, plus 2
bounded external-signal corroborations from NIS's own site. Most significantly, it surfaced a
discovery transcript that describes current non-liability practice in more operational detail than
anything the certified as-is set contains — flagged prominently above for human decision on
whether to trigger a scoped Excavator/Auditor re-run before this capability proceeds to the Arbiter.
Do not run the Benchmarker/Arbiter merge on this file until a human has reviewed these findings and
decided on the gap-closure recommendation.

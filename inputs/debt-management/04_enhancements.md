# 04 — Candidate Enhancements (Benchmarker) — Debt Management

**Mode for every row below: `enhancement`. Status for every row below: `candidate`.** Nothing in
this file is as-is fact, certified, or decided. No row may reach the Composer directly — the
Arbiter dispositions every enhancement item-by-item (never batch/auto-carried, per CLAUDE.md).

## Inputs read for this pass

- `outputs/debt-management/02_certified.md` — 93 nodes (64 auto / 29 review, 19 NEEDS SME), 71 edges.
- `outputs/debt-management/02_contradictions.md` (C-1..C-4) and `02_gap_ledger.md` (17 gaps).
- `outputs/debt-management/03_expectations.md` — **complete**: E-1..E-20 (15 attested, 5 inferred)
  and S-1..S-5 (external signal, NIS's own public channels only). Both Auditor and Listener outputs
  were read in full *before* any candidate below was drafted, per the task instruction to avoid the
  `benefits` capability's sequencing mistake (Benchmarker running ahead of a finished Listener).
- `outputs/00_context.md` (Scout).
- Standing decision (memory): NIS integrates with a **unified Guyana-wide Keycloak identity**
  rather than building bespoke auth — applied below wherever an enhancement touches login/identity.

## Method

Every candidate below required **two independent citations** to be written at all:
1. Which as-is gap it addresses (from `02_certified.md` / `02_gap_ledger.md`), and, where one
   exists, which `03_expectations.md` item(s) (E-1..E-20 / S-1..S-5) corroborate stakeholder appetite
   for it — noted inline in the "addresses" column as `(EXP: E-n)` or `(no EXP corroboration —
   flagged speculative)`.
2. A **real external benchmark source**, found via `WebSearch`/`WebFetch` this pass (ISSA Guidelines
   on Contribution Collection & Compliance / Service Quality / ICT, GOV.UK Service Standard and the
   UK Government Debt Management Strategy, OECD Tax Administration series, and — where the peer
   system is directly relevant — Guyana's own Judiciary digitization program). **An EXP citation is
   stakeholder corroboration, never a substitute for the external benchmark citation.** Every row
   has its own, independently sourced benchmark URL; none reuses another row's EXP citation as its
   "benchmark source."

Per the task brief's explicit constraint: **no candidate below assumes or proposes any numeric
interest-rate value.** BR-9 / gap-ledger item 4 (the unresolved rate) is treated only through a
transparency/publication-practice lens (EN-11), never a rate-setting one.

---

## Candidate enhancements

| id | enhancement | addresses (as-is gap) | benchmark source (URL) | rationale |
|---|---|---|---|---|
| EN-1 | System auto-clears/closes a non-payment or underpayment case once payments fully covering it are posted, instead of the case staying open indefinitely after settlement. | PROC-8/PROC-9/PROC-11 and BR-25 describe case entry and approval but no closure/auto-clear step; the as-is graph has no "case closed" state. (EXP: E-9, attested) | ISSA Guidelines on Service Quality — Structure, Guideline 31 "Business automation" (Operational Excellence section) — `https://www.issa.int/guidelines/sq/174850` | ISSA frames business-process automation (removing manual case-state upkeep) as core operational-excellence practice for social security institutions; directly matches the DMU's own stated pain point (E-9) that cases stay open after payment. |
| EN-2 | Real-time duplicate-record check at the point a non-payment/underpayment record or a payment is entered, flagging when a record already exists for the same employer/period before a second one is created. | BR-25 (case entry) and DE-19 (arrears auto-calc) contain no duplicate-detection step in the as-is procedure; employers submit piecemeal, so overlapping records are structurally possible. (EXP: E-4, E-10, both attested) | ISSA Guidelines on Service Quality — Guideline 13 "Data quality" — `https://www.issa.int/guidelines/sq/278563` | ISSA's data-quality guideline treats duplicate/overlap prevention at point of entry as a service-quality control, not merely a UX nicety — matches both T1's cashier pop-up idea (E-4) and T4's MoM decision (E-10) independently. |
| EN-3 | Add a "notice served date" field captured at the point the Demand Notice is physically served, and drive the Reminder/Final-Demand timing off that recorded date rather than off institutional memory. | DE-4/DE-5/DE-6 (Demand/Reminder/Final Demand Notice entities) carry no "served date" attribute in the as-is data model; BR-14's escalation sequence is described narratively with no triggering field. (EXP: E-11, attested) | GOV.UK Debt Management Communications Toolkit (public-sector cross-department guidance on structuring and timing debt communications) — `https://www.gov.uk/government/publications/public-sector-toolkits/debt-management-communications-toolkit-v1` | The toolkit's core recommendation — that debt communications be sequenced against a recorded trigger event, not ad hoc — maps directly onto the DMU's own stated need (E-11) to drive reminders off the actual service date. |
| EN-4 | Layer SMS/e-mail reminders (already partly requested, E-13) onto the existing paper notice sequence, using behaviourally-tested reminder wording (e.g. social-norm framing) rather than a plain restatement of the amount owed. | BR-14/DE-4-6 escalation is paper/manual-notice only in the as-is corpus; no multichannel or message-design entity exists. (EXP: E-12, E-13, both attested) | UK Local Government Association / Behavioural Insights Team case study — behaviourally-informed council-tax reminder letters increased payment rates 13–19% over the standard letter — `https://local.gov.uk/using-behavioural-insights-collect-council-tax-collection-medway-council` | A directly measured (not merely theoretical) effect size for exactly this kind of intervention in a peer public-collections context; strengthens, rather than replaces, the DMU's own E-12/E-13 ask. |
| EN-5 | Capture court hearing dates and inspector court-visit reporting as structured fields on the case record, and evaluate an electronic interface to Guyana's own Judiciary case-management systems (Magistrates' Court CCMS / Supreme Court e-Litigation portal) rather than manual date-tracking. | PROC-7 and DE-9/DE-10/DE-11 (Plaint, Summons, Writ) carry no hearing-date or visit-log attribute; BR-33/BR-34 (settlement-before-hearing, trial) presuppose someone manually knows the date. (EXP: E-14, attested) | Guyana Judiciary / NCSC — Magistrates' Court Case Management System (CCMS) launch, and Supreme Court of Judicature e-Litigation portal — `https://gy.usembassy.gov/u-s-government-and-guyanas-judiciary-launch-automated-court-case-management-system-to-modernize-court-operations/` and `https://ejudiciary.supremecourt.gy/guyana/` | This is not a foreign or hypothetical peer system — it is Guyana's own judiciary, already mid-digitization (Magistrates' Court CCMS piloted 2023–24; High Court/Court of Appeal e-Litigation live 2024). An interoperability path with a system NIS's own court-referred debt cases already run through is a materially stronger candidate than a generic case-management pattern. |
| EN-6 | Auto-generate the delinquent/indebted-employer listing for a given period directly from case data (excluding blocked inactivity periods), replacing inspectors manually keying date ranges. | BR-12/BR-13 (categorization/definitions) and PROC-4 (monitoring) are narrative/manual in the as-is graph; no report-generation entity exists. (EXP: E-15, E-16, both attested) | OECD Forum on Tax Administration — Tax Debt Management Maturity Model (2025 edition), which frames automated, data-driven delinquent-population identification as a maturity marker above manual list generation — `https://www.oecd.org/content/dam/oecd/en/topics/policy-issues/tax-administration/tax-debt-management-maturity-model-2025-edition.pdf` | The OECD maturity model is built specifically to benchmark debt-management functions (not tax assessment generally) against this exact automation dimension, making it a tight fit for E-15/E-16. |
| EN-7 | Make grace-period length and second-escalation-notice timing admin-configurable parameters (settable by NIS Operations) rather than values fixed in code/procedure. | BR-1/BR-2 (15th due date; 16th accrual) and BR-14 (escalation lettering) are fixed values baked into the as-is procedure narrative, with no configurability entity. (EXP: E-20, inferred — drawn from the "Draft, Partially Confirmed" approval-matrix document) | ISSA Guidelines on Information and Communication Technology — Objectives/Structure (ICT strategy and parameter-management principles for social security administration) — `https://www.issa.int/guidelines/ict/174552` | ISSA's ICT guidelines explicitly treat business-parameter configurability (vs. hard-coded rules) as an ICT-governance maturity marker; note the corroborating EXP item is `inferred` from a draft document, so this candidate should be weighted accordingly at the Arbiter. |
| EN-8 | Implement the interest-waiver decision as a structured, system-tracked workflow (recommend → Board/GM approval → recorded decision) with a full audit trail on the case record, rather than a paper/manual approval chain. | BR-10/BR-11 (statutory waiver discretion, subcommittee threshold) are narrated as an authority chain with no workflow-state or audit-trail entity in the as-is graph. (EXP: E-18, inferred — same draft document, GM-in-absence step explicitly "pending confirmation" in-source) | ISSA Guidelines on Service Quality — Guideline 29 "Building public trust through transparency and accountability" — `https://www.issa.int/guidelines/sq/180117` | Waiver decisions are exactly the kind of discretionary, money-bearing determination ISSA's transparency/accountability guideline targets with structured audit-trail recommendations; flag that the corroborating EXP item is `inferred` from an unconfirmed draft, so the workflow's exact approval chain (Board vs. GM-in-absence) needs SME confirmation before this is more than a candidate. |
| EN-9 | Provide an operational arrears dashboard for Compliance Inspectors/Officers to monitor delinquent employers on an ongoing basis, with escalation visibility for the Chief Compliance Officer on complex cases. | PROC-4 (debt monitoring & categorization) is a narrative procedure with no reporting/dashboard entity in the as-is graph. (EXP: E-19, inferred — same draft document) | OECD Tax Administration 2025 — Collection chapter, describing the Australian Taxation Office's "Centrl" dashboard consolidating case, filing, and profiling data for staff case management — `https://www.oecd.org/en/publications/2025/11/tax-administration-2025_6360fad8/full-report/collection_67239138.html` | A concrete, named peer-administration implementation (not a generic BI recommendation) of exactly the dashboard pattern E-19 describes, giving the Arbiter a tangible reference point for scope. |
| EN-10 | Automate the Compliance-certificate eligibility check against debt-management case/court status as a real-time system query (not a manual cross-check by certificate-issuing staff). | No as-is edge links Compliance certificate issuance to DMU case/court status; the dependency is currently implicit in staff process knowledge only. (EXP: E-17, attested — explicit cross-module dependency; externally corroborated by S-1..S-5's S-2: NIS's own FAQ states certificate eligibility requires no outstanding court matter/non-payment statement, confirming the rule exists but not that it is system-automated) | GovStack / X-Road "Information Mediator" building block — a standard pattern for secure, auditable cross-agency/cross-module data-exchange checks — `https://govstack.gitbook.io/sandbox/explore-stack/building-blocks/information-mediator-x-road` | E-17 explicitly names this as a cross-module dependency NIS wants formalized; X-Road/GovStack is the standard reference architecture for exactly this kind of "system B automatically checks system A's status before issuing" pattern in digital-public-infrastructure design, and is architecture-agnostic to NIS's specific systems. |
| EN-11 | Publish the currently applicable interest rate as a dated, versioned reference (whatever value the Finance Controller sets under BR-9/REG-3), so DMU/Debt Analysts and, potentially, employers can see the current figure and its effective date — a **transparency/publication-practice** enhancement only. **No specific rate value is proposed here.** | BR-9/gap-ledger item 4 — the interest rate is unpublished anywhere in the corpus and is conveyed "as needed" by the Finance Controller with no dated record. (No EXP corroboration among E-1..E-20; externally corroborated by S-1 — NIS's own public FAQ states the waiver-for-error rule but likewise publishes no numeric rate, consistent with the corpus gap) | GOV.UK — "HMRC interest rates for late and early payments" (a dated, versioned public rate table, updated each time the base rate changes) — `https://www.gov.uk/government/publications/rates-and-allowances-hmrc-interest-rates-for-late-and-early-payments/rates-and-allowances-hmrc-interest-rates` | Directly answers the task's constraint: this benchmarks the *publication/versioning discipline* (a dated rate table maintained whenever the underlying reference rate changes), not any specific figure — leaves BR-9's actual value exactly where it is now, `defer — needs SME`. |
| EN-12 | Allow partial/incremental record updates per paid month or portion, instead of requiring the full case/period to be settled before any update is recorded — both Employer and Self-Employed case entry. | BR-25/BR-26 (case entry, arrears auto-calc) as-is describe whole-case entry/approval steps with no partial-update capability. (EXP: E-5, E-7, both attested) | ISSA Guidelines on Contribution Collection and Compliance — Part C, "Operational Processes" (covers the process for recording contributions paid by a contributor over their lifetime, i.e. granular, ongoing ledger recording rather than batch/whole-case settlement) — `https://www.issa.int/guidelines/ccc/174412` | ISSA's own operational-process guideline frames contribution recording as a continuous, per-payment ledger function — the structural opposite of an all-or-nothing settlement gate, matching E-5/E-7 exactly. |
| EN-13 | Support non-continuous (broken-period) non-payment cases in Demand Notice generation, instead of only reflecting continuous first-to-last-month ranges. | DE-4 (Demand Notice) generation logic, per the as-is procedure (D2/D3), only reflects continuous periods. (EXP: E-6, E-8, both attested) | OECD — "Tax Administration Digitalisation and Digital Transformation Initiatives," data-management chapter (on data models needing to represent real-world payment/period gaps rather than assuming continuity) — `https://www.oecd.org/en/publications/tax-administration-digitalisation-and-digital-transformation-initiatives_c076d776-en/full-report/component-9.html` | The OECD chapter's underlying point — that legacy tax/collections data models frequently assume continuity that real payment behaviour doesn't have — is the general pattern E-6/E-8 describe as a specific, named defect in the Demand Notice logic. |
| EN-14 | Allow "nil" NIMS codes to be entered regardless of payment status, removing the current precondition that payment must exist before a code can be entered. | BR-25 (case entry pre-conditions) as-is blocks NIMS code entry until payment is recorded. (EXP: E-1, attested) | GOV.UK Service Standard — Point 4, "Make the service simple to use" — `https://www.gov.uk/service-manual/service-standard/point-4-make-the-service-simple-to-use` | Removing an artificial precondition that blocks a routine transaction (entering a code that should be enterable independent of payment state) is a textbook instance of this Service Standard point; a low-risk, high-frequency simplification. |
| EN-15 | Report prior-arrears payments in two explicit categories — established non-payment/underpayment vs. direct payments — instead of only reporting debts sourced from impounded records. | BR-4/PROC-4 (reporting/monitoring) as-is is narrower than the two-category model DMU itself describes wanting. (EXP: E-2, attested) | UK "Prevent. Resolve. Improve." 2026–2030 Government Debt Management Strategy — commits departments to "data-led approaches... to better understand risks across the system," explicitly citing categorized data granularity as a precondition — `https://www.gov.uk/government/publications/prevent-resolve-improve-26-30-government-debt-management-strategy/2023-26-government-debt-strategy-html` | The UK strategy's central claim — that more granular categorization of debt data is a precondition for better risk understanding and resolution — is the general case for exactly the two-category split DMU is already asking for in E-2. |
| EN-16 | Provide a debtor-facing (employer / self-employed) self-service view of case/balance/agreement status, authenticated through the **unified Guyana-wide Keycloak identity** rather than a bespoke NIS login, consistent with the standing cross-capability identity decision. | No debtor self-service entity exists anywhere in the as-is graph (ACT-16/ACT-17 interact only via in-person/paper flows in D2–D5); NIS's own public contributions page carries no debt/arrears content at all. (No EXP corroboration among E-1..E-20 — flagged speculative; externally corroborated only by S-5, an absence-signal: NIS's own public contributions-information page has zero debt/enforcement content) | GOV.UK Service Standard — Point 3, "Provide a joined up experience across all channels," and Point 9, "Create a secure service which protects users' privacy" — `https://www.gov.uk/service-manual/service-standard/point-3-join-up-across-channels` and `https://www.gov.uk/service-manual/service-standard/point-9-create-a-secure-service` | Speculative relative to the corpus (no stakeholder in T1–T5 asked for a debtor-facing portal — the DMU's own asks are all internal-staff-facing efficiency fixes); included because the *absence* signal (S-5) is itself notable and because, per the standing Keycloak decision, any future authenticated debtor channel should be scoped against the shared identity platform from day one rather than retrofitted. The Arbiter should weigh this as the lowest-corroboration item on this list. |

---

## Corroboration-strength summary (for the Arbiter's triage)

**Strongly corroborated (attested EXP item(s) + independent external benchmark):** EN-1, EN-2,
EN-3, EN-4, EN-5, EN-6, EN-10, EN-12, EN-13, EN-14, EN-15 — 11 of 16.

**Corroborated but from an `inferred`/draft EXP source (weight accordingly):** EN-7, EN-8, EN-9 — 3
of 16, all tracing to `NIS_Contributions_Approval_Matrix.docx`, a document whose own title states
"Draft, Partially Confirmed." Their as-is gap and external benchmark citations are solid; the
stakeholder-appetite signal is the weaker leg of the three-legged stool for these three.

**No EXP corroboration — flagged speculative, external-signal-only or benchmark-driven:** EN-11
(directly responsive to the task's rate-transparency framing; corroborated only by the S-1
absence-signal), EN-16 (corroborated only by the S-5 absence-signal; the only genuinely
capability-external idea on this list, introduced because it is a real modern-standard pattern this
capability's own stakeholders never raised).

**Especially high-value, low-risk (for the human's attention first):** EN-1 (auto-clear), EN-2
(duplicate detection), EN-3 (served-date field), and EN-14 (nil-code entry) — each fixes a
DMU-stated, attested, low-ambiguity operational pain point with a directly-matched benchmark, and
none touches a high-stakes rule (interest, waivers, court process) that would need additional SME
sign-off beyond the Arbiter's own review.

**Most speculative (for the human's attention with skepticism):** EN-16 (debtor self-service
portal) — no stakeholder in either T1–T5 or the certified as-is corpus asked for this; it is
included on external-standard grounds and the S-5 absence-signal alone, not on any internal appetite
signal.

---

## GATE — AWAITING HUMAN REVIEW

**Every row above is labelled `mode: enhancement`, `status: candidate`, and carries its own external
benchmark URL — none is presented as an extracted fact or a decision.** No row's benchmark citation
is an `EXP-n` reference; every `EXP-n`/`S-n` citation is corroboration only, kept in the "addresses"
column, separate from the mandatory external benchmark column.

**Counts:** 16 candidate enhancements (EN-1..EN-16). 11 strongly corroborated (attested EXP +
external benchmark), 3 corroborated only by `inferred`/draft EXP items (EN-7, EN-8, EN-9), 2 with no
EXP corroboration at all (EN-11, EN-16). Zero rows propose a numeric interest-rate value — BR-9/gap
4 is addressed only via EN-11's publication-practice framing, per the task's explicit constraint.

**Research gaps (nothing dropped silently):** no additional sourced benchmark was found this pass
for (a) a codified numbering/versioning standard for court-issued instruments like Plaint/Summons/
Writ analogous to ISO-controlled NIS forms (gap-ledger item 13) — this remains unaddressed by any
candidate above, not because it lacks merit but because no external benchmark source was located for
it in this pass; and (b) the D1 "amnesty on contribution interest" snippet (gap-ledger item 17) was
deliberately not turned into a candidate, since its very existence in-source is itself unconfirmed
and speculating an amnesty *enhancement* on top of an unconfirmed as-is snippet would compound
uncertainty rather than resolve it.

**Arbiter reminder (per CLAUDE.md):** every one of these 16 rows requires item-by-item human
disposition — none may be auto-carried or batch-approved, regardless of how strongly corroborated.

**Summary:** 16 sourced candidate enhancements cross-referenced against all 20 completed
`03_expectations.md` items and the certified as-is gaps, spanning case-lifecycle automation,
duplicate detection, notice/reminder timing and channel, court-system interoperability (uniquely,
against Guyana's own live judiciary digitization program), reporting/dashboard automation, a
cross-module compliance↔debt-management interoperability pattern, a rate-*transparency* (not
rate-*value*) practice, granular/partial recording, service-standard-aligned entry simplification,
and one speculative debtor self-service candidate framed against the standing unified-Keycloak
identity decision. Every candidate carries its own independent external benchmark citation distinct
from any EXP corroboration. STOP for human, item-by-item review at the Arbiter stage.

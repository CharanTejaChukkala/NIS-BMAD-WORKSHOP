# 03 — Expectations: refunds-appeals (Listener)

Two strictly separated streams, per the Listener contract. Neither stream is as-is fact and neither
is merged into `01_asis.md` / `02_certified.md`. Nothing here is promoted to a to-be graph — these
are inputs to the Arbiter's decision, to be dispositioned at the decision gate.

**Grounding read before extraction:** `02_certified.md` (50 nodes: 21 auto, 29 review, 12 NEEDS SME,
0 fabricated), `02_contradictions.md` (C-1 two-vs-four categories drafting error; C-2 CR-66 field
count 9 vs 15, deferred to Weaver), `02_gap_ledger.md` (four unreadable scans; F-7 ownership dispute;
F-8 triple-tag duplication; **the elderly-new-entrant refund gap, §A**), and `00_context.md` (Scout).

**Method — internal intent:** the source registry (`00_source_registry.md`) tags no document
`mode: intent, capability: refunds-appeals` directly — refunds-appeals' own tagged sources are all
`as-is`. Intent for this capability therefore lives inside the `cross-cutting`-tagged discovery
transcripts/MoM, which cover every module. I searched those transcripts for refund/appeal content
(via SharePoint search, then full read of the matching Minutes of Meeting) rather than reading all
~36 transcript/MoM files blind. Three sessions matched directly: **Session 13** (10 Jun — refund of
contributions + undrawn benefit, among other topics), **Session 14** (12 Jun — refund additional use
cases; flags appeals as an uncovered discovery area), and **Session 15** (15 Jun — dedicated Appeals
Workflow session). A fourth, **Session 17** (25 Jun — Registration BRD review), surfaced a high-
priority cross-capability finding on the elderly-new-entrant refund gap (see the flagged callout
below) even though its own subject is the Registration module.

**Method — external signal:** NIS's own live site (`nis.org.gy`) — FAQ, Downloads page, and a
`contributions.nis.org.gy` sub-site — read via `WebFetch`; `WebSearch` used only to locate these
official pages (and to confirm a form's *absence* from the public downloads catalog). No third-party
source was read.

---

## ⚑ FLAGGED — possible operational corroboration of the elderly-new-entrant refund gap

`02_gap_ledger.md` §A logs a confirmed gap: the Cap. 36:01 subsidiary legislation (cross-cutting
`BR-33`, Contributions Regs reg. 11) grants a refund basis for an insured person who reaches age 60
within one year of first becoming insured, but this capability's own operational source (`REFUND
PROCESSING.docx`, D3) describes only four categories and never mentions it.

**MoM_Discovery_Session17_NIS_June25.docx** — a *Registration*-module BRD review session — contains
this, in a discussion of self-employed registration for applicants aged 55 and over:

> "Legal position: the law permits registration from legal working age up to age 60 (even a day
> before 60), including elderly entrants. Where an elderly entrant pays for under a year and does
> not reach the 50-contribution threshold for the old-age grant, all contributions paid between 59
> and 60 must be refunded; administratively the GM may examine such cases for misuse."

This reads as NIS stating its **current** operational/legal position, not a future want — i.e. it is
an as-is-flavoured sentence sitting inside an intent-tagged document (the mirror image of the
guardrail's usual case, "a forward-looking sentence inside an as-is document is `intent`"). It is
**not** offered here as certified as-is fact — that determination belongs to the Excavator/Auditor,
on a scoped re-run — but it is exactly the kind of "discovery transcript discusses this operationally"
finding the gap ledger asked the Listener to watch for, so it is surfaced prominently rather than
folded quietly into the intent table below (it is also included as **INT-19** for completeness).
**Recommendation:** route this citation to the Excavator/Auditor as the lead for a scoped re-run
closing gap `02_gap_ledger.md` §A — it does not, by itself, close the gap (no field-level rule, no
application window, no form is stated), but it is the first evidence found anywhere in this
capability's discovery corpus that the elderly-new-entrant refund is discussed as *operating in
practice* (contributions paid between 59 and 60, refunded when the 50-contribution old-age-grant
threshold is not met) rather than existing only in statute.

{`MoM_Discovery_Session17_NIS_June25.docx`, "1. Self-Employed Registration — Age 55 and Above", §7 /
Decision 9} — attested.

---

## Intent

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| INT-1 | Automate the currently fully-manual refund-of-contributions process end-to-end (Compliance application intake → inspector verification → Finance cheque preparation → Data Entry/Records schedule adjustment), including automatic removal of duplicate/over-60 contributions from the schedule | Refund of Contributions | attested | {MoM_Discovery_Session13_NIS_June10_2026.docx, "5. Refund of Contributions (Compliance Walkthrough)" / Decision 10} |
| INT-2 | Capture the applicant's e-mail address on the refund application (CR66) and send the refund-entitlement notification electronically, in addition to/instead of today's hard-copy letter (posted or collected at the office) | Refund of Contributions | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, "7. Refund of Contributions — Additional Use Cases & Notifications" / Decision 11} |
| INT-3 | System should auto-generate both the refund-entitlement letter and the non-entitlement letter from templates (currently produced manually and posted) | Refund of Contributions | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, Decision 11} |
| INT-4 | Entitlement-determination logic must reconcile actual employment start/end dates with both employers before granting or denying a dual-employer refund, to distinguish genuine overlapping-period entitlement from the "apparent overlap" artifact created when an employer posts part-month earnings on a monthly (vs. weekly) schedule | Refund of Contributions — eligibility determination | attested; **high-stakes** (affects entitlement outcome, touches certified BR-2 review item) | {MoM_Discovery_Session14_NIS_June12_2026.docx, "7. …" non-entitlement scenarios / Decision 11} |
| INT-5 | Capture the GM-approval step and the payee-substitution (claim payee name/address changed to the claimant before payment) explicitly in the new claims design for short-term Undrawn Benefit | Undrawn Benefit claim | attested | {MoM_Discovery_Session13_NIS_June10_2026.docx, "4. Undrawn Benefit (Long-Term & Short-Term)" / Decision 9} |
| INT-6 | Undrawn Benefit's $750,000 letter-of-administration threshold should carry a spousal exception (a spouse claimant is exempt from the letter-of-administration requirement even above the threshold) — a detail not present in the certified as-is source (BR-15 states the threshold with no stated exception) | Undrawn Benefit claim | attested; flagged as a possible refinement to a NEEDS-SME certified rule (BR-15) | {MoM_Discovery_Session13_NIS_June10_2026.docx, "4. Undrawn Benefit" / Decision 8} |
| INT-7 | Digitise Form AT4 (single appeal form used for all benefit types) for online submission; add a mandatory contact-number field (currently collected but not printed on the paper form); auto-generate the appeal reference number by appeal type at submission (today assigned manually by the Tribunal Clerk) | Appeal against a GM decision | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Appeal Form (Form AT4)" / Decision 1} |
| INT-8 | Digitise and publish the AC-1 form (second-tier appeal to the Commissioner of Insurance — currently **not on the NIS website**); track the full escalation path in-system: Tribunal → Commissioner → Supreme Court → Court of Appeal → CCJ | Appeal escalation | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Appeal to Commissioner (AC-1)" / Decision 2} |
| INT-9 | Auto-route short-term appeals (sickness/maternity) by case type — a full-salary / no-salary flag derived from contribution records should automatically trigger the Compliance review path; capture the inspector's investigation report digitally, routed SI → CI → HOM → Operations Manager → GM | Short-term appeal | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Short-Term Appeal Routing" / Decision 4} |
| INT-10 | Support system-tracked routing of long-term appeals (old age / invalidity / survivors) from Tribunal Clerk → Compliance → GM → Tribunal, and post-Tribunal capture of ADC19B/DPS form preparation → GM → Records contribution-allotment → claim re-processing | Long-term appeal | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Long-Term Appeal Routing" / Decision 5} |
| INT-11 | Capture medical-appeal referrals digitally — short-term reimbursement appeals to the Medical Advisor; long-term invalidity appeals to the Medical Board panel — recording upheld/changed outcomes and linking them back to the originating appeal | Medical appeal | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, Decisions 6–7} |
| INT-12 | Capture full tribunal hearing details in-system (date, time, mode — physical/virtual, attendees, outcome notes); voice-to-text capture during proceedings to replace manual handwritten note-taking, **explicitly flagged by NIS as a high-priority requirement** | Tribunal hearing | attested; stakeholder-flagged high priority | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Hearing Modes" / Decision 8} |
| INT-13 | Track tribunal panel composition per hearing, including the rotating NIS-side representative (Pensions Officer / Benefits Officer / CI at Georgetown; Office Manager / Senior Inspector at local offices) | Tribunal hearing | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Tribunal Panel Composition" / Decision 9} |
| INT-14 | Auto-generate the tribunal outcome letter (allowed/disallowed) from the recorded decision and dispatch via e-mail as the primary channel (physical letter secondary) — no standard digital template exists today, though a paper template exists (not yet shared) | Appeal outcome communication | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Appeal Outcome Communication" / Decision 10} |
| INT-15 | Support claim transfer between benefit types following a tribunal decision (e.g. industrial injury reclassified as sickness benefit) with a full audit trail — reason, authorising officer, date, ownership reassignment, automatic notification to the receiving team; currently entirely manual in NIMS | Post-appeal claim transfer | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Claim Transfer (Benefit Type)" / Decision 11} |
| INT-16 | Classify each appeal at intake by category (Legal / Medical / Administrative Review) and auto-generate monthly reports (cases by category, stage-wise pipeline of outstanding vs. concluded, upheld vs. overturned) — currently informal categorisation with manually-produced reports | Appeal reporting | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Appeal Categories for Reporting" / Decision 12} |
| INT-17 | Build a Document Management System to digitise and index historical medical/appeal records (some dating to the 1970s–80s, not on NIMS) with configurable retention policies; NIS is separately seeking to extend its general appeal-record retention from 5 to 7 years to align with national law | Appeal document retention | attested | {MoM_Discovery_Session15_NIS_June15_2026.docx, "Document Retention — Appeals & Medical Records" / Decision 13} |
| INT-18 | Appeals discovery itself was flagged mid-project as an uncovered area — the Chief Inspector noted the appeals/tribunal process "has not yet been covered" as of Session 14 and required a dedicated follow-up session; the prior sessions' silence on appeals is a discovery-sequencing artifact, not evidence the process is out of scope | n/a — meta / discovery-process | attested | {MoM_Discovery_Session14_NIS_June12_2026.docx, "9. Appeals — Newly Flagged Discovery Area & Session Planning"} |
| INT-19 | **(see flagged callout above)** Elderly-new-entrant refund discussed as an operating practice: self-employed applicants who register between 55 and 60, pay under a year, and do not reach the 50-contribution old-age-grant threshold have "all contributions paid between 59 and 60" refunded; GM may examine such cases for misuse | Refund of Contributions (elderly-entrant) — cross-links to Registration self-employed 55+ | attested — **but flagged: reads as a current-practice statement inside an intent-tagged document; recommend Excavator/Auditor re-review for as-is reclassification, not a stakeholder want** | {MoM_Discovery_Session17_NIS_June25.docx, "1. Self-Employed Registration — Age 55 and Above" / Decision 9} |

**Note on C-1 (two-vs-four refund categories):** Session 13's own MoM describes refund of
contributions as "**Two** categories: (a) dual employer… (b) over-60…" — i.e. the same "two
categories" framing that `REFUND PROCESSING.docx` (D3) opens with before enumerating four. This is
useful context for `02_contradictions.md` C-1: the "two" framing was not a one-off drafting slip in
D3 alone — it appears to be how Compliance staff verbally describe the refund basis (grouping
Categories 1+2 as one theme and 3+4 as a second, employer-vs-employee-payee theme) even though the
written form and operational practice implement four distinct categories. Not merged into the
certified set; noted for the Auditor/SME confirming C-1.

---

## External signal

All items below are sourced only from NIS's own live public channels (`nis.org.gy`), captured
2026-07-09. Tier is `review` per the Listener contract — the Arbiter reviews every row by hand.

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| EXT-1 | NIS's own FAQ states, in its own words: *"If NIS Contributions are being deducted from your income, this should cease immediately and you can claim a refund of all Contributions deducted after age 60."* — a public, plain-language restatement of the over-60 refund entitlement | none (corroborates certified as-is `BR-3` — cross-referenced for context only, not merged) | {https://www.nis.org.gy/faq} | 2026-07-09 |
| EXT-2 | NIS's own Downloads page lists exactly two refunds-appeals forms as publicly self-service downloadable: "B700F1 UB R0 — Application for Undrawn Benefit" and "AP1100F4 R0 — Notice of Appeal" — form codes match the certified as-is (`F-1`, `F-2`) exactly, confirming both are live, unchanged, and public-facing today | none (corroborates certified as-is `F-1`/`F-2` — cross-referenced for context only, not merged) | {https://www.nis.org.gy/downloads} | 2026-07-09 |
| EXT-3 | The CR-66 refund-of-contributions application form is **not** among NIS's own publicly downloadable forms — confirmed both from the Downloads page listing and from a targeted site search for "CR66"/"C100F66," which returned no matching NIS document. A person wishing to apply for a refund cannot self-serve the application form online; only Undrawn Benefit and Notice of Appeal are self-service today | INT-1 (manual, non-digital refund process); also corroborates the as-is gap ledger's independent inability to locate a standalone CR-66 specimen — cross-referenced, not merged | {https://www.nis.org.gy/downloads} | 2026-07-09 |
| EXT-4 | NIS's own FAQ describes its appeal mechanism only in the most general terms — *"If or when we make a wrong decision based on inadequate or inaccurate information we allow for same to be corrected through an appeal process"* — with **no public detail** on Appeal Tribunal procedure, the two-month filing deadline, the AT4/AC-1 forms, or tribunal composition. NIS's own public channel does not surface the process detail that Session 15 shows exists internally | INT-7, INT-8 (digitise/publish AT4 and AC-1) | {https://www.nis.org.gy/faq} | 2026-07-09 |

---

## GATE — AWAITING HUMAN REVIEW

**Counts:** **19 intent items** (INT-1…INT-19, one of which — INT-19 — is also called out separately
above as a high-priority possible gap-closure lead) drawn from four discovery Minutes of Meeting
(Sessions 13, 14, 15, 17); **4 external signals** (EXT-1…EXT-4), all sourced exclusively from NIS
Guyana's own live public channels (`nis.org.gy` FAQ and Downloads pages), captured 2026-07-09. No
third-party news, blog, forum, or aggregator content was used anywhere in this pass.

**Flagged for priority human attention:**
1. **INT-19 / the elderly-new-entrant refund callout** — a discovery transcript (Session 17,
   nominally a *Registration*-module session) describes the elderly-new-entrant refund
   (`BR-33`/reg. 11's subject matter) as an operating practice, not just a statutory provision. This
   does not close `02_gap_ledger.md` §A by itself, but it is the strongest lead found so far and
   should route to a scoped Excavator/Auditor re-run rather than sit only in this Listener file.
2. **INT-4** is tagged high-stakes: it bears on the entitlement-determination logic for the
   already-`review`-tiered `BR-2` (Category 1 dual-employer refund).
3. **INT-6** proposes a spousal exception to the NEEDS-SME-certified `BR-15` ($750,000 threshold)
   that is not present in the certified as-is — flag for the SME certifying BR-15.
4. **EXT-3** is a genuine external corroboration of an existing as-is gap (CR-66 form not located)
   and should not be read as new fact — it only confirms the same form is equally absent from NIS's
   own public self-service channel.

**Not in scope / not asserted:** no expectation or signal here has been merged into `01_asis.md`,
`02_certified.md`, or any to-be graph. External signal rows are `tier: review` by construction and
require Arbiter/human disposition, never auto-carry.

**STOP — awaiting human review of this file before the Benchmarker or Arbiter proceeds.**

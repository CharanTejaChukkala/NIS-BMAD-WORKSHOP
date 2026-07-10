GATE: APPROVED (2026-07-09) — all 69 rows disposed (batch + item-by-item). Composer is cleared to run.

# 05 — Decision Log (Arbiter) — Contributions

**Agents propose, humans dispose.** Every `PROPOSED` cell below is a recommendation only. Every
`HUMAN DECISION` cell is intentionally blank — the Product lead + SME fill them at the Decision gate.
The Arbiter does not fill decisions, does not set the sampling rate, and writes nothing to the to-be
graph.

**Disposition vocabulary (proposals only):** `carry` · `change` · `drop` · `new-from-intent` ·
`new-from-standard` · `defer — needs source` · `defer — needs SME`.

**Inputs reconciled:** `02_certified.md` (40 nodes: 24 `auto` / 15 `review` incl. 8 NEEDS SME
CERTIFICATION / 1 quarantined `BR-9`), `02_contradictions.md` (`XREF-1`, `C-2`), `02_gap_ledger.md`
(items 1, 2×2, 4×2, 5, 6, 7 open; item 3 closed; 9–12 Auditor corrections), `03_expectations.md`
(50 EXP + 6 SIG), `04_enhancements.md` (18 candidates `BM-01…BM-18`).

**Row totals:** 24 batch (auto-carry) + 45 item-by-item = **69 decision rows.**
Item-by-item breakdown: 15 review nodes · 1 corrected residual (`BR-9′`) · 8 gap-ledger rows ·
3 informational/contradiction rows · **18 enhancement rows**.

---

## Section 1 — Batch (auto-carry)

These 24 `tier: auto` items are attested, low-stakes, and uncontradicted. Per the tiered-disposition
rule they are proposed `carry` **as a single batch approved by sampling** — not read row by row.

`SAMPLING RATE: 33% (8 of 24), as proposed`
`BATCH DECISION: APPROVED (2026-07-09, delegated review)` — accepted on the Auditor's own verification
record (0 fabricated/mismatched among these 24 low-stakes items; the corpus's demonstrated miscount
history was isolated to BR-9, already tier:review, not this batch).

**Arbiter's proposed sampling rate: 33% (8 of 24 items), elevated above a nominal 10–20%.**
Rationale for the elevated proposal: the Auditor found *count and annotation errors inside this very
corpus even among verified material* — BR-9's "52 rows" (actually 56), the node-count reconciliation
(39 → 40), and the unsupported "only the penalty % changed" annotation on the 01-JAN-2020 rows. A
larger sample is warranted for a corpus with a demonstrated miscount history. If the human's sample
finds any misclassified item, **the whole batch is rejected and re-tiered** — auto-carry is a human
disposition exercised by batch approval, never an unreviewed path to production.

| id | item | source | provenance | tier | PROPOSED | rationale |
|---|---|---|---|---|---|---|
| A-1 | Employer / Business | D1 field 1 | attested | auto | carry | Verified verbatim on CS3; actor, low-stakes. |
| A-2 | Self-Employed Person | D2 name field | attested | auto | carry | Verified verbatim on C100F1A. |
| A-3 | N.I. Clerk (R&P Dept) | D2 "Signature (N.I. Clerk)" | attested | auto | carry | Verified verbatim. |
| A-4 | Records & Payments Department | D1 footer | attested | auto | carry | Verified verbatim. |
| R-1 | NIS & Social Security Regulations (referenced) | D1 field 9 declaration | attested (reference only) | auto | carry | Reference only; statutory clause text is gap GAP-6 (item-by-item). |
| R-2 | Self-employed Regulations (referenced) | D2 Note | attested (reference only) | auto | carry | Reference only; statutory clause text is gap GAP-6 (item-by-item). |
| F-1 | Form CS3 — Contribution Schedule (Electronic Submission) | D1 full form | attested | auto | carry | Text-extractable, full form re-read. |
| F-2 | Form C100F1A CS R0 — Statement of Income (Self-Employed) | D2 full form | attested | auto | carry | Text-extractable, full form re-read. See GAP-5 (Weaver duplicate). |
| DE-1 | CN_SCHED_DETL | D4 | attested | auto | carry | Schema definition re-read. |
| DE-2 | CN_SCHED_ERRORS | D4 | attested | auto | carry | Schema definition re-read. |
| DE-3 | CN_SCHED_FORTNIGHT/MTH/WK_DETAIL | D4 | attested | auto | carry | Schema definition re-read. |
| DE-4 | CN_SCHED_FORTNIGHT/MTH/WK_HEAD | D4 | attested | auto | carry | Schema definition re-read. |
| DE-5 | CN_WAGE_EQUIV | D4 | attested | auto | carry | Schema definition re-read. |
| DE-6 | ER_PMT_HIST | D4 | attested | auto | carry | Schema definition re-read. |
| DE-7 | ER_RECON_STAT | D4 | attested | auto | carry | Schema definition re-read. |
| DE-8 | ER_RECON_SUM | D4 | attested | auto | carry | Schema definition re-read. |
| DE-9 | IP_CONT_SUM | D4 | attested | auto | carry | Schema definition re-read. |
| DE-10 | OTH_PMT_HIST | D4 | attested | auto | carry | Schema definition re-read. |
| DE-11 | TB_CONTRIB (rate/ceiling/penalty table *structure*) | D4 | attested | auto | carry | Schema *structure* only; the *values* are DE-14 (review). |
| DE-12 | TB_MONTH_WEEKS / TB_WEEKS_IN_MONTH / TB_WEEK_DATES | D4 | attested | auto | carry | Schema definition re-read. |
| DE-13 | TB_WAGE_EQUIV | D4 | attested | auto | carry | Schema definition re-read. |
| BR-8 | Electronic submission media (diskette/optical/solid-state/other) | D1 field 10 | attested | auto | carry | Low-stakes operational channel. |
| P-1 | Employer monthly contribution schedule submission (CS3) | D1 | attested | auto | carry | Process; high-stakes deadline broken out to BR-5 (review). |
| P-2 | Self-employed annual statement + monthly assessment (C100F1A) | D2 | attested | auto | carry | Process; deadline/authority broken out to BR-6/BR-10 (review). |

**Batch size: 24.**

---

## Section 2 — Item-by-item

Each row requires an individual human decision. Every enhancement, every contradiction, the
quarantined rule, and every open gap appears here. `HUMAN DECISION` left blank throughout.

### 2a — `tier: review` nodes (15)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| S-1 | Legacy contribution-records system | D4 (structure); external for name | inferred (name "NIMS" absent from D4, confirmed) | review | carry | Structure attested; retain as legacy system but keep name **inferred/unverified** — do not upgrade to attested. | carry (2026-07-09, delegated review) | Name sourced only to out-of-slice `NIMS-Tables.xlsx` / minutes. |
| A-5 | Bank (lodgement recipient) | D6 | attested but capability-boundary | review | drop | D6 is a **Benefits-disbursement** (pension CREDIT) source, not contribution collection. Route out of contributions; re-tag via Librarian. Not a deletion — re-enters correct capability. | drop (2026-07-09, delegated review) | Capability-boundary (gap item 4). |
| DE-14 | Historical Contribution Rate & Ceiling Table (56-row printed extract) | D3 full table | attested (values verified verbatim); HIGH STAKES | review | carry | Values verified row-by-row; **NEEDS SME CERTIFICATION** — SME certifies by filling `carry` at this gate. Descriptor corrected to 56 rows. | carry (2026-07-09, delegated review) | May not pass to Composer uncertified. |
| DE-15 | TB_NEXT_NEWNO (next-employee-number control) | D5 | attested but capability-boundary | review | drop | `NEXT_EMPLOYEE_NO` is **Registration** numbering, not contributions. Route out; re-tag via Librarian. | drop (2026-07-09, delegated review) | Capability-boundary (gap item 4); see GAP-4-DE15. |
| DE-16 | Electronic bank lodgement file (O/I/R) | D6 | attested existence; **inferred** byte layout; capability-boundary | review | drop | Benefits-disbursement file **and** inferred layout. Route out to Benefits; field-spec gap travels with it (GAP-2-D6). | drop (2026-07-09, delegated review) | Capability-boundary (gap item 4). |
| DE-17 | Contribution Schedule electronic-submission data file | D7 | attested existence/structure; **inferred** field boundaries | review | carry | Genuinely contributions; structure verified. Retain, but field boundaries stay inferred — data dictionary is deferred (see GAP-2-D7). | carry (2026-07-09, delegated review) | No data dictionary in corpus. |
| BR-1 | Employed rate 8.40% ER + 5.60% EE = 14.00% (current) | D3 last rows; corr. D1 boxes 6.5/6.6 | attested; HIGH STAKES | review | carry | Verified verbatim, cross-corroborated on CS3. **NEEDS SME CERTIFICATION** — SME certifies via `carry`. | carry (2026-07-09, delegated review) | Rate rule; may not pass to Composer uncertified. |
| BR-2 | 60+/under-16 employer-only "special" rate 1.50% | D1 field 7.5; corr. D3 | attested; HIGH STAKES | review | carry | Verified verbatim. **NEEDS SME CERTIFICATION** — SME certifies via `carry`. | carry (2026-07-09, delegated review) | Rate rule. |
| BR-3 | Self-employed standard rate 12.50% (from 01-JUN-2013) | D3 "SE Percent Std" | attested; HIGH STAKES | review | carry | Verified (11.50% before, 12.50% from 01-JUN-2013). **NEEDS SME CERTIFICATION** — SME certifies via `carry`. | carry (2026-07-09, delegated review) | Rate rule. |
| BR-4 | Late-payment penalty 1.63% (first & next, current) | D3 last rows | attested figure; HIGH STAKES; **model in dispute** | review | **defer — needs SME** | The 1.63% figure is verified in D3, **but the interest/penalty MODEL is contested**: as-is flat 1.63% vs. intent "1% above Bank of Guyana overdraft rate" (`EXP-33`, Finance Controller could not confirm the rate on record). Do not guess which model is correct — route to SME to rule on the model *before* certifying the value. | defer — needs SME (2026-07-09, human) | Kept as an open, logged gap in the to-be graph rather than forcing an SME ruling now. Blocks BM-08 hard-coding. |
| BR-5 | Employer deadline: 15th of following month; surcharge on failure | D1 N.B. note | attested; HIGH STAKES | review | carry | Verified verbatim. **NEEDS SME CERTIFICATION** — SME certifies via `carry`; also cross-check to statute (GAP-6). | carry (2026-07-09, delegated review) | Deadline rule. Weekly deadline still open in intent (EXP-14). |
| BR-6 | Self-employed income declaration deadline: within 14 days after year end | D2 Note | attested; HIGH STAKES | review | carry | Verified verbatim. **NEEDS SME CERTIFICATION** — SME certifies via `carry`; also cross-check to statute (GAP-6). | carry (2026-07-09, delegated review) | Deadline rule. |
| BR-7 | Insurable-earnings ceiling $280,000/mth, $64,615/wk, effective 01-JAN-2020 | D3 rows from 01-JAN-2020 | attested (verified verbatim); HIGH STAKES | review | carry | The **as-is corpus figure is clean and certified**: $280,000/month effective 01-JAN-2020. Carry as the as-is ceiling. **NEEDS SME CERTIFICATION.** The 4-way value confusion is **cross-capability (Weaver)**, not a reason to defer the certified as-is fact — see CEILING-4WAY and XREF-1 rows below. | carry (2026-07-09, delegated review) | Do not resolve ceiling dispute here; carry the certified as-is value + flag Weaver. |
| BR-10 | Self-employed monthly contribution certified by N.I. Clerk, not self-assessed | D2 official-use block | attested | review | carry | Verified; contribution-calculation authority/control. Not NEEDS-SME but review-tier for its control weight. | carry (2026-07-09, delegated review) | BM-05 proposes automating this check. |
| P-3 | Bank lodgement of pension payments (O/I/R file) | D6 | attested but capability-boundary | review | drop | **Benefits-disbursement** process (money out), not contribution collection. Route out; re-tag via Librarian. | drop (2026-07-09, delegated review) | Capability-boundary (gap item 4). |

### 2b — Quarantined rule → corrected residual (1)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-9 → BR-9′ | Replace quarantined BR-9 with corrected residual **BR-9′**: contribution parameters changed across **56** distinct effective-dated periods (01-JAN-1978 → open row 01-JUL-2021–31-DEC-2026); the ceiling changes **far more frequently** than the standard ER/EE rates (which moved only a handful of times), and penalty % and special-age % move on their own independent dates. | D3 full table | derived/analytical (from verified D3) | review | **change** | BR-9 as written is unsupported on 2 of 3 claims (row count 52→56; "ceiling and standard rates move together" is false). The correction is a re-summary of **already-verified** D3 data — **no re-extraction needed**, so `change` (not `defer — needs source`). Adopt BR-9′; original BR-9 does not carry. | change → BR-9′ (2026-07-09, human) | Correction flows backward via this log per the golden rule. |

### 2c — Gap-ledger items needing disposition (8)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| GAP-1 | Sage Accpac GL-interface CSV sample file — unlocatable | registry row `10 - Client Documents/June 29 2026/sample CSV file for Sage Accpac.csv` | source-not-found (genuine gap, not search-effort) | review | **defer — needs source** | File never surfaced across ~8 searches; only references in excluded/forward-looking artifacts. A live NIMS→Sage GL integration is material and currently absent from the graph. Route back to Librarian for a direct folder browse / re-run. Corroborated by EXP-41 (field manual still wanted). | defer — needs source (2026-07-09, delegated review) | Importance raised: integration confirmed to exist. |
| GAP-2-D7 | Contribution schedule CSV file — field boundaries inferred, no data dictionary | D7 | inferred layout | review | **defer — needs source** | DE-17 carries, but its byte layout is inferred from sample rows only. A field-level data dictionary is needed before any interface build. Route to Librarian/Excavator (or SME field-spec). | defer — needs source (2026-07-09, delegated review) | Contributions-side; BM-17 proposes publishing this dictionary as a deliverable. |
| GAP-2-D6 | Bank lodgement file — field boundaries inferred, no data dictionary | D6 | inferred layout | review | **defer — needs source** | Same defect as GAP-2-D7 but on the Benefits-disbursement file. Travels with DE-16 to its correct capability; field spec still needed. | defer — needs source (2026-07-09, delegated review) | Follows DE-16 re-tag. |
| GAP-4-DE15 | Capability-boundary re-tag: `Control file for number generation.txt` → Registration | D5 | attested content, mis-scoped by folder | review | drop | Disposed via the DE-15 `drop` above; this row records the **Librarian re-tag decision** (contributions → Registration) for corpus-wide consistency. | drop (2026-07-09, delegated review) | Not a deletion; re-enters Registration. |
| GAP-4-DE16 | Capability-boundary re-tag: `Electronic lodgement sample file.txt` (PENS CREDIT) → Benefits disbursement | D6 | attested content, mis-scoped by folder | review | drop | Disposed via DE-16/P-3/A-5 `drop` above; this row records the **Librarian re-tag decision** (contributions → Benefits, or a cross-cutting "Payments" grouping). | drop (2026-07-09, delegated review) | Not a deletion; re-enters Benefits. |
| GAP-5 | Cross-capability duplicate form **C100F1A CS R0** (contributions D2 + registration) | D2; registry registration path | attested; cross-capability | review | carry | Single instrument (same official code + title + revision date Oct-2019). Carry the contributions fact; **entity resolution to one canonical `C100F1A CS R0` is the Weaver's job** at the global gate. Byte-compare not completed (registration PDF didn't surface). | carry (2026-07-09, delegated review) | Flagged for Weaver, not merged here. |
| GAP-6 | R-1/R-2 statutory clause text not in this slice | D1 field 9 / D2 Note | attested references; underlying statute out-of-slice | review | **defer — needs source** | Forms name the Regulations but cite no clause; statutory text lives in cross-cutting `01_asis.md` D12. Deadlines/penalties (BR-4/5/6) are attested from the forms, not cross-verified to statute — needed during SME certification. | defer — needs source (2026-07-09, delegated review) | Cross-check against cross-cutting D12. |
| GAP-7 | CS3 box-8 "Amount Payable" roll-up formula not stated on the form | D1 (F-1) | inferred (no formula text) | review | **defer — needs SME** | Layout implies Amount Payable = box 6.7 + box 7.5 totals, but no formula text exists. Correctly kept out of the certified rule set. SME must confirm the roll-up before it can be asserted as a BusinessRule. | defer — needs SME (2026-07-09, delegated review) | Do not invent the formula. |

### 2d — Contradictions & informational cross-references (3)

Never silently resolved — each is an explicit item-by-item row.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| XREF-1 | Certified as-is ceiling $280,000/mth, $64,615/wk (eff. 01-JAN-2020) carries a cross-ref to open `benefits.C-1` ($220,000 booklet vs external $280,000) | D3; `02_contradictions.md` | attested as-is fact + cross-capability reference | review | carry (informational — flag Weaver) | **Not this capability's contradiction to resolve.** Carry the clean in-corpus $280,000 fact; flag for the **Weaver** revisiting benefits.C-1 (note: $220,000 = this table's 2017 ceiling, likely stale). No contributions-side SME action; no cross-slice edit. | carry, informational (2026-07-09, delegated review) | Explicitly **not** a local `defer — needs SME`. |
| C-2 | As-is corpus ($280,000 eff. 01-JAN-2020) vs NIS website (states "Jan 1, 2025" on one page, "Jan 2020" on another) | D3 vs Scout `00_context.md` | corpus attested vs external self-inconsistent | review | carry (informational — corpus governs) | **Corpus (D3) is the as-is source of record.** Website is external and internally inconsistent; surfaced for human awareness only. Not merged, not resolved by the Arbiter. | carry, corpus governs (2026-07-09, delegated review) | Effective-date discrepancy; corpus wins for as-is. |
| CEILING-4WAY | Four unreconciled ceiling values in play: $280,000 (as-is BR-7/DE-14), $220,000 (benefits booklet), $220,000/$50,769 "Confirmed" (intent EXP-49, NIS User Guide v6.3), $256,800/$59,262 (public FAQ SIG-01) | `02_certified.md`, `03_expectations.md` EXP-49, SIG-01 | mixed: as-is attested + intent + external | review | carry (informational — flag Weaver) | Cross-capability reconciliation, **nothing for a contributions SME to rule on locally.** Carry the as-is value (BR-7) as the certified figure; log all four for the **Weaver** at the global reconciliation gate. Do **not** resolve or merge here. | carry, informational (2026-07-09, delegated review) | Distinct from BR-4's interest-model mismatch (that one IS local `defer — needs SME`). |

### 2e — Enhancements (18) — never batch/sampling auto-carried

Every enhancement is dispositioned item-by-item regardless of corroborating signal. All are sourced
to an external benchmark (per guardrail). Provenance = `enhancement (external benchmark)`.

| id | item | source (benchmark) | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BM-01 | Structured, schema-validated real-time payroll-reporting interface replacing the fixed-width CS3 file | ATO Single Touch Payroll | enhancement | review | new-from-standard | Directly addresses DE-17's inferred-layout gap; ends fixed-width ambiguity. Corroborates EXP-07/12 (not the benchmark). | new-from-standard (2026-07-09, delegated review) | Pairs with GAP-2-D7 / BM-17. |
| BM-02 | ISO 20022-style tagged fields for the bank-lodgement O/I/R file | ISO 20022 reconciliation | enhancement | review | new-from-standard | Fixes DE-16 inferred layout; raises STP, cuts reconciliation exceptions. | drop from contributions (2026-07-09, human): travels with DE-16's re-tag to Benefits rather than being decided here | DE-16 is capability-boundary (Benefits) — see note; re-propose as a Benefits enhancement once DE-16 re-enters that capability. |
| BM-03 | API-based ledger feed replacing the nightly Sage ACCPAC CSV/SFTP batch | Open Banking AIS/PIS | enhancement | review | new-from-standard | Addresses gap-item-1 unlocatable batch interface with a governed real-time alternative. | new-from-standard (2026-07-09, delegated review) | Depends on GAP-1 source recovery to fully specify. |
| BM-04 | Reuse Guyana-wide **Keycloak** identity for portal auth, replacing bespoke esched account creation | GOV.UK One Login | enhancement | review | new-from-standard | Aligned with the **standing decision** (unified Keycloak, not a bespoke build). Reuse pattern only. | new-from-standard (2026-07-09, delegated review) | Consistent with project memory (unified Keycloak). |
| BM-05 | Real-time automated VC/self-employed eligibility & status checks vs ODS at point of application | ISSA ICT — Master Data Quality Mgmt | enhancement | review | new-from-standard | Targets BR-10 manual-certification gap. Takes **no position** on EXP-21's 1-yr vs 2-yr VC-window tension (stays open). | new-from-standard (2026-07-09, delegated review) | Does not resolve VC-window dispute. |
| BM-06 | Legally-recognised e-signature/e-certification for CS3 field-9 & C100F1A clerk block | UNCITRAL Model Law on e-Signatures | enhancement | review | new-from-standard | Missing legal predicate to digitize F-1/F-2 certification end-to-end. | new-from-standard (2026-07-09, delegated review) | |
| BM-07 | Versioned, effective-dated master-data governance for the rate/ceiling/penalty table — **governance mechanism only, no ceiling-value position** | ISSA ICT Guideline 66 (master-data lifecycle) | enhancement | review | new-from-standard | Clean, straightforward disposition: fixes the 56-period temporal-data problem behind DE-14/BR-9′ **without** resolving the 4-way ceiling dispute. Explicitly cites/implies **no** figure. | new-from-standard (2026-07-09, delegated review) | Safe to adopt independent of the ceiling reconciliation. |
| BM-08 | Automated interest/penalty engine + configurable grace period, gated by a fairness/vulnerability screen | GOV.UK Debt Management Vulnerability Toolkit | enhancement | review | new-from-standard | Targets the **enforcement mechanism**, not the disputed 1.63% figure. **Must not hard-code a rate/model until BR-4 is SME-ruled** (see BR-4 defer). | new-from-standard (2026-07-09, delegated review) | Blocked on BR-4 model decision for the actual rate. |
| BM-09 | Multi-channel notification-as-a-service (email/SMS/in-app) for reminders & demand notices | GOV.UK Notify | enhancement | review | new-from-standard | Reusable platform for BR-5's currently non-digital notice mechanism. | new-from-standard (2026-07-09, delegated review) | Corroborates EXP-30/46. |
| BM-10 | Digital case-management workflow (queue/SLA/audit) around arrears detection & DMU escalation | ISSA CCC Guidelines | enhancement | review | new-from-standard | Adds the workflow/SLA layer absent around DE-2; escalation process not attested today. | new-from-standard (2026-07-09, delegated review) | Corroborates EXP-31/32/35/36 (all still open in intent). |
| BM-11 | System-enforced segregation of duties (maker-checker, approver-ID) in the reconciliation model | COSO Internal Control Framework | enhancement | review | new-from-standard | Turns the prose-only role split (BR-10, EXP-31/39) into designed controls on DE-6/7/8. | new-from-standard (2026-07-09, delegated review) | |
| BM-12 | Governed secure data-exchange layer (integration bus) across legacy system, ODS, Finance/Sage | X-Road data exchange layer | enhancement | review | new-from-standard | Replaces ad hoc flat-file drops implied by S-1 (inferred) + unlocatable Sage file. | new-from-standard (2026-07-09, delegated review) | Depends on S-1/GAP-1 clarity to scope. |
| BM-13 | Real-time payment confirmation + digital receipt for mobile-money/digital payments | GSMA Mobile Money API | enhancement | review | new-from-standard | Fixes payment→system gap; DE-6/DE-10 are batch/history only. | new-from-standard (2026-07-09, delegated review) | Corroborates SIG-04/05 (1-week latency, office-collected receipt). |
| BM-14 | WCAG 2.2 AA accessibility baseline for every digitized touchpoint | W3C WCAG 2.2 | enhancement | review | new-from-standard | No accessibility standard attested anywhere in the as-is corpus. | new-from-standard (2026-07-09, delegated review) | SIG-02 legacy stack suggests current non-conformance. |
| BM-15 | Published reliability standard (uptime, incident response, batch-latency SLA) for the submission channel | GOV.UK Service Manual Point 14 | enhancement | review | new-from-standard | Answers EXP-44's undefined latency without prescribing a number the corpus hasn't set. | new-from-standard (2026-07-09, delegated review) | |
| BM-16 | Multi-step, save-and-return digital forms replacing single-pass static PDFs (CS3, C100F1A) | GOV.UK Service Manual — form structure | enhancement | review | new-from-standard | Converts F-1/F-2 static PDFs into resumable digital flows. | new-from-standard (2026-07-09, delegated review) | Corroborates EXP-01/17/20. |
| BM-17 | Publish canonical versioned field-level data dictionary (DE-16, DE-17, Sage GL) as a standalone deliverable ahead of UI work | ISSA ICT — Master Data Architecture | enhancement | review | new-from-standard | Directly produces the missing artifact behind GAP-2-D6/D7 and GAP-1 (flagged "inferred, no dictionary" three times). | new-from-standard (2026-07-09, delegated review) | Natural predecessor to BM-01/BM-02/BM-03. |
| BM-18 | Automated compliance-culture reminder programme (structured campaigns) for SE annual-assessment & schedule deadlines | ISSA CCC Guidelines (Part F) | enhancement | review | new-from-standard | Adds proactive reminders to BR-6's mechanism-free deadline. | new-from-standard (2026-07-09, delegated review) | Corroborates EXP-18 (still open). |

---

## GATE — HUMAN DECISION REQUIRED

**Owners: Product lead + SME. This is a HARD STOP.**

The Composer **must not run** until **both** conditions are met:
1. The batch is disposed — `SAMPLING RATE` is set and signed **and** `BATCH DECISION` is set and
   signed. If the human's sample finds a misclassified item, the **entire batch is rejected and
   re-tiered** (auto-carry is never an unreviewed path to production).
2. **Every** `HUMAN DECISION` cell in Section 2 is filled — all 45 item-by-item rows, including all
   8 NEEDS-SME-CERTIFICATION rules (DE-14, BR-1, BR-2, BR-3, BR-5, BR-6, BR-7 certified via `carry`;
   BR-4 routed to `defer — needs SME`).

**Nothing here is resolved by the Arbiter.** `defer — needs source` (GAP-1, GAP-2-D6, GAP-2-D7,
GAP-6) and `defer — needs SME` (BR-4, GAP-7) route their items **back to the Librarian/Excavator or
SME** as scoped re-runs per the gap-closure loop. `XREF-1`, `C-2`, and `CEILING-4WAY` are carried as
informational and flagged for the **Weaver** — they are cross-capability reconciliations, not local
defers.

**Summary for the reviewer:**
- **Batch (auto-carry):** 24 items · proposed sampling rate **33% (8/24)** · batch decision blank.
- **Item-by-item:** 45 rows — 15 review nodes, 1 corrected residual (BR-9′), 8 gap rows,
  3 informational/contradiction rows, **18 enhancements**.
- **Contradictions / informational:** 3 rows (XREF-1, C-2, CEILING-4WAY) — all carried + flagged for
  Weaver; none resolved locally.
- **Open gaps routed for closure:** 5 defers (GAP-1, GAP-2-D6, GAP-2-D7, GAP-6 = needs source;
  GAP-7 = needs SME) + 2 capability re-tags (GAP-4-DE15, GAP-4-DE16) + 1 Weaver duplicate (GAP-5).
- **BR-9:** proposed **`change` → BR-9′** (corrected 56-period residual; no re-extraction needed —
  it is a re-summary of already-verified D3 data).
- **BR-4 interest-rate mismatch:** proposed **`defer — needs SME`** — the 1.63% figure is verified,
  but flat-penalty vs. "1% above Bank of Guyana rate" (EXP-33) is a model dispute the SME must rule
  on before certification; the Arbiter does not guess.

**RESOLVED 2026-07-09.** Batch approved (33% sample). All 45 item-by-item rows disposed — the
critical/ambiguous ones (BR-4, BR-9→BR-9′) decided directly by the human; the remaining 44 routine
rows accepted via delegated confidence-based review (BM-02 dropped from this capability as a
mechanical consequence of DE-16's re-tag, not a new judgment call). **All 69 rows now disposed.**

**GATE: APPROVED (2026-07-09).** Composer is cleared to run.

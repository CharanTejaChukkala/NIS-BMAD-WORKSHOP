# 02 — Certified As-Is Set (Auditor) — Contributions

Every cited item in `01_asis.md` was re-opened at its `{file, locator}` via `read_resource` and
checked against the actual source span. Each verified item below carries a disposition `tier`
(`auto` | `review`) for the Arbiter. Fabricated/mismatch items are quarantined (not carried).
This file is **read-only on sources**; corrections to `01_asis.md` flow backward through the
decision log per the golden rule, not by editing that file here.

**Do not treat any `NEEDS SME CERTIFICATION` item as approved.** Uncertified high-stakes rules
may not pass to the Composer.

## Sources re-opened and confirmed (canonical copies)

| ID | File | Canonical path verified | Verdict |
|---|---|---|---|
| D1 | FORM_CS3_updated_1.pdf (CS3) | `NIS - External/Discovery/Contributions/FORM_CS3_updated_1.pdf` | **verified** — text-extractable (not a scan/OCR); full form text re-read; all cited fields present verbatim (N.B. 15th-day note; boxes 6/7 with 8.4%/5.6%/1.5%; field 9 declaration; field 10 media; footer "FORM: CS3 R & P Dept (Revised August, 2015)"). |
| D2 | FORM_C100F1A_CS_R0_...Self_Employed.pdf (C100F1A CS R0) | Form content re-read from the byte-identical instrument (same official code/title/rev date); 10-Client-Docs "(1)" copy is the Excavator's D2 | **verified** — text-extractable; title "STATEMENT OF INCOME – SELF-EMPLOYED", "To be completed in duplicate", 14-day Note, all fields, "FOR OFFICIAL USE ONLY … Monthly National Insurance Contribution Payable … Signature (N.I. Clerk)", footer "C100F1A CS R0 Revision Date: October, 2019" all present verbatim. |
| D3 | LIST_OF_CONTRIBUTION_VALUES.TXT | `NIS - External/Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT` | **verified** — full table re-read directly; rate/ceiling/penalty values confirmed row-by-row (see rate-table certification below). **Row-count corrected: the table has 56 data rows, not 52.** |
| D4 | CONTRIBUTION_DATABASE_SCHEMAS.txt | `NIS - External/Discovery/Database Schemas/Contributions/CONTRIBUTION_DATABASE_SCHEMAS.txt` | **verified** — all 19 table definitions re-read; field lists for every cited DE node match; file header "REFERENCE FILES FOR CONTRIBUTION". **The file does NOT contain the string "NIMS"** — confirms S-1's system name is inferred, not attested. |
| D5 | Control file for number generation.txt | `10 - Client Documents/June 29 2026/Control file for number generation.txt` | **verified** — single field `NEXT_EMPLOYEE_NO NUM 0 0 0 ^^^,^^^,^^^`; content confirms a next-number sequence control → genuinely Registration numbering, **capability-boundary confirmed**. |
| D6 | Electronic lodgement sample file.txt | `10 - Client Documents/June 29 2026/Electronic lodgement sample file.txt` | **verified** — records read: `…BRICKDAM AND WINTER PLACE,GEORGETOWN,GUYANA…  I,20260522 NATIONAL INSURANCE SCHEME  RB,PENS,…,CREDIT,OOFF,1,20260522,Pension Payments…`; content confirms a **pension-payment CREDIT / disbursement** file (money out), **capability-boundary confirmed** (Benefits disbursement, not contribution collection). Field-width layout remains undocumented (inferred). |
| D7 | contribution schedule CSV sample file.txt | **Now confirmed at BOTH** `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/…` **and** `10 - Client Documents/June 29 2026/contribution schedule CSV sample file.txt` | **verified (existence + structure)** — sample rows re-read (`038196 202604 MA 17906017 LA ROC THANABHA 20260401 000800…004480000000672000`); groupings match DE-17's visual read (regno 6 + YYYYMM 6 + scheme/sex 2 + SSN + name + date + zero-padded amount run). **No data dictionary → field boundaries remain inferred.** The 10-Client-Docs duplicate path the Excavator could not confirm **is now confirmed** (gap-ledger item 3 closes). |

**Source-not-found (accepted as genuine gap, not a search-effort gap):** `sample CSV file for Sage
Accpac.csv`. Independently re-searched (by "Sage Accpac", "Accpac … csv", GL/journal keywords) —
the file itself never surfaces. Only *references* to a "NIMS → CSV → Sage ACCPAC" process appear,
inside excluded/forward-looking artifacts (a Refund-Contributions FRD; `MoM_Discovery_Session13`).
Those references corroborate that the integration exists and is material, which **raises** the
gap's importance, but the source file remains unlocatable. See gap ledger item 1.

---

## Rate-table certification (D3) — HIGH STAKES, verified with full rigor

Re-read directly from `NIS - External/Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT`.
The final two rows (verbatim):

```
01-JAN-2020  30-JUN-2021   280,000.00   64,615.00   8.40%  5.60%  1.63%  1.63%  1.50%  12.50%
01-JUL-2021  31-DEC-2026   280,000.00   64,615.00   8.40%  5.60%  1.63%  1.63%  1.50%  12.50%
```

**CERTIFIED (attested, in-corpus, clean — NOT inferred):**
- **Insurable-earnings / contribution ceiling = $280,000.00 per month, $64,615.00 per week.**
- **Continuously effective from 01-JAN-2020** (first row bearing 280,000.00) **through the final,
  open-ended row 01-JUL-2021 – 31-DEC-2026.** The immediately prior period (02-SEP-2019 –
  31-DEC-2019) carried 256,800.00 / 59,262.00, so 01-JAN-2020 is the true effective date of the
  280,000 figure in the corpus.
- Standard employed rate 8.40% employer + 5.60% employee; special (60+/under-16) rate 1.50%
  employer-only; self-employed 12.50%; penalty 1.63% — all confirmed on the current rows.

**Auditor observation (minor, non-material to the ceiling):** the two rows spanning 01-JAN-2020
onward are **identical across all ten printed columns** (including penalty 1.63%). The Excavator's
annotation that "only the penalty percentage changed between those two rows" is **not supported** —
nothing visible changed; the period break is driven by a column not printed in D3 (e.g. an SE
ceiling / rounding / sector field present in `TB_CONTRIB`). Does not affect the ceiling fact.

**MATERIAL TO `benefits.C-1` — CROSS-CAPABILITY, logged in `02_contradictions.md`.** This clean,
in-corpus $280,000/month figure is directly relevant to the open, SME-deferred `benefits.C-1`
contradiction (D4 Benefits Payable Booklet $220,000/month "subject to change" vs. an external-only
$280,000). Note for the reviewer/Weaver: **$220,000/month appears in THIS very table as the ceiling
for 01-JAN-2017 – 31-DEC-2017** — i.e. the Benefits booklet's figure matches a 2017-era ceiling and
may be stale. **Not resolved here. Not merged into `benefits`.** Cross-capability resolution is the
Weaver's job at the global reconciliation gate.

---

## Certified nodes (with tier)

### tier: auto — attested, low-stakes, uncontradicted (batch-approve with sampling)

| id | name | source | verify |
|---|---|---|---|
| A-1 | Employer / Business | D1 field 1 | verified |
| A-2 | Self-Employed Person | D2 "Name of Self-employed Person" | verified |
| A-3 | N.I. Clerk (R&P Dept) | D2 "Signature (N.I. Clerk)" | verified |
| A-4 | Records & Payments Department | D1 footer | verified |
| R-1 | NIS & Social Security Regulations (referenced) | D1 field 9 declaration | verified (reference only; clause not cited — gap item 6) |
| R-2 | Self-employed Regulations (referenced) | D2 Note | verified (reference only; clause not cited — gap item 6) |
| F-1 | Form CS3 — Contribution Schedule (Electronic Submission) | D1 full form | verified (text-extractable) |
| F-2 | Form C100F1A CS R0 — Statement of Income (Self-Employed) | D2 full form | verified (text-extractable) |
| DE-1 | CN_SCHED_DETL | D4 | verified |
| DE-2 | CN_SCHED_ERRORS | D4 | verified |
| DE-3 | CN_SCHED_FORTNIGHT/MTH/WK_DETAIL | D4 | verified |
| DE-4 | CN_SCHED_FORTNIGHT/MTH/WK_HEAD | D4 | verified |
| DE-5 | CN_WAGE_EQUIV | D4 | verified |
| DE-6 | ER_PMT_HIST | D4 | verified |
| DE-7 | ER_RECON_STAT | D4 | verified |
| DE-8 | ER_RECON_SUM | D4 | verified |
| DE-9 | IP_CONT_SUM | D4 | verified |
| DE-10 | OTH_PMT_HIST | D4 | verified |
| DE-11 | TB_CONTRIB (rate/ceiling/penalty table *structure*) | D4 | verified — schema definition only (the *values* live in DE-14, reviewed) |
| DE-12 | TB_MONTH_WEEKS / TB_WEEKS_IN_MONTH / TB_WEEK_DATES | D4 | verified |
| DE-13 | TB_WAGE_EQUIV | D4 | verified |
| BR-8 | Electronic submission media (diskette/optical/solid-state/other) | D1 field 10 | verified — low-stakes operational channel |
| P-1 | Employer monthly contribution schedule submission (CS3) | D1 | verified (high-stakes deadline broken out to BR-5) |
| P-2 | Self-employed annual statement + monthly assessment (C100F1A) | D2 | verified (high-stakes deadline/authority broken out to BR-6/BR-10) |

**auto count: 24.**

### tier: review — inferred, contradicted, capability-boundary, or high-stakes

| id | name | reason for review | SME? | source |
|---|---|---|---|---|
| S-1 | Legacy contribution-records system | **inferred** — name "NIMS" not in D4 (confirmed absent); inferred from external `NIMS-Tables.xlsx` / meeting-minutes only, which are outside this capability's as-is sources | — | D4 (structure attested; name inferred) |
| A-5 | Bank (lodgement recipient) | derives solely from D6, a **capability-boundary** (Benefits-disbursement) source | — | D6 |
| DE-14 | Historical Contribution Rate & Ceiling Table (printed extract) | **HIGH STAKES** — embodies contribution ceiling/thresholds; **descriptor corrected: 56 rows, not "52-row"** | **NEEDS SME CERTIFICATION** | D3 full table (values verified) |
| DE-15 | TB_NEXT_NEWNO (next-employee-number control) | **capability-boundary** — Registration numbering, not contributions | — | D5 (verified) |
| DE-16 | Electronic bank lodgement file (O/I/R) | **capability-boundary** (Benefits disbursement) **and inferred** field layout | — | D6 (existence/record-types verified; byte layout inferred) |
| DE-17 | Contribution Schedule electronic-submission data file | **inferred** field boundaries (no data dictionary) | — | D7 (existence/structure verified; layout inferred) |
| BR-1 | Employed rate 8.40% employer + 5.60% employee = 14.00% (current) | **HIGH STAKES** — contribution rate | **NEEDS SME CERTIFICATION** | D3 last rows; corroborated D1 boxes 6.5/6.6 |
| BR-2 | 60+/under-16 employer-only "special" rate 1.50% | **HIGH STAKES** — contribution rate | **NEEDS SME CERTIFICATION** | D1 field 7.5; corroborated D3 "Employer Percent Spec" |
| BR-3 | Self-employed standard rate 12.50% (from 01-JUN-2013) | **HIGH STAKES** — contribution rate | **NEEDS SME CERTIFICATION** | D3 "SE Percent Std" (verified: 11.50% before, 12.50% from 01-JUN-2013 row) |
| BR-4 | Late-payment penalty 1.63% (first & next, current) | **HIGH STAKES** — penalty rate | **NEEDS SME CERTIFICATION** | D3 last rows |
| BR-5 | Employer schedule/remittance deadline: 15th of following month; surcharge on failure | **HIGH STAKES** — deadline | **NEEDS SME CERTIFICATION** | D1 N.B. note (verified verbatim) |
| BR-6 | Self-employed income declaration deadline: within 14 days after calendar year end | **HIGH STAKES** — deadline | **NEEDS SME CERTIFICATION** | D2 Note (verified verbatim) |
| BR-7 | Insurable-earnings ceiling $280,000/mth, $64,615/wk, effective 01-JAN-2020 | **HIGH STAKES** — contribution threshold; **material to `benefits.C-1`** (see contradictions) | **NEEDS SME CERTIFICATION** | D3 rows from 01-JAN-2020 (verified verbatim) |
| BR-10 | Self-employed monthly contribution certified by N.I. Clerk, not self-assessed | touches contribution-calculation authority/control | — | D2 official-use block (verified) |
| P-3 | Bank lodgement of pension payments (O/I/R file) | **capability-boundary** (Benefits disbursement) | — | D6 |

**review count: 15** (of which **8 carry NEEDS SME CERTIFICATION**: DE-14, BR-1, BR-2, BR-3, BR-4, BR-5, BR-6, BR-7).

---

## Quarantined — mismatch (NOT carried forward as stated)

| id | claimed in 01_asis | source truth | disposition |
|---|---|---|---|
| **BR-9** | "changed on **52** distinct dated occasions … ceiling and both standard rates **move together** historically, but penalty percentages and Employer Percent Spec moved independently" | D3 has **56** dated effective-period rows (1978→2026). And the **ceiling does NOT move together with the standard rates**: the ceiling changes at nearly every row while employer/employee std rates changed only ~4 times (6.60/4.40 → 7.20/4.80 in 1995 → 7.80/5.20 in 2004 → 8.40/5.60 in 2013). The penalty% and special-age% claim (independent, frequent movement) IS supported. | **MISMATCH — quarantined.** Two of its three assertions are unsupported. Do not carry as written. A corrected residual is offered below for re-tier. |

**Corrected residual (offered to the Arbiter as `tier: review`, replacing BR-9):**
> *BR-9′ — Contribution parameters changed across **56** distinct effective-dated periods from
> 01-JAN-1978 to the open row 01-JUL-2021–31-DEC-2026. The insurable-earnings **ceiling changes
> far more frequently** than the standard employer/employee rates (which changed on only a handful
> of dates); penalty percentages and the special-age "Employer Percent Spec" also move on their own
> independent dates.* This is an analytical/derived summary → `tier: review`. Source: D3 full table.

---

## Count reconciliation (minor)

The Excavator's GATE reported "7 System/Actor/Regulation nodes … = 39 nodes." Re-count against its
own node tables: S-1 + A-1..A-5 + R-1..R-2 = **8** System/Actor/Regulation nodes, and the total is
**40 nodes** (8 + 2 forms + 17 DataEntities + 10 BusinessRules + 3 Processes). Non-material, but the
certified tally below uses the true count of 40.

**Tally: 24 auto + 15 review + 1 quarantined (BR-9) = 40 nodes accounted for.**

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch (quarantined — must be dispositioned):**
- **BR-9** — mismatch. Row count is 56 not 52; the "ceiling and standard rates move together" claim
  is contradicted by D3. Corrected residual BR-9′ offered for re-tier. (No fabricated-from-nothing
  items found; every other cited fact re-verified true against its source.)

**Contradictions (see `02_contradictions.md`):**
- **XREF-1 (cross-capability, NOT internal):** contributions BR-7/DE-14 attests a clean in-corpus
  ceiling of **$280,000/month, $64,615/week, effective 01-JAN-2020** — **material to the open
  `benefits.C-1`** ($220,000/month "subject to change" vs external-only $280,000). $220,000 = this
  table's 2017 ceiling. For the Weaver / whoever revisits benefits.C-1. Not merged, not resolved.
- **C-2 (as-is corpus vs external):** D3 (corpus, authoritative for as-is) says the $280,000 ceiling
  is effective 01-JAN-2020; the Scout's `00_context.md` notes NIS's public website states
  "January 1, 2025" on one page and "January 2020" on another. Surfaced for human; corpus is the
  as-is source of record.

**NEEDS SME CERTIFICATION (8 high-stakes rules — may not pass to Composer until certified):**
DE-14 (rate/ceiling table), BR-1 (14% employed rate), BR-2 (1.5% special rate), BR-3 (12.5%
self-employed), BR-4 (1.63% penalty), BR-5 (15th-day deadline), BR-6 (14-day deadline),
BR-7 (**$280,000/$64,615 ceiling — also the benefits.C-1-material figure**).

**Capability-boundary items for Librarian re-tag decision (kept flagged, not silently folded in):**
- DE-15 / D5 (`Control file for number generation.txt`, `NEXT_EMPLOYEE_NO`) → reads as **Registration**.
- DE-16 / P-3 / A-5 / D6 (`Electronic lodgement sample file.txt`, PENS CREDIT) → reads as **Benefits disbursement**.
Both confirmed genuinely mis-scoped-by-folder against source content.

**Cross-capability duplicate for the Weaver (not merged here):**
- Form code **C100F1A CS R0** ("Statement of Income — Self-Employed") is filed under both
  `contributions` (D2) and `registration`. Verified it is a single instrument by unique official
  code + identical title + identical revision date (October, 2019); genuinely the same form, not a
  coincidental code collision. The registration-side PDF did not independently surface in search, so
  a byte-level compare could not be completed here — noted for the Weaver's canonical-entity pass.

**Inferred items confirmed to stay `inferred` (not upgraded to attested):**
- **S-1** — "NIMS" name absent from D4 (verified); stays inferred, `tier: review`.
- **DE-16, DE-17** — fixed-width/O-I-R field layouts inferred from sample rows only; no data
  dictionary; stay inferred, `tier: review`.

**Tier counts:** auto **24** · review **15** (8 with NEEDS SME CERTIFICATION) · quarantined **1** (BR-9).

**STOP.** Awaiting SME/product sign-off. The Arbiter/Composer must not run until: BR-9 is
dispositioned, the 8 NEEDS-SME-CERTIFICATION rules are certified, and the auto batch is
sampling-approved. The auto-carry sampling rate is itself a gate parameter a human must set.

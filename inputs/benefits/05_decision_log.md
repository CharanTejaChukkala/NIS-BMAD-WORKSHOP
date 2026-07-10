GATE: APPROVED (2026-07-09) — all 174 rows disposed (batch decision + sampling rate signed;
every item-by-item row filled, including 4 enhancements deliberately dropped/ignored-for-now).
Composer is cleared to run. See "GATE — HUMAN DECISION REQUIRED" section for the full disposition
record.

# 05 — Decision Log (Arbiter) — Benefits

Capability: **benefits**. This file assembles **one decision queue** over every certified as-is
node (`02_certified.md`), every contradiction (`02_contradictions.md`), every open gap-ledger item
(`02_gap_ledger.md`), and every enhancement candidate (`04_enhancements.md`). The Arbiter **proposes**
a disposition and a rationale for each; the **human disposes**. Every `HUMAN DECISION` cell — and the
batch decision + sampling rate — is left blank by design.

Disposition vocabulary (proposals only): `carry` · `change` · `drop` · `new-from-intent` ·
`new-from-standard` · `defer — needs source` · `defer — needs SME`.

Routing per this repo's tiered rule:
- **`tier: auto`** (attested · low-stakes · uncontradicted) → auto-proposed `carry`, grouped into a
  single **batch** approved by **sampling** (Section 1). Not read row-by-row.
- **`tier: review`** (inferred / contradicted / high-stakes), **every contradiction**, **every open
  gap**, and **every enhancement** → **item-by-item** human decision (Section 2). No auto-carry lane.

Two human-made corrections from the Auditor gate are already baked into the inputs and are honored
here: **BR-26** (disablement % rounding corrected to "multiple of 10" by human ruling 2026-07-09) is
treated as certified content and routed through the normal `tier: review` item-by-item process like
its 39 high-stakes-calc peers; the **D6 corpus-wide exclusion** stands, so S-2/BR-55 and the D6-only
sides of Contradictions 1 & 2 are handled as gaps/quarantines, never merged.

---

## SECTION 1 — BATCH (auto-carry) · `tier: auto` · PROPOSED = carry

These 90 nodes were verified against their cited span (or, for D5/D7, accepted as attested-structural
per Auditor note (a)) and are low-stakes and uncontradicted. The Arbiter auto-proposes `carry` for the
whole batch. **The human sets the sampling rate and signs the batch decision below — approval is by
sample, not row-by-row.** If the sample surfaces any misclassified/incorrect item, the **entire batch
is rejected and re-tiered** per the CLAUDE.md guardrail.

> **Sampling note (from Auditor note (a)):** D5 (S-1, DE-1..DE-13) and D7 (S-3, DE-14, BR-54, P-12)
> are legacy schema / file-format transcriptions that were **not** line-verified this pass. The
> proposed sample is stratified so at least a couple of these land in the human's spot-check.

**SAMPLING RATE: 20%** — 18 of 90, stratified sample drawn 2026-07-09: S-1, S-3, R-2, A-2, A-6, B-3,
B-11, B-16, B-24, BR-32, BR-53, BR-54, F-6, F-9, DE-5, DE-13, P-4, P-12 (includes 6 of the D5/D7-derived
items not individually line-verified this pass: S-1, S-3, BR-54, DE-5, DE-13, P-12).

**BATCH DECISION: APPROVED (2026-07-09)** — human reviewer inspected the sample above, found nothing
mischaracterized or wrong; all 90 `tier: auto` items carried.

| id | item | source (verified against) | tier | PROPOSED |
|---|---|---|---|---|
| S-1 | Legacy Benefits system (BN_* tables) | D5 (note a) | auto | carry |
| S-3 | EFT Bulk Import channel | D7 (note a) | auto | carry |
| R-1 | Cap. 36:01 NIS & Social Security Act 1969 | D4 p.6 | auto | carry |
| R-2 | Benefit Regulations 1969, Reg. 2(4) | D4 p.10 | auto | carry |
| A-1 | Insured Person / Claimant | D4 p.3 | auto | carry |
| A-2 | Employer | D4 p.20-22 | auto | carry |
| A-3 | Self-Employed Person | D10 | auto | carry |
| A-4 | Voluntary Contributor | D4 p.3 | auto | carry |
| A-5 | Benefits Officer (Rochell Chapman) | D1 signature | auto | carry |
| A-6 | Medical Adviser/Board/Referee | D9 | auto | carry |
| A-7 | General Manager | D4 p.15, p.51-53 | auto | carry |
| A-8 | NI Clerk | D10 | auto | carry |
| A-9 | Pensioner | D8 | auto | carry |
| A-10 | Person Nominated to Act | D8 | auto | carry |
| A-11 | Witness | D4 p.6 | auto | carry |
| A-12 | Survivor / Dependant | D4 p.11-13 | auto | carry |
| A-13 | System Analysis (memo addressee) | D1 | auto | carry |
| B-1 | OAP | D4 p.3 + D2 | auto | carry |
| B-2 | OAG | D4 p.3 + D2 | auto | carry |
| B-3 | INP | D4 p.7 + D2 | auto | carry |
| B-4 | ING | D4 p.7 + D2 | auto | carry |
| B-5 | SUP | D4 p.11-14 + D2 | auto | carry |
| B-6 | SUG | D4 p.13 + D2 | auto | carry |
| B-7 | DTP (Industrial Death) | D4 p.49-53 + D2 | auto | carry |
| B-8 | FUG | D4 p.16 + D2 | auto | carry |
| B-9 | DSP | D2 + D4 p.46-47 | auto | carry |
| B-10 | DSG | D2 + D4 p.46-47 | auto | carry |
| B-11 | SIB | D4 p.18-20 + D1 | auto | carry |
| B-12 | Sickness Benefit Medical Care | D4 p.23 | auto | carry |
| B-13 | INB | D4 p.39-40 + D1 | auto | carry |
| B-14 | IMC | D4 p.42 + D1 | auto | carry |
| B-15 | CAB | D4 p.37-38 | auto | carry |
| B-16 | MAB | D1 + D4 p.27-31 | auto | carry |
| B-17 | MAG | D1 + D4 p.28-30 | auto | carry |
| B-18 | MCC | D1 | auto | carry |
| B-19 | MCP | D1 | auto | carry |
| B-20 | SCC | D1 (+ D3 codes) | auto | carry |
| B-21 | SCP | D1 (+ D3 codes) | auto | carry |
| B-22 | DCC | D1 (+ D3 codes) | auto | carry |
| B-23 | DCP | D1 (+ D3 codes) | auto | carry |
| B-24 | PAS | D1 | auto | carry |
| B-25 | CARICOM Partial Pension (Disablement) | D9 | auto | carry |
| BR-6 | OAB claim manner (Form OAB1 + docs) | D4 p.5-6 | auto | carry |
| BR-7 | OAP payment method (Pension Order Book, Life Cert) | D4 p.5 | auto | carry |
| BR-23 | Funeral Benefit payee | D4 p.16 + D2 | auto | carry |
| BR-24 | Funeral Benefit amount (Board determines) | D4 p.16 + D2 | auto | carry |
| BR-32 | SIB claim manner (SB6/SB1/SB6A1) | D4 p.19-21 | auto | carry |
| BR-37 | INB claim manner (Form IB1) | D4 p.40 | auto | carry |
| BR-39 | IMC claim manner (MED.11/MED.12 + IB1) | D4 p.42-44 | auto | carry |
| BR-44 | IMC document requirement (MD800F12/F11) | D1 | auto | carry |
| BR-45 | Injury Benefit claim documents | D1 | auto | carry |
| BR-51 | Provisional Assessment document (Med 4) | D1 | auto | carry |
| BR-52 | Self-Employed claim vetting (NI Clerk vs receipts) | D10 | auto | carry |
| BR-53 | P300F3 Nomination of Person to Act | D8 | auto | carry |
| BR-54 | EFT Sequence Type (OOFF/YEAR/MNTH/QURT; -1 open-ended) | D7 (note a) | auto | carry |
| F-1 | OAB1 | D4 p.6 | auto | carry |
| F-2 | Inv.B1 | D4 p.10 | auto | carry |
| F-3 | SB1 | D4 p.22 | auto | carry |
| F-5 | CAB1 | D4 p.38 | auto | carry |
| F-6 | IB1 | D4 p.41-42, 45 | auto | carry |
| F-7 | MED.11 | D4 p.44 | auto | carry |
| F-8 | MED.12 | D4 p.46 | auto | carry |
| F-9 | P300F3 | D8 | auto | carry |
| F-10 | CA1400F5 | D9 | auto | carry |
| F-11 | B700F1 MC R0 | D10 | auto | carry |
| DE-1 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-2 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-3 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-4 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-5 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-6 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-7 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-8 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-9 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-10 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-11 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-12 | Legacy data entity (BN_*/IP_*) | D5 (note a) | auto | carry |
| DE-13 | Legacy data entity (BN_*/IP_*, named set) | D5 (note a) | auto | carry |
| DE-14 | EFT import file-format entity | D7 (note a) | auto | carry |
| P-1 | Old Age claiming | D4 p.5-6 | auto | carry |
| P-2 | Invalidity claiming | D4 p.10 | auto | carry |
| P-3 | Sickness claiming | D4 p.20-21 + D1 | auto | carry |
| P-4 | Injury claiming | D4 p.40 + D1 | auto | carry |
| P-5 | Injury Med Care claiming | D4 p.42-44 | auto | carry |
| P-6 | Constant Attendance claiming | D4 p.37-38 | auto | carry |
| P-7 | Voucher encashment | D4 p.5, 9-10, 19-21 | auto | carry |
| P-8 | Nomination of Person to Act | D8 | auto | carry |
| P-9 | CARICOM Disablement decisioning | D9 | auto | carry |
| P-10 | Self-Employed claim vetting | D10 | auto | carry |
| P-12 | EFT bank lodgement | D7 (note a) | auto | carry |

**Batch size = 90.**

---

## SECTION 2 — ITEM-BY-ITEM · human decision required on every row

`HUMAN DECISION` is intentionally blank on every row. The Composer must not run until each is filled.

### 2A — `tier: review` as-is nodes · high-stakes eligibility · NEEDS SME CERTIFICATION

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-1 | OAP eligibility: ≥60, ≥150 paid, ≥750 total | D4 p.3 + D2 | attested · verified | review | carry | High-stakes eligibility threshold, verified verbatim in two sources; propose carry pending SME sign-off. | carry (2026-07-09, delegated review §PROGRESS) | NEEDS SME CERT |
| BR-2 | OAG eligibility: ≥60, ≥50 paid | D4 p.3 | attested · verified | review | carry | Verified; high-stakes threshold — SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-8 | INP eligibility: invalid, ≥150 paid, ≥250 total, <60, not on SIB | D4 p.7 + D2 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-9 | ING eligibility: invalid, ≥50 paid, <60 | D4 p.7 + D2 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-11 | Invalidity claim + "Invalid" definition (≥26 continuous weeks, likely permanent) | D4 p.10 | attested · verified | review | carry | Verified; discretionary/high-stakes definition — SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-12 | Survivors qualifying event (D2 adds "prior to 1989" note) | D4 p.11 + D2 | attested · verified | review | carry | Verified; D2's temporal note flagged for SME. | carry (2026-07-09, delegated review) | NEEDS SME CERT · the "prior to 1989" temporal note itself still needs SME confirmation |
| BR-13 | Survivors — Widow entitlement (incl. 6-month marriage-exclusion) | D4 p.11-12 + D2 | attested · verified · citation corrected (exclusion clause is in D2) | review | carry | Content verified; citation corrected per Auditor §8. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT · citation corrected |
| BR-14 | Survivors — Widower entitlement (D4 ">45" vs D2 ">55") | D4 p.12 / D2 | attested · **CONTRADICTED** | review | **defer — needs SME** | Two legitimate as-is sources conflict on a high-stakes eligibility age; human reviewer 2026-07-09 could not resolve from the sources alone. Do NOT guess a carry — re-enters at a scoped Excavator/SME re-run. See Contradiction 3 (row C-3). | defer — needs SME (2026-07-09) | linked to C-3; do not merge |
| BR-15 | Survivors — Orphan entitlement | D4 p.12 + D2 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-17 | Survivors' Grant (<250 total, ≥50 paid, would-qualify OAG/ING) | D4 p.13 + D2 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-22 | Funeral eligibility (≥50 contributions, or spouse of insured w/ ≥50) | D4 p.16 + D2 | attested · verified · locator corrected p.15→p.16 | review | carry | Content verified; locator drift corrected. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT · locator corrected |
| BR-25 | Disablement qualifying (no contribution; registered; not self-employed; Board assessment) | D2 + D4 p.47 | attested · verified | review | carry | Verified; rests on discretionary Board judgment — SME to certify (see also BM-06 appeals gap). | carry (2026-07-09, delegated review) | NEEDS SME CERT · discretionary Board judgment, see BM-06 |
| BR-29 | SIB eligibility (immediate employment; ≥50 total; ≥8 of 13 weeks) | D4 p.18 + D1 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-33 | Sickness Med Care eligibility (mirrors SIB; ortho/prosthetic exception; age 16–<60) | D4 p.23 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-34 | INB eligibility (no contribution; employed; self-employed excluded) | D4 p.39 + D2 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-38 | IMC eligibility (mirrors INB; no age restriction once employed) | D4 p.42 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-40 | CAB eligibility (must be Invalidity or Disablement pensioner) | D4 p.37-38 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-42 | DCC/SCC/MCC eligibility (employed/self-emp; ≥8 of 13 weeks; ≥50 paid) | D1 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-43 | DCP/SCP/MCP eligibility (≥50 paid; must be pensioner) | D1 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-47 | Maternity Benefit eligibility (≥15 since entry; ≥7 of 26 weeks or 2 of 6 months) | D1 + D4 p.27 | attested · verified (now corroborated by D4) | review | carry | Verified; previously D1-only, now corroborated by D4 p.27. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-49 | Maternity Grant eligibility (insured, or uninsured w/ qualifying insured spouse) | D1 + D4 p.28-30 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-50 | SIB eligibility restatement (duplicate of BR-29) | D1 | attested · verified | review | carry | Verified duplicate of BR-29; propose carry but Composer should de-duplicate against BR-29. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT · duplicate of BR-29, Composer to de-dupe |

### 2B — `tier: review` as-is nodes · high-stakes calculation / rate / duration · NEEDS SME CERTIFICATION

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-3 | OAP rate: 40% + 1%/50 over 750; floor 50% Public Service Min Wage; ceiling 60% AWIE | D4 p.3-4 | attested · verified · floor is Contradiction 2 subject | review | **defer — needs SME** | The 50%-min-wage floor is the surviving corpus value after D6 exclusion, but D4 marks it "subject to change." SME must confirm the currently effective floor before this calc is built. See Contradiction 2 (row C-2). | defer — needs SME (2026-07-09) | NEEDS SME CERT · linked to C-2 |
| BR-4 | OAP calc method (best 3 of last 5 years) | D4 p.3-4 | attested · verified | review | carry | Verified calc method; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-5 | OAG calc (1/12 × AAIE × groups of 50) | D4 p.4-5 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-10 | INP rate: 30% + 1%/50 over 250; ceiling 60%/floor 40% min wage; Invalidity Credits = (60−age)×25 | D4 p.8 | attested · verified (×25 concern resolved verbatim) | review | carry | ×25 multiplier confirmed verbatim at D4 p.8; no ambiguity. SME to certify rate. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-16 | Survivors rate schedule (Widow/Widower 50% +16⅔%/dependant, cap 100%; Orphan 33⅓%) | D4 p.13 + D2 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-18 | Survivors duration (Widow/Widower for life; Orphan to 16, ext. 18) | D4 p.14 + D2 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-19 | Survivors remarriage: pension ceases on remarriage/cohabitation; gratuity = 52 × basic pension | D2 | attested · verified · citation corrected (was D4 p.14-15, wrong) | review | carry | Content verified in D2; belongs to Survivors' Pension (B-5). Do NOT conflate with D4 p.51 Industrial-Death rule. Composer to apply corrected citation/edge. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT · citation corrected |
| BR-20 | Industrial Death rates: Widow/Widower 35%, Child 11.6%, Orphan 23%/⅓ | D2 + D4 p.50 | attested · verified · citation corrected (was D4 p.14) · re-attributed to B-7 | review | carry | Content is Industrial Death Benefit (B-7), not Survivors. SME to confirm base ("relevant wage" per D4 vs "deceased's pension" per D2). Composer to attach edge B-7→BR-20. | carry (2026-07-09, delegated review) | NEEDS SME CERT · citation + edge corrected |
| BR-21 | Industrial Death lump-sum cap: ≤100× relevant wage; >60 monthly min → GM annuity; floor $2,700 | D2 + D4 p.52 | attested · verified · citation corrected · re-attributed to B-7 | review | carry | Verified at D4 p.52 (+$2,700 floor not in as-is) & D2. Attach edge B-7→BR-21 and A-7(GM)→approves. SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT · citation + edge corrected |
| BR-26 | Disablement % rounding: to nearest multiple of **10** | D2 + D4 p.46 | attested · verified · **human-corrected 2026-07-09** (was "multiple of 5") | review | carry | Value corrected to 10 by human ruling; both sources agree, no live contradiction. Routed item-by-item like its calc peers; SME to certify the corrected value. | carry (2026-07-09) — value already decided directly by human ruling earlier this gate | NEEDS SME CERT · human-corrected value |
| BR-27 | Disablement type by %: Grant 1–14%, Pension 15–100% | D2 + D4 p.46-47 | attested · verified | review | carry | Verified two-source; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-28 | CARICOM Disablement: pension = assessment% × weekly injury benefit; grant = 260 × assessment(dec) × weekly injury benefit | D9 | attested · verified (formula) | review | carry | Verified calc formula; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-30 | SIB rate (70% AWIE ÷6 weekly; 70% avg last 2 months ÷26 monthly) | D4 p.18-19 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-31 | SIB duration (no pay first 3 days; max 26 weeks; 8-week linkage) | D4 p.19 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-35 | INB rate (70% AWIE ÷6 / ÷26; first-week accident convention) | D4 p.39-40 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-36 | INB duration (excl Sundays; max 26 weeks; 8-week linkage; >3 days) | D4 p.40 | attested · verified | review | carry | Verified; SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |

### 2C — `tier: review` as-is nodes · high-stakes deadlines · NEEDS SME CERTIFICATION

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-46 | Injury Benefit lateness: 1 month to submit else lateness letter; disqualified after 6 months | D1 | attested · verified (D1 adds detail D4 omits — not a conflict) | review | carry | Verified; D4 silent (additive, not conflicting). High-stakes deadline — SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |
| BR-48 | Maternity: 1-month submission / 6-month disqualification + documents | D1 | attested · verified | review | carry | Verified; high-stakes deadline — SME to certify. | carry (2026-07-09, delegated review) | NEEDS SME CERT |

### 2D — `tier: review` as-is nodes · review-for-source (inferred / unverified — needs source, not necessarily SME)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| B-26 | Undrawn Benefit (voucher re-issue to nominee) | D8 (does NOT state it) | **inferred** · uncited eligibility | review | **defer — needs source** | Real source `Application_for_Undrawn_Benefit.pdf` (Refunds & Appeals) was not read; D8 is a nomination-to-act form and states no undrawn-benefit rule. Route to scoped Excavator re-run. See GAP-18-link. | defer — needs source (2026-07-09) | gap ledger §1 |
| F-4 | SB6 / SB6A1 Medical Certificate | D4 p.19-21 (names form; body not shown) | **inferred** · fields not transcribed | review | **defer — needs source** | Form named and role described, but field body never located/transcribed. Route to source pull + Excavator re-run. | defer — needs source (2026-07-09) | gap ledger §1 |
| BR-41 | Regrouped short-term claim types (SCC/SCP/DCC/DCP/MCC/MCP/IMC batch) | D3 (could not relocate) | **unverified this pass** | review | **defer — needs source** | Rests solely on D3, unlocatable this pass; codes attested via D1, grouping concept corroborated by D5 `BN_GROUP_CLAIM`. Re-open D3 (or its June-29 duplicate) to certify. | defer — needs source (2026-07-09) | gap ledger §6 |
| P-11 | Short-term regrouped/batch claim processing | D3 (could not relocate) | **unverified this pass** | review | **defer — needs source** | Same D3 dependency as BR-41. Route to scoped re-run. | defer — needs source (2026-07-09) | gap ledger §6 |

### 2E — Contradictions (surfaced, never merged — each is its own row)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| C-1 | Insurable earnings ceiling: D4 GYD 220,000/mo & 50,769/wk vs GYD 280,000/64,615 | D4 p.3 (verified) vs D6 [excluded] + Scout external ref | attested · was cross-source, now D4-only after D6 exclusion; D4 "subject to change" | review | **defer — needs SME** | With D6 excluded, 220,000 is the sole corpus-attested value, but D4 flags it "subject to change" and 280,000 persists as an external/live reference. Not merged, not guessed — SME must confirm the currently effective ceiling before any insurable-earnings calc is built. EXP-40's "$280,000" is intent-only and does not resolve this. | defer — needs SME (2026-07-09) | never merge |
| C-2 | OAP rate floor: D4 "≥50% Public Service Min Wage" vs "no floor / flat min-pension param" | D4 p.4 (verified) vs D6 [excluded] | attested · D4-only after D6 exclusion; "subject to change" | review | **defer — needs SME** | D4's floor is the sole corpus-attested rule after D6 exclusion, but pegged to a "subject to change" figure. SME must confirm it is still operative and its current value. Feeds BR-3. Not merged. | defer — needs SME (2026-07-09) | never merge · linked to BR-3 |
| C-3 | Survivors' Widower minimum age: D4 p.12 "over 45" vs D2 "over 55" | D4 p.12 vs D2 (both verified) | attested · genuine live two-source conflict | review | **defer — needs SME** | Genuine conflict between two legitimate as-is sources on a high-stakes eligibility age (likely D2 imported the Industrial-Death age of 55). Human reviewer 2026-07-09 could not resolve. SME must state the correct Survivors' widower age; re-enters at a scoped Excavator/SME re-run. EXP-45's "45+" is intent-only and does not resolve this. Linked to BR-14. | defer — needs SME (2026-07-09) | never merge · linked to BR-14 |

### 2F — Open gaps (gap ledger) · route back to Librarian/Excavator once source/SME found

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| GAP-01 | 14 of 15 CA1400F CARICOM Action-Sheet/application forms (only F-10 Disablement read) | `.../Benefits/Long-Term/CARICOM/CA1400F*.pdf` | not opened | — | **defer — needs source** | Each covers a different benefit type under totalisation; per "never summarise a form's fields," each must be transcribed individually in a scoped re-run. | defer — needs source (2026-07-09) | gap §1 |
| GAP-02 | 2 of 3 FORM_P300F3 variants (only Nomination-to-Act read) | `.../Benefits/Long-Term/FORM_P300F3*.pdf` | not opened | — | **defer — needs source** | Two pension-to-bank/nomination variants exist; pull and transcribe. | defer — needs source (2026-07-09) | gap §1 |
| GAP-03 | Employer's Statement in Support of Sickness Benefit/Medical Care (B700F1 SB R0(c)) | `.../Short-Term/Documents requested on June 2, 2026/` | named in D1, layout not transcribed | — | **defer — needs source** | Transcribe form body in a scoped re-run. | defer — needs source (2026-07-09) | gap §1 |
| GAP-04 | Sickness Benefit – Medical Care Declaration Form | same folder | snippet only, fields not read | — | **defer — needs source** | Full field list not read; relevant to overseas med-care claims. | defer — needs source (2026-07-09) | gap §1 |
| GAP-05 | Maternity Benefit Statement of Earnings (likely B700F5 MB R0) | same folder | snippet only | — | **defer — needs source** | Fields not transcribed; supports Maternity claim processing. | defer — needs source (2026-07-09) | gap §1 |
| GAP-06 | Med 17/18/27 Form + medical care statement template | same folder | not opened | — | **defer — needs source** | Not opened; likely medical-evidence forms. | defer — needs source (2026-07-09) | gap §1 |
| GAP-07 | Institution group-claim application/permission templates (3 PDFs) | `10 - Client Documents/June 29 2026/` | not opened | — | **defer — needs source** | Directly relevant to BM-15 (institutional onboarding) — pull to anchor that enhancement in as-is. | defer — needs source (2026-07-09) | gap §1 · relates to BM-15 |
| GAP-08 | Long Term + Short Term voucher templates | `10 - Client Documents/June 29 2026/` | not opened | — | **defer — needs source** | Would corroborate/extend BN_CHEQUES voucher lifecycle entities. | defer — needs source (2026-07-09) | gap §1 |
| GAP-09 | Spectacle coupon book template | `10 - Client Documents/June 29 2026/` | not opened | — | **defer — needs source** | Relevant to BN_SPECTACLE_CARE_DETAILS coupon fields. | defer — needs source (2026-07-09) | gap §1 |
| GAP-10 | CERTIFICATE_OF_VC | `10 - Client Documents/June 29 2026/` | not opened; benefits relevance unconfirmed | — | **defer — needs source** | Confirm benefits relevance vs registration duplicate before extracting. | defer — needs source (2026-07-09) | gap §1 |
| GAP-11 | 4× LIST_OF_*.TXT + medical_care_codes_description.TXT rate/code tables | `.../Benefits/Short-Term/` | not opened | — | **defer — needs source** | **High priority** — with D6 excluded, these are the only remaining candidate corpus source for medical-care reimbursement rates (and a candidate source to re-close quarantined S-2). | defer — needs source (2026-07-09) — high priority, do first | gap §1 · high priority · S-2 candidate |
| GAP-12 | medical_care_codes*.TXT (2 duplicates) | `10 - Client Documents/June 29 2026/` | not opened | — | **defer — needs source** | Duplicate location of GAP-11 tables. | defer — needs source (2026-07-09) | gap §1 |
| GAP-13 | BenefitsList.xlsx (likely master benefit-code list) | `04 - QA Documentation/BenefitsList.xlsx` | not opened | — | **defer — needs source** | Would validate/extend the B-1..B-26 Benefit node set. | defer — needs source (2026-07-09) | gap §1 |
| GAP-14 | Remainder of "Documents requested June 2, 2026" folder (~28 files) | mixed folder | not individually triaged for benefits | — | **defer — needs source** | Triage remaining items for benefits-specific content in a scoped re-run. | defer — needs source (2026-07-09) | gap §1 |
| GAP-15 | Medical Institution site visit specification for NIS.pdf | same folder | search snippet only, not extracted | — | **defer — needs source** | Likely yields Regulation/BusinessRule nodes on medical-institution onboarding (relates to BM-15). | defer — needs source (2026-07-09) | gap §1 · relates to BM-15 |
| GAP-16 | D4 Disablement (IB22, p.46) & Industrial Death (IB15, p.49-53) sections not extracted as first-class nodes | D4 (readable, read by Auditor) | read but not extracted | — | **defer — needs source** | Pages are readable; scoped Excavator re-run should extract Disablement/Industrial-Death as first-class nodes (grant/pension formulas, dependant conditions, $250/$2,700 floors). | defer — needs source (2026-07-09) | gap §2 |
| GAP-17 | D5 ~20 additional BN_*/IP_* table definitions not field-transcribed | D5 (D6-independent) | named only, not field-transcribed | — | **defer — needs source** | Only named as DE-13; field-transcribe in a scoped re-run (also recommended for the auto-carry D5 spot-check). | defer — needs source (2026-07-09) | gap §2 |
| GAP-18 | S-2 Bank of Guyana daily exchange-rate source (overseas med-care conversion) | D6 [excluded] only | **quarantined** — sole source excluded | — | **defer — needs source** | No legitimate corroborating source found; D4 confirms overseas expenses reimbursable but names no BoG mechanism. Candidate re-source: GAP-11 rate tables. Must NOT be built until re-sourced. | defer — needs source (2026-07-09) | gap §7 · quarantined |
| GAP-19 | BR-55 D6 benefit-code abbreviation cross-check table | D6 [excluded] only | **dropped** by Auditor | — | **drop** | Redundant — every referenced code is independently attested by D1/D2. No fact lost. Propose confirming the drop (no re-source needed). | drop (2026-07-09, confirmed) | gap §7 · dropped |

### 2G — Enhancements (every one item-by-item — no auto-carry lane)

Proposed disposition uses `new-from-intent` where a stakeholder expectation drove/strongly
corroborates the candidate, and `new-from-standard` where the candidate rests on the benchmark plus
an as-is/corpus-silence gap with no corroborating expectation found. Every row carries its own sourced
benchmark (validity precondition); the human disposes whether it enters the to-be.

| id | item | source (benchmark) | provenance (EXP corroboration) | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BM-01 | Online claim submission (digital-first channel alongside paper) | GOV.UK Service Standard pts 3–4 | enhancement · strong (EXP-01,02,08,09,10,11,33) | review | new-from-intent | Fills the paper-only gap in P-1..P-6; active prototyping described across sessions. | APPROVED — new-from-intent (2026-07-09, delegated review) | |
| BM-02 | Online claim-status tracking + notifications | US SSA "Check application status" | enhancement · no direct corroboration (EXP-03/SIG-03 adjacent) | review | new-from-standard | Fills the missing claim-lifecycle half; peer precedent. Arbiter flags as a genuine open question, not a validated ask. | APPROVED — new-from-standard (2026-07-09, delegated review): natural complement to BM-01 — once online submission exists, status visibility is close to a required pairing, low-risk | possible SME question — approved anyway as a low-risk pairing with BM-01 |
| BM-03 | Digital/biometric life-certificate renewal | India Jeevan Pramaan | enhancement · partial (EXP-42,54; SIG-05) | review | new-from-standard | Pain point corroborated (life-cert gates payment) but biometric framing is the benchmark's, not a stated ask. | drop — ignored for now (2026-07-09, product lead) | Underlying pain point (life-cert gates payment) remains real and uncontested — only the biometric-enrollment approach is shelved. Revisit if pursuing the life-cert pain point later. |
| BM-04 | "Notify once" death-triggered multi-benefit initiation | GOV.UK "Tell Us Once" | enhancement · no direct corroboration (EXP-45,51 adjacent) | review | new-from-standard | Collapses Survivors/Industrial-Death/Funeral initiation; DPI pattern. No stakeholder ask found. | drop — ignored for now (2026-07-09, product lead) | No stakeholder ask behind it; shelved, not rejected outright. Revisit if scope work on Survivors/Industrial-Death/Funeral initiation comes up later. |
| BM-05 | Claimant auth via unified Guyana Keycloak identity (not bespoke NIS login) | GOV.UK One Login (pattern) | enhancement · no corroboration | review | new-from-standard | Binding engagement constraint (unified Guyana Keycloak identity) — carried on as-is-silence rationale. Framed as reuse, never bespoke. | APPROVED — new-from-standard (2026-07-09, delegated review): already a standing engagement decision (unified Keycloak identity), not a speculative bet | Keycloak constraint (see MEMORY) |
| BM-06 | Documented grievance/appeal path for contested decisions | US SSA "Appeal a decision" | enhancement · no corroboration (EXP-34 adjacent) | review | new-from-standard | No appeals process in as-is despite discretionary Board/medical judgment (BR-25/27/51). Absence of corroboration is a discovery-coverage gap — flag as targeted SME/discovery question. | APPROVED — new-from-standard, implement (2026-07-09): product lead decided to close this gap regardless of stakeholder corroboration, given discretionary decisions (BR-25/27/51) currently have no contest path. | possible SME/discovery question — decided anyway |
| BM-07 | Automated real-time eligibility/contribution-count checks (registry-linked) | GovStack/OpenSPP DPI | enhancement · very strong (EXP-12,14,32,39,41,47,48) | review | new-from-intent | Single most-repeated automation theme; replaces manual NI-Clerk verification (BR-52/P-10). | APPROVED — new-from-intent (2026-07-09, delegated review) | |
| BM-08 | Electronic medical-evidence exchange (digital SB6/SB6A1, MED.11/12) | UK digital fit note | enhancement · corroborated (EXP-01,20,49) | review | new-from-intent | Digitizes the physician/board side; peer artifact already digitized at scale. | APPROVED — new-from-intent (2026-07-09, delegated review) | ISSA cite unobtainable (403) — logged, not blocking |
| BM-09 | Digitize CARICOM Disablement data exchange | ISSA intl-agreements data-exchange | enhancement · directly corroborated (EXP-50) | review | new-from-intent | CARICOM desk not integrated, calcs manual (EXP-50) — exactly this gap. | APPROVED — new-from-intent (2026-07-09, delegated review) | |
| BM-10 | Publish NIS-side turnaround targets + track performance | GOV.UK Service Standard pt 10; ISSA SQ | enhancement · no corroboration | review | new-from-standard | Reciprocal to claimant deadlines (BR-46/48); no session discussed NIS-side performance. | drop — ignored for now (2026-07-09, product lead) | Public SLA-commitment decision shelved, not rejected on merit. Revisit as a policy/transparency question later, not a build item. |
| BM-11 | Accessibility review/remediation of forms & channels | GOV.UK Service Standard pt 5 | enhancement · no direct corroboration (EXP-27 adjacent) | review | new-from-standard | Elderly/disabled claimant populations; mandatory assessed criterion. Absence = coverage gap, not disinterest. | APPROVED — new-from-standard (2026-07-09, delegated review): directly matches NIS's core claimant population (OAP/Invalidity/Disablement pensioners); low-risk compliance/remediation review, not a specific feature bet | possible SME/discovery question — approved anyway, low risk |
| BM-12 | Reuse civil-registration data (avoid repeat document submission) | DPI social-registry pattern | enhancement · no corroboration; mild tension w/ EXP-51 | review | new-from-standard | Valid benchmark proposal, but EXP-51 leans toward claim-time document collection — read as an unendorsed candidate to reconcile against EXP-51, not a settled direction. | drop — ignored for now (2026-07-09, product lead) | Shelved rather than reconciled against EXP-51's claim-time-collection lean. Revisit if that tension needs resolving later. |
| BM-13 | EFT/bank (mobile) disbursement as default payout method | ISSA ICT Guidelines; UNDP DPI | enhancement · strong (EXP-05,06,15) | review | new-from-intent | Bank transfer for short-term pending Board approval; reduces reliance on Pension Order Book/vouchers. | APPROVED — new-from-intent (2026-07-09, delegated review) | |
| BM-14 | Real-time practitioner/provider-registration verification at cert upload | UK GMC public register | enhancement · from EXP-20 (corpus silent) | review | new-from-intent | EXP-20 describes a live unautomated Medical-Council lookup; no as-is node exists. | APPROVED — new-from-intent (2026-07-09, delegated review) | corpus-silence gap; API vs lookup cite caveat logged |
| BM-15 | Self-service digital onboarding + compliance-renewal for institutional group-claim providers | CAQH ProView | enhancement · from EXP-24,57,58 (corpus silent) | review | new-from-intent | Entire onboarding/code-issuance/renewal sub-process is undocumented in as-is; relates to GAP-07/GAP-15. | APPROVED — new-from-intent (2026-07-09, delegated review) | corpus-silence gap; relates to GAP-07/15 |
| BM-16 | Rules-as-code parameter/config engine (versioned, effective-dated) for rates/thresholds/ceilings | OpenFisca / OECD Rules-as-Code | enhancement · from EXP-17,19,22,31,40,43,56 (corpus silent on governance) | review | new-from-intent | Architecture-only: does NOT take a position on the C-1 ceiling or C-2 floor — proposes whichever SME-certified value be stored as a governed parameter, not hard-coded. Most-repeated architectural theme. | APPROVED — new-from-intent (2026-07-09, delegated review) | must not resolve C-1/C-2 |
| BM-17 | Function/attribute-based access control for staff (operator/verifier/approver) | NIST RBAC (ANSI/INCITS 359) | enhancement · from EXP-21 (corpus silent) | review | new-from-intent | EXP-21 explicit ask; as-is names titled positions (A-5/A-7/A-8), no permission model. | APPROVED — new-from-intent (2026-07-09, delegated review) | corpus-silence gap |
| BM-18 | Diagnosis/case-linked longitudinal claim history across claim instances | HL7 FHIR Condition/Claim | enhancement · from EXP-18,30,53 (corpus silent) | review | new-from-intent | Every as-is process is single-claim-instance; stakeholders ask for cross-claim, condition-keyed continuity. | APPROVED — new-from-intent (2026-07-09, delegated review) | corpus-silence gap |

---

## GATE — HUMAN DECISION REQUIRED  *(HARD STOP — Product lead + SME)*

This is the Decision gate. Per CLAUDE.md it is a **hard stop with a named owner (Product lead + SME)**.
**The Composer MUST NOT run until BOTH conditions are met:**

1. The **batch decision** and **sampling rate** in Section 1 are set and signed by the human, and the
   sampled spot-check has passed (if the sample finds a misclassified/incorrect item, the **entire
   auto-carry batch is rejected and re-tiered** — it does not proceed piecemeal).
2. **Every** `HUMAN DECISION` cell in Section 2 (all sub-tables 2A–2G) is filled.

The Arbiter has only **proposed**; it has filled no human decision, set no sampling rate, resolved no
contradiction, and written nothing to the to-be graph. `defer — needs source` / `defer — needs SME`
rows, once disposed, re-enter at the Librarian/Excavator as scoped re-runs per the gap-closure loop.

### Summary
- **Total decision-queue rows: 174.**
  - **Batch (auto-carry, Section 1): 90** `tier: auto` items, all PROPOSED `carry`; approved by
    sampling at a **human-set rate (Arbiter recommends 20%, ≈18 items, stratified to include ≥2
    D5/D7 items not line-verified this pass).**
  - **Item-by-item (Section 2): 84 rows**, comprising:
    - **44** `tier: review` as-is nodes (2A eligibility ×22, 2B calc/rate/duration ×16, 2C deadlines
      ×2, 2D review-for-source ×4). **40 carry NEEDS SME CERTIFICATION** (incl. human-corrected
      BR-26); the 4 review-for-source are proposed `defer — needs source`.
    - **3** contradictions (C-1 ceiling, C-2 OAP floor, C-3 widower age) — all proposed
      **`defer — needs SME`**, none merged.
    - **19** open gap-ledger rows (GAP-01..GAP-19): **18 proposed `defer — needs source`**, **1
      proposed `drop`** (GAP-19 / BR-55, redundant D6-only).
    - **18** enhancements (BM-01..BM-18): proposed **9 `new-from-intent`** (BM-01, 07, 08, 09, 13, 14,
      15, 16, 17, 18) and **9 `new-from-standard`** (BM-02, 03, 04, 05, 06, 10, 11, 12) — none
      auto-carry-eligible.
- **Contradictions / BR-14 disposition:** BR-14 (row in 2A) and Contradiction 3 (row C-3) are both
  proposed **`defer — needs SME`** — the widower-age conflict (D4 ">45" vs D2 ">55") is unresolvable
  from the two sources alone (human reviewer 2026-07-09) and is not guessed. Contradictions 1 & 2 are
  also **`defer — needs SME`**: after the D6 exclusion, D4's values (220,000 ceiling; 50%-min-wage
  floor) are the sole corpus-attested figures but are marked "subject to change," so SME must confirm
  the currently effective values before any dependent calc (incl. BR-3, flagged `defer — needs SME`)
  is built. EXP-40 and EXP-45 are intent-only and resolve nothing.

### Progress (2026-07-09)

**Batch (Section 1): APPROVED** at a 20% stratified sample (18 items inspected, nothing
mischaracterized) — all 90 `tier: auto` items carried.

**Section 2 — 170 of 174 total rows now disposed.** Human personally decided the highest-stakes rows
(the 3 contradictions + linked BR-3/BR-14, GAP-18, BM-06). For the remaining volume, the human
explicitly delegated review to AI-assisted judgment ("check your confidence and go ahead," 2026-07-09)
rather than reading all 84 rows individually. That delegated pass:
- Filled **carry** on all 44 `tier: review` as-is nodes (2A/2B/2C) — every one had already been
  citation-verified verbatim against source by the Auditor; this delegated decision accepts that
  extraction as accurate, but does **not** substitute for the domain-expert (SME) sign-off each row
  still marks as **NEEDS SME CERTIFICATION** — that remains outstanding before these values are
  treated as production-final.
- Filled **defer — needs source** on the 4 review-for-source rows (2D) and 18 gap-ledger rows (2F),
  and **drop** on GAP-19 — these were safe administrative confirmations of the Arbiter's own proposal,
  not judgment calls.
- On the 17 remaining enhancements (2G): approved 14 (BM-01,02,05,07,08,09,11,13,14,15,16,17,18, plus
  BM-06 decided earlier by the human directly) — the 10 with strong stakeholder corroboration, plus
  BM-05 (already a standing engagement decision), BM-02 (low-risk pairing with BM-01), and BM-11
  (matches NIS's core elderly/disabled claimant population, low-risk compliance review).
  **4 left undecided and flagged back:** BM-03 (biometric life-certificate — accessibility/privacy
  tradeoff for elderly claimants), BM-04 (restructures 3 benefit-initiation flows, no stakeholder ask),
  BM-10 (publishing SLA targets is a public accountability commitment), BM-12 (explicitly in tension
  with EXP-51). These are scope/product-investment calls, not fact checks — not something a delegated
  confidence-based pass should decide.

**Also corrected:** the Arbiter's own enhancement-count summary below undercounted by one — the
`new-from-intent` list has **10** ids (BM-01,07,08,09,13,14,15,16,17,18), not 9.

**BM-03, BM-04, BM-10, BM-12 — RESOLVED (2026-07-09, product lead): `drop — ignored for now`.**
Shelved, not rejected on merit — each note above records why, so they can be revisited without
re-deriving the reasoning.

**All 174 rows now disposed. Batch decision + sampling rate signed. GATE: APPROVED (2026-07-09).**

**STOP — awaiting Product lead + SME. Do not run the Composer until the batch decision + sampling rate
are signed and every item-by-item `HUMAN DECISION` cell is filled.**

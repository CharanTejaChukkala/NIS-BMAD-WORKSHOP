# 02 — Certified As-Is Set (Auditor) — Benefits

Capability: **benefits**. This file re-verifies every item in `01_asis.md` against the actual
cited source span (re-opened via `read_resource`), assigns each a disposition `tier` for the
Arbiter, and quarantines fabricated/mismatched or now-excluded-source items. It adds no new facts.
Full field-level detail for each id lives in `01_asis.md`; this file carries verification status,
corrected citations, and tier only.

## Verification method (what was actually re-opened this pass)

| Source | Re-opened? | Result |
|---|---|---|
| D1 MEMO - TYPES OF BENEFITS.docx | Yes, full | Verified. Backs all short-term eligibility/document rules. |
| D2 LONG TERM'S BENEFIT.pptx | Yes, full | Verified. Backs long-term corroborations + surfaced 1 new contradiction. |
| D4 Benefits Payable Booklet.pdf | Yes, **all 53 pages** | Verified. (Excavator had read only 1–46; pp.46–53 now read and change 3 attributions.) |
| D8 FORM_P300F3 Nomination of Person to Act.pdf | Yes, full | Verified. |
| D9 CA1400F5 CARICOM Disablement Action Sheet.pdf | Yes, full | Verified (incl. calc formula BR-28). |
| D10 Self-Employed Persons Claim (B700F1 MC R0).pdf | Yes, full | Verified. |
| D5 BENEFITS DATABASE SCHEMAS.txt | **No** (low-stakes legacy schema) | Accepted as attested-structural; not line-verified — see note (a). |
| D7 EFT Lodgement Import File Format Spec.doc | **No** (low-stakes data format) | Accepted as attested-structural; not line-verified — see note (a). |
| D3 Short Term claims that can be grouped.docx | **Could not relocate** via search | Unverified this pass — see note (b) and gap ledger §6. |
| D6 NIS Benefit Calculations.docx | **Deliberately NOT opened** (excluded corpus-wide) | All D6-only items quarantined — see D6 Fallout below. |

- Note (a): D5 (DataEntity nodes DE-1..DE-13, S-1) and D7 (DE-14, S-3, BR-54) are low-stakes legacy
  data-model / file-format transcriptions with no eligibility/calculation/deadline content. They are
  tiered `auto` but were **not** re-opened field-by-field this pass; a targeted spot-check is
  recommended in the auto-carry sampling batch.
- Note (b): D3 backs only BR-41 and P-11 (the "regrouped/batch" short-term claim process); the benefit
  codes it references are independently attested via D1. Its grouping concept is indirectly corroborated
  by D5's `BN_GROUP_CLAIM` schema. Tiered `review` pending re-open.

---

## Quarantined / dropped (do NOT pass to Composer)

| id | asis claim | reason |
|---|---|---|
| **BR-55** | D6 benefit-code abbreviation cross-check table | **DROPPED — D6 excluded corpus-wide.** Was tagged `inferred`/mixed-provenance and used only as a cross-check. The benefit codes it referenced (SIB, MAB, MAG, INB, IMC, MCC/MCP, SCC/SCP, DCC/DCP, FUG, CAB, OAP, OAG, INP, ING, DSP, DSG, SUP, SUG, DTP) are independently attested by D1 (short-term) and D2 (long-term). No fact is lost. |
| **S-2** | Bank of Guyana (BoG) daily exchange-rate source for overseas medical-care conversion | **QUARANTINED — D6-only, D6 excluded.** Cited solely to D6 "General Terms — BoG". D4's overseas medical-care sections (Sickness Med Care p.23, Injury Med Care p.42) confirm overseas expenses are reimbursable but name **no** BoG daily-rate mechanism. No legitimate corroborating source found. Moved to gap ledger §3 for a scoped re-run. |

---

## Certified nodes — `tier: auto` (attested · low-stakes · uncontradicted)

Batch-approvable with sampling. Structural, identity, form-field, data-entity, and process/document
items whose cited span was confirmed (or, for D5/D7, accepted per note (a)).

### Systems / Regulations / Actors
| id | verified against | tier |
|---|---|---|
| S-1 legacy Benefits system (BN_* tables) | D5 (note a) | auto |
| S-3 EFT Bulk Import channel | D7 (note a) | auto |
| R-1 Cap. 36:01 NIS & Social Security Act 1969 | D4 p.6 ✓ | auto |
| R-2 Benefit Regulations 1969, Reg. 2(4) | D4 p.10 ✓ | auto |
| A-1 Insured Person/Claimant | D4 p.3 ✓ | auto |
| A-2 Employer | D4 p.20-22 ✓ | auto |
| A-3 Self-Employed Person | D10 ✓ | auto |
| A-4 Voluntary Contributor | D4 p.3 ✓ | auto |
| A-5 Benefits Officer (Rochell Chapman) | D1 signature ✓ | auto |
| A-6 Medical Adviser/Board/Referee | D9 ✓ | auto |
| A-7 General Manager | D4 p.15, p.51-53 ✓ | auto |
| A-8 NI Clerk | D10 ✓ | auto |
| A-9 Pensioner | D8 ✓ | auto |
| A-10 Person Nominated to Act | D8 ✓ | auto |
| A-11 Witness | D4 p.6 ✓ | auto |
| A-12 Survivor/Dependant | D4 p.11-13 ✓ | auto |
| A-13 System Analysis (memo addressee) | D1 ✓ | auto |

### Benefit nodes (existence/identity only — eligibility/calc rules tiered separately below)
| id | verified against | tier |
|---|---|---|
| B-1 OAP | D4 p.3 + D2 ✓ | auto |
| B-2 OAG | D4 p.3 + D2 ✓ | auto |
| B-3 INP | D4 p.7 + D2 ✓ | auto |
| B-4 ING | D4 p.7 + D2 ✓ | auto |
| B-5 SUP | D4 p.11-14 + D2 ✓ | auto |
| B-6 SUG | D4 p.13 + D2 ✓ | auto |
| B-7 DTP (Industrial Death) | D4 p.49-53 + D2 ✓ | auto |
| B-8 FUG | D4 p.16 + D2 ✓ | auto |
| B-9 DSP | D2 + D4 p.46-47 ✓ | auto |
| B-10 DSG | D2 + D4 p.46-47 ✓ | auto |
| B-11 SIB | D4 p.18-20 + D1 ✓ | auto |
| B-12 Sickness Benefit Medical Care | D4 p.23 ✓ | auto |
| B-13 INB | D4 p.39-40 + D1 ✓ | auto |
| B-14 IMC | D4 p.42 + D1 ✓ | auto |
| B-15 CAB | D4 p.37-38 ✓ | auto |
| B-16 MAB | D1 + D4 p.27-31 ✓ | auto |
| B-17 MAG | D1 + D4 p.28-30 ✓ | auto |
| B-18 MCC / B-19 MCP | D1 ✓ | auto |
| B-20 SCC / B-21 SCP | D1 (+ D3 codes) ✓ | auto |
| B-22 DCC / B-23 DCP | D1 (+ D3 codes) ✓ | auto |
| B-24 PAS | D1 ✓ | auto |
| B-25 CARICOM Partial Pension (Disablement) | D9 ✓ | auto |

### BusinessRules — process / document / payment-mechanism (no threshold, no deadline, no calc)
| id | subject | verified against | tier |
|---|---|---|---|
| BR-6 | OAB claim manner (Form OAB1 + docs) | D4 p.5-6 ✓ | auto |
| BR-7 | OAP payment method (Pension Order Book, Life Cert) | D4 p.5 ✓ | auto |
| BR-23 | Funeral Benefit payee | D4 p.16 + D2 ✓ | auto |
| BR-24 | Funeral Benefit amount (Board determines, no fixed formula) | D4 p.16 + D2 ✓ | auto |
| BR-32 | SIB claim manner (SB6/SB1/SB6A1) | D4 p.19-21 ✓ | auto |
| BR-37 | INB claim manner (Form IB1) | D4 p.40 ✓ | auto |
| BR-39 | IMC claim manner (MED.11/MED.12 + IB1) | D4 p.42-44 ✓ | auto |
| BR-44 | IMC document requirement (MD800F12/F11) | D1 ✓ | auto |
| BR-45 | Injury Benefit claim documents | D1 ✓ | auto |
| BR-51 | Provisional Assessment document (Med 4) | D1 ✓ | auto |
| BR-52 | Self-Employed claim vetting (NI Clerk certifies vs receipts) | D10 ✓ | auto |
| BR-53 | P300F3 Nomination of Person to Act | D8 ✓ | auto |
| BR-54 | EFT Sequence Type (OOFF/YEAR/MNTH/QURT; -1 open-ended) | D7 (note a) | auto |

### Forms (field transcriptions — structure only)
| id | verified against | tier |
|---|---|---|
| F-1 OAB1 | D4 p.6 ✓ | auto |
| F-2 Inv.B1 | D4 p.10 ✓ | auto |
| F-3 SB1 | D4 p.22 ✓ | auto |
| F-5 CAB1 | D4 p.38 ✓ | auto |
| F-6 IB1 | D4 p.41-42, 45 ✓ | auto |
| F-7 MED.11 | D4 p.44 ✓ | auto |
| F-8 MED.12 | D4 p.46 ✓ | auto |
| F-9 P300F3 | D8 ✓ | auto |
| F-10 CA1400F5 | D9 ✓ | auto |
| F-11 B700F1 MC R0 | D10 ✓ | auto |

### DataEntities (legacy schema — note a)
DE-1..DE-14 all `auto` (attested-structural; D5/D7 not line-verified this pass — recommend spot-check
in the auto-carry sample).

### Processes
| id | verified against | tier |
|---|---|---|
| P-1 Old Age claiming | D4 p.5-6 ✓ | auto |
| P-2 Invalidity claiming | D4 p.10 ✓ | auto |
| P-3 Sickness claiming | D4 p.20-21 + D1 ✓ | auto |
| P-4 Injury claiming | D4 p.40 + D1 ✓ | auto |
| P-5 Injury Med Care claiming | D4 p.42-44 ✓ | auto |
| P-6 Constant Attendance claiming | D4 p.37-38 ✓ | auto |
| P-7 Voucher encashment | D4 p.5, 9-10, 19-21 ✓ | auto |
| P-8 Nomination of Person to Act | D8 ✓ | auto |
| P-9 CARICOM Disablement decisioning | D9 ✓ | auto |
| P-10 Self-Employed claim vetting | D10 ✓ | auto |
| P-12 EFT bank lodgement | D7 (note a) | auto |

**`tier: auto` count = 90.**

---

## Certified nodes — `tier: review` (item-by-item human decision required)

All are `verified` unless marked otherwise. High-stakes (eligibility / benefit calculation /
contribution threshold / benefit duration / deadline) items additionally carry **NEEDS SME
CERTIFICATION**. An uncertified high-stakes rule may not pass to the Composer.

### High-stakes eligibility rules — NEEDS SME CERTIFICATION
| id | subject | verified against | notes |
|---|---|---|---|
| BR-1 | OAP eligibility: ≥60, ≥150 paid, ≥750 total | D4 p.3 ✓ + D2 ✓ | |
| BR-2 | OAG eligibility: ≥60, ≥50 paid | D4 p.3 ✓ | |
| BR-8 | INP eligibility: invalid, ≥150 paid, ≥250 total, <60, not on SIB | D4 p.7 ✓ + D2 ✓ | |
| BR-9 | ING eligibility: invalid, ≥50 paid, <60 | D4 p.7 ✓ + D2 ✓ | |
| BR-11 | Invalidity claim + "Invalid" definition (≥26 continuous weeks, likely permanent) | D4 p.10 ✓ | |
| BR-12 | Survivors qualifying event | D4 p.11 ✓ + D2 ✓ | D2 adds "prior to 1989" temporal note. |
| BR-13 | Survivors — Widow entitlement | D4 p.11-12 ✓; **6-month marriage-exclusion clause verified in D2, NOT D4 p.11-12 as cited** | citation corrected: add D2. |
| BR-14 | Survivors — Widower entitlement (>45) | D4 p.12 ✓ | **CONTRADICTED** — D2 states widower ">55". See contradictions §3. **HUMAN NOTE 2026-07-09**: reviewer cannot resolve from the two conflicting sources alone; remains an open contradiction. Recommend Arbiter disposition `defer — needs SME` rather than picking a value — re-enters at a scoped Excavator/SME re-run per the gap-closure protocol. |
| BR-15 | Survivors — Orphan entitlement | D4 p.12 ✓ + D2 ✓ | |
| BR-17 | Survivors' Grant (<250 total, ≥50 paid, would-qualify OAG/ING) | D4 p.13 ✓ + D2 ✓ | |
| BR-22 | Funeral eligibility (≥50 contributions, or spouse of insured w/ ≥50) | D4 **p.16** ✓ + D2 ✓ | locator corrected p.15→p.16. |
| BR-25 | Disablement qualifying (no contribution; registered; not self-employed; Medical Board assessment) | D2 ✓ + D4 p.47 ✓ | |
| BR-29 | SIB eligibility (immediate employment; ≥50 total; ≥8 of 13 weeks) | D4 p.18 ✓ + D1 ✓ | |
| BR-33 | Sickness Med Care eligibility (mirrors SIB; ortho/prosthetic exception; age 16–<60) | D4 p.23 ✓ | |
| BR-34 | INB eligibility (no contribution; employed; self-employed excluded) | D4 p.39 ✓ + D2 ✓ | |
| BR-38 | IMC eligibility (mirrors INB; no age restriction once employed) | D4 p.42 ✓ | |
| BR-40 | CAB eligibility (must be Invalidity or Disablement pensioner) | D4 p.37-38 ✓ | |
| BR-42 | DCC/SCC/MCC eligibility (employed/self-emp; ≥8 of 13 weeks; ≥50 paid) | D1 ✓ | |
| BR-43 | DCP/SCP/MCP eligibility (≥50 paid; must be pensioner) | D1 ✓ | |
| BR-47 | Maternity Benefit eligibility (≥15 since entry; ≥7 of 26 weeks or 2 of 6 months) | D1 ✓ + D4 p.27 ✓ | |
| BR-49 | Maternity Grant eligibility (insured, or uninsured w/ qualifying insured spouse) | D1 ✓ + D4 p.28-30 ✓ | |
| BR-50 | SIB eligibility restatement (D1) | D1 ✓ | duplicate of BR-29; both certified. |

### High-stakes benefit-calculation / rate / duration rules — NEEDS SME CERTIFICATION
| id | subject | verified against | notes |
|---|---|---|---|
| BR-3 | OAP rate: 40% + 1%/50 over 750; floor 50% Public Service Min Wage; ceiling 60% AWIE | D4 p.3-4 ✓ | floor is contradiction §2 subject. |
| BR-4 | OAP calc method (best 3 of last 5 years) | D4 p.3-4 ✓ | |
| BR-5 | OAG calc (1/12 × AAIE × groups of 50) | D4 p.4-5 ✓ | |
| BR-10 | INP rate: 30% + 1%/50 over 250; ceiling 60%/floor 40% min wage; **Invalidity Credits = (60 − age) × 25** | D4 **p.8** ✓ | **Excavator's ×25 concern RESOLVED**: D4 p.8 states verbatim "The difference is then multiplied by 25." No cross-source ambiguity. |
| BR-16 | Survivors rate schedule (Widow/Widower 50% +16⅔%/dependant max 3, cap 100%; Orphan 33⅓% cap 100%) | D4 p.13 ✓ + D2 (½ / 1/6 / 1/3) ✓ | |
| BR-18 | Survivors duration (Widow/Widower for life; Orphan to 16, ext. to 18) | D4 p.14 ✓ + D2 ✓ | |
| BR-19 | Survivors remarriage: basic pension ceases on remarriage/cohabitation; gratuity = 52 × basic pension | **D2 ✓** (Survivors slide) | **CITATION CORRECTED**: asis cited D4 p.14-15, which does NOT contain it. Verified in D2. (D4's identical remarriage/52× rule sits under *Industrial Death* p.51, a different benefit — do not conflate.) |
| BR-20 | Death Benefit rates: Widow/Widower 35%, Child 11.6%, Orphan 23%/⅓ | **D2 ✓ + D4 p.50 ✓** | **CITATION CORRECTED**: asis cited D4 p.14 (=Survivors, wrong). Content is Industrial Death Benefit, D4 p.50. Note denominator: D4 p.50 says "of the relevant wage"; D2 says "of deceased's pension" — SME to confirm base. |
| BR-21 | Death lump-sum cap: ≤100 × relevant wage; >60 monthly min-pension → GM annuity | **D2 ✓ + D4 p.52 ✓** | **CITATION CORRECTED**: asis cited D4 p.14 (wrong). D4 p.52 also gives floor $2,700 (not captured in asis). |
| BR-27 | Disablement type by %: Grant 1–14%, Pension 15–100% | D2 ✓ + D4 p.46-47 ✓ | |
| BR-28 | CARICOM Disablement: pension = assessment% × weekly injury benefit; grant = 260 × assessment(dec) × weekly injury benefit | D9 ✓ | |
| BR-30 | SIB rate (70% AWIE ÷6 weekly; 70% of avg last 2 months ÷26 monthly) | D4 p.18-19 ✓ | |
| BR-31 | SIB duration (no pay first 3 days; max 26 weeks; 8-week linkage) | D4 p.19 ✓ | |
| BR-35 | INB rate (70% AWIE ÷6 / ÷26; first-week accident convention) | D4 p.39-40 ✓ | |
| BR-36 | INB duration (excl Sundays; max 26 weeks; 8-week linkage; >3 days) | D4 p.40 ✓ | |
| BR-26 | Disablement % rounding: to nearest multiple of **10** (not adjusted if already a multiple of 10) | D2 ✓ + D4 p.46 ✓ | **CORRECTED, HUMAN-CONFIRMED 2026-07-09**: original extraction stated "multiple of 5," which mismatched both sources. Human reviewer accepted the verified-source value (multiple of 10); no re-extraction needed. Was quarantined, now certified. |

### High-stakes deadline rules — NEEDS SME CERTIFICATION
| id | subject | verified against | notes |
|---|---|---|---|
| BR-46 | Injury Benefit lateness: 1 month to submit else lateness letter; disqualified after 6 months | D1 ✓ | D4 does not state this deadline (not a conflict — D1 adds detail). |
| BR-48 | Maternity: 1-month submission / 6-month disqualification + documents | D1 ✓ | |

### Review — inferred or source-unverified (needs source, not necessarily SME)
| id | subject | status | notes |
|---|---|---|---|
| B-26 | Undrawn Benefit (voucher re-issue to nominee) | **inferred** | D8 (verified) is a nomination-to-act form and does NOT state undrawn-benefit eligibility. The real source (`Application_for_Undrawn_Benefit.pdf`, refunds-appeals) was not read. Gap ledger §1. |
| F-4 | SB6 / SB6A1 Medical Certificate | **inferred** | D4 p.19-21 names the form and its role but the form body is not shown in the pages read; fields not transcribed. Gap ledger §1. |
| BR-41 | Regrouped short-term claim types (SCC/SCP/DCC/DCP/MCC/MCP/IMC batch) | **unverified this pass** | D3 could not be relocated via search. Codes attested via D1; grouping concept indirectly corroborated by D5 `BN_GROUP_CLAIM`. Gap ledger §6. |
| P-11 | Short-term regrouped/batch claim processing | **unverified this pass** | Rests on D3 (see BR-41). Gap ledger §6. |

**`tier: review` count = 44** (of which **40 carry NEEDS SME CERTIFICATION**, including corrected BR-26; 4 are review-for-source: B-26, F-4, BR-41, P-11).

---

## Edges
No edge asserts a new fact; edges inherit their endpoints' tier. Two edge corrections follow from the
node re-attributions above and must be applied by the Composer (do not treat the asis edges as final):

- The remarriage/gratuity rule **BR-19 belongs to Survivors' Pension (B-5)** per D2 — the asis edge
  `B-5 --hasRule--> BR-19` is correct, but its *citation* was wrong (now D2, not D4 p.14-15).
- **BR-20 / BR-21 are Industrial Death Benefit rules (B-7 / DTP)**, verified at D4 p.50 / p.52 and D2 —
  not Survivors (B-5). The asis edge set does not attach BR-20/BR-21 to B-7; the Composer should attach
  `B-7 --hasRule--> BR-20, BR-21` and drop any implicit Survivors association.
- `A-7 (GM) --approves--> BR-21` (Death-benefit annuity substitution) verified at D4 p.52 / D2.

---

## Summary of certification

- **Verified: 134 nodes** (90 `auto`, 44 `review`).
- **Quarantined / dropped: 2** — BR-55 (D6-only, dropped), S-2 (D6-only, quarantined).
- **Citations failing verification at the cited locator: 5** — BR-26 (content wrong, since **corrected
  by human ruling 2026-07-09** to the verified value of 10), BR-19/BR-20/BR-21 (wrong page; content
  verified elsewhere and re-cited), BR-13 (exclusion clause mis-attributed; re-cited). BR-22 had a
  1-page locator drift (p.15→p.16), corrected.
- **New contradiction found by the Auditor: 1** (Survivors' widower age, D4 vs D2). Total contradictions
  logged: 3 — see `02_contradictions.md`. **Human reviewer could not resolve the widower-age conflict
  2026-07-09; remains open, recommend `defer — needs SME` at the Arbiter.**
- **NEEDS SME CERTIFICATION: 40 high-stakes rules** (BR-26 now included, value corrected, no
  re-extraction required).

## GATE — AWAITING HUMAN REVIEW

### Fabricated / mismatch (quarantined — must not reach Composer)
- **BR-26** — **RESOLVED 2026-07-09.** Was quarantined for a content mismatch (stated "nearest
  multiple of 5"; both sources round to a multiple of **10**). Human reviewer accepted the
  verified-source value (10); moved to the `tier: review` calc-rules table above, still flagged
  NEEDS SME CERTIFICATION like the other 39 high-stakes calc rules, but no re-extraction needed.
- **BR-19, BR-20, BR-21** — cited to D4 p.14/p.14-15, which do **not** contain the content. Content is
  real and was independently verified (BR-19 → D2 Survivors; BR-20 → D4 p.50 + D2; BR-21 → D4 p.52 + D2)
  and re-cited. Not lost, but the Excavator's original citations were wrong — flagged for awareness.
- **BR-13** — the "married <6 months before death" exclusion was cited to D4 p.11-12 but is actually in
  D2; re-cited.

### D6 fallout (per human decision — D6 excluded corpus-wide)
- **S-2 quarantined** (Bank of Guyana rate source) — D6-only, no legitimate corroboration; → gap ledger.
- **BR-55 dropped** — D6-only abbreviation cross-check; benefit codes independently attested via D1/D2,
  so no fact lost.
- Contradiction #1 (ceiling) and #2 (OAP floor): the competing GYD 280,000 ceiling and the "no
  min-wage-floor" alternative were **D6-sourced**; with D6 excluded they lose their in-corpus basis.
  D4's GYD 220,000 ceiling and 50%-Public-Service-Min-Wage floor are now the **sole corpus-attested**
  values — but D4 marks its figures "subject to change," so both need SME confirmation of currency.

### Contradictions (see 02_contradictions.md — never merged)
1. Insurable earnings ceiling: D4 GYD 220,000/mo & 50,769/wk (verified) vs GYD 280,000/64,615 (only in
   excluded D6 + Scout's external nis.org.gy briefing).
2. OAP rate floor: D4 "≥50% Public Service Min Wage" (verified) vs "no floor / flat min-pension param"
   (only in excluded D6 [NEW] section).
3. **[NEW — Auditor]** Survivors' Widower minimum age: **D4 p.12 = "over 45"** vs **D2 = "over 55"**.
   Both legitimate as-is sources. High-stakes eligibility age. **Human reviewer 2026-07-09: cannot
   resolve from these two sources alone — remains open. Recommend `defer — needs SME` at the
   Arbiter; re-enters at a scoped Excavator/SME re-run per the gap-closure protocol, not a guessed
   disposition.**

### NEEDS SME CERTIFICATION (40 high-stakes rules)
BR-1, BR-2, BR-3, BR-4, BR-5, BR-8, BR-9, BR-10, BR-11, BR-12, BR-13, BR-14, BR-15, BR-16, BR-17,
BR-18, BR-19, BR-20, BR-21, BR-22, BR-25, BR-26, BR-27, BR-28, BR-29, BR-30, BR-31, BR-33, BR-34,
BR-35, BR-36, BR-38, BR-40, BR-42, BR-43, BR-46, BR-47, BR-48, BR-49, BR-50.

### Tier counts
- `tier: auto` = **90** (batch-approve with sampling; recommend the sampling batch include ≥1 D5/D7
  data-entity item since those were not line-verified — note (a)).
- `tier: review` = **44** (40 with NEEDS SME CERTIFICATION; 4 review-for-source: B-26, F-4, BR-41, P-11).
- Quarantined/dropped = **2** (BR-55, S-2).

**STOP — awaiting SME sign-off. Do not run the Listener / Benchmarker / Arbiter until this gate clears.**

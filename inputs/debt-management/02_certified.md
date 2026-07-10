# 02 — Certified As-Is Set (Auditor) — Debt Management

Verification of `outputs/debt-management/01_asis.md` against the five cited source documents,
each re-opened in full via `read_resource` for this pass. This file is read-only on sources and
writes only the certified set, tiers, and certification flags. Contradictions are in
`02_contradictions.md`; missing/uncited items are in `02_gap_ledger.md`. Nothing was merged,
corrected-in-place, or invented.

## Verification method

All five sources were re-opened and read end-to-end (not snippet-sampled):

| ID | File | Canonical path (Discovery copy) | Read result |
|---|---|---|---|
| D1 | Debt Management Overview.pptx | `NIS - External/Discovery/Debt Management/` | Full deck read; every cited slide-heading located and matched. |
| D2 | Entering Emp. Agreement Cases in Module.docx | `NIS - External/Discovery/Debt Management/` | Full text (steps 1–23 + APPROVING AGREEMENT CASES) read. |
| D3 | ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx | `NIS - External/Discovery/Debt Management/` (verified via byte-identical BMAD mirror, per Excavator note & Librarian Gate #2) | Full text read. |
| D4 | ENTERING SELF-EMPLOYED CASES.docx | `NIS - External/Discovery/Debt Management/` | Full text (BEFORE ENTERING 1–7 + ENTERING 1–20 + APPROVING DEBT CASES) read. |
| D5 | Steps for Court Action.docx | `NIS - External/Discovery/Debt Management/` | Full text (sections 1–7) read. |

**Headline result:** of 93 nodes and 71 edges (the JSON contract in `01_asis.md`), **0 are
fabricated and 0 are hard mismatches.** The corpus is genuinely first-person operational narration,
so the Excavator's near-universal `attested` tagging is substantially correct. However, the
Auditor's line-by-line re-read surfaced **one over-generalized citation (BR-24), one weakly-attested
actor (ACT-18), and two source-internal screen-code inconsistencies (DE-14, DE-15)** that the
Excavator either understated or did not flag. These are quarantined to `tier: review`, not dropped.

**On "zero inferred":** substantially true, with three qualifications now tiered `review`:
(a) BR-24 extends an employer-only "status Active" check to self-employed case entry (D4), where the
source contains no such check — a mild inference/partial mismatch; (b) ACT-18 (Cashier) as an as-is
actor is named in-source only inside *intent-adjacent* efficiency narration, not on the pure as-is
"Receipts used" slide; (c) the code fields for DE-14/DE-15 silently pick a canonical value where the
sources actually disagree. None rises to fabrication.

---

## Certified nodes

Legend — `tier: auto` = attested + low-stakes + uncontradicted (batch-approvable with sampling);
`tier: review` = inferred, contradicted, or high-stakes (item-by-item); `SME` = also carries
**NEEDS SME CERTIFICATION** (may not pass to Composer until certified).

### System

| id | verify | tier | note |
|---|---|---|---|
| SYS-1 NIMS | verified | auto | D1 "Some Important Screens" (Master Menu opt 14 = Debt Management), D2 step 1, D3 BEFORE-ENTERING step 7. Confirmed. |

### Actors

| id | verify | tier | note |
|---|---|---|---|
| ACT-1 Debt Recovery Manager | verified | auto | D1 title slide "Ms Louise Bryan, 19 June 2026". |
| ACT-2 Debt Analyst | verified | auto | D1 "4 Debt recovery mechanisms"; D5 steps 1.b/3/7. |
| ACT-3 Senior Debt Analyst | verified | auto | D5 step 1.a. |
| ACT-4 Compliance Department | verified | auto | D1 "Responsibility…" workflow para. |
| ACT-5 Debt Management Dept / DMU | verified | auto | D1 "Responsibility…". |
| ACT-6 Inspector(s) | verified | auto | D1 "1. Establishing Debt Owed…"; D3 BEFORE-ENTERING step 3 (Inspector's Memo). |
| ACT-7 Agreement Committee | verified | auto | D1 "F. Enter into an Agreement…". |
| ACT-8 Finance Controller | verified | auto (see edge) | D1 "#2 Cont…" ("Finance Controller will provide the applicable interest rate"). |
| ACT-9 Chairman, NI Board | verified | auto | D1 "#2 Cont…". |
| ACT-10 Subcommittee (≤ $250,000) | verified | auto | D1 "#2 Cont…". The $250k scope is high-stakes but is captured in BR-11 (review+SME); the actor node itself is low-stakes. |
| ACT-11 General Manager | verified | auto | D1 "#2 Cont…" (Reg 19 quote); D5 step 2. |
| ACT-12 Legal Advisor | verified | auto | D5 step 2. |
| ACT-13 Clerk of Court | verified | auto | D5 step 2. |
| ACT-14 Magistrate | verified | auto | D5 steps 4/5. |
| ACT-15 Court Bailiff | verified | auto | D5 steps 3/7. |
| ACT-16 Employer | verified | auto | D3 throughout. |
| ACT-17 Self-Employed Person | verified | auto | D4 throughout. |
| **ACT-18 Cashier** | **verified — weakly attested** | **review** | The word "cashier" appears in-source **only** inside intent-adjacent efficiency narration (D3 "Actions to Enhance Operational Efficiency" bullet 1; D1 "Required Action to Improve Efficiency" pop-up bullet). The pure as-is "Receipts used" slide (D1) does **not** name a cashier. As-is standing is corroborated but not cleanly on-slide — flagged so the Composer does not treat it as fully attested. |
| ACT-19 Defaulter / Defendant | verified | auto | D5 steps 1.b/3 throughout. |
| ACT-20 Police | verified | auto | D5 step 7. |

### Processes

| id | verify | tier | note |
|---|---|---|---|
| PROC-1 Debt establishment & interest handoff | verified | auto | D1 "Responsibility…". |
| PROC-2 Presumptive Debt Report & Inspector investigation | verified | auto | D1 "1. Establishing Debt Owed…". |
| PROC-3 Real Debt calculation | verified | auto (governing rules BR-5/6/7 are review+SME) | D1 "2. Calculate the Real Debt". |
| PROC-4 Debt monitoring & categorization | verified | auto | D1 "3. To monitor…". |
| PROC-5 Recovery escalation sequence | verified | auto | D1 "4 Debt recovery mechanisms". |
| PROC-6 Installment Agreement negotiation | verified | auto | D1 "F. Enter into an Agreement…". |
| PROC-7 Court Action process | verified | auto (court rules BR-30–35 are review) | D1 "C. Court Cases Filed"; D5 §1–7. |
| PROC-8 Enter Employer case into NIMS | verified | auto | D3 in full. |
| PROC-9 Enter Self-Employed case into NIMS | verified | auto | D4 in full. |
| PROC-10 Enter Employer Agreement case into NIMS | verified | auto | D2 in full. |
| PROC-11 Approve debt/agreement case | verified | auto | D2/D3/D4 "APPROVING…". |

### Regulations — all `review` + NEEDS SME CERTIFICATION (legal)

| id | verify | tier | note |
|---|---|---|---|
| REG-1 Cap. 36:01 (NI & SS Act) | verified in D1 | review · SME | D1 "#2 Cont…" quotes the Act. The **quotation** is attested; whether D1 quotes the statute accurately was **not** verified against the Act itself (the Act PDF `Laws of Guyana … Cap. 28.04–36.01` is in-corpus but out of this capability's tagged scope). Certify statutory citations before they anchor the interest/penalty rules. |
| REG-2 Collection of Contributions Reg. 19 (due date) | verified in D1 | review · SME | As above. Anchors BR-1 (deadline). |
| REG-3 s.41(1) (interest rate basis) | verified in D1 | review · SME | As above. Anchors BR-8/BR-9 (the interest-rate rule). |
| REG-4 s.44(4) (waiver/redetermine) | verified in D1 | review · SME | As above. Anchors BR-10/BR-11. |

### DataEntities

| id | verify | tier | note |
|---|---|---|---|
| DE-1 NPGLE case no. | verified | auto | D3 step 12. |
| DE-2 NPGLS case no. | verified | auto | D4 step 12. |
| DE-3 AGLE agreement no. | verified | auto | D2 step 17. |
| DE-4 Demand Notice | verified | auto | D1 "4 Debt…" A; D3/D4 APPROVING step 4 ("Enter screen 19 to print the Demand Notice"). No form code in source (see gap 13). |
| DE-5 Reminder Notice | verified | auto | D1 "4 Debt…" B. No code (gap 13). |
| DE-6 Final Demand Notice | verified | auto | D1 "4 Debt…" C; D5 step 1.a-b. No code (gap 13). |
| DE-7 Promissory Note | verified | auto | D1 "C. Court Cases Filed"; D2 steps 10–11. No code (gap 13). |
| DE-8 Inspector's Memo | verified | auto | D3 steps 3/7; D4 step 3. |
| DE-9 Plaint | verified | auto | D5 step 2. Court instrument — no NIS code (gap 13). |
| DE-10 Summons | verified | auto | D5 step 3. Court instrument — no NIS code (gap 13). |
| DE-11 Writ of Execution | verified | auto | D5 step 7. Court instrument — no NIS code (gap 13). |
| DE-12 Without Prejudice Receipt | verified | auto | D1 "Receipts used". |
| DE-13 Presumptive Debt Report | verified | auto | D1 "1. Establishing Debt Owed…". |
| **DE-14 EQ_1031 (Registration/Business Address screen 31)** | **verified — code contradicted** | **review** | D1 uses **EQ_1031** three times; D4 step 4 uses **EQ_1031**; but **D3 step 4 uses BOTH "EQ_2031" AND "EQ_31"** in the same sentence. Near-certain typo cluster in D3; canonical is EQ_1031. Recorded, **not merged**. See contradiction C-1. Low-stakes but confirm with NIMS/SME before Composer treats DE-14 as one canonical screen. |
| **DE-15 EQ_1036 / IP_1036 (screen 36 SE assessed income/business address)** | **verified — code contradicted** | **review** | D1 section C uses **IP_1036**; D4 step 5 uses **EQ_1036** for the same screen. The Excavator captured both in the code field but did **not** flag the conflict. See contradiction C-2. Confirm with NIMS/SME. |
| DE-16 EQ_2036 (Notes, Employer) | verified | auto | D1 "Some Important Screens" A/B. |
| DE-17 EQ_1035 (Notes, Self-Employed) | verified | auto | D1 "Some Important Screens" C. |
| DE-18 CN_4700 (Non/Under Payments Agreements) | verified | auto | D2 step 4. |
| DE-19 CN_4327A (Arrears, auto-calc) | verified | auto | D3 step 14. |
| DE-20 CN_4327B (Documents) | verified | auto | D3 step 16. |
| DE-21 CN_7327 (Debt Maintenance Non/Under Payment) | verified | auto | D3 step 20; D4 step 19. |
| DE-22 EQ_1046 / EQ_1051 (verify no payment, SE) | verified | auto | D4 BEFORE-ENTERING step 6. (Note: D3 step 6 uses "screen 44" for the employer equivalent — not extracted as an entity; not a conflict, different persona path.) |

### BusinessRules

High-stakes = deadlines, contribution thresholds/rates, debt/interest calculation, statutory
discretion, waiver thresholds. Court/enforcement rules are tiered `review` (err toward review;
they govern litigation and property seizure).

| id | subject | verify | tier | note |
|---|---|---|---|---|
| BR-1 | Due by 15th; late thereafter | verified | review · SME | Deadline. D1 "Responsibility…" + REG-2. |
| BR-2 | Interest accrues from 16th; next working day if holiday | verified | review · SME | Deadline/accrual. D1 "Responsibility…" ("at the current rate" — rate not stated, see gap 4). |
| BR-3 | Current-year window Dec→Nov; DMU manages earlier | verified | review · SME | Defines contribution-year boundary + DMU/Compliance jurisdiction. D1 "Responsibility…". |
| BR-4 | Presumptive Debt Report → Compliance/Inspector | verified | auto | D1 "1. Establishing Debt Owed…". |
| BR-5 | Real debt = contributions + interest (monthly calc) | verified | review · SME | Debt computation core. D1 "2. Calculate the Real Debt". |
| BR-6 | Interest frozen once real debt determined; pay established sum | verified | review · SME | Debt computation. **Directly contradicted in spirit by an intent statement on the same slide** (3-month freeze then recalc) — see contradiction C-3. Likely a known pain point, not a settled keep-as-is rule. |
| BR-7 | Office total = sum of individual real debts | verified | review · SME | Aggregation calc. D1 "2. Calculate the Real Debt". |
| BR-8 | Interest = Contribution × Rate × Months late | verified | review · SME | The interest formula. D1 "#2 Cont…". |
| BR-9 | Rate = commercial-bank overdraft rate (or prescribed); exact figure not stated | verified | review · SME | **The unresolved interest-rate parameter (gap 4).** Confirmed: no numeric % anywhere in D1–D5. Finance Controller supplies it. Do not guess — `defer — needs SME`. |
| BR-10 | Board may waive/redetermine for non-deliberate error (s.44(4)) | verified | review · SME | Statutory discretion. D1 "#2 Cont…". |
| BR-11 | Waiver to Chairman; subcommittee decides if ≤ $250,000 | verified | review · SME | Authority threshold. D1 "#2 Cont…". |
| BR-12 | Categorization dimensions | verified | auto | Descriptive. D1 "3. To monitor…". |
| BR-13 | Definitions: underpayment vs non-payment | verified | auto | Definitional. D1 "3. To monitor…". |
| BR-14 | Escalation order Demand→Reminder→Final→visit→campaigns | verified | auto | D1 "4 Debt…". Lettering A,B,C,(blank),E is a source-internal quirk (C-4), not a fact conflict — faithfully extracted. |
| BR-15 | Rates: 14% employer (5.6/8.4), 12.5% self-employed | verified | review · SME | Contribution rates feeding debt calc. D1 "Things that can contribute to Queries". |
| BR-16 | Insurable ceiling eff. 1 Jan 2020: monthly 256,800→280,000; weekly 59,262→64,615; in effect June 2026 | verified | review · SME | Ceiling feeding calc. D1 "Things that can contribute to Queries". |
| BR-17 | Agreement Committee determines "inactive" classification | verified | auto | D1 "F…". |
| BR-18 | Two repayment options (full / installments) | verified | auto | D1 "F…". |
| BR-19 | Non-settlement → legal action | verified | auto | D1 "F…". |
| BR-20 | Court triggers (seized-record non-pay, no Promissory Note, agreement breach) | verified | review | Legal-consequence trigger. D1 "C. Court Cases Filed". |
| BR-21 | Court action blocks offsetting current payments vs prior debt | verified | auto | D1 "C…". |
| BR-22 | Direct receipt vs Without-Prejudice receipt | verified | auto | D1 "Receipts used". |
| BR-23 | Payment assignment (immediate vs "other payment") | verified | auto | D1 "Receipts used". |
| **BR-24** | Pre-entry verification | **verified — partial mismatch** | **review** | Registration/address match + no-existing-payment are attested for **both** D3 & D4. But **"confirm employer status is Active" is in D3 (employer) step 4 only; D4 (self-employed) contains NO such check.** The rule as written over-generalizes to self-employed. Scope correction: split the Active-status clause to employer-only. See gap ledger. |
| BR-25 | Case entry F→E, NP, received=memo stamp, process=received | verified | auto | D3 steps 1–9; D4 steps 1–9. |
| BR-26 | Arrears screen auto-calcs contribution/months/interest | verified | auto | D3 step 14; D4 step 13. |
| BR-27 | Approve: verify vs schedules, enter A + US, print Demand Notice | verified | auto | D2/D3/D4 "APPROVING…" ("11, then A, then US"; "screen 19 to print the Demand Notice"). |
| BR-28 | Agreement fields (period, amount, installments, adjustment, status) | verified | review | Money-bearing agreement terms. D2 steps 9–15. |
| BR-29 | NP linkage: total owed = initial owed − initial payment | verified | review · SME | Money calc/formula. D2 step 19. |
| BR-30 | Pre-filing investigation; in-person service of Final Demand/Reminder | verified | review | Legal process. D5 step 1.a-b. |
| BR-31 | NIS files Plaint via GM, pays filing fee; Plaint content reqs | verified | review · SME (legal) | Statutory filing + fee. D5 step 2. Certify with Legal Advisor. |
| BR-32 | Service of Plaint/Summons; analyst accompanies Bailiff | verified | review | Legal process. D5 step 3. |
| BR-33 | Settle-before-hearing withdrawal; default in absence | verified | review | Legal rights consequence. D5 step 4. |
| BR-34 | Trial before Magistrate; appeal to Full Court | verified | review | Legal rights consequence. D5 steps 5–6. |
| BR-35 | Writ of Execution; seize property excl. tools of trade; levy costs | verified | review · SME (legal) | Property seizure. D5 step 7. Certify with Legal Advisor. |

---

## Certified edges (JSON contract — 71 edges)

All 71 JSON edges trace to source and are **verified**. Tiering follows the stakes of the endpoints.

**`tier: review` edges (21)** — inherit review because they encode a high-stakes rule/regulation/
calculation relationship or touch a code-contradicted entity:

`PROC-1→BR-1`, `PROC-1→BR-2`, `PROC-1→BR-3`, `PROC-3→BR-5`, `PROC-3→BR-6`, `PROC-3→BR-7`,
`BR-8→REG-1`, `BR-9→REG-2`, `BR-9→REG-3`, `BR-10→REG-4`, `ACT-8→PROC-3` (supplies_rate),
`ACT-9→ACT-10` (waiver delegation ≤$250k), `PROC-7→BR-20`, `PROC-8→BR-24`, `PROC-9→BR-24`,
`PROC-10→BR-28`, `PROC-10→BR-29`, `PROC-8→DE-14`, `PROC-9→DE-14`, `PROC-9→DE-15`, `ACT-18→BR-22`.

**`tier: auto` edges (50)** — the remaining actor→process, process→document, process→system, and
process-sequence edges (all plainly attested from the procedure/court docs).

**Housekeeping (not a source issue) — markdown/JSON drift in `01_asis.md`:** the prose edge table
lists two edges the JSON block omits: `ACT-19 (Defaulter) requests ACT-9 (Chairman)` and
`ACT-14 (Magistrate) issues judgment`. Because the JSON is the machine contract the Composer
consumes, these two are **not carried**. The "defaulter requests waiver" relation is in any case a
mild inference (D1 names the addressee, not the requester). Flag for the Composer; no re-extraction
needed unless the human wants either edge restored (that would loop back to the Excavator).

---

## Certification tally

- **Nodes:** 93 total — **64 `auto`**, **29 `review`** (of which **19 carry NEEDS SME CERTIFICATION**:
  REG-1/2/3/4 + BR-1/2/3/5/6/7/8/9/10/11/15/16/29/31/35).
- **Edges:** 71 total (JSON contract) — **50 `auto`**, **21 `review`**.
- **Fabricated:** 0. **Hard mismatch:** 0. **Partial mismatch / over-generalization:** 1 (BR-24).
  **Weakly-attested (intent-adjacent):** 1 (ACT-18). **Code contradictions:** 2 (DE-14, DE-15).
- No high-stakes rule is certified `auto`. No uncertified high-stakes rule may pass to the Composer.

See `02_contradictions.md` and `02_gap_ledger.md`.

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch (quarantine / correct):**
- Fabricated: **none**.
- Hard mismatch: **none**.
- Partial mismatch — **BR-24**: "employer status is Active" is D3/employer-only; the rule wrongly
  extends it to D4/self-employed. Tiered `review`; scope-correction noted (do not certify the
  self-employed Active-status clause).
- Weakly-attested — **ACT-18 (Cashier)**: named in-source only inside intent-adjacent efficiency
  narration; tiered `review`.

**Contradictions (see `02_contradictions.md`, never merged):**
- C-1 — screen-31 code: **EQ_1031** (D1 ×3, D4) vs **EQ_2031 / EQ_31** (D3 step 4). [DE-14]
- C-2 — screen-36 SE code: **IP_1036** (D1) vs **EQ_1036** (D4 step 5). [DE-15] *(new — Excavator did
  not flag this one)*
- C-3 — interest-freeze duration: BR-6 as-is (frozen indefinitely) vs same-slide intent (3-month
  freeze then recalc). Cross-mode tension, not a same-mode fact conflict — routed to Listener/Arbiter.
- C-4 — D1 "4 Debt recovery mechanisms" lettering (A,B,C,—,E; "C" reused) — source-internal quirk,
  faithfully extracted; no fact conflict.

**NEEDS SME CERTIFICATION (19 items) — may not pass to Composer until certified:**
- Legal/statutory (Legal Advisor): REG-1, REG-2, REG-3, REG-4, BR-31, BR-35.
- Finance/calculation (Finance Controller / Debt Recovery Manager): BR-1, BR-2, BR-3, BR-5, BR-6,
  BR-7, BR-8, **BR-9 (the unresolved interest rate — `defer — needs SME`, do not guess)**, BR-10,
  BR-11, BR-15, BR-16, BR-29.

**Tier counts:** nodes 64 auto / 29 review; edges 50 auto / 21 review. The **auto-carry sampling
rate is a gate parameter the human must set** before the Arbiter batch-approves the auto tier.

STOP. Do not run Listener / Benchmarker / Arbiter until this gate is signed off.

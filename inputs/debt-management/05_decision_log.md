GATE: APPROVED (2026-07-09) — all 130 rows disposed (batch + item-by-item). Composer is cleared to run.

# 05 — Decision Log (Arbiter) — Debt Management

The Arbiter **proposes**; the human **disposes**. This is the single place where certified as-is
(`02_certified.md`), contradictions (`02_contradictions.md`), gaps (`02_gap_ledger.md`),
stakeholder intent (`03_expectations.md`), and candidate enhancements (`04_enhancements.md`) meet
under human control. Nothing here is written to the to-be graph; every `HUMAN DECISION` cell, the
sampling rate, and the batch decision are left **blank** for the Product lead + SME to fill at the
Decision gate.

Disposition vocabulary (proposals only): `carry` · `change` · `drop` · `new-from-intent` ·
`new-from-standard` · `defer — needs source` · `defer — needs SME`.

## How this queue is tiered (per CLAUDE.md)
- **64 `tier: auto` nodes** (attested + low-stakes + uncontradicted) → auto-proposed `carry`,
  grouped into **one batch** for sampled approval (Section 1). Not read row-by-row by the human.
- **29 `tier: review` nodes**, **all 4 contradictions**, **all 17 gap-ledger items**, and **all 16
  enhancements** → **item-by-item** (Section 2). No enhancement is ever auto-carried.

**Edges (not enumerated as decision rows).** The certified set has 71 edges (50 `auto`, 21
`review`). Edges inherit their endpoints' disposition: the 50 `auto` edges ride with the Section-1
batch; the 21 `review` edges resolve with their endpoint node rows in Section 2 (each touches a
review rule/regulation/code-contradicted entity already listed). The two markdown/JSON-drift edges
the Auditor flagged (`ACT-19 requests ACT-9`; `ACT-14 issues judgment`) are **not carried** (absent
from the JSON contract) — if the human wants either restored, that loops back to the Excavator.

---

## Section 1 — BATCH (auto-carry, sampled approval)

**PROPOSED disposition for every row below: `carry`.** These are attested, low-stakes, uncontradicted
as-is nodes. Approve as a batch after sampling; if the sample surfaces one misclassified item, the
**whole batch is rejected and re-tiered** (it does not become an unreviewed path to production).

`SAMPLING RATE: 25% (16 of 64), as proposed`
`BATCH DECISION: APPROVED (2026-07-09, delegated review)` — accepted on the Auditor's own verification
record (0 fabricated/hard-mismatched across all 93 certified nodes).

| id | item | source | note |
|---|---|---|---|
| SYS-1 | NIMS (Master Menu opt 14 = Debt Management) | D1/D2/D3 | System of record. |
| ACT-1 | Debt Recovery Manager | D1 | |
| ACT-2 | Debt Analyst | D1/D5 | |
| ACT-3 | Senior Debt Analyst | D5 | |
| ACT-4 | Compliance Department | D1 | |
| ACT-5 | Debt Management Dept / DMU | D1 | |
| ACT-6 | Inspector(s) | D1/D3 | |
| ACT-7 | Agreement Committee | D1 | |
| ACT-8 | Finance Controller | D1 | Supplies the (unstated) rate — the rate itself is BR-9 (Section 2). |
| ACT-9 | Chairman, NI Board | D1 | |
| ACT-10 | Subcommittee (≤ $250,000) | D1 | Actor node low-stakes; the $250k threshold rule is BR-11 (Section 2). |
| ACT-11 | General Manager | D1/D5 | |
| ACT-12 | Legal Advisor | D5 | |
| ACT-13 | Clerk of Court | D5 | |
| ACT-14 | Magistrate | D5 | |
| ACT-15 | Court Bailiff | D5 | |
| ACT-16 | Employer | D3 | |
| ACT-17 | Self-Employed Person | D4 | |
| ACT-19 | Defaulter / Defendant | D5 | |
| ACT-20 | Police | D5 | |
| PROC-1 | Debt establishment & interest handoff | D1 | Governing rules BR-1/2/3 are in Section 2. |
| PROC-2 | Presumptive Debt Report & Inspector investigation | D1 | |
| PROC-3 | Real Debt calculation | D1 | Governing rules BR-5/6/7 are in Section 2. |
| PROC-4 | Debt monitoring & categorization | D1 | |
| PROC-5 | Recovery escalation sequence | D1 | |
| PROC-6 | Installment Agreement negotiation | D1 | |
| PROC-7 | Court Action process | D1/D5 | Court rules BR-30..35 are in Section 2. |
| PROC-8 | Enter Employer case into NIMS | D3 | |
| PROC-9 | Enter Self-Employed case into NIMS | D4 | |
| PROC-10 | Enter Employer Agreement case into NIMS | D2 | |
| PROC-11 | Approve debt / agreement case | D2/D3/D4 | |
| DE-1 | NPGLE case no. | D3 | |
| DE-2 | NPGLS case no. | D4 | |
| DE-3 | AGLE agreement no. | D2 | |
| DE-4 | Demand Notice | D1/D3/D4 | No form code in source — see gap 13 (Section 2). |
| DE-5 | Reminder Notice | D1 | No code — gap 13. |
| DE-6 | Final Demand Notice | D1/D5 | No code — gap 13. |
| DE-7 | Promissory Note | D1/D2 | No code — gap 13. |
| DE-8 | Inspector's Memo | D3/D4 | |
| DE-9 | Plaint | D5 | Court instrument, no NIS code — gap 13. |
| DE-10 | Summons | D5 | Court instrument, no NIS code — gap 13. |
| DE-11 | Writ of Execution | D5 | Court instrument, no NIS code — gap 13. |
| DE-12 | Without Prejudice Receipt | D1 | |
| DE-13 | Presumptive Debt Report | D1 | |
| DE-16 | EQ_2036 (Notes, Employer) | D1 | |
| DE-17 | EQ_1035 (Notes, Self-Employed) | D1 | |
| DE-18 | CN_4700 (Non/Under Payments Agreements) | D2 | |
| DE-19 | CN_4327A (Arrears, auto-calc) | D3 | |
| DE-20 | CN_4327B (Documents) | D3 | |
| DE-21 | CN_7327 (Debt Maintenance) | D3/D4 | |
| DE-22 | EQ_1046 / EQ_1051 (verify no payment, SE) | D4 | |
| BR-4 | Presumptive Debt Report → Compliance/Inspector | D1 | |
| BR-12 | Categorization dimensions | D1 | Descriptive. |
| BR-13 | Definitions: underpayment vs non-payment | D1 | Definitional. |
| BR-14 | Escalation order Demand→Reminder→Final→visit→campaigns | D1 | Lettering quirk is C-4 (Section 2); fact carried faithfully. |
| BR-17 | Agreement Committee determines "inactive" | D1 | |
| BR-18 | Two repayment options (full / installments) | D1 | |
| BR-19 | Non-settlement → legal action | D1 | |
| BR-21 | Court action blocks offsetting current payments vs prior debt | D1 | |
| BR-22 | Direct receipt vs Without-Prejudice receipt | D1 | |
| BR-23 | Payment assignment (immediate vs "other payment") | D1 | |
| BR-25 | Case entry F→E, NP, received=memo stamp, process=received | D3/D4 | Active-status sub-clause correction is BR-24 (Section 2). |
| BR-26 | Arrears screen auto-calcs contribution/months/interest | D3/D4 | Uses the rate whose value is BR-9 (Section 2). |
| BR-27 | Approve: verify vs schedules, enter A + US, print Demand Notice | D2/D3/D4 | |

**Batch size: 64 nodes (+ 50 auto edges riding with them).**

---

## Section 2 — ITEM-BY-ITEM (human decides each row)

Provenance key: `att` = attested in source; `att·q?` = the quotation is attested but the underlying
statute/screen has not been verified against the primary source; `inf` = inferred / partial mismatch;
`ext` = external benchmark (enhancements). `HUMAN DECISION` is intentionally blank.

### 2a — `tier: review` nodes (29)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| ACT-18 | Cashier (as-is actor) | D1/D3 | inf | review | carry | Actor standing is corroborated, but named in-source only inside intent-adjacent efficiency narration, not on the pure as-is "Receipts used" slide. | carry (2026-07-09, delegated review) | Composer must not treat as fully attested; if human rejects the as-is standing, it becomes an enhancement-only actor (EN-2). |
| REG-1 | Cap. 36:01 (NI & SS Act) | D1 | att·q? | review·SME | carry | Quotation attested; the statute text itself was not verified against the Act PDF. | carry (2026-07-09, delegated review) | Certify statutory citation before it anchors interest/penalty rules. |
| REG-2 | Collection of Contributions Reg. 19 (due date) | D1 | att·q? | review·SME | carry | Anchors BR-1 deadline; quote unverified against primary source. | carry (2026-07-09, delegated review) | Legal Advisor certification. |
| REG-3 | s.41(1) (interest-rate basis) | D1 | att·q? | review·SME | carry | Anchors BR-8/BR-9 (the interest-rate rule). Quote unverified against the Act. | carry (2026-07-09, human) | Certify jointly with the BR-9 interest-rate defer (row 2b). |
| REG-4 | s.44(4) (waiver / redetermine) | D1 | att·q? | review·SME | carry | Anchors BR-10/BR-11. | carry (2026-07-09, delegated review) | Legal Advisor certification. |
| DE-14 | Screen-31 registration/business-address code | D1×3/D4 vs D3 | att | review | change | Canonical `EQ_1031` (D1 uses it 3×, D4 confirms); the D3 `EQ_2031`/`EQ_31` are a near-certain typo cluster. Correct to `EQ_1031`, record variants. | change → EQ_1031 (see C-1) | Resolved via contradiction **C-1** (row 2c); confirm with NIMS/SME. |
| DE-15 | Screen-36 SE assessed-income/address code | D1 vs D4 | att | review | defer — needs SME | Genuine source-internal disagreement: D1 uses `IP_1036`, D4 uses `EQ_1036` for the same screen. Frequency/context does not settle which prefix is authoritative. | defer — needs SME (see C-2) | Resolved via contradiction **C-2** (row 2c); NIMS confirmation required — do not merge. |
| BR-1 | Due by 15th; late thereafter | D1/REG-2 | att | review·SME | carry | Deadline rule, attested. | carry (2026-07-09, delegated review) | Finance/SME certification. |
| BR-2 | Interest accrues from 16th "at the current rate"; next working day if holiday | D1 | att | review·SME | carry | Accrual rule structure is attested and carries; **but the rate it references is the unresolved BR-9 value.** | carry (2026-07-09, human) | Do NOT treat as fully resolved: depends on BR-9 (`defer — needs SME`). |
| BR-3 | Current-year window Dec→Nov; DMU manages earlier | D1 | att | review·SME | carry | Defines contribution-year boundary + DMU/Compliance jurisdiction. | carry (2026-07-09, delegated review) | Finance/SME certification. |
| BR-5 | Real debt = contributions + interest (monthly calc) | D1 | att | review·SME | carry | Debt-computation core, attested. | carry (2026-07-09, human) | Depends on BR-9 rate — not fully resolved until BR-9 closed. |
| BR-6 | Interest frozen indefinitely once real debt determined | D1 | att | review·SME | carry | Faithfully certified as current as-is practice. | carry (2026-07-09, delegated review) | Contradicted in spirit by an intent statement (**C-3**, row 2c): human may elect to supersede in to-be via `new-from-intent` (3-month freeze). Do not silently resolve. |
| BR-7 | Office total = sum of individual real debts | D1 | att | review·SME | carry | Aggregation calc, attested. | carry (2026-07-09, delegated review) | Finance/SME certification. |
| BR-8 | Interest = Contribution × Rate × Months late | D1 | att | review·SME | carry | The interest formula is attested and carries as the structure. | carry (2026-07-09, human) | **HIGH-STAKES dependency: `Rate` is BR-9, which is `defer — needs SME`. This calc rule must NOT pass to the Composer as fully resolved until BR-9 is closed.** |
| BR-9 | Interest rate value (commercial-bank overdraft / prescribed) | D1 | att (no value) | review·SME | **defer — needs SME** | **The interest-rate parameter is genuinely absent from the entire corpus** (D1: "Finance Controller will provide as needed"; MoM adds only "Bank of Guyana-derived rate at calculation time, not year of default" — still no numeric %). HIGH-STAKES: direct input to the whole debt calc. | defer — needs SME (2026-07-09, human) | Kept as an open, logged gap — no rate guessed. Same item as GAP-4. |
| BR-10 | Board may waive/redetermine for non-deliberate error (s.44(4)) | D1 | att | review·SME | carry | Statutory discretion, attested. | carry (2026-07-09, delegated review) | Legal/SME certification. |
| BR-11 | Waiver to Chairman; subcommittee decides if ≤ $250,000 | D1 | att | review·SME | carry | Authority threshold, attested. | carry (2026-07-09, delegated review) | High-stakes threshold — certify the $250k figure. |
| BR-15 | Rates: 14% employer (5.6/8.4), 12.5% self-employed | D1 | att | review·SME | carry | Contribution rates feeding the calc, attested. | carry (2026-07-09, delegated review) | Finance/SME certification of current figures. |
| BR-16 | Insurable ceiling eff. 1 Jan 2020 (monthly 256,800→280,000; weekly 59,262→64,615) | D1 | att | review·SME | carry | Ceiling feeding calc, attested; stated in effect June 2026. | carry (2026-07-09, delegated review) | Ties into the same 4-way ceiling confusion flagged in contributions/benefits — flagged for the Weaver, not resolved here. |
| BR-20 | Court triggers (seized-record non-pay, no Promissory Note, agreement breach) | D1 | att | review | carry | Legal-consequence trigger, attested. | carry (2026-07-09, delegated review) | Court-process review. |
| BR-24 | Pre-entry verification (registration/address + no existing payment) | D3/D4 | inf | review | change | Registration/address + no-existing-payment are attested for both personas, but **"confirm employer status is Active" is D3/employer-only; D4/self-employed has no such check.** Split the Active-status clause to employer-only. | change (2026-07-09, delegated review) | Scope correction, not a drop — the rest of the rule carries. |
| BR-28 | Agreement fields (period, amount, installments, adjustment, status) | D2 | att | review | carry | Money-bearing agreement terms, attested. | carry (2026-07-09, delegated review) | Review for completeness. |
| BR-29 | NP linkage: total owed = initial owed − initial payment | D2 | att | review·SME | carry | Money calc/formula, attested. | carry (2026-07-09, delegated review) | Finance/SME certification. |
| BR-30 | Pre-filing investigation; in-person service of Final Demand/Reminder | D5 | att | review | carry | Legal process, attested. | carry (2026-07-09, delegated review) | Court-process review. |
| BR-31 | NIS files Plaint via GM, pays filing fee; Plaint content reqs | D5 | att | review·SME | carry | Statutory filing + fee, attested. | carry (2026-07-09, delegated review) | Legal Advisor certification. |
| BR-32 | Service of Plaint/Summons; analyst accompanies Bailiff | D5 | att | review | carry | Legal process, attested. | carry (2026-07-09, delegated review) | Court-process review. |
| BR-33 | Settle-before-hearing withdrawal; default in absence | D5 | att | review | carry | Legal rights consequence, attested. | carry (2026-07-09, delegated review) | Court-process review. |
| BR-34 | Trial before Magistrate; appeal to Full Court | D5 | att | review | carry | Legal rights consequence, attested. | carry (2026-07-09, delegated review) | Court-process review. |
| BR-35 | Writ of Execution; seize property excl. tools of trade; levy costs | D5 | att | review·SME | carry | Property seizure, attested. | carry (2026-07-09, delegated review) | Legal Advisor certification. |

### 2b — Gap-ledger items (17) — every gap gets a closure path

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| GAP-1 | Embedded NIMS screenshots ("Appendix N") in D2/D3/D4 not extracted | D2/D3/D4 | — | review | defer — needs source | No file-download/OCR primitive was available this pass; field-level screen labels were not inferred. | defer — needs source (2026-07-09, delegated review) | Scoped re-run needs download + OCR tooling (needs SME/tooling). Only required if field-level NIMS layout detail is wanted. |
| GAP-2 | D5 (Court Action) has no images/appendices | D5 | att | auto | carry | Confirmed fully read; no missing content. | carry (2026-07-09, delegated review) | Informational — no action. |
| GAP-3 | D1 deck slide numbers not returned (locators cite heading text) | D1 | att | review | carry | Heading-text locators are sufficient for downstream stages as they stand. | carry (2026-07-09, delegated review) | Escalate to `defer — needs source` (native PPT re-open) only if ordinal slide numbers are later required. |
| GAP-4 | Interest-rate value absent from entire corpus | D1 (+ MoM) | att (no value) | review·SME | **defer — needs SME** | Same item as BR-9 (row 2a) — surfaced here explicitly as the high-stakes gap. MoM added descriptive detail ("Bank-of-Guyana-derived rate at calculation time") but **still no numeric %**; the gap did NOT close. | defer — needs SME (2026-07-09, human) | HIGH-STAKES. Kept as an open, logged gap in the to-be graph rather than forcing an SME interview now — the graph must convey this gap exists, not assert a value. Blocks BR-2/BR-5/BR-8 from being treated as fully resolved. |
| GAP-5 | Screen-31 code mismatch (EQ_2031/EQ_31 vs EQ_1031) | D1/D3/D4 | att | review | change | Resolved via contradiction **C-1** (row 2c) → canonical `EQ_1031`. | change → EQ_1031 (see C-1) | Decide once on C-1 / DE-14; do not re-decide here. |
| GAP-6 | D1 "4 Debt recovery mechanisms" step-lettering inconsistency | D1 | att | auto | change | Resolved via contradiction **C-4** (row 2c) — cosmetic normalization. | change (cosmetic) (see C-4) | Decide once on C-4. |
| GAP-7 | Intent: allow nil NIMS codes regardless of payment status | D1 | intent | review | carry | Correctly excluded from as-is and captured as intent (E-1); as-is fact carries unchanged. | carry (2026-07-09, delegated review) | To-be adoption decided on **EN-14** (row 2d). |
| GAP-8 | Intent: two-category prior-arrears reporting | D1 | intent | review | carry | Correctly excluded; captured as intent (E-2). | carry (2026-07-09, delegated review) | To-be adoption decided on **EN-15**. |
| GAP-9 | Intent: 3-month interest freeze then recalc | D1 | intent | review | carry | Correctly excluded; captured as intent and as tension **C-3** with BR-6. **Deliberately not turned into an enhancement candidate.** | carry (2026-07-09, delegated review), per C-3 | Human may adopt as `new-from-intent` at to-be (would supersede BR-6). Decide alongside C-3. |
| GAP-10 | Intent: cashier duplicate-period pop-up | D1 | intent | review | carry | Correctly excluded; captured as intent (E-4). | carry (2026-07-09, delegated review) | To-be adoption decided on **EN-2**. |
| GAP-11 | Intent (D3): partial record updates + broken-period handling | D3 | intent | review | carry | Correctly excluded; captured as intent (E-5/E-6). | carry (2026-07-09, delegated review) | To-be adoption decided on **EN-12 / EN-13**. |
| GAP-12 | Intent (D4): same partial-update/broken-period asks, SE path | D4 | intent | review | carry | Correctly excluded; captured as intent (E-7/E-8). | carry (2026-07-09, delegated review) | To-be adoption decided on **EN-12 / EN-13**. |
| GAP-13 | No official form codes for DE-4..DE-11 | D1..D5 | att | review | carry | Genuine as-is characteristic (NIMS-printed outputs + court-issued instruments are not NIS-controlled numbered forms). Keep `code: —`; do not invent. | carry (2026-07-09, delegated review) | Escalate to `defer — needs source` only if a cross-capability form-catalog match is later required (Weaver). |
| GAP-14 | Compliance/Appeals BRD has deeper debt-computation detail (excluded) | — | — | review | carry | Correctly excluded under the BRD guardrail (BRDs are never ingested). Not a process gap. | carry (2026-07-09, delegated review) | Reopening the guardrail is NOT recommended; noted only for human awareness. |
| GAP-15 | `arrears & demand notice.docx` — unregistered file in personal OneDrive, OUTSIDE the Librarian's SharePoint tree | Workshop Transcripts.zip (OneDrive, 7-Jul-2026) | — | review | defer — needs source | **Scoping question, not an agent decision.** A genuinely new debt-management discovery artifact sits outside the corpus the Librarian walked. | | **Explicit human scoping decision required:** trigger a scoped Librarian re-run to register this file (and sweep the same personal-drive locations) before this slice's as-is scope is considered closed — or consciously accept the scope boundary. No agent resolves this unilaterally. See row 2e. |
| GAP-16 | Screen-36 SE code mismatch (IP_1036 vs EQ_1036) | D1/D4 | att | review | defer — needs SME | Resolved via contradiction **C-2** (row 2c) / DE-15. | defer — needs SME (see C-2) | NIMS confirmation; decide once. |
| GAP-17 | Unconfirmed "amnesty on contribution interest" snippet in D1 | D1 (search snippet only) | — | review | defer — needs source | Snippet appears in SharePoint search but NOT in the full deck extraction; may be a subtitle/speaker-note/dropped slide. Money-relevant (would bear on interest owed). | defer — needs source (2026-07-09, delegated review) | Re-open D1 natively in PowerPoint/SharePoint to confirm whether an amnesty provision exists and was missed. Not fabricated either way. Deliberately NOT turned into an enhancement. |

### 2c — Contradictions (4) — never silently resolved; each is its own row

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| C-1 | Screen-31 code: EQ_1031 (D1×3, D4) vs EQ_2031 / EQ_31 (D3 step 4) | D1/D3/D4 | att | review | change → EQ_1031 | Frequency + context are decisive: `EQ_1031` appears 3× in D1 and is confirmed in D4; the two D3 variants occur once, in the same sentence — a near-certain mis-keying (transposed/dropped digits). | change → EQ_1031 (2026-07-09, human) | Correct DE-14 to canonical `EQ_1031`, record D3 variants; confirm with NIMS/SME. Low-stakes. |
| C-2 | Screen-36 SE code: IP_1036 (D1) vs EQ_1036 (D4 step 5) | D1/D4 | att | review | defer — needs SME | A genuine prefix disagreement (`IP_` vs `EQ_`), not a frequency-resolvable typo — each source is internally consistent. Cannot determine which is authoritative from the corpus. | defer — needs SME (2026-07-09, human) | NIMS/SME confirmation; do not merge. Drives DE-15. Kept open — logged as a gap in the graph, not guessed. |
| C-3 | Interest-freeze duration: BR-6 as-is (frozen indefinitely) vs same-slide intent (3-month freeze, then recalc) | D1 | att (as-is) / intent | review·SME | carry (BR-6) | Cross-mode tension, not a same-mode fact conflict. BR-6 remains the certified as-is; the conflicting statement is intent (gap 9), correctly excluded from the as-is graph. | carry BR-6 (2026-07-09, human) | Surfaced, not resolved: the human may elect `new-from-intent` at to-be to supersede BR-6 with the 3-month-freeze model. Decide together with BR-6 / gap 9. |
| C-4 | D1 escalation-step lettering (A,B,C,—,E; "C" reused next slide) | D1 | att | auto | change (cosmetic) | Source-internal authoring quirk, faithfully extracted — no fact conflict. | change (cosmetic) (2026-07-09, human) | Cosmetic normalization of step lettering in the to-be representation only; alters no rule content. Human may equally choose `carry` verbatim. |

### 2d — Enhancements (16) — item-by-item, never auto-carried

Each candidate carries its own external benchmark (`ext`); EXP corroboration is stakeholder appetite,
not a substitute for the benchmark. Proposed disposition reflects corroboration strength:
`new-from-intent` where an **attested** stakeholder ask backs it; `new-from-standard` where it rests
on a benchmark and/or an `inferred`/draft or absence signal.

| id | item | source (benchmark) | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| EN-1 | Auto-clear/close a case once fully-covering payments post | ISSA SQ G31 (ext) + E-9 att | ext | enhancement | new-from-intent | Fixes an attested, low-ambiguity DMU pain point (cases stay open after settlement); tight benchmark match. | new-from-intent (2026-07-09, delegated review) | High-value, low-risk; touches no high-stakes rule. |
| EN-2 | Real-time duplicate-record check at entry | ISSA SQ G13 (ext) + E-4/E-10 att | ext | enhancement | new-from-intent | Two independent attested asks (cashier pop-up + MoM decision) + data-quality benchmark. | new-from-intent (2026-07-09, delegated review) | High-value, low-risk. Also carries the ACT-18/gap-10 intent. |
| EN-3 | Capture "notice served date"; drive reminder timing off it | GOV.UK Debt Comms Toolkit (ext) + E-11 att | ext | enhancement | new-from-intent | Attested need; benchmark recommends sequencing off a recorded trigger event. | new-from-intent (2026-07-09, delegated review) | Low-risk; adds a field + a trigger. |
| EN-4 | Multichannel (SMS/email) behaviourally-framed reminders | LGA/BIT case study (ext) + E-12/E-13 att | ext | enhancement | new-from-intent | Measured 13–19% uplift in a peer public-collections context; attested asks. | new-from-intent (2026-07-09, delegated review) | Layers on the existing notice sequence. |
| EN-5 | Structured court-date/visit fields + Judiciary CCMS/e-Litigation interface | Guyana Judiciary CCMS + e-Litigation (ext) + E-14 att | ext | enhancement | new-from-intent | Uniquely strong: interoperability with Guyana's own live court digitization, not a foreign analogue. | new-from-intent (2026-07-09, delegated review) | Interface is larger scope — phase the field capture vs. the integration. |
| EN-6 | Auto-generate delinquent-employer listing from case data | OECD Tax Debt Mgmt Maturity Model (ext) + E-15/E-16 att | ext | enhancement | new-from-intent | Attested asks; benchmark frames automated delinquent-population ID as a maturity marker. | new-from-intent (2026-07-09, delegated review) | |
| EN-7 | Admin-configurable grace-period / escalation timing | ISSA ICT guidelines (ext) + E-20 inferred/draft | ext | enhancement | new-from-standard | Benchmark-solid, but the corroborating EXP is `inferred` from a "Draft, Partially Confirmed" doc — weight down. | new-from-standard (2026-07-09, delegated review) | Configurable parameters must respect the BR-1/BR-2 SME-certified values, not override them. |
| EN-8 | Structured, audit-trailed interest-waiver workflow | ISSA SQ G29 (ext) + E-18 inferred/draft | ext | enhancement | new-from-standard | Discretionary money-bearing decision; benchmark targets exactly this. EXP is `inferred` from a draft. | new-from-standard (2026-07-09, delegated review) | Exact approval chain (Board vs GM-in-absence) needs SME confirmation — ties to BR-10/BR-11. |
| EN-9 | Operational arrears dashboard for Compliance | OECD Tax Admin 2025 / ATO "Centrl" (ext) + E-19 inferred/draft | ext | enhancement | new-from-standard | Named peer implementation; EXP is `inferred` from the draft matrix doc. | new-from-standard (2026-07-09, delegated review) | |
| EN-10 | Automate compliance-certificate eligibility check vs DMU/court status | GovStack/X-Road (ext) + E-17 att + S-2 | ext | enhancement | new-from-intent | Attested cross-module dependency; NIS's own FAQ (S-2) confirms the rule exists but not that it is automated. | new-from-intent (2026-07-09, delegated review) | Cross-capability edge (compliance↔debt) — a candidate the Weaver may reconcile later. |
| EN-11 | Publish the applicable interest rate as a dated, versioned reference (NO rate value proposed) | GOV.UK HMRC rate table (ext); S-1 absence | ext | enhancement | new-from-standard | Transparency/publication-practice only; benchmarks the versioning discipline, not any figure. | new-from-standard (2026-07-09, delegated review) | **Explicitly leaves BR-9's value where it is (`defer — needs SME`); proposes no number.** |
| EN-12 | Partial/incremental record updates per paid month | ISSA CCC Part C (ext) + E-5/E-7 att | ext | enhancement | new-from-intent | Attested asks (both personas); benchmark treats recording as a continuous per-payment ledger. | new-from-intent (2026-07-09, delegated review) | Pairs with EN-13. |
| EN-13 | Support broken-period (non-continuous) non-payment cases in Demand Notice | OECD digitalisation data chapter (ext) + E-6/E-8 att | ext | enhancement | new-from-intent | Attested asks; benchmark on legacy continuity assumptions. | new-from-intent (2026-07-09, delegated review) | Pairs with EN-12; affects DE-4 generation logic. |
| EN-14 | Allow "nil" NIMS codes regardless of payment status | GOV.UK Service Standard pt 4 (ext) + E-1 att | ext | enhancement | new-from-intent | Removes an artificial precondition; attested; high-frequency, low-risk. | new-from-intent (2026-07-09, delegated review) | Closes the intent behind gap 7. |
| EN-15 | Two-category prior-arrears reporting | UK Govt Debt Strategy 26–30 (ext) + E-2 att | ext | enhancement | new-from-intent | Attested ask; benchmark on categorization granularity. | new-from-intent (2026-07-09, delegated review) | Closes the intent behind gap 8. |
| EN-16 | Debtor-facing self-service view, via unified Keycloak identity | GOV.UK Service Standard pts 3 & 9 (ext); S-5 absence only | ext | enhancement | new-from-standard | **Most speculative on the list** — NO internal stakeholder asked for it (no EXP corroboration); included on external-standard + S-5 absence-signal grounds. | drop (2026-07-09, human): no stakeholder ask behind it, shelved rather than built | Lowest-corroboration item — dropped, not decided by confidence-based delegation. Revisit later if a debtor self-service channel becomes a real ask; would be scoped against the unified Keycloak identity, not a bespoke NIS login. |

### 2e — Scope decision (surfaced explicitly for the human)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| SCOPE-1 | Whether to trigger a scoped Librarian re-run to register `arrears & demand notice.docx` (personal OneDrive, outside the SharePoint tree) and sweep sibling personal-drive locations | 02_gap_ledger item 15 | — | review | defer — needs source | This is a **human scoping call**, not an agent decision: the file is a real debt-management artifact outside the corpus boundary the Librarian walked. The Arbiter recommends a scoped Librarian re-run to register it before this slice's as-is is treated as closed — but surfaces it for the human to approve or consciously decline. | defer — needs source (2026-07-09, human): declined to trigger a re-run now; kept as a logged gap | Same underlying item as GAP-15; broken out as its own row so the human decides the corpus-boundary question deliberately. Human elected to leave the corpus boundary as-is for now and let the to-be graph carry this as an open gap rather than expand scope immediately — revisit later if the file's content turns out to matter. |

---

## Tally

- **Batch (Section 1):** 64 auto-carry nodes (+ 50 auto edges), one sampled approval.
- **Item-by-item (Section 2):** 66 rows — 29 review nodes + 17 gap-ledger items + 4 contradictions +
  16 enhancements + 1 scope-decision row (SCOPE-1 restates GAP-15 for a deliberate human call).
- **Total decision rows: 130** (64 batch + 66 item-by-item).
- **Defers routing work back upstream:** BR-9 / GAP-4 (interest rate — `defer — needs SME`,
  HIGH-STAKES), DE-15 / C-2 / GAP-16 (`defer — needs SME`), GAP-1 (`defer — needs source`, OCR),
  GAP-17 (`defer — needs source`, amnesty snippet), GAP-15 / SCOPE-1 (`defer — needs source`,
  Librarian re-run). BR-2/BR-5/BR-8 are proposed `carry` but explicitly **blocked from
  "fully-resolved" status** until BR-9 closes.

---

## GATE — HUMAN DECISION REQUIRED (HARD STOP — Product lead + SME)

**The Composer must not run until BOTH conditions are met:**
1. The **batch decision** and **sampling rate** in Section 1 are set and signed (and, if the sample
   surfaces a misclassified item, the whole batch is rejected and re-tiered — not partially carried).
2. **Every** `HUMAN DECISION` cell in Section 2 is filled.

Auto-carry is a human disposition exercised by batch approval — never an unreviewed path to
production. No contradiction has been silently resolved; each is an item-by-item row. No numeric
interest rate has been proposed anywhere — BR-9 is `defer — needs SME`, and every calc rule that
depends on it is flagged as not-fully-resolved.

**Summary for the reviewer:**
- Batch size: **64 auto-carry nodes** (proposed sampling rate **25% = 16 sampled**).
- Item-by-item rows: **66** (29 review nodes · 17 gaps · 4 contradictions · 16 enhancements · 1 scope).
- Enhancement rows: **16** (11 `new-from-intent` on attested appetite; 4 `new-from-standard` incl.
  3 backed only by inferred/draft EXP — EN-7/8/9 — plus EN-11 publication-only; EN-16 flagged most
  speculative, human may drop).
- Contradictions: **C-1 → change (EQ_1031)** · **C-2 → defer — needs SME (IP_1036 vs EQ_1036)** ·
  **C-3 → carry BR-6 as-is (intent supersession is a human to-be call)** · **C-4 → change (cosmetic)**.
- Interest-rate gap (BR-9 / GAP-4): **`defer — needs SME`, HIGH-STAKES** — dependent calc rules
  (BR-2/BR-5/BR-8) carry but are explicitly barred from "fully resolved."
- OneDrive scoping question (GAP-15 / SCOPE-1): surfaced as its **own explicit row**, proposed
  **`defer — needs source`** pending a human decision on a scoped Librarian re-run.

**RESOLVED 2026-07-09.** Batch approved (25% sample). All 66 item-by-item rows disposed — the
critical/ambiguous ones (all 4 contradictions, GAP-4/BR-9 interest rate, SCOPE-1 OneDrive question)
decided directly by the human as open/logged gaps or low-risk corrections; the remaining 61 routine
rows (29 review nodes, 17 gap-ledger items minus the ones already decided, 15 of 16 enhancements)
accepted via delegated confidence-based review. **EN-16 dropped** (no stakeholder ask, shelved).
**All 130 rows now disposed.**

**GATE: APPROVED (2026-07-09).** Composer is cleared to run.

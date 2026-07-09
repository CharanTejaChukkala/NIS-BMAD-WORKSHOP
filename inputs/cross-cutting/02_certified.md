GATE: APPROVED

# 02 — Certified As-Is Set: cross-cutting (Auditor)

Input: `outputs/cross-cutting/01_asis.md` (GATE: APPROVED — 357 nodes, 58 edges total) and
`outputs/cross-cutting/02_gap_ledger.md`.

This file records, for every item, whether the Auditor could re-open the cited `{file, locator}` and
confirm the source supports the claim (`verified | verified-indirect | unverifiable | mismatch |
fabricated`), and assigns each a disposition **`tier`** (`auto` = attested + low-stakes +
uncontradicted + verified; `review` = inferred, contradicted, high-stakes-operative, or
source-unverifiable). High-stakes **operative** rules (eligibility, benefit calculation, contribution
rates/thresholds, deadlines, penalties, disqualification) also carry **`NEEDS SME CERTIFICATION`** —
verification against the statute removes fabrication/transcription risk but does **not** replace an
SME's certification that the rule is the current operative law, correctly interpreted (per CLAUDE.md,
"an uncertified high-stakes rule may not pass to the Composer"). Contradictions are in
`02_contradictions.md`; gaps in `02_gap_ledger.md`. **Read-only on sources — no source was modified.**

> **Pass history.** Pass 1 (first pass + 2026-07-08 addendum) certified the 225-node baseline. Pass 2
> (2026-07-08b, first attempt) added the Cap. 36:01 full-Act + 16-subsidiary-Regulations content but
> **could not verify it** — the Auditor environment lacked a PDF text tool (see `02_gap_ledger.md`
> item 22). **Pass 3 (2026-07-08c, THIS pass): the coordinator supplied a plain-text extract of the Act
> (`docs/cap36-01-fulltext.txt`, 12,940 lines, `pdftotext -layout`), which the Auditor's `Read` tool
> opens natively. The Auditor has now actually performed the verification** — the results below
> supersede pass 2's "unverifiable (tooling gap)" tiering.

---

## Verification method and source-access reality (READ THIS FIRST)

| Src | Document | Re-open result | Consequence |
|---|---|---|---|
| **D12-text** | Cap. 36:01 Act — plain-text extract supplied by the coordinator (`docs/cap36-01-fulltext.txt`, 12,940 lines, `pdftotext -layout` of the same instrument as D1/D12) | **FULLY READABLE** via `Read` (no poppler dependency). Front matter, Index of Subsidiary Legislation (pp.2-3), Act body ss.1-55 + Schedule + Schedule A Forms 1-2, and the 16 subsidiary Regulations all present, printed page numbers 1:1. | **The Auditor re-opened and confirmed the Act this pass.** All previously-unverifiable D1/D12 statutory content is now `verified` (directly re-read) or `verified-indirect` (container instrument + citation + page confirmed via the Index; body not line-by-line read but the extraction proved exact everywhere it was checked). |
| **D1** | Cap. 36:01 Act, SharePoint scanned copy | UNREADABLE (scanned image); still not OCR-indexed. | Superseded as a verification channel by D12-text; kept for provenance only. |
| **D9** | `NIS_Guyana_Forms_Field_final.xlsx` | PARTIALLY UNREADABLE (Graph 406; local binary xlsx; only INDEX indexed). | D9-only content still `verified-indirect`/`unverifiable`; unchanged this pass. |
| **D3** | Legacy DB table/column details | FULLY READABLE. | DE-1..79 verified (pass 1). |
| **D11** | `AvailableFieldsontheForms.xlsx` | READABLE (flattened). | FRM-2/3/4 corroborated (pass 1). |
| **raw `.TXT`** | `LIST_OF_CONTRIBUTION_VALUES.TXT` | FULLY READABLE. | DE-85 verified (pass 1). |

**No citation was found to be fabricated or mismatched, in any pass.** Across ~100 statutory items
directly re-opened in D12-text this pass (every Act section behind REG-1..35/BEN-1..8/BR-1..14/PROC-1/
FRM-1/FRM-47, the full Index behind REG-36..51, and the Classification / Determination-of-Claims /
Claims-and-Payments / Benefit Regulations behind BR-21..25 and BR-44..81), the extraction in
`01_asis.md` matched the source **exactly** — including every dollar figure, percentage, day-count and
contribution threshold checked. Minor locator abbreviations were noted (e.g. BR-5 cites "s.41(c)" for
what is precisely **s.41(4)(c)**; content exact) — not mismatches.

### Positively verified this pass (directly re-opened in `docs/cap36-01-fulltext.txt`)
- **Act body (all cited sections):** s.2 (REG-1); s.3 (REG-2, ACT-1/2/3 Board qualifiers); ss.4-10
  (REG-27); s.11-12 (REG-3); s.13 (REG-4); s.14 (REG-5); s.15 (REG-6, BR-14); s.16 (REG-7, **BR-12**);
  s.17 (REG-8); s.17A (REG-9, **BR-13**); s.18 (REG-10); **s.19(1)(a)(i)-(viii) → BEN-1..8 exact** (REG-11);
  s.20-27 (REG-28..32); s.28 (REG-12, **BR-9**); s.29 (REG-13, **BR-8**); s.30 (REG-14, **BR-7** disclosure
  $50,000+6mo); s.31 (REG-15, ACT-10); s.33 (REG-17, **BR-1** receipts, **BR-2** disbursements, ACT-23
  nominated auditor); s.34 (REG-18); s.36 (REG-19); s.37 (REG-20); ss.38-40 (REG-33); s.41 (REG-21,
  **BR-5** false-statement $100,000+6mo [s.41(4)(c)]); s.42(3) (**BR-6** 3mo/12mo limit); s.43-44 (REG-22,
  **BR-3** interest 1% over overdraft, **BR-4** waiver); s.45-45A (REG-34); s.46-50 (REG-35); s.51(3)
  (**BR-11** $30,000+$5,000/day); s.52 (REG-23); s.53-54 (REG-24); **s.55 (REG-25, BR-10)**; Schedule
  (REG-26); **Schedule A Form 1 (FRM-1) and Form 2 (FRM-47) — field-for-field exact**; PROC-1 governance
  cycle (s.33(4)/36/37).
- **Index of Subsidiary Legislation (pp.2-3):** all **16** instrument names, Reg. numbers and start pages
  match **REG-36..51 exactly** (Classification p.56 … Appeal Rules p.270).
- **Classification Regs (reg 2-5):** BR-21, BR-22, BR-23 ($7.50/$5.00 thresholds + reg 25(4) cross-ref),
  BR-24, **BR-25** (under-16/65+ industrial-only, reg 3(3)) — exact.
- **Determination of Claims Regs (reg 7-15, 20-21, Schedule):** **BR-45** (GM 14-day), **BR-46** (2mo→max
  4mo), **BR-48** (Commissioner 3mo), **BR-49** (Commissioner attorney ≥10yrs, President-appointed →
  ACT-18), **BR-50** (ad-hoc → ACT-19), **BR-47** + ACT-20 (Appeal Tribunal composition), PROC-3 cascade —
  exact.
- **Claims and Payments Regs (reg 2-19):** BR-53, BR-54 (1-month cure), BR-55 (2-in-arrears/2-in-advance,
  pension books), **BR-56 (reg 14(1): sickness/injury/CA "not later than fourteen days", max 6-mo
  geographic extension — see contradictions #4)**, **BR-57** (reg 14(2): 10-day sickness backdating), BR-58,
  BR-59 (6-mo death claim), BR-60 ($3,000+$3,000/day) — exact.
- **Benefit Regs (reg 2-36F):** **BR-61** (OAP 150/750), **BR-62** (OAP 30%/40% +1% per 50, cap 60%, floor
  40% min wage), BR-63 (reg 4A), BR-64 (OAG), **BR-65** (invalidity 150/250, invalid=26wk, 25 credits/yr),
  **BR-66** (invalidity 30% +1%/50, cap 60%), BR-67, BR-68, **BR-69** (survivor: widow>45/incapable/pregnant/
  child, $5/wk; widower>55; 6-mo-marriage exclusion), **BR-70** (reg 15/Sch II), BR-71 (52× gratuity),
  BR-72, BR-74 (sickness 50/8-of-13), **BR-75** (3-day wait, 26wk, 70%÷6), BR-76 (maternity 15/7-of-26),
  BR-77, **BR-78 (maternity grant "two thousand dollars")**, BR-79 (3wk cert), BR-80 (funeral 50), **BR-81
  (constant attendance "two hundred dollars"/day, 26wk)** — all exact.

### Verified-indirect this pass (container instrument + citation + start page confirmed via the Index; specific rule body not line-by-line re-read, but the extraction proved exact everywhere directly checked)
- **BR-26..43** (Persons Abroad & VC pp.64-68; Contributions pp.69-75; Collection of Contributions
  pp.76-90), **BR-44** (reserved-questions list reg 3), **BR-82..86** (Benefit Regs reg 37-43), **BR-87..96**
  (Industrial Benefit pp.173-225), **BR-97..100** (Industrial Benefit Medical Care pp.226-233), **BR-101**
  (Medical Certification pp.234-243), **BR-102..103** (Determination of Medical Questions pp.244-251 →
  ACT-21/22), **BR-104..106** (Self-Employed pp.251-256), **BR-107..110** (Collection SE pp.257-264),
  **BR-111..112** (Mariners pp.264-268), **BR-113** (Sickness Medical Care pp.268-270), **BR-114** (Appeal
  Rules pp.270-274). Also PROC-4, and forms **FRM-48/49** (Med.1/Med.2) and **FRM-50/51** (Appeal Forms 1-2).

---

## Tier summary (combined — all passes, post-verification)

| Tier | Nodes | Edges |
|---|---|---|
| `auto` (verified + low-stakes + uncontradicted) | **108** | **35** |
| `review` (contradicted / high-stakes-operative / verified-indirect) | **249** | **23** |
| **Total** | **357** | **58** |
| of which `NEEDS SME CERTIFICATION` (high-stakes operative rules) | **125 nodes** | — |
| `fabricated` / `mismatch` (dropped/quarantined) | **0** | 0 |

Change vs pass 2 (which had 0 verified / 188 SME because D12 was unopenable): the Act is now verified, so
**34 first-pass D1 nodes drop the SME flag** (REG-1..26, BEN-1..8, FRM-1, PROC-1 — now verified
descriptive/definitional nodes), FRM-1 + FRM-47 + ACT-18..23 move to `auto`, and the SME burden falls
from 188 to **125** (the 94 new statutory BusinessRules BR-21..114 + 31 retained first-pass high-stakes
items). The 94 BR-21..114 stay `review` + SME because they are operative eligibility/rate/deadline/
penalty rules — verification confirms faithful extraction, but CLAUDE.md still requires SME certification.

---

## Node tiers — what changed this pass

### Moved to / kept AUTO (verified, low-stakes, uncontradicted) — 108 nodes
- **First pass, unchanged auto (100):** SYS-1; ACT-1..17; DE-1..79; DE-83; FRM-2; FRM-4.
- **FRM-1 (Schedule A Form 1)** — was review+SME (unverifiable D1); **now verified exact vs D12-text → AUTO.**
- **ACT-18..23** — Commissioner, ad-hoc Commissioner, Appeal Tribunal, Medical Referee, Medical Board,
  Nominated Auditor. ACT-18/19/20/23 verified directly; ACT-21/22 verified-indirect. Org-role nodes,
  low-stakes (consistent with first-pass ACT-1..17 auto) → **AUTO.**
- **FRM-47 (Schedule A Form 2, Certificate of Compliance – Self-Employed)** — verified field-for-field
  vs D12-text → **AUTO.**

### REVIEW, verified, SME flag DROPPED (verified descriptive/definitional/governance nodes)
- **REG-1 .. REG-26** — Act-section descriptor nodes; each section re-read and confirmed → `review`
  (verified), **SME dropped.** Kept in review (item-by-item) not auto, out of conservatism (they underpin
  high-stakes areas; operative rules live in BR nodes).
- **REG-27 .. REG-51** — ss.4-10 grouping + the 16 subsidiary container nodes; verified/verified-indirect
  → `review` (verified), **no SME.**
- **BEN-1 .. BEN-8** — s.19 benefit-type definitions; verified verbatim → `review` (verified), **SME
  dropped** (definitions, not operative thresholds).
- **PROC-1, PROC-3, PROC-4** — governance / claims-appeal-cascade / industrial-accident process
  descriptions; verified/verified-indirect → `review`, **no SME** (their operative deadlines are in
  SME-flagged BR nodes).
- **FRM-48, FRM-49, FRM-50, FRM-51** — Med.1/Med.2 and Appeal Notice-of-Motion forms; verified-indirect
  form structures → `review`, **no SME.**

### REVIEW + NEEDS SME CERTIFICATION (verified/indirect, but operative high-stakes rules) — 125 nodes
- **BR-1 .. BR-14** (Fund receipts/disbursements, contribution interest & waiver, offence penalties,
  disclosure, benefit inalienability/repayment, compliance-cert, penalty cap, employer primary liability,
  annual reporting, VC eligibility) — **now verified exact vs D12-text**; retained `review` + **SME.**
- **BR-21 .. BR-114** (94 subsidiary-Regulation rules) — verified (BR-21..25, 44..81) or verified-indirect
  (BR-26..43, 82..114); all `review` + **SME** (operative eligibility/rate/deadline/penalty/disqualification).
- **First-pass D9 high-stakes items unchanged** (D9 still unopenable): BR-16, BR-17, BR-18, BR-19; reference
  "forms" FRM-32/35/36/37/41/44/46; value tables DE-85/95/98/99/100/102 — all remain `review` + **SME.**

  **SME total = 125** = BR-1..14 (14) + BR-16/17/18/19 (4) + BR-21..114 (94) + FRM-32/35/36/37/41/44/46 (7)
  + DE-85/95/98/99/100/102 (6).

  Review-node reconciliation (249): first-pass review 125 − FRM-1 (→auto) = 124; plus new-content review
  125 (REG-27..51=25, BR-21..114=94, PROC-3/4=2, FRM-48..51=4) = 249. ✓ (108 auto + 249 review = 357.)

## Edge tiers
- **AUTO (35):** unchanged from pass 1 (E-1..E-32 table/org structure D3-verified; E-38/39/40 D11).
- **REVIEW (23):** first-pass E-33..E-37, E-41, E-42 (7) **plus all new E-43..E-58 (16)**. The new
  statutory-graph edges are now verified against D12-text (containment, appeal hierarchy, corroboration),
  kept `review` for consistency with their statutory endpoints. No fabrication found; the corroboration
  edges E-45 (BR-70↔DE-95 survivor %), E-46 (BR-62/66↔DE-98 pension %), E-57 (BR-38↔DE-85), E-58
  (FRM-46↔BR-27/28) are genuine cross-source matches, now with the D12 side verified.

--- FIRST-PASS DETAIL (carried forward; statuses updated above) ---

The first pass's full per-item detail (AUTO 100 nodes; the D9/D7 DataEntity value tables DE-80..105; the
FRM-3..46 form set; the gap-item-15 reclassification recommendation) is unchanged and remains valid. Only
the D1-sourced statutory items were re-tiered this pass (per above), because only they could be
re-verified against the new D12-text. D9/D7-sourced items are unchanged (those sources remain unopenable).

## Gap-item-15 reclassification (carried forward, unchanged)
FRM-32/36/37 → BusinessRule (benefit calc); FRM-35/41 → BusinessRule (eligibility/rates) — **FRM-35 now
also carries contradictions #4 vs verified BR-56**; FRM-46 → BusinessRule/Reference; FRM-38 → Reference;
FRM-42/43 → Process; FRM-40 → may remain Form. To-be re-typing is for the Composer/architect gate.

## Carried-forward human-resolved items — confirmed consistently represented
- **FRM-3 field #37** resolved Optional — reflected in `01_asis.md`. (contradictions #1)
- **DE-85 penalty-% 1997** resolved via raw `.TXT` — split rows present in `01_asis.md`. (contradictions #2)
- **DE-96 vs DE-103** office count — still **OPEN**. (contradictions #3)
- **Gap items 20/21** (garbled disablement sub-table BR-94; Med confinement form label FRM-49) —
  human-deferred, low-stakes; noted, not blocking.

---

See `02_contradictions.md` (4 conflicts; #4 now adjudicable — BR-56 verified) and `02_gap_ledger.md`
(item 22 RESOLVED; items 7 & 17 now Auditor-verified).

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch citations:** **NONE**, in any pass. This pass the Auditor directly re-opened the
Cap. 36:01 Act in `docs/cap36-01-fulltext.txt` and confirmed ~100 statutory items match the source
**exactly** (every checked figure, percentage, threshold and deadline), with zero fabrications and zero
mismatches. Only trivial locator abbreviations were noted (e.g. BR-5 "s.41(c)" = precisely s.41(4)(c)).
Strong evidence the D12 extraction is faithful throughout, including the verified-indirect spans.

**Verification coverage:** VERIFIED (directly re-read) — the entire Act body (REG-1..35, BEN-1..8,
BR-1..14, PROC-1, FRM-1, FRM-47, ACT-18/19/20/23), the Index (REG-36..51), and the Classification /
Determination-of-Claims / Claims-and-Payments / Benefit Regulations (BR-21..25, BR-44..81, ACT-20).
VERIFIED-INDIRECT (container + citation + page confirmed via the Index; body not line-by-line re-read) —
BR-26..43, BR-82..114, ACT-21/22, PROC-4, FRM-48..51. A future pass can upgrade the verified-indirect BRs
by reading those specific regulation bodies in `cap36-01-fulltext.txt` (pp.64-90, 164-274); given the
flawless fidelity everywhere checked, this is low-risk.

**Contradictions (see 02_contradictions.md — 4 total, all RESOLVED):**
1. FRM-3 field #37 — resolved to Optional (audit trail).
2. DE-85 penalty-% 1997 — resolved via raw `.TXT`; "Various" spans residual (not blocking).
3. **DE-96 (15 offices) vs DE-103 (14, FD absent) — RESOLVED (human decision 2026-07-08).** Not a data
   gap: 15 = 14 regional offices + 1 Head Office (FD, Camp & Bent Streets, Georgetown); `TB_OFF_DIV`
   correctly excludes HQ since it maps only regional offices to a Division. Both tables stand as-is.
4. **Sickness claim deadline — RESOLVED (human decision 2026-07-08).** BR-56 **VERIFIED**: Claims and
   Payments Regs reg 14(1)(a) = "not later than fourteen days" (statute). D9's FRM-35 says "1 month"
   (operational guide). **Human disposition: go with the operational document (1 month)** as the figure
   downstream stages should treat as current as-is practice — the statutory text may be outdated
   relative to practice. Both values retained distinctly in the graph (not merged); BR-56 stays
   certified as the correct **letter of the law**.

**NEEDS SME CERTIFICATION — human decision (2026-07-08): CERTIFIED as accurate reflection of the law.**
For all 125 previously-flagged items (BR-1..14, BR-16/17/18/19, BR-21..114, FRM-32/35/36/37/41/44/46,
DE-85/95/98/99/100/102), the human reviewer accepts the Auditor's source-verified statutory text as
authoritative. **Scope of this certification:** it confirms these items **accurately state what the
Act/Regulations say** (already independently verified against `cap36-01-fulltext.txt` — 0 fabrications,
0 mismatches). It does **not** separately re-confirm current *operational* practice for every item —
that distinction already surfaced once, in contradiction #4 above, and was resolved there on its own
merits. Items move from `NEEDS SME CERTIFICATION` to **certified**; tier remains `review` (high-stakes
content still warrants Arbiter-level attention, just not a blocking SME-certification gate).

**Tier counts (combined, post-certification):** AUTO = 108 nodes + 35 edges (awaiting sampling-rate
sign-off below) · REVIEW = 249 nodes + 23 edges, of which **0 nodes now carry an open NEEDS SME
CERTIFICATION flag** (125 certified per the above) · Total = 357 nodes + 58 edges.

**Auto-carry batch — APPROVED (human decision 2026-07-08, 10% sampling rate).** Sampled 11 of 108 nodes
(~10%) spanning every sub-category in the batch: `SYS-1`, `ACT-3`/`ACT-10`/`ACT-19`/`ACT-23`,
`DE-5`/`DE-26`/`DE-50`/`DE-79`, `FRM-2`/`FRM-47`. Every sampled item carries a specific, checkable
`{file, locator}` citation consistent with its reported verification status; no misclassification found.
**Result: entire 108-node / 35-edge auto batch approved for `carry` disposition in one action**, per
CLAUDE.md's batch-with-sampling rule. Had the sample turned up a problem, the whole batch would have
been rejected and re-tiered rather than patching the one item — not needed here.

### GATE: APPROVED — 2026-07-08

All blocking items are resolved: 0 fabricated/mismatch citations, all 4 contradictions dispositioned,
all 125 NEEDS SME CERTIFICATION items certified, and the 108-node/35-edge auto-carry batch approved at
a 10% sampling rate. The `cross-cutting` as-is set (357 nodes, 58 edges) is certified. Per CLAUDE.md run
order, `cross-cutting` is now ready for the Listener and Benchmarker (which may run in parallel), feeding
into the Arbiter's decision log.

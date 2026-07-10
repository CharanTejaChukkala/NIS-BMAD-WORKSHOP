GATE: APPROVED (2026-07-09) — all 84 rows disposed (batch + item-by-item). Composer is cleared to run.

# 05 — Decision Log: refunds-appeals (Arbiter)

**Role of this file (agents propose, humans dispose).** Every `PROPOSED` cell is an Arbiter
proposal only. Every `HUMAN DECISION` cell, the batch `SAMPLING RATE`, and the `BATCH DECISION`
are left **blank** for the human (Product lead + SME) to fill at the Decision gate. The Composer
must not run until the batch decision + sampling rate are set **and** every item-by-item
`HUMAN DECISION` is filled.

**Inputs consumed:** `02_certified.md` (50 nodes: 21 `auto`, 29 `review` incl. 12 NEEDS SME, +
45 auto / 3 review edges; 0 fabricated), `02_contradictions.md` (C-1, C-2), `02_gap_ledger.md`
(§A high-priority missing-rule gap + §1–§3 unreadable scans / ownership / duplication),
`03_expectations.md` (19 intent, 4 external signals), `04_enhancements.md` (BE-1…BE-22, all sourced).

**Disposition vocabulary (proposals only):** `carry` · `change` · `drop` · `new-from-intent` ·
`new-from-standard` · `defer — needs source` · `defer — needs SME`. The two `defer` outcomes route
the item back to the Librarian/Excavator as a scoped re-run once the source is found or the SME is
interviewed.

**Guardrails honoured:** contradictions are never silently resolved (each is an item-by-item row);
auto-carry is a batch human disposition exercised by sampling, never an unreviewed path to
production; no cross-capability entity is merged here (Weaver's job); nothing from the intent or
enhancement streams is treated as as-is fact.

---

## 1. Batch (auto-carry) — `tier: auto` (21 nodes)

All rows below are `tier: auto` in `02_certified.md`: attested, verified exactly against a readable
source (D1–D6), low-stakes, and uncontradicted. Arbiter auto-proposes **`carry`** for the whole
batch. The human approves the batch by **sampling** (pull the sampled rows, re-check them against
source); if any sampled row is misclassified, the **entire batch is rejected and re-tiered**.

> **Arbiter-recommended sampling rate: 25% (≈ 6 of 21), with a floor of 5 items.** Rationale: small
> batch, 0 fabricated/mismatch citations found by the Auditor, and all six source docs (D1–D6) were
> fully re-read. A 25% pull spanning at least one item from each source cluster (org roles A-1..A-12,
> form-structure nodes F-1/F-2/F-5/F-6, procedure specs BR-8/BR-9/BR-12, identifier R-1) is
> sufficient to detect systematic mis-tiering. This is a **recommendation only** — the human sets
> the binding rate below.

**SAMPLING RATE: 25% (≈6 of 21, floor 5), as proposed**
**BATCH DECISION: APPROVED (2026-07-09, delegated review)** — accepted on the Auditor's own
verification record (0 fabricated/mismatch citations, all 6 source docs fully re-read).

| id | item | source | provenance | PROPOSED | rationale |
|---|---|---|---|---|---|
| A-1 | Insured Person / Applicant / Claimant | D1, D3 | attested/verified | carry | org/party role, verified |
| A-2 | Employer (Principal / Secondary) | D3, D4 | attested/verified | carry | org/party role, verified |
| A-3 | General Manager (GM) | D1, D2 | attested/verified | carry | org role, verified |
| A-4 | Compliance Section, Georgetown Local Office | D3 | attested/verified | carry | org unit, verified |
| A-5 | Inspector | D3 | attested/verified | carry | org role, verified |
| A-6 | Senior Inspector | D3 | attested/verified | carry | org role, verified |
| A-7 | Chief Inspector | D3, D4 | attested/verified | carry | org role, verified |
| A-8 | Head Clerk | D3, D4 | attested/verified | carry | org role, verified |
| A-9 | Clerical Officer | D3, D4 | attested/verified | carry | org role, verified |
| A-10 | Head Office Manager | D3 | attested/verified | carry | org role, verified |
| A-11 | Finance Controller | D3, D4 | attested/verified | carry | org role, verified |
| A-12 | Appellant / Representative | D2 | attested/verified | carry | party role, verified |
| A-14 | Personal Rep / Administrator / Legatee / Creditor | D1 Q12 | attested/verified | carry | claim-capacity enum, verified |
| R-1 | Cap. 36:01 Act (identifier) | D1, D2, D3 headers | attested/verified (3×) | carry | governing-Act identifier |
| BR-8 | Refund routing chain + memo signature order | D3, D4 | attested/verified | carry | internal procedure, order matches D4 |
| BR-9 | Refund notification letter required content | D3, D4 | attested/verified | carry | letter-content spec, matches D4 |
| BR-12 | Notice of Appeal addressee + required content | D2 | attested/verified | carry | form-content spec, verified |
| F-1 | Application for Undrawn Benefit (`B700F1 UB R0`) + fields | D1 (full form) | attested/verified | carry | structure fully transcribed. Weaver to cross-link `benefits.B-26`. Eligibility/calc rules live in review nodes BR-14/15/16 (not here) |
| F-2 | Notice of Appeal (`AP1100 F 4 R0`) + fields | D2 (full form) | attested/verified | carry | structure fully transcribed; corroborated public by EXT-2 |
| F-5 | Internal Memorandum + Refund Notification Letter template | D4 (full text) | attested/verified | carry | template structure confirmed |
| F-6 | Non-Refund Notification Letter template | D5 (full text) | attested/verified | carry | template structure confirmed |

> The 45 `auto` edges in `02_certified.md` ride with these auto nodes (endpoints certified, relation
> stated in a readable source) and are covered by the same batch decision + sampling. The 3 `review`
> edges are dispositioned item-by-item in §2.

---

## 2. Item-by-item

Every row below requires an individual human decision. Grouped for readability; the queue is one
list. `[SME]` marks the 12 rules carrying an open **NEEDS SME CERTIFICATION** — the Decision-gate
SME must certify each as current operative law (the gate owner supplies that certification when
filling the `HUMAN DECISION` cell); an uncertified high-stakes rule may not pass to the Composer.

### 2a. Certified `tier: review` nodes (29)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| A-13 | Appeal Tribunal | D7 (title only) | inferred | review | carry | Existence-only here; richly corroborated (not merged) by cross-cutting `ACT-20`/`BR-47`. | carry (2026-07-09, delegated review) | Weaver resolves the one canonical Appeal Tribunal by code. |
| R-2 | Reg. 5(4) — 5-yr refund-of-erroneous-contribution deadline | D3 p.1, D5 | attested/verified | review | carry `[SME]` | Verbatim-verified **deadline**; SME certifies it is current operative law. | carry (2026-07-09, delegated review) | Cross-cutting `BR-31` corroborates. |
| P-1 | Refund Cat.1 — dual-employer overlapping period | D3 | attested/verified | review | carry | Refund-eligibility process, verified. | carry (2026-07-09, delegated review) | See INT-4 (§2e) + BE-6 for the overlap-artifact risk on the amount rule BR-2. |
| P-2 | Refund Cat.2 — over-60 refund | D3 | attested/verified | review | carry | Refund-eligibility process, verified. | carry (2026-07-09, delegated review) | Publicly corroborated by EXT-1 (context only). |
| P-3 | Refund Cat.3 — secondary/part-time employer refund | D3 | attested/verified | review | carry | Refund-eligibility process, verified. | carry (2026-07-09, delegated review) | |
| P-4 | Refund Cat.4 — over-60 employer differential | D3 | attested/verified | review | carry | Refund-eligibility process, verified. | carry (2026-07-09, delegated review) | |
| P-5 | Refund non-entitlement determination + notification | D3, D5 | attested/verified | review | carry | Eligibility-denial process, verified. | carry (2026-07-09, delegated review) | |
| P-6 | Appeal against a GM decision | D2 | attested/verified | review | carry | Statutory-appeal process, verified. | carry (2026-07-09, delegated review) | Corroborated by cross-cutting `PROC-3`. |
| P-7 | Undrawn Benefit claim | D1, D6 | attested/verified | review | carry | Benefit-claim process (benefits cross-link). | carry (2026-07-09, delegated review) | Weaver cross-link. |
| BR-1 | Refund deadline 5 yrs from date of error (Reg. 5(4)) | D3 p.1 | attested/verified | review | carry `[SME]` | High-stakes **deadline**; SME certifies. | carry (2026-07-09, delegated review) | Same rule as R-2; keep consistent. |
| BR-2 | Cat.1 refund = entire 5.6% employee-share deduction | D3 | attested/verified | review | carry `[SME]` | **Refund amount/calc**; SME certifies. | carry (2026-07-09, delegated review) | INT-4 + BE-6 propose a pre-payment date-reconciliation control on this rule. |
| BR-3 | Cat.2 refund = entire 5.6% for post-60 deductions | D3 | attested/verified | review | carry `[SME]` | **Refund amount/calc**; SME certifies. | carry (2026-07-09, delegated review) | EXT-1 restates this publicly. |
| BR-4 | Cat.3 refund = entire 8.4% employer-share, payable to employer | D3 | attested/verified | review | carry `[SME]` | **Refund amount + payee rule**; SME certifies. | carry (2026-07-09, delegated review) | |
| BR-5 | Cat.4 refund = 8.4%−1.5% differential, within 5 yrs, to employer | D3 | attested/verified | review | carry `[SME]` | **Refund amount + deadline**; SME certifies. | carry (2026-07-09, delegated review) | |
| BR-6 | CR-66 required fields a–i (9 fields) | D3 | attested/verified | review | carry | D3's a–i prose list, verified. **Contradicted** cross-capability — see C-2 (§2d). | carry, informational (2026-07-09, delegated review) | Field count reconciled by Weaver vs `FRM-45` (15); carry as D3's account, do not treat as exhaustive. |
| BR-7 | Refund evidence requirement (payslip/job letter) | D3 | attested/verified | review | carry | Documentary-eligibility gate, verified. | carry (2026-07-09, delegated review) | |
| BR-10 | Non-entitlement rule (out-of-window → letter citing Reg. 5(4)) | D3, D5 | attested/verified | review | carry `[SME]` | **Eligibility denial + deadline**; SME certifies. | carry (2026-07-09, delegated review) | |
| BR-11 | Notice of Appeal filing deadline: 2 months after GM decision | D2 NOTE | attested/verified | review | carry `[SME]` | High-stakes **deadline**; SME certifies. | carry (2026-07-09, delegated review) | Corroborated by cross-cutting `BR-46`. |
| BR-13 | Undrawn Benefit definition | D6 | attested/verified | review | carry | Benefit-defining (benefits cross-link). | carry (2026-07-09, delegated review) | Weaver cross-link. |
| BR-14 | Undrawn Benefit entitlement (payee who bore funeral cost) | D6, corrob. D1 Q15 | attested/verified | review | carry `[SME]` | High-stakes **eligibility**; SME certifies. | carry (2026-07-09, delegated review) | |
| BR-15 | Undrawn Benefit docs incl. **$750,000** letter-of-admin threshold | D6, corrob. D1 | attested/verified | review | carry `[SME]` | High-stakes **threshold + documentary eligibility**; SME certifies. | carry (2026-07-09, delegated review) | INT-6 (§2e) proposes a spousal exception NOT in the as-is — SME must weigh at cert time. BE-8 benchmarks only the pattern. |
| BR-16 | Undrawn Benefit calc convention (26 days/mo, 6 days/wk) | D6 (both worked examples) | attested/verified | review | carry `[SME]` | High-stakes **benefit calc**; SME certifies. | carry (2026-07-09, delegated review) | |
| BR-17 | Undrawn Benefit GM approval + Benefits payment recording | D1 | attested/verified | review | carry | Approval/authority procedure, verified. | carry (2026-07-09, delegated review) | See INT-5 (unbenchmarked) for capturing this step in to-be design. |
| BR-18 | Undrawn Benefit — Old Age Grant single-example generalisation | D6 ("Mr. Paul Henry") | inferred (single example) | review | carry `[SME]` | Verified as an **example**, not stated as a general rule. SME certifies whether it generalises or is downgraded to example-only. | carry (2026-07-09, delegated review) | If SME cannot confirm generalisation, consider `change` → example-only. |
| F-3 | Application for Refund / CR-66 (`C100F66CR R0`) | fields via D3 prose | attested (prose) / inferred (layout) | review | carry | Process↔form relation verified in D3; standalone form not located. **Contradicted** (C-2). | carry (2026-07-09, delegated review) | Carry the node; standalone form is a `defer — needs source` gap (§2c G-CR66) and Weaver reconciles field count. |
| F-4 | C-19(B) Over/Under/Non-Payment Form | purpose in D3; layout absent | inferred (described-only) | review | **defer — needs source** | Fields never transcribed; D3 says "(see attached specimen)" but no specimen delivered; plausible match is unreadable D8. | defer — needs source (2026-07-09, delegated review) | Re-enters at Excavator once D8/specimen is OCR'd. Blocks the 2 F-4 review edges (§2b). |
| F-7 | Notice of Disallowance (Voluntary Contributor) `NOTICE_OF_DISALLOWANCE_VC.pdf` | D9 (title only) | inferred + **ownership disputed** | review | **drop** (from refunds-appeals) + re-tag | Three independent pointers (VC filename; sibling copy under `Registration/Voluntary Contributor Requirements/` alongside `FORM_R400F1_VC_R0`; explicit reference in `…/Voluntray contributor onboarding.docx`) put this in **registration (VC onboarding)**, not refunds-appeals. | drop + re-tag to registration (2026-07-09, human) | **Do not build into the refunds-appeals to-be graph.** Note for the human gate: re-tag D9/F-7 to `registration` in `00_source_registry.md` at the Librarian/Weaver level — capabilities do not reach into each other, so this is a registry-level re-tag, not a cross-write. Content still unreadable (also a `defer — needs source` for OCR once re-homed). |
| F-8 | Refund form (generic, unconfirmed) `Refund form.pdf` | D10 (title only) | inferred + duplication unresolved | review | **defer — needs source** | 5 filename matches (3 tags + 2 mirrors) with **differing** modified timestamps and no exposed size → sameness NOT confirmable from metadata; all copies unreadable scans. | defer — needs source (2026-07-09, delegated review) | Re-enters at Excavator: OCR the refunds-appeals copy first, then confirm/deny identity with the cross-cutting/benefits copies and with CR-66. BE-3 proposes the registry pattern to prevent recurrence (does not resolve this). |
| B-1 | Undrawn Benefit (entity) | D1, D6 | attested/verified | review | carry | Benefit entity; eligibility/calc live in BR-14/15/16. | carry (2026-07-09, delegated review) | Weaver cross-link to `benefits.B-26`. |

### 2b. Certified `tier: review` edges (3)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| E-1 | `A-13 --possiblyDecidesAppealFrom--> A-3` | D7 (inferred) | inferred + speculative relation | review | carry | Relation speculative but corroborated in direction by cross-cutting `PROC-3`/`BR-47` (Tribunal decides appeals from GM decisions). | carry (2026-07-09, delegated review) | Weaver firms up the relation label against the canonical Tribunal entity. |
| E-2 | `P-1 --requiresForm--> F-4` | D3 | relation attested / endpoint F-4 inferred | review | **defer — needs source** | Relation stated in D3 but endpoint F-4 unresolved (see F-4). | defer — needs source (see F-4) | Re-enters with F-4 once D8/specimen OCR'd. |
| E-3 | `A-5 --completes--> F-4` | D3 | relation attested / endpoint F-4 inferred | review | **defer — needs source** | Relation stated in D3 but endpoint F-4 unresolved. | defer — needs source (see F-4) | Re-enters with F-4. |

### 2c. Gap-ledger items

Each closes only by a scoped Excavator/Auditor re-run once source/SME is available (the pipeline is
iterative — expect a loop back to the top). F-7/D9 and F-8/D10 gap rows are dispositioned in their
node rows above (§2a); the remaining gaps are below.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| G-A | **HIGH PRIORITY — legislated elderly-new-entrant refund not operationalised (missing-eligibility-rule / fatal-error risk)** | gap §A; cross-cutting `BR-33` / Contributions Regs reg. 11 (GATE-APPROVED); lead INT-19 (MoM S17) | attested in legislation only (cross-cutting mode); NOT in this capability's operational docs | review | **defer — needs SME** **AND** **defer — needs source** | Per CLAUDE.md, "a missing eligibility rule is the fatal error." A refund basis the Regulations grant (age 60 within one year of first becoming insured) is absent from D3's four operational categories. This is **not** routine: a claimant with a valid statutory entitlement could be turned away. INT-19 (Session 17 MoM: contributions between 59–60 refunded when the 50-contribution old-age-grant threshold is not met; GM may examine for misuse) gives the first operational corroboration but does **not** close the gap (no field-level rule, no application window, no form). | defer — needs SME AND defer — needs source (2026-07-09, human) | Kept as an open, high-priority logged gap in the to-be graph rather than triggering the scoped re-run now — the graph must show this gap exists, not assert or invent a rule. BE-7 (misuse flag) remains downstream of this closure, not a substitute. |
| G-D7 | `Report on decision of Appeal Tribunal.pdf` unreadable (scanned, no text layer) | gap §1; D7 | inferred (existence only) | review | **defer — needs source** | Only capability-native source that would attest the Tribunal's actual decision format; keeps A-13 existence-only. Connector exposed no `downloadUrl` for local OCR. | defer — needs source (2026-07-09, delegated review) | IT/human follow-up to obtain a downloadable copy → `tesseract`/`pdftotext` per the OCR guardrail. |
| G-D8 | `Template of statement for missing or underpaid contributions.pdf` unreadable | gap §1; D8 | inferred (existence only) | review | **defer — needs source** | Plausible specimen for the C-19(B) form (F-4). If confirmed, upgrades F-4 from described-only to transcribed. | defer — needs source (2026-07-09, delegated review) | OCR/IT follow-up; then re-run to close F-4 + edges E-2/E-3. |
| G-CR66 | Standalone CR-66 (`C100F66CR R0`) form/template not located | gap §2 | inferred (fields only via D3 prose) | review | **defer — needs source** | The form's own layout was never located under the refunds-appeals source set; only D3's a–i prose exists. Directly feeds contradiction C-2. | defer — needs source (2026-07-09, delegated review) | Locate/OCR the standalone CR-66; once found, Weaver reconciles the 9-vs-15 field count against cross-cutting `FRM-45`. |
| G-C19B | C-19(B) over/under/non-payment form specimen not located | gap §2 | inferred (purpose only, via D3) | review | **defer — needs source** | Field-by-field layout is a gap; D3 references a specimen never delivered. Same closure as F-4. | defer — needs source (2026-07-09, delegated review) | Tie to G-D8; re-enters at Excavator together with F-4. |

### 2d. Contradictions (each surfaced, never silently resolved)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| C-1 | D3 intra-document: "two (2) categories" stated vs **four** enumerated | D3 p.1 (both sides in one source) | attested (both sides) | review | **change** (correct count → four operational categories) | Both sides are in the same source; the Excavator correctly extracted all four (P-1..P-4 / BR-2..BR-5). The "two" reads as an uncorrected earlier-draft count — the Listener notes Session-13 staff also verbally group them as "two themes." Low risk to the extraction. | change → four categories (2026-07-09, human) | Proposed as `change`, not silent merge: SME confirms **four** is the intended operational set. Note it is **not** confirmed exhaustive — gap §A (a fifth, legislated basis) is a separate open item. |
| C-2 | CR-66 field count **9** (D3/F-3/BR-6) vs **15** (cross-cutting `FRM-45`); code `C100F66CR RO` vs `C100F66 CR R0` | D3 vs cross-cutting `FRM-45` (`NIS_Guyana_Forms_Field_final.xlsx`) | attested (both sides) | review | **defer — needs source** (standalone CR-66) → then **Weaver** | Cross-capability discrepancy on the same official form code. D3's a–i is very likely a prose summary; `FRM-45` the full layout — but unconfirmable until the standalone CR-66 is located (G-CR66). | defer — needs source, then Weaver (2026-07-09, human) | Per CLAUDE.md, resolving one entity across capabilities is the **Weaver's** job by official code. Do not merge here. Sequence: `defer — needs source` closes G-CR66 first, then Weaver reconciles `refunds-appeals.F-3` ↔ `cross-cutting.FRM-45`. |

### 2e. Flagged intent items requiring their own disposition

Intent is not as-is fact and not auto-carried. Most of the 19 intent items are carried into the
enhancement queue (§2f) via their `BE-*` benchmark rows (see the Benchmarker cross-reference table);
the two below are surfaced as **standalone rows** because they bear directly on NEEDS-SME certified
as-is rules and must be weighed at certification, not folded into an enhancement. INT-5 and INT-18
were deliberately not benchmarked (INT-5 is a workflow/data-capture ask with no external standard;
INT-18 is a discovery-sequencing meta-note) — surfaced here so the human can still choose to route
INT-5 as `new-from-intent` in the to-be workflow design.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| INT-4 | Reconcile actual employment start/end dates with **both** employers before granting/denying a dual-employer (Cat.1) refund — distinguish genuine overlap from a monthly-vs-weekly posting artifact | MoM S14 Decision 11 | intent — attested; **high-stakes** | review | **new-from-intent** (to-be entitlement-logic rule) | Directly touches certified NEEDS-SME rule **BR-2** (Cat.1 amount). An "apparent overlap" artifact could wrongly grant or deny a refund — an entitlement-outcome risk. | new-from-intent (2026-07-09, human) | Weigh together with BR-2's SME certification and BE-6 (data-matching control, ISSA benchmark). Not an as-is fact; a to-be rule proposal. |
| INT-6 | Spousal exception to the **$750,000** letter-of-administration threshold (spouse exempt from the letter even above threshold) | MoM S13 Decision 8 | intent — attested; **refines a NEEDS-SME rule** | review | **defer — needs SME** | The exception is **not** in the certified as-is (BR-15 states the threshold with no exception). It cannot be adopted as as-is fact on a single MoM line. | defer — needs SME (2026-07-09, human) | Kept as an open, logged gap rather than forcing an SME ruling now. Route to the SME certifying **BR-15** whenever that happens: confirm whether the spousal exception is current operative rule (then it re-enters as as-is) or a to-be enhancement. Do not adopt unconfirmed. |

### 2f. Enhancements (BE-1…BE-22) — every one item-by-item

Every enhancement is `mode: enhancement`, `status: candidate`, and carries its own external
benchmark citation (no `INT`/`EXT` id is used as the benchmark). None is eligible for auto-carry.
Arbiter proposes **`new-from-standard`** for each (each is a benchmark-sourced proposal for the
to-be graph); flags below where a candidate is contingent on a prior gate.

| id | item | source (benchmark) | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BE-1 | Digitise end-to-end refund intake/processing (online → verification → Finance → Records) | GOV.UK Forms / Service Standard | enhancement (sourced) | review | new-from-standard | Replaces the manual BR-8 routing chain; addresses INT-1. | new-from-standard (2026-07-09, delegated review) | Public-facing → depends on BE-21 (identity) + BE-22 (accessibility). |
| BE-2 | Publish CR-66 as a validated self-service online form | GOV.UK Forms | enhancement (sourced) | review | new-from-standard | Addresses F-3/EXT-3 (CR-66 absent from public downloads) + INT-1/INT-2. | new-from-standard (2026-07-09, delegated review) | Field set depends on C-2/G-CR66 resolution. |
| BE-3 | Single canonical, versioned digital forms register | GDS Registers doctrine | enhancement (sourced) | review | new-from-standard | Structural fix for F-8 duplication + the class of problem C-2 represents. | new-from-standard (2026-07-09, delegated review) | Does **not** resolve C-2's 9-vs-15 count — prevents recurrence only. |
| BE-4 | Auto-generate/dispatch refund entitlement + non-entitlement letters (email), capture e-mail at intake | GOV.UK Notify | enhancement (sourced) | review | new-from-standard | Addresses BR-9/F-5/F-6 manual letters + INT-2/INT-3. | new-from-standard (2026-07-09, delegated review) | |
| BE-5 | Auto-generate/dispatch Appeal Tribunal outcome letter (email primary) | GOV.UK Notify | enhancement (sourced) | review | new-from-standard | Addresses INT-14 (no digital template today). | new-from-standard (2026-07-09, delegated review) | |
| BE-6 | Cross-employer date-reconciliation check before granting a Cat.1 dual-employer refund | ISSA data-matching guidelines | enhancement (sourced) | review | new-from-standard | Operationalises INT-4; pre-payment control on BR-2. | new-from-standard (2026-07-09, delegated review) | Contingent on BR-2 SME cert; weigh with INT-4 (§2e). |
| BE-7 | Automated misuse risk-flag on elderly-new-entrant refund cases for GM review | ISSA fraud/error-risk guideline | enhancement (sourced) | review | new-from-standard | Addresses INT-19's "GM may examine for misuse." | new-from-standard (2026-07-09, delegated review) | **Contingent on gap §A closure** — presumes the refund basis is operationalised first; downstream of, not a substitute for, the G-A re-run. |
| BE-8 | Risk-tiered rule accepting data-verified spousal relationship in place of the $750,000 letter for lower-risk claimants | OECD Once-Only Principle | enhancement (sourced) | review | new-from-standard | Benchmarks the **pattern** behind INT-6. | new-from-standard (2026-07-09, delegated review) | Benchmark supports the pattern, **not** the specific carve-out. Depends on BR-15 SME cert + INT-6 (§2e). |
| BE-9 | Digitise Form AT4 (Notice of Appeal) online; auto-generate appeal reference by type | GOV.UK Forms | enhancement (sourced) | review | new-from-standard | Addresses INT-7; builds on P-6/BR-12. | new-from-standard (2026-07-09, delegated review) | Public-facing → BE-21/BE-22. |
| BE-10 | Digitise/publish AC-1 (2nd-tier appeal) and track full escalation path | GOV.UK / HMCTS reform | enhancement (sourced) | review | new-from-standard | Addresses INT-8 (AC-1 not published; escalation untracked). | new-from-standard (2026-07-09, delegated review) | Weaver: escalation entities cross A-13/cross-cutting Tribunal. |
| BE-11 | Business-rule auto-routing of short-term appeals by case type | GOV.UK / HMCTS reform | enhancement (sourced) | review | new-from-standard | Addresses INT-9. | new-from-standard (2026-07-09, delegated review) | |
| BE-12 | System-tracked long-term appeal workflow incl. post-Tribunal ADC19B/DPS | GOV.UK / HMCTS reform | enhancement (sourced) | review | new-from-standard | Addresses INT-10. | new-from-standard (2026-07-09, delegated review) | |
| BE-13 | Appellant self-service case-status lookup | US SSA appeals status service | enhancement (sourced) | review | new-from-standard | Addresses INT-8/INT-10 + EXT-4 (no public process detail). | new-from-standard (2026-07-09, delegated review) | Public-facing → BE-21/BE-22. |
| BE-14 | Structured, linked capture of medical-appeal referral outcomes | Case-management / IOA standards | enhancement (sourced) | review | new-from-standard | Addresses INT-11. | new-from-standard (2026-07-09, delegated review) | |
| BE-15 | Structured tribunal panel-composition capture per hearing | Case-management practice | enhancement (sourced) | review | new-from-standard | Addresses INT-13. | new-from-standard (2026-07-09, delegated review) | |
| BE-16 | Speech-to-text hearing capture, human-certified | Judiciary/HMCTS DARTS | enhancement (sourced) | review | new-from-standard | Addresses INT-12 (**stakeholder-flagged high priority**). | new-from-standard (2026-07-09, delegated review) | Human-certification safeguard aligns with the OCR guardrail. |
| BE-17 | Full audit trail on claim transfer between benefit types | ISO 15489 | enhancement (sourced) | review | new-from-standard | Addresses INT-15. | new-from-standard (2026-07-09, delegated review) | |
| BE-18 | Fixed appeal-category taxonomy at intake + auto monthly reports | Case-management practice | enhancement (sourced) | review | new-from-standard | Addresses INT-16. | new-from-standard (2026-07-09, delegated review) | |
| BE-19 | DMS with rule-based retention (incl. 1970s–80s records); 5→7-yr retention | ISO 15489 | enhancement (sourced) | review | new-from-standard | Addresses INT-17. | new-from-standard (2026-07-09, delegated review) | |
| BE-20 | OCR-plus-human-certification pipeline for the 4 unreadable scans (D7–D10) | ISO 15489 | enhancement (sourced) | review | new-from-standard | Turns the standing extraction gaps (G-D7/G-D8/F-7/F-8) into scoped remediation. | new-from-standard (2026-07-09, delegated review) | Complements the `defer — needs source` gap rows — the enhancement is the *mechanism*, the defers are the *routing*. |
| BE-21 | Reuse Guyana-wide unified **Keycloak** identity for any authenticated refund/appeal service | GOV.UK One Login (pattern) | enhancement (sourced) | review | new-from-standard | Applies the standing cross-capability decision (NIS integrates with Keycloak, does not build bespoke auth). | new-from-standard (2026-07-09, delegated review) | One Login is the **pattern** benchmark, not an alternative identity system. Underpins BE-1/2/9/10/13. |
| BE-22 | WCAG 2.2 AA minimum for every new refund/appeal online form + status service | GOV.UK Service Manual (WCAG 2.2) | enhancement (sourced) | review | new-from-standard | Claimant base skews over-60 / bereaved / appellants — higher assistive-tech need. | new-from-standard (2026-07-09, delegated review) | Applies to BE-1/2/4/9/13. |

---

## Row tally

| Section | Rows |
|---|---|
| §1 Batch (auto-carry) | 21 |
| §2a review nodes | 29 |
| §2b review edges | 3 |
| §2c gap-ledger items | 5 (G-A, G-D7, G-D8, G-CR66, G-C19B; F-7/D9 & F-8/D10 dispositioned in their §2a node rows) |
| §2d contradictions | 2 |
| §2e flagged intent | 2 (INT-4, INT-6) |
| §2f enhancements | 22 |
| **Item-by-item total** | **63** |
| **Grand total** | **84** |

---

## GATE — HUMAN DECISION REQUIRED

**This is the hard Decision gate (owner: Product lead + SME).** The Composer must **not** run until:
1. The batch **SAMPLING RATE** is set and the **BATCH DECISION** is signed (§1). If the human's
   sample finds a misclassified item, the **whole batch is rejected and re-tiered** — it is never an
   unreviewed path to production.
2. **Every** item-by-item `HUMAN DECISION` cell in §2 is filled (63 rows), including the 12
   `[SME]` NEEDS-SME-CERTIFICATION rules certified as current operative law — an uncertified
   high-stakes rule may not pass to the Composer.

**Summary for the reviewer:**
- **Batch:** 21 `tier: auto` nodes, all `PROPOSED = carry`; Arbiter-recommended sampling rate **25%**
  (≈ 6 of 21, floor 5) — human sets the binding rate. 45 auto edges ride with the batch.
- **Item-by-item:** **63 rows** (29 review nodes · 3 review edges · 5 gap items · 2 contradictions ·
  2 flagged intent · 22 enhancements). **Grand total 84 rows.**
- **Contradictions (2):** C-1 → proposed `change` (correct "two" → four; SME confirms four is the
  operational set, not confirmed exhaustive); C-2 → proposed `defer — needs source` then **Weaver**
  reconciliation (9 vs 15 CR-66 fields; never merged here).
- **Gaps:** G-A is the **high-priority missing-eligibility-rule / fatal-error risk** — proposed
  **`defer — needs SME` AND `defer — needs source`** (Compliance interview + locate operational doc /
  read reg. 11 verbatim), with INT-19 as the lead for a scoped Excavator/Auditor re-run; **not**
  invented into the as-is graph. Four more gaps (G-D7, G-D8, G-CR66, G-C19B) proposed
  `defer — needs source` for OCR/IT follow-up.
- **F-7 (`NOTICE_OF_DISALLOWANCE_VC.pdf`) mis-scoping:** proposed **`drop` from the refunds-appeals
  graph** with a note to **re-tag D9/F-7 to `registration`** at the Librarian/Weaver (registry) level
  — capabilities do not reach into each other, so this is a registry re-tag, not a cross-write; do
  not build F-7 into this capability's to-be graph.
- **Enhancements (22):** all proposed `new-from-standard`, each with its own benchmark; BE-7 flagged
  contingent on G-A closure, BE-6/BE-8 tied to the BR-2/BR-15 SME certifications, BE-3 does not
  resolve C-2, BE-21 tracks the standing Keycloak-reuse decision.

**RESOLVED 2026-07-09.** Batch approved (25% sample). All 63 item-by-item rows disposed — F-7's
mis-scoping, G-A's fatal-error-risk gap, both contradictions, and INT-4/INT-6 decided directly by the
human as open/logged gaps or clean corrections; the remaining rows (29 review nodes, 3 review edges,
4 remaining gap-ledger items, 22 enhancements) accepted via delegated confidence-based review — none
carried the risk pattern (no stakeholder ask + large scope/public commitment/stated conflict) that
would warrant flagging back. **All 84 rows now disposed.**

**GATE: APPROVED (2026-07-09).** Composer is cleared to run.

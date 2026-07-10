# 02 — Certified As-Is Set: refunds-appeals (Auditor)

Input: `outputs/refunds-appeals/01_asis.md` (Excavator — 50 nodes, 48 edges) and
`outputs/refunds-appeals/02_gap_ledger.md` (Excavator pass).

For every cited item the Auditor re-opened the cited `{file, locator}` in SharePoint and confirmed
whether the source actually supports the claim (`verified | verified-indirect | unreadable |
mismatch | fabricated`), then assigned a disposition **`tier`**:
- `tier: auto` — attested AND low-stakes AND uncontradicted AND verified. Safe to batch-approve.
- `tier: review` — inferred, contradicted (incl. cross-capability), or **high-stakes** (eligibility,
  refund/benefit calculation, contribution thresholds, deadlines). High-stakes operative rules also
  carry **`NEEDS SME CERTIFICATION`** — source verification removes fabrication/transcription risk but
  does not replace an SME's certification that the rule is current operative law.

Contradictions are in `02_contradictions.md`; gaps in `02_gap_ledger.md`. **Read-only on sources — no
source was modified.** No downstream file was edited (cross-capability links are surfaced for the
Weaver, never merged here).

---

## Verification method and source-access reality (READ THIS FIRST)

| Src | Document | Re-open result | Consequence |
|---|---|---|---|
| **D1** | `Application_for_Undrawn_Benefit.pdf` (`B700F1 UB R0`) | **FULLY RE-READ** (`NIS - External/Discovery/Refunds and Appeals/…`) — both parts (a) and (b). | All D1 citations `verified`. |
| **D2** | `Notice_of_Appeal.pdf` (`AP1100 F 4 R0`) | **FULLY RE-READ** (form + note; canonical copy indexed only under the byte-identical `BMAD-NIS-Repo/Client Documents/…` mirror — content identical). | All D2 citations `verified`. |
| **D3** | `REFUND PROCESSING.docx` | **FULLY RE-READ** (6 pp.; via byte-identical `BMAD-NIS-Repo` mirror — same bytes per registry). | All D3 citations `verified`. |
| **D4** | `Template of notification of refund.docx` | **FULLY RE-READ** (`NIS - External/Discovery/…`). | All D4 citations `verified`. |
| **D5** | `Template for notification of non-refund.docx` | **FULLY RE-READ** (`NIS - External/Discovery/…`). | All D5 citations `verified`. |
| **D6** | `UNDRAWN BENEFIT.pptx` | **FULLY RE-READ** (`NIS - External/Discovery/…`, all slides). | All D6 citations `verified`. |
| **D7** | `Report on decision of Appeal Tribunal.pdf` | **UNREADABLE** — `read_resource` returned no content; search index shows body = filename only (scanned, no text layer). | A-13 stays existence-only/`inferred`. |
| **D8** | `Template of statement for missing or underpaid contributions.pdf` | Not re-attempted (already logged unreadable; not cited by any certified node). | Gap, unchanged. |
| **D9** | `NOTICE_OF_DISALLOWANCE_VC.pdf` | **UNREADABLE** — `read_resource` returned no content for both the refunds-appeals copy and the registration copy. | F-7 existence-only; **ownership disputed — see finding below**. |
| **D10** | `Refund form.pdf` | **UNREADABLE** — `read_resource` returned no content for the refunds-appeals copy; all 3 tagged copies index body = filename only. | F-8 existence-only; **duplication unresolved — see finding below**. |

**No citation was found to be fabricated or mismatched.** Every claim in `01_asis.md` sourced to a
readable document (D1–D6) matched its source **exactly**, including every dollar figure, percentage,
day-count and deadline checked (5.6% / 8.4% / 1.5% refund rates; 5-year and 2-month deadlines;
$750,000 letter-of-administration threshold; 26-days-per-month / 6-days-per-week undrawn-benefit
convention; the CR-66 field list a–i; the memo signature order; both undrawn-benefit worked
examples). Only inferred / unreadable-source nodes are quarantined to `review`; nothing is dropped as
fabricated.

### Notes surfaced during verification (see `02_contradictions.md`)
1. **D3 self-inconsistency:** D3's opening sentence says "There are basically **two (2)** categories of
   refunds" but then enumerates and fully describes **four** (Categories 1–4). The Excavator correctly
   extracted all four (P-1..P-4 / BR-2..BR-5); the "two" is a source drafting error. Logged as an
   intra-document inconsistency (surfaced, not merged).
2. **CR-66 cross-capability discrepancy (deferred to Weaver):** F-3 / BR-6 transcribe **9** fields
   (a–i) from D3's prose; the cross-cutting Excavator independently transcribed **15** fields for the
   same form code (`FRM-45`, `C100F66 CR R0`, from `NIS_Guyana_Forms_Field_final.xlsx`). Code format
   also varies (`C100F66CR RO` in D3 vs `C100F66 CR R0` in cross-cutting). Not merged; logged.
3. **A-13 (Appeal Tribunal) corroboration:** existence-only here from D7's unreadable title, but richly
   and independently attested in `outputs/cross-cutting/02_certified.md` (verified) — `ACT-20`
   (composition, Determination-of-Claims Regs reg. 8 + Schedule) and `BR-47`. Noted for the A-13 tier
   rationale only; **not merged** (cross-capability entity resolution is the Weaver's job).

---

## Node tiers

### AUTO — verified, low-stakes, uncontradicted (21 nodes)

| id | node | verify | rationale |
|---|---|---|---|
| A-1 | Insured Person / Applicant / Claimant | verified (D1, D3) | org/party role |
| A-2 | Employer (Principal / Secondary) | verified (D3, D4) | org/party role |
| A-3 | General Manager (GM) | verified (D1, D2) | org role |
| A-4 | Compliance Section, Georgetown Local Office | verified (D3) | org unit |
| A-5 | Inspector | verified (D3) | org role |
| A-6 | Senior Inspector | verified (D3) | org role |
| A-7 | Chief Inspector | verified (D3, D4) | org role |
| A-8 | Head Clerk | verified (D3, D4) | org role |
| A-9 | Clerical Officer | verified (D3 memo signature item 1; D4 "Prepared by") | org role |
| A-10 | Head Office Manager | verified (D3 signature item 5) | org role |
| A-11 | Finance Controller | verified (D3, D4 "TO: Finance Controller") | org role |
| A-12 | Appellant / Representative | verified (D2) | party role |
| A-14 | Personal Representative / Administrator / Legatee / Creditor | verified (D1 Q12) | claim-capacity enum |
| R-1 | Cap. 36:01 Act (identifier) | verified (D1, D2, D3 headers) | governing-Act identifier, corroborated 3× |
| BR-8 | Refund routing chain + memo signature order | verified (D3, D4) | internal procedure (order matches D4 exactly) |
| BR-9 | Refund notification letter required content | verified (D3, D4) | letter-content spec; D4 matches all elements |
| BR-12 | Notice of Appeal addressee + required content | verified (D2) | form-content spec |
| F-1 | Application for Undrawn Benefit (`B700F1 UB R0`) + fields (a),(b) | verified (D1, full form) | form structure fully transcribed & confirmed |
| F-2 | Notice of Appeal (`AP1100 F 4 R0`) + fields | verified (D2, full form) | form structure fully transcribed & confirmed |
| F-5 | Internal Memorandum + Refund Notification Letter template + fields | verified (D4, full text) | template structure confirmed |
| F-6 | Non-Refund Notification Letter template + fields | verified (D5, full text) | template structure confirmed |

> Note: F-1 is the anchor that closes the `benefits` capability's `B-26` placeholder. Its *structure*
> is auto; the *eligibility/calculation rules* it embodies live in BR-14/15/16 (review + SME). Surfaced
> for the Weaver to cross-link `benefits.B-26 → refunds-appeals.B-1/F-1` — not merged.

### REVIEW — inferred, contradicted, or high-stakes (29 nodes)

| id | node | verify | tier reason | SME? |
|---|---|---|---|---|
| A-13 | Appeal Tribunal | unreadable (D7 title only) | inferred; body not in this capability's readable sources. Corroborated (not merged) by cross-cutting `ACT-20`/`BR-47`. | — |
| R-2 | Reg. 5(4) — 5-year refund-of-erroneous-contribution deadline | verified verbatim (D3 p.1, D5) | high-stakes **deadline** | **SME** |
| P-1 | Refund Cat.1 — dual employer overlapping period | verified (D3) | refund-eligibility process | — |
| P-2 | Refund Cat.2 — over-60 refund | verified (D3) | refund-eligibility process | — |
| P-3 | Refund Cat.3 — secondary/part-time employer refund | verified (D3) | refund-eligibility process | — |
| P-4 | Refund Cat.4 — over-60 employer differential | verified (D3) | refund-eligibility process | — |
| P-5 | Refund non-entitlement determination + notification | verified (D3, D5) | eligibility-denial process | — |
| P-6 | Appeal against a GM decision | verified (D2) | statutory-appeal process | — |
| P-7 | Undrawn Benefit claim | verified (D1, D6) | benefit-claim process (benefits cross-link) | — |
| BR-1 | Refund deadline 5 years from date of error (Reg. 5(4)) | verified (D3 p.1) | high-stakes **deadline** | **SME** |
| BR-2 | Cat.1 refund = entire 5.6% employee-share deduction | verified (D3) | **refund calculation/amount** | **SME** |
| BR-3 | Cat.2 refund = entire 5.6% for post-60 deductions | verified (D3) | **refund calculation/amount** | **SME** |
| BR-4 | Cat.3 refund = entire 8.4% employer-share, payable to employer | verified (D3) | **refund calculation/amount + payee rule** | **SME** |
| BR-5 | Cat.4 refund = 8.4%−1.5% differential, within 5 yrs, payable to employer | verified (D3) | **refund calculation/amount + deadline** | **SME** |
| BR-6 | CR-66 required fields a–i | verified (D3) | **contradicted** cross-capability (9 vs 15 fields, `FRM-45`) | — |
| BR-7 | Refund evidence requirement (payslip/job letter) | verified (D3) | documentary-eligibility gate | — |
| BR-10 | Non-entitlement rule (out-of-window → letter citing Reg. 5(4)) | verified (D3, D5) | high-stakes **eligibility denial + deadline** | **SME** |
| BR-11 | Notice of Appeal filing deadline: 2 months after GM decision | verified (D2 NOTE) | high-stakes **deadline** | **SME** |
| BR-13 | Undrawn Benefit definition | verified (D6) | benefit-defining (benefits cross-link) | — |
| BR-14 | Undrawn Benefit entitlement (payee who bore funeral cost) | verified (D6, corrob. D1 Q15) | high-stakes **eligibility** | **SME** |
| BR-15 | Undrawn Benefit required docs incl. **$750,000** letter-of-admin threshold | verified (D6, corrob. D1) | high-stakes **threshold + documentary eligibility** | **SME** |
| BR-16 | Undrawn Benefit calc convention (26 days/mo, 6 days/wk) | verified (D6, both worked examples) | high-stakes **benefit calculation** | **SME** |
| BR-17 | Undrawn Benefit GM approval + Benefits payment recording | verified (D1) | approval/authority procedure | — |
| BR-18 | Undrawn Benefit — Old Age Grant single-example generalisation | verified-as-example (D6 "Mr. Paul Henry") | **inferred** generalisation + benefit calc | **SME** |
| F-3 | Application for Refund / CR-66 (`C100F66CR R0`) | verified (fields via D3 prose) | **contradicted** cross-capability (field count/code vs `FRM-45`); standalone form not located | — |
| F-4 | C-19(B) Over/Under/Non-Payment Form | verified-partial (purpose in D3; layout not transcribed) | **inferred** — fields never transcribed; specimen absent | — |
| F-7 | Notice of Disallowance (Voluntary Contributor) | unreadable (D9 title only) | **inferred + OWNERSHIP DISPUTED — recommend re-tag to `registration`** (see finding) | — |
| F-8 | Refund form (generic, unconfirmed) | unreadable (D10 title only) | **inferred + duplication unresolved** (3 tags) | — |
| B-1 | Undrawn Benefit | verified (D1, D6) | benefit entity (benefits cross-link; eligibility/calc in BR-14/15/16) | — |

**NEEDS SME CERTIFICATION (12 nodes):** R-2, BR-1, BR-2, BR-3, BR-4, BR-5, BR-10, BR-11, BR-14, BR-15,
BR-16, BR-18. An uncertified high-stakes rule may not pass to the Composer.

## Edge tiers (48 edges)

- **AUTO (45):** all edges whose relationship is stated in a readable source and whose endpoints are
  certified — the governedBy / hasRule / requiresForm / producesForm / routesTo / submits / owns /
  approves / claimedVia edges anchored in D1–D6. Edges touching F-3 are auto (the process↔form
  *relationship* is verified in D3; only F-3's field *count* is the cross-capability discrepancy).
- **REVIEW (3):**
  - `A-13 --possiblyDecidesAppealFrom--> A-3` — inferred endpoint (A-13) and speculative relation.
  - `P-1 --requiresForm--> F-4` and `A-5 --completes--> F-4` — relation stated in D3, but endpoint F-4
    is inferred (layout untranscribed).

## Tier summary

| Tier | Nodes | Edges |
|---|---|---|
| `auto` | **21** | **45** |
| `review` | **29** | **3** |
| **Total** | **50** | **48** |
| of which `NEEDS SME CERTIFICATION` | **12 nodes** | — |
| `fabricated` / `mismatch` (dropped) | **0** | 0 |

---

## Findings on the four items the Excavator flagged for the Auditor

1. **F-7 / D9 (`NOTICE_OF_DISALLOWANCE_VC.pdf`) — MIS-SCOPED (recommend re-tag to `registration`).**
   Content still unreadable (both copies returned no text). But verification surfaced **new
   corroborating evidence**: `02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/
   Voluntray contributor onboarding.docx` explicitly references `NOTICE_OF_DISALLOWANCE_VC` under
   "Document flow for the Voluntary Contributor." Combined with (a) the "VC" = Voluntary Contributor
   filename, and (b) the sibling copy filed in `Registration/Voluntary Contributor Requirements/`
   alongside `FORM_R400F1_VC_R0` / `F7_VC_R0`, the weight of evidence is that this is a **registration
   (VC-onboarding) artifact**, not a refunds-appeals one. **Recommendation:** do not build F-7 into the
   refunds-appeals to-be graph; the human gate should re-tag it to `registration` in the source
   registry. Retained here as `review`, quarantined pending that decision.

2. **F-8 / D10 (`Refund form.pdf`) triple-duplication — still a gap; sameness NOT confirmable.** All
   copies unreadable (index body = filename only). Located **five** filename matches (three canonical
   tags + two BMAD mirrors): refunds-appeals `10 - Client Documents/June 29 2026/` (modified
   2026-06-15 18:15), cross-cutting `Discovery/Reference Files/Updated/` (2026-06-15 14:51), benefits
   `Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` (2026-06-15 14:49). Sizes are
   not exposed and the **modified timestamps differ**, so I cannot confirm they are byte-identical or
   even the same instrument from metadata alone. Stays a gap; F-8 remains existence-only. Recommend
   OCR of the refunds-appeals copy first, then confirm/deny identity with the other two.

3. **5th refund basis — GENUINE GAP CONFIRMED (missing-rule risk).** I read D3 in full: it operational-
   ises exactly **four** refund categories and no elderly-new-entrant refund. I located the
   independently-attested 5th basis in `outputs/cross-cutting/01_asis.md` **`BR-33`
   (`CONTRIB-REFUND-ELDERLY-ENTRANT`, Contributions Regulations reg. 11):** *"An insured person who
   reaches age 60 within one year of first becoming insured is…"* — Auditor-verified (verified-indirect)
   and GATE-APPROVED in `outputs/cross-cutting/02_certified.md`. This is **not** an extraction error: a
   legislated refund basis exists that the refunds-appeals operational documentation (D3, `REFUND
   PROCESSING.docx`) does not cover. Logged as a high-priority gap (`02_gap_ledger.md` §A) for a scoped
   re-run / SME interview, per the pipeline's fatal-error gap-closure protocol. **Not** invented into
   the refunds-appeals graph here.

4. **A-13 (Appeal Tribunal) cross-capability corroboration (noted, not merged).** A-13 is existence-only
   here (D7 unreadable). It is richly and consistently attested in cross-cutting (`ACT-20` composition,
   `BR-46`/`BR-47`/`BR-48` filing/composition/escalation), which corroborates that the entity is real
   and that the appeal cascade P-6/BR-11/BR-12 is faithful. Per the guardrail, A-13 stays `review`
   (inferred within this capability's own sources); the cross-capability resolution of one canonical
   Appeal Tribunal is the Weaver's job.

**Undrawn Benefit citations (benefits cross-link) — verified carefully, as requested.** B-1, BR-13,
BR-14, BR-15, BR-16, BR-17, BR-18 and F-1 all re-read exactly against D1 (`Application_for_Undrawn_
Benefit.pdf`) and D6 (`UNDRAWN BENEFIT.pptx`): the definition, the funeral-cost entitlement, the
$750,000 letter-of-administration threshold, the 26/6-day calculation with both worked examples (Paul
John OAP $216,928; Pat Persaud Invalidity $215,375), the Old-Age-Grant example ($500,300), and the
GM-certification / Record-of-Payment blocks. BR-18 remains correctly flagged `inferred` (a single
illustrative example, not stated as a general rule). These citations are sound for the Weaver to
cross-link to `benefits.B-26`.

---

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch citations:** **NONE.** Every D1–D6 citation re-read exactly against source.

**Unreadable sources (gaps, no field asserted):** D7 (Appeal Tribunal report), D8 (missing/underpaid
contributions statement), D9 (Notice of Disallowance VC), D10 (Refund form) — all scanned PDFs with no
text layer; confirmed unreadable this pass. Nodes A-13, F-7, F-8 are existence-only; F-4 is
described-only.

**Contradictions (see `02_contradictions.md` — 2):**
1. D3 intra-document: "two (2) categories" vs four categories enumerated (source drafting error).
2. Cross-capability (deferred to Weaver): CR-66 field count 9 (D3/F-3/BR-6) vs 15 (cross-cutting
   `FRM-45`), plus code-format variance `C100F66CR RO` vs `C100F66 CR R0`.

**NEEDS SME CERTIFICATION (12 high-stakes operative rules) — must be certified before the Composer:**
R-2 (5-yr refund deadline), BR-1 (5-yr deadline), BR-2/BR-3 (5.6% refund), BR-4 (8.4% employer refund),
BR-5 (8.4%−1.5% differential), BR-10 (non-entitlement/deadline), BR-11 (2-month appeal deadline),
BR-14 (undrawn-benefit entitlement), BR-15 ($750,000 threshold), BR-16 (undrawn-benefit calc), BR-18
(Old Age Grant undrawn — also inferred).

**Capability-ownership decision needed:** F-7 (`NOTICE_OF_DISALLOWANCE_VC.pdf`) — recommend re-tag to
`registration` (new corroboration found); do not build into refunds-appeals until decided.

**High-priority gap (missing-rule risk):** legislated elderly-new-entrant refund (cross-cutting BR-33,
Contributions Regs reg. 11) is not operationalised in this capability's process docs — see
`02_gap_ledger.md` §A.

**Tier counts:** AUTO = 21 nodes + 45 edges (awaiting sampling-rate sign-off) · REVIEW = 29 nodes +
3 edges (of which 12 nodes carry an open NEEDS SME CERTIFICATION) · Total = 50 nodes + 48 edges · 0
fabricated/mismatch.

**STOP — awaiting SME/product sign-off.** Do not run the Listener/Benchmarker/Arbiter until this gate
is reviewed: the 12 NEEDS-SME rules certified (or dispositioned), the F-7 re-tag decided, and the
auto-carry sampling rate set.

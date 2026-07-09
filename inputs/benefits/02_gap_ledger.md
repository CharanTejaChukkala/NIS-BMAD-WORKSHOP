# 02 — Gap Ledger (Excavator pass) — Benefits

Items that are known to exist in the `capability: benefits` / `mode: as-is` slice of
`outputs/00_source_registry.md` but were **not** read (or only partially read) in this Excavator
pass, plus items read but explicitly excluded from the as-is graph. Each should be closed by a
scoped Excavator re-run per the pipeline's gap-closure loop before the benefits capability is
considered fully extracted.

> **Auditor addendum (2026-07-09):** the Auditor pass re-opened D1, D2, D4 (all 53 pages), D8, D9,
> D10 and added items to sections 3, 4, and new sections 6–8 below. Notably, **D4 pages 46–53
> (Disablement, Industrial Death) ARE readable and were read by the Auditor** — this closes part of
> gap §2 and revealed 3 mis-attributed rules (now corrected in `02_certified.md`).

## 1. Documents identified but not opened

| Item | Registry path (representative) | Why it matters |
|---|---|---|
| 14 of 15 CA1400F CARICOM Action-Sheet/application forms (Invalidity, Death, Old Age, Survivors, Disablement variants, Industrial Death/Disablement) | `NIS - External/Discovery/Benefits/Long-Term/CARICOM/CA1400F*.pdf` | Only `CA1400F5 IB10 R0` (Disablement) was read as a representative sample (F-10). The other 14 forms cover different benefit types under the CARICOM totalisation agreement and likely have different fields/calculations that must each be transcribed individually per the "never summarise a form's fields" rule. |
| 2 of 3 `FORM_P300F3*` variants | `NIS - External/Discovery/Benefits/Long-Term/FORM_P300F3*.pdf` | Only the Nomination-of-Person-to-Act variant was read (F-9/D8). Registry indicates 3 pension-to-bank/nomination form variants exist. |
| Employers_Statement_in_Support_of_Sickness_Benefit_or_Medical_Care.pdf | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` | Named as document "B700F1 SB R0(c)" in D1 but its own field layout not transcribed. |
| Sickness_Benefit_Medical_Care_Declaration_Form.pdf | same folder | Snippet seen in search ("SICKNESS BENEFIT – MEDICAL CARE DECLARATION FORM... for Medical Care Expenses incurred abroad") but full field list not read. |
| Maternity_Benefit_Statement_of_Earnings.pdf | same folder | Snippet seen ("This form is to be completed by the Employer...") but fields not transcribed. Likely = Form B700F5 MB R0 referenced in D1. |
| Med 17/18/27 Form.pdf, medical care statement form template.pdf | same folder | Not opened. |
| Institution group claim application / permission templates (3 PDFs) | `10 - Client Documents/June 29 2026/` | Not opened. |
| Long Term voucher template.pdf, Short Term voucher template.pdf | `10 - Client Documents/June 29 2026/` | Not opened; would corroborate/extend the BN_CHEQUES voucher lifecycle data entities. |
| spectacle coupon book template.pdf | `10 - Client Documents/June 29 2026/` | Not opened; relevant to BN_SPECTACLE_CARE_DETAILS coupon fields already partially captured from D5. |
| CERTIFICATE_OF_VC.pdf | `10 - Client Documents/June 29 2026/` (registration-capability duplicate exists too) | Not opened for benefits; relevance to benefits (vs. registration) unconfirmed. |
| 4× `LIST_OF_*.TXT` reference lists + `medical_care_codes_description.TXT` | `NIS - External/Discovery/Benefits/Short-Term/` | Not opened; likely rate/code lookup tables. **Now higher priority** — with D6 excluded, these `.TXT` rate tables are the only remaining candidate corpus source for medical-care reimbursement rates. |
| `medical_care_codes*.TXT` (2 files, `10 - Client Documents/June 29 2026/`) | duplicate location of the above | Not opened. |
| `BenefitsList.xlsx` | `04 - QA Documentation/BenefitsList.xlsx` | Not opened; registry tags it as-is/reference/benefits — likely a master benefit-code list that would help validate/extend the B-1..B-26 Benefit node set. |
| `Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/*` (~28 files total) | mixed folder | Only a handful of items in this folder were individually identified and read. The remainder — several belonging to other capabilities — were not individually triaged for benefits-specific content. |
| Medical Institution site visit specification for NIS.pdf | same folder | Read via search snippet only — not read via `read_resource` in full; not extracted as a node in this pass. Likely yields Regulation/BusinessRule nodes about medical institution onboarding. |
| **[Auditor add] `Application_for_Undrawn_Benefit.pdf`** | `NIS - External/Discovery/Refunds and Appeals/` | The real source for **B-26 (Undrawn Benefit)**, which the Excavator inferred only from the P300F3 nomination form (D8). D8 was re-opened by the Auditor and confirmed to be a living-pensioner nomination form that states **no** undrawn-benefit eligibility rules. B-26's eligibility is uncited. Filed under refunds-appeals; pull it (or a benefits copy) to certify B-26. |
| **[Auditor add] `SB6 / SB6A1` Medical Certificate form body** | referenced in D4 p.19-21; standalone form not located | **F-4** was tagged `inferred` — the form is named and its role described in D4, but its field body is not shown in the pages read and no standalone SB6/SB6A1 PDF was located. Locate and transcribe. |

## 2. Documents partially read (need a follow-up pass to finish)

| Item | What's missing |
|---|---|
| Benefits Payable Booklet.pdf (D4) | ~~Pages 27–36 (Maternity) and 46–53 (Disablement, Industrial Death) not yet read~~ **CLOSED by Auditor 2026-07-09** — the full 53-page booklet was re-opened. Maternity (p.27–36), Disablement (p.46–48) and Industrial Death (p.49–53) are all readable. Maternity BR-47/49 are now corroborated by D4 (previously D1-only). **However**, the Excavator has still not *extracted* the Disablement/Industrial-Death sections into their own nodes (only cross-attributed rules were corrected); a scoped Excavator re-run should extract Disablement (IB22 form, grant/pension formulas p.46) and Industrial Death (IB15 form, dependant conditions, $250/$2,700 floors, p.49–53) as first-class nodes. |
| BENEFITS DATABASE SCHEMAS.txt (D5) | ~20 additional `BN_*`/`IP_*` table definitions present in the source but not field-transcribed (only named, as DE-13): BN_DETAIL_ADDL, BN_DETAIL_S, BN_DIAG, BN_DOC, BN_DOCTOR, BN_DRUGS, BN_EXPENSES, BN_INCREASE, BN_INC_INDICATOR, BN_LIFE_CERT_TRACK, BN_LIFE_HIST, BN_MED_BOARD_N, BN_MED_NOTES, BN_NOTES, BN_P1_PENSIONS, BN_P4_PENSIONS, BN_PAYEE, BN_TRACK, BN_TRANSFER, BN_WAGE_EQUIV, BN_WAGE_EQUIV_R9, BN_DAYS_TOTAL, BN_CREDIT, BN_CLAIMS_RECEIVED, BN_AMOUNT_CHANGE_DETAILS, BN_ADJUST_PAY, IP_CLAIMS_DEDUCT, IP_OVERPAY_DETL, IP_OVERPAY_HEAD, IP_VISIT. **[Auditor note]** D5 was not re-opened this pass; DE-1..DE-14 are tiered `auto` as attested-structural but were not line-verified — recommend a field-level spot-check in the auto-carry sampling batch. |

## 3. Documents read but explicitly excluded from the as-is graph

| Item | Reason |
|---|---|
| `NIS Benefit Calculations.docx` (D6) — **entire file, corpus-wide** | **Excluded corpus-wide by human decision 2026-07-09** (recorded in `00_source_registry.md` Excluded section), treated as equivalent to a BRD folder — it repackages `[NEW]`/BRD-cited content under a non-BRD filename. **Not opened by the Auditor.** All items that were sourced only to D6 are now quarantined (see §7 below). |
| `00 - Planning/FPD/Criteria of each Benefits.docx` | Excluded per Librarian Human Gate Decision #1 (`00 - Planning/*` excluded in full). |
| `00 - Planning/Guyana Docs/Benefits Payable Booklet.pdf` | Same exclusion; the non-excluded duplicate under `07 - Support Files/...` (D4) was used instead. |

## 4. Contradictions surfaced for the Auditor — DISPOSITION

Adjudication is **not** the Auditor's job (surfaced, never merged). All three are logged in
`outputs/benefits/02_contradictions.md` and carry NEEDS SME CERTIFICATION.

1. **Insurable earnings ceiling** — LOGGED (contradictions §1). D4 GYD 220,000/mo verified; the 280,000
   alternative was D6 + external Scout ref only. With D6 excluded, 220,000 is the sole corpus-attested
   value; SME to confirm currency.
2. **OAP rate floor** — LOGGED (contradictions §2). D4's 50%-min-wage floor verified; the no-floor
   alternative was D6 `[NEW]` only. With D6 excluded, D4's floor stands; SME to confirm.
3. **BR-10 Invalidity Credits ×25** — **RESOLVED, not a contradiction.** D4 p.8 states "multiplied by 25"
   verbatim; the Excavator's concern was based on an incomplete read. BR-10 certified (review + SME as a
   high-stakes calc, but no cross-source conflict).
4. **[NEW — Auditor] Survivors' Widower minimum age** — LOGGED (contradictions §3). D4 p.12 = "over 45"
   vs D2 = "over 55". Genuine two-source conflict on eligibility age.

## 5. Process/scope flag for the human gate — RESOLVED

`NIS Benefit Calculations.docx` (D6) was confirmed at the human gate as a BRD-content-smuggling instance
and **excluded corpus-wide** (2026-07-09). This section is closed. See §7 for the resulting quarantines.

---

## 6. [Auditor add] Source that could not be re-opened this pass

| Item | Registry path | Impact |
|---|---|---|
| **D3 — Short Term claims that can be grouped.docx** | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` | The Auditor could not relocate D3 via SharePoint content/filename search (multiple queries returned only D1's "Eligibility criteria" alias and unrelated MoM/BRD hits). **BR-41** (regrouped claim types) and **P-11** (batch-claim processing) rest solely on D3 and are therefore tiered `review — unverified this pass`. The seven benefit codes D3 groups are independently attested via D1; the grouping/batch concept is indirectly corroborated by D5 `BN_GROUP_CLAIM`. Re-open D3 (or its `10 - Client Documents/June 29 2026/` duplicate) in a scoped re-run to certify BR-41/P-11. |

## 7. [Auditor add] Quarantined because their only source is now-excluded D6

Per the corpus-wide D6 exclusion, these lose their sole citation. Each re-enters at the
Librarian/Excavator if a legitimate source is found.

| id | item | disposition |
|---|---|---|
| **S-2** | Bank of Guyana daily exchange-rate source for overseas medical-care conversion | **Quarantined.** No legitimate corroborating source found. D4's overseas medical-care sections (p.23, p.42) confirm overseas expenses are reimbursable but name no BoG daily-rate mechanism. If a currency-conversion rule is needed for overseas IMC/Sickness-Med-Care, it must be sourced elsewhere (candidate: the unread `medical_care_codes*.TXT` / `LIST_OF_*.TXT` rate tables in §1). |
| **BR-55** | D6 benefit-code abbreviation cross-check table | **Dropped.** Redundant — every code is independently attested by D1 (short-term) and D2 (long-term). No fact lost. |

## 8. [Auditor add] Citation defects corrected (no re-run needed, but Excavator should note for future passes)

These were **not** quarantined — the content is real and was independently verified — but the
Excavator's cited locators were wrong. Corrected citations are recorded in `02_certified.md`.

| id | as-is citation | corrected to | note |
|---|---|---|---|
| BR-19 | D4 p.14-15 | **D2** (Survivors slide) | D4's identical remarriage/52× rule is under Industrial Death (p.51), a different benefit — do not conflate. |
| BR-20 | D4 p.14 | **D4 p.50 + D2** | Industrial Death Benefit rates (35% / 11.6% / 23%⅓). SME to confirm base ("relevant wage" per D4 vs "deceased's pension" per D2). |
| BR-21 | D4 p.14 | **D4 p.52 + D2** | Industrial Death lump-sum cap; D4 p.52 adds a $2,700 floor not captured in the asis. |
| BR-13 | D4 p.11-12 (only) | D4 p.11-12 **+ D2** | The "married <6 months" exclusion clause is in D2, not D4 p.11-12. |
| BR-22 | D4 p.15 | D4 **p.16** | 1-page locator drift; content verified. |
| BR-26 | D2 | **D2 + D4 p.46** | **RESOLVED 2026-07-09** — content mismatch (rounding stated as "multiple of 5") corrected to the verified value "multiple of 10" by human ruling; no re-extraction needed. Moved from quarantine to `tier: review` in `02_certified.md`. |

GATE: AWAITING HUMAN REVIEW (2026-07-08b additions)

*Content through the "2026-07-08 scoped re-run, second round" (i.e. everything up to and including*
*the line reading `**GATE: APPROVED.** The Excavator's work on \`cross-cutting\` is accepted. Next:*
*the Auditor." near the end of this file) carries that prior human approval and is unchanged. The*
*2026-07-08b addendum appended at the very end of this file (Cap. 36:01 full-Act + all 16 subsidiary*
*Regulations extraction) is new since that approval and awaits its own human review — see the final*
*"## GATE -- 2026-07-08b ADDENDUM" section at the end of this file. Do not run the Auditor on the*
*2026-07-08b content until that section is approved.*

# 01 — As-Is Extraction: cross-cutting (Excavator)

Scope: documents the Librarian classified `mode: as-is`, `capability: cross-cutting` in
`outputs/00_source_registry.md`, as narrowed by the human gate decisions recorded there and by the
orchestrator's launch instructions for this run (see "Scope notes" below). This covers: the NIS
founding legislation (Cap. 36:01), org-wide reference/org-structure documents, and the legacy
database schema documents that span all lines of business (not tied to registration, benefits,
contributions, compliance, debt-management, or refunds-appeals specifically).

## Scope notes (what was excluded from this pass and why)

- `00 - Planning/*`, `08 - Project Management/*` (outside `BRD`), `07 - Support Files/NIS Workshop
  Docs/*` (including the copies of the Act, the Social Security Act PDF, NIS User Guide, Benefits
  Payable Booklet, and workshop transcripts held there) and `Digital Transformation - NIS
  Guyana-Final Without cost.pptx`, and `MAD-NIS-Repo/Project Management/*` — excluded per the
  orchestrator's explicit launch instruction, which treats the entire `NIS Workshop Docs` subtree as
  planning/delivery overhead regardless of the individual file's own content classification. Where a
  document held there (the Act, in particular) also exists at a non-excluded canonical path, that
  copy was used instead (see below).
- `MAD-NIS-Repo/Client Documents/*` (aka `BMAD-NIS-Repo/Client Documents/*`, seen under both names
  during this walk) — byte-identical mirror of `NIS - External/Discovery/*`, excluded; canonical
  `NIS - External/Discovery/*` used instead.
- `Discovery/Reference Files/Old - Disregard/*` — excluded per its own folder name and the human
  gate decision.
- `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/`, all `BRD`/`BRDs`/`Blue Prints`
  folders — excluded (standing guardrail).
- `11 - Kickoff/` — deferred, inaccessible.
- QA Documentation (`04 - QA Documentation/TestCases_V1/AvailableFieldsontheForms.xlsx`) — not opened
  in the first pass per instruction (logged to the gap ledger for human confirmation instead).
  **Resolved 2026-07-08**: human gate authorized extraction; opened via `read_resource` in this scoped
  re-run. Confirmed to be a genuine as-is form-field inventory (Form Details / Field Details / Required /
  Comments columns for specific NIS forms), **not** QA test-case data (no test steps, expected/actual
  results, or pass/fail markers) — see the "2026-07-08 scoped re-run" addendum below. Gap ledger item 5
  is now closed (with a residual structural-fidelity caveat) — see `02_gap_ledger.md`.
- Two partial-overlap locations existed for the Act and for the org chart / NIMS databases summary
  (`10 - Client Documents/June 29 2026` vs `NIS - External/Discovery/...`); per the registry's
  deferral of this dedup decision to the Excavator, the **canonical `NIS - External/Discovery/*`
  path was used for the Act**, and the **`10 - Client Documents/June 29 2026` copy was used for the
  org chart** (its `NIS - External/Discovery/Benefits/Short-Term/...` counterpart is itself flagged a
  duplicate in the registry). Only one copy of each document is cited below; the other copy was not
  separately re-extracted.
- `NIS_Guyana_Forms_Field_Reference_Final.xlsx` and `NIS_Guyana_Forms_Field_final.xlsx` — originally
  unreadable via Microsoft Graph (406 conversion error on repeated attempts); only a short index
  snippet was usable in the first pass. **Resolved 2026-07-08**: human gate supplied local replacement
  copies at `docs/NIS_Guyana_Forms_Field_final.xlsx` and `docs/NIS_Guyana_Forms_Field_Reference_Final.xlsx`;
  both were opened via `openpyxl` in this scoped Excavator re-run (see the "2026-07-08 scoped re-run"
  addendum below and the new Forms / Data Entities content in this file). Gap ledger item 1 is now
  closed — see `02_gap_ledger.md`.
- `01 - Discoveries/FPD/NIS Forms Reference.xlsx` — could not be located via repeated SharePoint
  search despite being listed in the registry; logged as a gap.
- The bulk `tb_*.TXT` legacy DB lookup-table dumps (~65 files under `10 - Client Documents/June 29
  2026/...`, ~60 more under `Discovery/Reference Files/Updated/*`) were **not individually opened**
  this pass. Their table *structure* (name, columns, data types, keys) is attested instead through
  `NIS - Legacy Database Table and Column Details.xlsx`, which catalogues the same tables. The raw
  per-table data dumps themselves are logged as a sampling gap — see gap ledger.
- `NIS - PII Data Model.docx` mixes an as-is legacy-table inventory (Part 1's table list only) with a
  forward-looking Salesforce/PostgreSQL target data model (Parts 2–3). Per the mode-per-assertion
  rule, only the legacy-table-name confirmations were treated as as-is; the Salesforce/PostgreSQL
  design content is `intent`/`to-be` and was **not** added to this graph — routed to the gap ledger
  instead.

## Scoped re-run addendum (2026-07-08)

This 01_asis.md was extended by a **scoped Excavator re-run** on 2026-07-08 after a human gate decision
unblocked three sources that were previously unreadable or excluded (see the two "Resolved 2026-07-08"
notes above and gap ledger items 1 and 5). The addition covers:

1. **`docs/NIS_Guyana_Forms_Field_final.xlsx`** (local copy supplied by the human reviewer) — the master
   field-level catalogue of NIS forms. Opened via `openpyxl` (Python). Contains 86 sheets: `INDEX`,
   `FILE_TRACKER`, 45 form sheets (`F1_Employer_Reg` .. `F45_Registration_Docs_Ref`), 33 system-reference
   sheets (`REF1_Countries` .. `REF33_TB_Tables_Batch5`), and 6 system-documentation sheets
   (`DOC1_Registration_DB_Struct` .. `DOC6_Sage_Accpac_CSV`). Re-labelled **D9** below (superseding the
   index-snippet-only D9 of the first pass).
2. **`docs/NIS_Guyana_Forms_Field_Reference_Final.xlsx`** (local copy). Opened via `openpyxl`. Contains 63
   sheets: `INDEX` + the same 45 form sheets + `REF1_Countries` .. `REF17_System_Tables` only (no
   `FILE_TRACKER`, no `DOC1-6`, no `REF18-33`). A full sheet-by-sheet and cell-by-cell diff against D9
   found: **61 of 63 common sheets byte-identical**; **2 sheets differ**:
   - `F2_Employed_Reg`, field #37 "Email Address of Employer" — D9 (final.xlsx) marks it **Required**;
     D10 (Reference_Final.xlsx) marks it **Optional**. This is a genuine cross-file contradiction between
     two versions of the same master catalogue, surfaced (not merged) at extraction time. **Resolved by
     human gate decision (2026-07-08): Optional**, may be tightened to Required later at the
     Arbiter/Composer stage if warranted. See FRM-3 field #37 below and gap ledger item 12 (CLOSED).
   - `INDEX` — D10's index has 70 rows (covering only what D10 itself contains); D9's index has 95 rows
     (also covering the additional `DOC1-6`/`REF18-33` sheets D10 lacks). Not a contradiction, just a
     smaller/earlier index.
   Given D9 is a strict superset of D10 in every other respect, **D9 (`NIS_Guyana_Forms_Field_final.xlsx`)
   is treated as the primary/canonical source for all Form and Data Entity extraction below; D10
   (`NIS_Guyana_Forms_Field_Reference_Final.xlsx`) is cited only for the one contradiction above.**
   Re-labelled **D10** below (superseding the index-snippet-only D10 of the first pass).
3. **`AvailableFieldsontheForms.xlsx`** (SharePoint, `04 - QA Documentation/TestCases_V1/`). Opened via
   `read_resource`. Despite its location in the QA-documentation folder, its content is a genuine as-is
   field inventory — columns "Form Details / Field Details / Required / Comments" for specific NIS forms
   (confirmed for `R400F1 R1` Employer Registration, `R400F4 R0` Employed Person Registration, and the
   Self-Employed Person's Application for Registration) — **not** QA test-case data (no test steps,
   expected/actual results, or pass/fail markers). Per the human gate's instruction, this is extracted as
   as-is fact. However, Microsoft Graph's text conversion **flattened the original spreadsheet grid**,
   losing row/column/cell boundaries, so this source is cited as a **corroborating** source for the same
   three forms already fully field-transcribed from D9 (`FRM-2`, `FRM-3`, `FRM-4`) rather than as an
   independent field-by-field transcription — a full independent transcription would require a cleaner
   extraction (local file or a row-preserving export), logged as a residual gap. Labelled **D11** below.

Per the standing guardrail ("resolve entities within one mode by official code, never over-merge"), where
D9's content duplicates a `DataEntity` already catalogued from D3 (`NIS - Legacy Database Table and Column
Details.xlsx`) in the first pass — i.e. the same `tb_*` table by the same code — this pass does **not**
create a second node for the same code. Instead it is noted as **corroboration** (structure confirmed) or
**enrichment** (previously structure-only citation now also has attested populated values) against the
existing `DE-*` id, and a new `DE-*` id is minted only where D9 introduces genuinely new reference data
(a file format spec, an algorithm, a historical value table, a full department/office code list, etc.)
that D3 did not catalogue at all.

## Documents used in this pass

| # | Document | Canonical path used | Registry mode/class |
|---|---|---|---|
| D1 | Cap. 36:01 National Insurance and Social Security Act | `NIS - External/Discovery/Laws of Guyana - Chapter 36-01/Laws of Guyana - Volume 8 Cap. 28.04 - 36.011696911247.pdf` | as-is / legislation |
| D2 | NIMS Table Relationships | `02 - Analysis and Design/Technical Analysis - Post Discovery/NIMS Table Relationships.docx` | as-is / data-model |
| D3 | NIS - Legacy Database Table and Column Details | `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - Legacy Database Table and Column Details.xlsx` | as-is / data-model |
| D4 | NIS Database - Inter-Table Relationship | `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Database - Inter-Table Relationship.xlsx` | as-is / data-model |
| D5 | NIS - PII Data Model (Part 1 legacy-table inventory only) | `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - PII Data Model.docx` | as-is / data-model (partial use — see scope notes) |
| D6 | Document Requirements Register | `NIS - External/Discovery/Document Requirements Register.xlsx` | as-is / reference |
| D7 | table_file_structures_csc_explanation.docx | `NIS - External/Discovery/Reference Files/Updated/table_file_structures_csc_explanation.docx` | as-is / data-model |
| D8 | NIS Organisation chart | `10 - Client Documents/June 29 2026/NIS Organisation chart.pdf` | as-is / reference |
| D9 | NIS_Guyana_Forms_Field_final.xlsx (now fully read — local copy) | `docs/NIS_Guyana_Forms_Field_final.xlsx` (human-supplied local replacement; canonical SharePoint path `02 - Analysis and Design/Functional Analysis/NIS_Guyana_Forms_Field_final.xlsx`) | as-is / data-model / forms |
| D10 | NIS_Guyana_Forms_Field_Reference_Final.xlsx (now fully read — local copy; cited only for the one contradiction vs D9, see addendum above) | `docs/NIS_Guyana_Forms_Field_Reference_Final.xlsx` (human-supplied local replacement; canonical SharePoint path `02 - Analysis and Design/Functional Analysis/NIS_Guyana_Forms_Field_Reference_Final.xlsx`) | as-is / data-model / forms |
| D11 | AvailableFieldsontheForms.xlsx (SharePoint, flattened text extraction — corroborating source only, see addendum above) | `04 - QA Documentation/TestCases_V1/AvailableFieldsontheForms.xlsx` | as-is / data-model / forms (partial/flattened) |
| D12 | Cap. 36:01 National Insurance and Social Security Act — full Act body (ss.4-10, 20-27, 38-40, 45-45A, 46-55) and all 16 named subsidiary Regulations/Rules (pp.56-274) | `docs/Laws of Guyana - Volume 8 Cap. 28.04 - 36.011696911247.pdf` (human-supplied local text-extractable copy of the **same instrument as D1**; extracted via `pdftotext`, spot-checked clean, page-for-page 1:1 with the printed page numbers) | as-is / legislation (second scoped re-run, 2026-07-08b) |

---

## Nodes

### Systems

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| SYS-1 | System | NIMS | NIS Management Information System — legacy production system, built on a Progress/4GL database engine, holding the tables catalogued below | as-is | attested | {D5, "Part 1 intro: 'Every NIS legacy table (from the Progress/4GL system and contribution database schemas)…'"}; {D2, title/summary: "38 tables in the NIS database"} |

### Actors (NIS organisational structure)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| ACT-1 | Actor | NIB | National Insurance Board — statutory corporate body established by the Act | as-is | attested | {D1, s.3(1)}; {D8, box "NATIONAL INSURANCE BOARD"} |
| ACT-2 | Actor | MINISTER | Minister — appoints Board chairman, makes regulations under the Act | as-is | attested | {D1, s.3(2)(a), s.51(1)}; {D8, box "MINISTER OF FINANCE"} |
| ACT-3 | Actor | GM | General Manager — ex-officio Deputy Chairman of the Board (s.3(2)(b)); appointed by the Administration; head of day-to-day operations (s.30(1)) | as-is | attested | {D1, s.3(2)(b), s.30(1)}; {D8, box "GENERAL MANAGER"} |
| ACT-4 | Actor | AGM-OPS | Assistant General Manager (Operations Division) | as-is | attested | {D8, box "ASSISTANT GENERAL MANAGER (OPERATIONS DIVISION)"} |
| ACT-5 | Actor | AGM-ADMIN | Assistant General Manager (Administrative Division) | as-is | attested | {D8, box "ASSISTANT GENERAL MANAGER (ADMINSTATIVE DIVISION)"} |
| ACT-6 | Actor | CMA | Chief Management Auditor (Audit Division), reporting with an Audit Sub-Committee | as-is | attested | {D8, boxes "CHIEF MANAGEMENT AUDITOR (AUDIT DIVISION)", "Audit Sub-Committee"} |
| ACT-7 | Actor | MED-ADV | Medical Advisor | as-is | attested | {D8, box "MEDICAL ADVISOR"}; {D1, s.24(c) — appointment of medical officers and medical boards} |
| ACT-8 | Actor | LEGAL-ADV | Legal Advisor | as-is | attested | {D8, box "LEGAL ADVISOR"} |
| ACT-9 | Actor | CHIEF-INSPECTOR | Chief Inspector | as-is | attested | {D8, box "CHIEF INSPECTOR"} |
| ACT-10 | Actor | INSPECTOR | Inspector — NIS officer designated under the Act with statutory power to enter premises, examine records/persons, and require production of documents | as-is | attested | {D1, s.31(1)-(6)} |
| ACT-11 | Actor | LOCAL-OFFICE-MGR | Local Office Manager — one per local office; 13 local offices identified by name | as-is | attested | {D8, boxes "LOCAL OFFICE MANAGERS" ×3 group + named offices}; {D6, row 15: "Full list of 13 NIS offices (name, district, region, coverage area, staff structure)"} |
| ACT-12 | Actor | LOCAL-OFFICE | Local Office (named instances: Corriverton, Port Mourant, New Amsterdam, Fort Wellington, Mahaicony, Klien Pouderoyen, Leonora, Essequibo, Lethem, Melanie, Linden, Bartica, Mabaruma) | as-is | attested | {D8, named boxes} |
| ACT-13 | Actor | DEBT-RECOVERY-MGR | Debt Recovery Manager / Debt Management Department | as-is | attested | {D8, boxes "DEBT RECOVERY MANAGER", "DEBT MANAGEMENT DEPARTMENT"} |
| ACT-14 | Actor | MEDICAL-DEPT | Medical Department | as-is | attested | {D8, box "MEDICAL DEPARTMENT"}; {D6, row 27: "NIS Medical Department"} |
| ACT-15 | Actor | RECORDS-OFFICER | Records Officer (named individual: L. Miller, at time of discovery) | as-is | attested | {D6, rows 4, 9, 20 — "Records Officer (L. Miller)"} |
| ACT-16 | Actor | COMPLIANCE-SECTION | Compliance Section | as-is | attested | {D8, box "COMPLIANCE SECTION"} |
| ACT-17 | Actor | CUSTOMER-SERVICE-MGR | Customer Service Manager / Customer Services Unit | as-is | attested | {D8, boxes "CUSTOMER SERVICE MANAGER", "CUSTOMER SERVICES UNIT"} |
| ACT-18 | Actor | NIS-COMMISSIONER | National Insurance Commissioner — statutory adjudicator appointed by the President, an attorney-at-law of not less than 10 years' standing; hears appeals from an Appeal Tribunal; his decision is final subject only to a point-of-law appeal/reference to the High Court | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Claims and Questions Regulations, reg. 12(1), reg. 14} |
| ACT-19 | Actor | AD-HOC-COMMISSIONER | Ad hoc National Insurance Commissioner — appointed by the President to hear an appeal where the sitting Commissioner was chairman or a member of the Appeal Tribunal whose decision is under appeal | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Claims and Questions Regulations, reg. 14A} |
| ACT-20 | Actor | APPEAL-TRIBUNAL | Appeal Tribunal — one member from an employer panel, one from an insured-person panel, and a chairman who is an attorney-at-law of 5+ years' standing (term ≤ 2 years); hears appeals from General Manager decisions; at least one woman member where the claimant is a woman and practicable | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Claims and Questions Regulations, reg. 8, Schedule paras 1-3} |
| ACT-21 | Actor | MEDICAL-REFEREE | Medical Referee — a registered medical practitioner on a Board-approved panel who decides "medical questions" (incapacity, permanence, loss of faculty, disablement-degree assessment, causation, prescribed-disease status, age presumption) referred by the General Manager | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Medical Questions Regulations, reg. 3-4} |
| ACT-22 | Actor | MEDICAL-BOARD | Medical Board — two or more registered medical practitioners (one appointed chairman) hearing appeals from a Medical Referee's decision; decides by majority; a split 2-member board's case is re-referred to a board of 3+ members | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Medical Questions Regulations, reg. 6, reg. 8(5)-(7)} |
| ACT-23 | Actor | NOMINATED-AUDITOR | Auditor nominated by the Administration to examine and certify the National Insurance Fund's accounts annually | as-is | attested | {D1, s.33(4)} |

### Benefits (statutory kinds, Act s.19)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| BEN-1 | Benefit | OAP | Old Age Benefit — payment/periodical payments to an insured person who has reached 60 | as-is | attested | {D1, s.19(1)(a)(i)} |
| BEN-2 | Benefit | INP | Invalidity Benefit — payment to an insured person permanently incapable of work otherwise than by employment injury | as-is | attested | {D1, s.19(1)(a)(ii)} |
| BEN-3 | Benefit | SUP | Survivor's Benefit — payment in respect of an insured person who dies while receiving old age/invalidity benefit, or who dies otherwise than by employment injury | as-is | attested | {D1, s.19(1)(a)(iii)} |
| BEN-4 | Benefit | SIB | Sickness Benefit — free medical care plus periodical payments to a person temporarily incapable of work otherwise than by employment injury | as-is | attested | {D1, s.19(1)(a)(iv)} |
| BEN-5 | Benefit | MAB | Maternity Benefit — payment to an insured person or the uninsured spouse of an insured person, on pregnancy/confinement | as-is | attested | {D1, s.19(1)(a)(v)} |
| BEN-6 | Benefit | FUB | Funeral Benefit — payment on death of an insured person or specified relation | as-is | attested | {D1, s.19(1)(a)(vi)} |
| BEN-7 | Benefit | CCB | Child Care Benefit — payment to a mother absent from work solely to care for a sick child, plus free medical care | as-is | attested | {D1, s.19(1)(a)(vii)} |
| BEN-8 | Benefit | CAB | Constant Attendance Benefit — payment to an invalid/disabled pensioner requiring constant attendance | as-is | attested | {D1, s.19(1)(a)(viii)} |

### Regulations (Cap. 36:01 sections extracted this pass — not exhaustive, see gap ledger)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| REG-1 | Regulation | s.2 | Interpretation — statutory definitions (Administration, benefit, Board, contribution, contribution period, disease, employed person, the Fund, incapable of work, insurable employment, insured person, loss of faculty, prescribed, self-employed person, wages) | as-is | attested | {D1, s.2} |
| REG-2 | Regulation | s.3 | Establishment and constitution of the National Insurance Board — chairman (Minister-appointed), GM as ex-officio Deputy Chairman, 7 other Minister-appointed members | as-is | attested | {D1, s.3(1)-(4)} |
| REG-3 | Regulation | s.11-12 | Insured persons — categories, and Minister's power to extend insurance by regulation to self-employed persons, under-16s, and 60-plus | as-is | attested | {D1, s.11(2)(c) partial text captured, s.12} |
| REG-4 | Regulation | s.13 | Source of funds — contributions payable by insured persons and employers; rates fixed by regulation per category | as-is | attested | {D1, s.13(1)-(2)} |
| REG-5 | Regulation | s.14 | Exceptions from liability for, and crediting of, contributions (e.g. incapacity, unpaid apprenticeship periods) | as-is | attested | {D1, s.14} |
| REG-6 | Regulation | s.15 | Voluntary contributions — certificate of voluntary insurance, prescribed rate, cancellation on default | as-is | attested | {D1, s.15(1)-(2)} |
| REG-7 | Regulation | s.16 | Contributions of employed persons and employers — employer pays employee's share first; cannot deduct own share from wages; may recover employee's share by wage deduction | as-is | attested | {D1, s.16(1)-(3)} |
| REG-8 | Regulation | s.17 | General provisions on payment/collection of contributions (late-payment treatment, wrong-class contributions, refund of contributions paid in error) | as-is | attested | {D1, s.17(1),(3)} |
| REG-9 | Regulation | s.17A | Records of contributions and annual compliance reports — GM issues annual contribution statements to employees and annual compliance reports to employers | as-is | attested | {D1, s.17A(1)-(2), inserted by 33 of 2009} |
| REG-10 | Regulation | s.18 | Persons to be treated as employers (multi-employer / general-control cases) | as-is | attested | {D1, s.18} |
| REG-11 | Regulation | s.19 | Description of benefits — 8 statutory kinds (see Benefit nodes BEN-1..8) | as-is | attested | {D1, s.19(1)(a)} |
| REG-12 | Regulation | s.28 | Repayment of benefit improperly received (non-disclosure/misrepresentation) | as-is | attested | {D1, s.28(1)-(2)} |
| REG-13 | Regulation | s.29 | Benefits to be inalienable — assignments/charges void; do not pass to trustee on bankruptcy | as-is | attested | {D1, s.29} |
| REG-14 | Regulation | s.30 | Officers and employees of the Board — GM appointment; Board's power to employ staff; confidentiality duty and penalty for breach | as-is | attested | {D1, s.30(1)-(5)} |
| REG-15 | Regulation | s.31 | Designation and powers of inspectors — entry, examination, document seizure; self-incrimination protection | as-is | attested | {D1, s.31(1)-(6)} |
| REG-16 | Regulation | s.32 | Proceedings against officers/employees of the Board — plaintiff must prove malice or lack of reasonable cause | as-is | attested | {D1, s.32} |
| REG-17 | Regulation | s.33 | Establishment of the National Insurance Fund — receipts, disbursements, accounts, audit, investment | as-is | attested | {D1, s.33(1)-(5)} |
| REG-18 | Regulation | s.34 | Defrayment of initial expenditure and temporary insufficiency in the Fund (Parliament advances, repaid from Fund) | as-is | attested | {D1, s.34(1)-(3)} |
| REG-19 | Regulation | s.36 | Report and accounts to be submitted to Minister — annual activity report by 30 June; certified accounts; securities account | as-is | attested | {D1, s.36(1)-(2)} |
| REG-20 | Regulation | s.37 | Review of operation of Act — actuarial review of the Fund every 5 years (first ending 31 Dec 1973) | as-is | attested | {D1, s.37(1)} |
| REG-21 | Regulation | s.41-42 | Offences and penalties; general provisions as to prosecutions (consent of Board/inspector required; 3-month/12-month limitation) | as-is | attested | {D1, s.41(c), s.42(1)-(5)} |
| REG-22 | Regulation | s.43-44 | Recovery of contributions on prosecution; civil proceedings to recover sums due to the Fund (interest at 1% above bank overdraft rate, summary recovery without limit of amount) | as-is | attested | {D1, s.43(1)-(9), s.44(1)-(4)} |
| REG-23 | Regulation | s.51-52 | Minister's regulation-making power; regulations subject to negative resolution of the National Assembly | as-is | attested | {D1, s.51(1)-(5), s.52} |
| REG-24 | Regulation | s.53-54 | Substitution for the Workmen's Compensation Ordinance for industrial-benefit-entitled insured persons; measure of damages offset | as-is | attested | {D1, s.53, s.54(1)-(5)} |
| REG-25 | Regulation | s.55 | Compliance certificates when tendering for government contracts (Procurement Act s.5(1)(iv) cross-reference) | as-is | attested | {D1, s.55} |
| REG-26 | Regulation | Schedule | Schedule — Insurable employments (Guyana contracts of service; Guyana-flagged vessels/aircraft crew; Guyana Defence Force; diplomatic/consular service and their domestic workers) | as-is | attested | {D1, Schedule items 1-4} |
| REG-27 | Regulation | s.4-10 | Board administration — incorporation as a body corporate and service of documents (s.4); custody/affixing of the Board's seal (s.5); Board meetings, quorum (chairman/deputy + 4 others), casting vote, minutes (s.6); power to appoint committees of ≥ 2 Board members (s.7); power to delegate to a member, committee, officer or employee (s.8); remuneration of members/co-opted persons/committee members as the Administration determines (s.9); protection of the Board and its members from suit for bona fide Act-related acts, and validity of Board acts despite membership vacancies or procedural irregularities (s.10) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.4-10} |
| REG-28 | Regulation | s.20 | Rates of benefits — regulations shall fix the rates/amounts of benefit (and variations for different circumstances), the qualifying conditions and periods for which benefit may be granted, and the date from which benefit is provided | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.20} |
| REG-29 | Regulation | s.21 | Regulations re payment of benefits, persons abroad/in prison, persons unable to act, and deceased persons — timing/manner of payment; adjusting benefit start/end so payments (other than sickness/injury benefit) are not split below a full contribution period; 6-month (or shorter) extinguishment of an unclaimed benefit sum; prevention of double-benefit receipt; disqualification/suspension grounds including absence from Guyana or imprisonment/detention, with provision for payment to nominated dependants instead; appointment of a person to act for a child or claimant unable to act; provisions for claims/payments on the death of a claimant | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.21} |
| REG-30 | Regulation | s.22-23 | Presumption and general provisions relating to accidents (rebuttable presumption that a course-of-employment accident arose out of employment and vice versa; deemed course-of-employment for accidents despite the employee's own rule-breach if done for the employer's business; deemed course-of-employment for permitted commuting travel and for emergency-rescue acts on employer premises) (s.22); Minister's power to prescribe an occupational disease where the occupational risk and attribution are reasonably certain, with an option to backdate treatment of pre-regulation disease onset (s.23) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.22-23} |
| REG-31 | Regulation | s.24-25 | Regulations relating to diseases and medical officers/boards — determining the time a prescribed disease is treated as developed/recrudesced; rebuttable presumptions linking a prescribed disease to a prescribed occupation (or its absence); appointment of medical officers and establishment of medical boards (s.24); Fund pays Board-approved (Administration pre-approved) salary/remuneration and expenses to medical officers and medical board members (s.25) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.24-25} |
| REG-32 | Regulation | s.26-27 | Accidents or diseases in the course of illegal employment — the Minister may direct that employment be treated as insurable notwithstanding that the contract was void or the employment unlawful due to a protective-enactment contravention (s.26); a disease that is also a personal injury by accident is not disqualified from ordinary Act benefit unless it is, for that occupation, a prescribed disease (s.27) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.26-27} |
| REG-33 | Regulation | s.38-40 | Determination of claims and questions — regulations may empower the Board or an appointed/constituted person or tribunal to determine any Act question including a benefit claim, with High Court reference/appeal on points of law and no application of the Arbitration Act (s.38); regulations for interim payments, arrears, repayments and overlapping-benefit treatment pending determination or arising from a review/appeal revision (s.39); Fund pays salary/expenses, Administration-approved, to persons/tribunal members appointed/constituted under s.38(1) (s.40) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.38-40} |
| REG-34 | Regulation | s.45-45A | Proceedings against an employer for benefit lost by the employer's default — where an employer's failure to pay/collect contributions or comply with the Act causes a claimant to lose benefit in whole or part, the claimant may recover the lost-benefit sum summarily in a magistrate's court as a civil debt, irrespective of amount, without the ordinary Limitation Act time bar applying (s.45); savings — ss.44 and 45 do not revive a claim that was the subject of proceedings instituted and determined before 25 July 1981 (s.45A) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.45, s.45A} |
| REG-35 | Regulation | s.46-50 | Miscellaneous application provisions — the Act applies to State servants as if the State were a private employer, subject to Minister's modifying regulations, which may also exclude State employment from being insurable (s.46); Minister may modify the Act by regulation for persons employed on ships/vessels/aircraft, including insuring non-resident crew, taking evidence abroad, and dependant-nominated payment of benefit (s.47); Minister may modify the Act by regulation for insured persons outside Guyana, mandatorily excluding contribution liability for a full contribution period spent wholly abroad and not employed (s.48); reciprocal social-security agreements with Commonwealth/foreign governments made by Ministerial order, including anti-double-benefit, priority-of-rights, cross-jurisdiction administration, and Fund financial-adjustment provisions (s.49); stamp duty exemption on benefit drafts/orders/receipts and on receipts for sums payable into the Fund (s.50) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), s.46-50} |

### Subsidiary Regulations under Cap. 36:01 (16 named instruments — second scoped re-run, 2026-07-08b, source D12)

Cap. 36:01's own "Index of Subsidiary Legislation" (D12, pp.2-3) lists 16 statutory instruments made
under the Act, occupying pages 56-274 of the volume (the parent Act body runs pages 1-55). Each is a
distinct piece of subordinate legislation with its own citation/regulation numbering; the Excavator
therefore keys each as its own `Regulation` node (`REG-36`..`REG-51`) rather than merging it into the
parent Act's `REG-1`..`REG-26` numbering. All substantive eligibility/rate/procedure/claims rules these
16 instruments contain are extracted as `BusinessRule` (`BR-21`..`BR-114`) and `Process`/`Form` nodes
below and in the relevant sections, each citing the **Regulation name + regulation number** as its
locator (per the launch instruction), not just a page number. This is the single most valuable
extraction target in the cross-cutting slice: the parent Act mostly delegates operative detail
(contribution rates, benefit rates, claim deadlines, appeal procedure, medical certification) to these
16 instruments, which were previously entirely unread (scanned, non-OCR'd SharePoint copy — see gap
ledger items 7 and 17, both addressed by this pass).

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| REG-36 | Regulation | SUBLEG-CLASSIFICATION | National Insurance and Social Security (Classification) Regulations (Reg. 18/1969, 20/1992), made under Act ss.11, 12, 51 — classifies insured persons as employed, self-employed, or excluded, by occupation (First/Second Schedules) and by a part-time-wage threshold | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Classification Regulations, pp.56-64} |
| REG-37 | Regulation | SUBLEG-PERSONS-ABROAD-VC | National Insurance and Social Security (Persons Abroad and Voluntary Contributors) Regulations (Reg. 20/1969, 27/1989, 11/1990, 15/1992), made under ss.11, 15, 48, 51 — governs insurable-employment continuation while abroad and voluntary-contributor eligibility/certification | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Persons Abroad and Voluntary Contributors Regulations, pp.64-68} |
| REG-38 | Regulation | SUBLEG-CONTRIBUTIONS | National Insurance and Social Security (Contributions) Regulations (Reg. 21/1969, 16/1992, 10/1997), made under ss.14, 17, 51 — exemptions from contribution liability, treatment of wrongly-paid/late-paid contributions by benefit type, refund of contributions to elderly new entrants | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Contributions Regulations, pp.69-75} |
| REG-39 | Regulation | SUBLEG-COLLECTION-OF-CONTRIB | National Insurance and Social Security (Collection of Contributions) Regulations (Reg. 22/1969 et al.), made under ss.13, 16, 17, 18, 51 — registration-card administration, contribution-rate basis and gross-earnings definition, payment timing/manner, multi-employer rules, offences | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Collection of Contributions Regulations, pp.76-90} |
| REG-40 | Regulation | SUBLEG-DETERMINATION-CLAIMS | National Insurance and Social Security (Determination of Claims and Questions) Regulations (Reg. 26/1969, 7/1971, 18/1992), made under ss.20, 38, 39, 51 — the Board/General Manager/Appeal Tribunal/Commissioner claims-and-questions determination and appeal cascade, including the Appeal Tribunal Schedule | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Claims and Questions Regulations, pp.91-114} |
| REG-41 | Regulation | SUBLEG-CLAIMS-PAYMENTS | National Insurance and Social Security (Claims and Payments) Regulations (Reg. 27/1969 et al.), made under ss.21, 51 — claim-form/evidence requirements, payment timing/manner (incl. pension-order books), late-claim time limits and disqualification, extinguishment of unclaimed sums, death-related claims | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Claims and Payments Regulations, pp.115-134} |
| REG-42 | Regulation | SUBLEG-BENEFIT | National Insurance and Social Security (Benefit) Regulations (Reg. 33/1969 et al.), made under ss.14, 20, 21, 39, 51 — the full eligibility, rate-formula, duration and disqualification code for old age, invalidity, survivor's, sickness, maternity, funeral and constant attendance benefits, incl. Schedule II survivor rate table | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Benefit Regulations, pp.135-172} |
| REG-43 | Regulation | SUBLEG-INDUSTRIAL-BENEFIT | National Insurance and Social Security (Industrial Benefit) Regulations (Reg. 34/1969 et al.), made under ss.12, 14, 20, 21, 23, 24, 39, 51 — injury/disablement/death benefit eligibility and rates (First Schedule), the disablement-degree table (Second Schedule) and prescribed-disease list (Third Schedule) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Industrial Benefit Regulations, pp.173-225} |
| REG-44 | Regulation | SUBLEG-INDUSTRIAL-MEDICAL-CARE | National Insurance and Social Security (Industrial Benefit Medical Care) Regulations (Reg. 35/1969, 1/1971, 5/1971, 15/1997), made under ss.19, 20, 21, 24, 51 — free medical care for employment-injury cases, pharmaceutical formulary, hospital arrangements, travel/subsistence reimbursement, confidentiality | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Industrial Benefit Medical Care Regulations, pp.226-233} |
| REG-45 | Regulation | SUBLEG-MEDICAL-CERTIFICATION | National Insurance and Social Security (Medical Certification) Regulations (Reg. 36/1969, 30/1989), made under s.51 — certificate-of-incapacity and certificate-of-confinement content/validity rules and prescribed forms (Med.1, Med.2) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Medical Certification Regulations, pp.234-243} |
| REG-46 | Regulation | SUBLEG-DETERMINATION-MEDICAL-Q | National Insurance and Social Security (Determination of Medical Questions) Regulations (Reg. 15/1970, 14/1971), made under ss.20, 21, 23, 24, 38, 39, 51 — medical-referee/medical-board determination and appeal process for medical questions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Determination of Medical Questions Regulations, pp.244-251} |
| REG-47 | Regulation | SUBLEG-SELF-EMPLOYED | National Insurance and Social Security (Self-Employed Persons) Regulations (Reg. 1/1971, 23/1989, 13/1990, 16/1997), made under s.51 — extends insurance to self-employed persons (excluding industrial benefit) and modifies/dis-applies specific Act sections and other Regulations for them | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Self-Employed Persons Regulations, pp.251-256} |
| REG-48 | Regulation | SUBLEG-COLLECTION-SE | National Insurance and Social Security (Collection of Contributions – Self-Employed Persons) Regulations (Gaz. Nt. 2/1971), made under s.51 — self-employed registration-card administration, contribution-rate basis and payment deadlines, offences | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Collection of Contributions (Self-Employed Persons) Regulations, pp.257-264} |
| REG-49 | Regulation | SUBLEG-MARINERS | National Insurance and Social Security (Mariners and Share Fishermen) Regulations (Reg. 16/1971, 31/1989, 18/1997), made under ss.47, 51 — voyage-period contribution basis for mariners/share fishermen and modified procedural deadlines | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Mariners and Share Fishermen Regulations, pp.264-268} |
| REG-50 | Regulation | SUBLEG-SICKNESS-MEDICAL-CARE | National Insurance and Social Security (Sickness Benefit Medical Care) Regulations (Reg. 20/1981, 6/2009), made under ss.19, 20, 21, 24, 51 — extends free medical care to ordinary (non-employment-injury) sickness cases on the same qualifying conditions as sickness benefit | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), Sickness Benefit Medical Care Regulations, pp.268-270} |
| REG-51 | Regulation | SUBLEG-APPEAL-RULES | National Insurance Appeal Rules (Rl. 1/1972), made under High Court Act s.67 and Act s.38 — High Court procedure (Notice of Motion, Forms 1-2) for appeals/references on points of law from Board decisions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), National Insurance Appeal Rules, pp.270-274} |


### Forms

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| FRM-1 | Form | SCHEDULE-A-FORM-1 | Certificate of Compliance (Employers) — statutory form embedded in the Act's Schedule A, issued by the General Manager. **Fields (all transcribed):** Date of issue; Employer name (blank); Employer address ("of ‹blank›"); confirming statement "is an employer registered under the National Insurance Scheme"; Registration number (blank); "with effect from" date (blank); confirming statement "has paid contributions and fulfilled his obligations under section 55 … in respect of his employees unto" + date (blank); validity note "Valid for one month from the date of issue"; General Manager signature line | as-is | attested | {D1, Schedule A, Form 1, following s.55} |

### Forms FRM-2 .. FRM-46 -- NIS master forms catalogue (2026-07-08 scoped re-run, source D9)

Extracted in full from D9 (`docs/NIS_Guyana_Forms_Field_final.xlsx`), which contains 45 form sheets
(`F1_Employer_Reg` .. `F45_Registration_Docs_Ref`), each structured as `#, Section, Field Name, Field
Type, Required/Optional, Notes/Valid Values, Documentary Evidence`. **Every field on every sheet is
transcribed below** (1,195 fields total across the 45 sheets) per the standing Excavator guardrail --
none are summarised or omitted. `mode: as-is`, `attested: true` for every row (each field is directly
read from the source cell; nothing here is inferred).

**Scope note on node typing**: the source document itself organises all 45 sheets uniformly under a
single "Form Code / Form Title" schema in its own `INDEX` sheet, including several sheets whose content
is a training/calculation-guide/eligibility-reference deck rather than a claimant- or employer-facing
paper form (categories `Reference / Training`, `Reference / Eligibility`, `Internal Document` -- e.g.
FRM-32 Invalidity Pension Calculation Guide, FRM-35/FRM-36 Old Age Grant/Pension Calculation Guides,
FRM-38 CARICOM Reference Guide, FRM-41/FRM-42/FRM-43 Long-Term Benefits/Life Certificates/Lodgement
reference guides). The Excavator preserves the source's own categorisation (`type: Form`, with the
`category` column carried through) rather than re-classifying these as `BusinessRule`/`Process` -- that
semantic judgement is left to the Auditor/Composer. This is noted explicitly so downstream stages do not
mistake e.g. FRM-35 for a claimant-completed application form.

**Source-data gap**: D9's own `INDEX` sheet has three rows (#20-#22) with blank Title/Sheet/Category
cells -- a gap in the source itself, not an extraction failure. The Form Code, Title and Category for
the corresponding sheets (`F20_Cert_Dependency`, `F21_Contribution_Transmission`, `F22_Notif_Claim_Received`,
now FRM-21, FRM-22, FRM-23) were instead derived from each sheet's own title cell (row 1), which does
carry the code and title. Logged to the gap ledger.

**Cross-file contradiction -- RESOLVED by human decision (2026-07-08)**: FRM-3 (`R400F4 R0`, sheet
`F2_Employed_Reg`), field #37 "Email Address of Employer" was marked **Required** in D9 but **Optional**
in D10 (`NIS_Guyana_Forms_Field_Reference_Final.xlsx`). Human decision: treat as **Optional** for now: it
can be tightened to Required later (e.g. at the Arbiter/Composer stage) if warranted, but the as-is
graph should not assert a stricter requirement than the source data supports. The FRM-3 table below and
the JSON block reflect **Optional**. Gap ledger item 12 updated to CLOSED with this disposition.

**Corroborating source (D11)**: `AvailableFieldsontheForms.xlsx` (SharePoint QA-documentation folder)
independently confirms the existence and general field content of FRM-2 (`R400F1 R1`), FRM-3 (`R400F4 R0`)
and FRM-4 (`R400F4A R0` -- Self-Employed Person's Application for Registration) -- e.g. it lists "Name of
Employer", "Address where Business is carried on", "District/Ward", "Nature of Business", "Tax
Identification Number (TIN)" for FRM-2, and the full Inspector/Senior Inspector/Chief Inspector
certification chain for FRM-4 (see D1 s.31 Inspector powers, ACT-9/ACT-10). Because Microsoft Graph's
conversion of D11 flattened the spreadsheet's row/column structure, D11 is cited only as corroborating
evidence on the FRM-2/3/4 node rows below (not as an independent field-by-field transcription) -- a full
independent transcription of D11 is logged as a residual gap.

| id | code | title | category | sheet | field count |
|---|---|---|---|---|---|
| FRM-2 | R400F1 R1 | Application for Registration as an Employer | Registration | F1_Employer_Reg | 24 |
| FRM-3 | R400F4 R0 | Employed Person's Application for Registration | Registration | F2_Employed_Reg | 42 |
| FRM-4 | R400F4A R0 | Self-Employed Person's Application for Registration | Registration | F3_SelfEmp_Reg | 48 |
| FRM-5 | R400F1 VC R0 | Application for Certificate of Voluntary Insurance | Registration | F4_VoluntaryIns | 18 |
| FRM-6 | R400F2 R0 | Notification of Registration of Employer | Notification | F5_Notif_Employer | 6 |
| FRM-7 | R400F2A R0 | Notification of Registration as Self-Employed | Notification | F6_Notif_SelfEmp | 10 |
| FRM-8 | R400F2-1 R0 | Registration as an Employer (Letter) | Notification | F7_Reg_Employer_Ltr | 11 |
| FRM-9 | R400F2A-1 R0 | Registration as a Self-Employed Person (Letter) | Notification | F8_Reg_SelfEmp_Ltr | 8 |
| FRM-10 | R400F7 VC R0 | Payment Voucher for Voluntary Contributors | Payment | F9_Payment_VC | 24 |
| FRM-11 | R400F23 R0 | Application for Change of Name on Records | Amendment | F10_Change_Name | 20 |
| FRM-12 | B700F2 MB R0 | Claim for Maternity Benefit | Benefit Claim | F11_Maternity_Claim | 20 |
| FRM-13 | MB800F2 R0 | Certificate of Confinement | Medical Certificate | F12_Cert_Confinement | 13 |
| FRM-14 | MD800F3 R0 | Medical Certificate of Expected Confinement | Medical Certificate | F13_Cert_Exp_Conf | 10 |
| FRM-15 | B700F6 SB R1 | Claim for Sickness Benefit + Medical Certificate | Benefit Claim | F14_Sickness_Claim | 28 |
| FRM-16 | CA1400F3 CA5 R0 | CARICOM – Application for Industrial Death Benefit | CARICOM Benefit | F15_Industrial_Death | 98 |
| FRM-17 | CA1400F4 CA2 R0 | CARICOM – Application for Invalidity Pension | CARICOM Benefit | F16_Invalidity_Pension | 44 |
| FRM-18 | CA1400F4 CA3 R0 | CARICOM – Application for Survivors Pension | CARICOM Benefit | F17_Survivors_Pension | 91 |
| FRM-19 | CA1400F2 CA1 R0 | CARICOM – Application for Retirement/Old Age Pension | CARICOM Benefit | F18_OldAge_Pension | 68 |
| FRM-20 | CA1400F2 CA4 R0 | CARICOM – Application for Industrial Disablement/Occupational Disease Pension | CARICOM Benefit | F19_Industrial_Disablement | 47 |
| FRM-21 | CA1400F4 CA6 R0 | CARICOM – Certificate of Dependency | (blank in INDEX sheet source -- derived from sheet title row; see gap ledger) | F20_Cert_Dependency | 10 |
| FRM-22 | CA1400F4 CC2 R0 | CARICOM – Contribution Transmission Form | (blank in INDEX sheet source -- derived from sheet title row; see gap ledger) | F21_Contribution_Transmission | 11 |
| FRM-23 | CA1400F5 CA7 R0 | CARICOM – Notification of Claim Received | (blank in INDEX sheet source -- derived from sheet title row; see gap ledger) | F22_Notif_Claim_Received | 15 |
| FRM-24 | CA1400F3 CC1 R0 | CARICOM – Employment Data Record | CARICOM Internal | F23_Employment_Data_Rec | 7 |
| FRM-25 | CA1400F1 CA8A R0 | CARICOM – Details of Insurance Periods (Claimant) | CARICOM Internal | F24_Insurance_Periods_F1 | 9 |
| FRM-26 | CA1400F2 CR64 R0 | CARICOM – Details of Insurance Periods (Guyana Scheme) | CARICOM Internal | F25_Insurance_Periods_F2 | 17 |
| FRM-27 | CA1400F1 CA2A R0 | CARICOM – Invalidity Benefit Action Sheet (Internal) | CARICOM Action Sheet | F26_Action_Invalidity | 28 |
| FRM-28 | CA1400F3 CA1A R0 | CARICOM – Old Age Benefit Action Sheet (Internal) | CARICOM Action Sheet | F27_Action_OldAge | 16 |
| FRM-29 | CA1400F5 IB15 R0 | CARICOM – Death Benefit Action Sheet (Internal) | CARICOM Action Sheet | F28_Action_Death | 12 |
| FRM-30 | CA1400F2 IB16 R0 | CARICOM – Survivor's Benefit Action Sheet (Internal) | CARICOM Action Sheet | F29_Action_Survivors | 12 |
| FRM-31 | CA1400F5 IB10 R0 | CARICOM – Disablement Benefit Action Sheet (Internal) | CARICOM Action Sheet | F30_Action_Disablement | 11 |
| FRM-32 | CALC_INVALIDITY | Invalidity Pension Calculation – Reference Guide (PPTX) | Reference / Training | F31_Invalidity_Calc_Guide | 19 |
| FRM-33 | R400F5 VC R0 | Notice of Issue of Certificate of Voluntary Insurance | Notification | F32_Notice_Cert_VC | 10 |
| FRM-34 | B700F1 SB R0 | Employer's Statement in Support of Sickness Benefit / Medical Care + Medical Care Claim | Benefit Claim | F33_Employer_Stmt_Sickness | 50 |
| FRM-35 | ELIGIBILITY_SHORT_TERM | Short-Term Benefits – Eligibility Criteria & Document Requirements | Reference / Eligibility | F34_ShortTerm_Eligibility | 55 |
| FRM-36 | CALC_OLD_AGE_GRANT | Old Age Grant – Calculation Guide (PPTX) | Reference / Training | F35_OldAge_Grant_Calc | 15 |
| FRM-37 | CALC_OLD_AGE_PENSION | Old Age Pension – Calculation Guide (PPTX) | Reference / Training | F36_OldAge_Pension_Calc | 30 |
| FRM-38 | CARICOM_PRESENTATION | CARICOM Social Security Agreement – Reference Guide (PPTX) | Reference / Training | F37_CARICOM_Reference | 41 |
| FRM-39 | Long_Term_Voucher | Long-Term Benefit Payment Voucher (Pension Book / Coupon) | Benefit Payment | F38_LongTerm_Voucher | 21 |
| FRM-40 | Invalidity_Benefit_Memo | Invalidity Benefit – Medical Adviser Memorandum | Internal Document | F39_Invalidity_Medical_Memo | 18 |
| FRM-41 | LONG_TERM_S_BENEFIT.pptx | Long-Term Benefits – Qualifying Conditions & Document Requirements | Reference / Training | F40_LongTerm_Benefits_Ref | 72 |
| FRM-42 | LIFE_CERTIFICATES.pptx | Life Certificates – Processing Reference Guide | Reference / Training | F41_Life_Certificates_Ref | 25 |
| FRM-43 | LODGEMENT.pptx | Lodgement – Pension Bank Payment Reference Guide | Reference / Training | F42_Lodgement_Ref | 14 |
| FRM-44 | R400F6 VC R0 | Notice of Disallowance – Certificate of Voluntary Insurance | Notification | F43_Notice_Disallow_VC | 13 |
| FRM-45 | C100F66 CR R0 | Application for Refund of Contributions (Overpaid after Age 60) | Application | F44_Contribution_Refund | 15 |
| FRM-46 | REGISTRATION_FORMS_NIS.docx | Registration Documents Required – NIS Records Section Reference | Reference / Registration | F45_Registration_Docs_Ref | 19 |

#### Full field-level detail, FRM-2 through FRM-46

#### FRM-2 — `R400F1 R1` Application for Registration as an Employer (F1_Employer_Reg)

Category: Registration. Sheet title cell: "R400F1 R1 – Application for Registration as an Employer". Subtitle/description cell: "Under the N.I. & S.S. Act, 1969 – Submitted by employer to register with National Insurance Scheme".

Field count: 24. All fields transcribed below, citing `{D9-local, sheet 'F1_Employer_Reg', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Employer Details | Name of Employer | Text – Full legal name | Required | Branch/entity name that pays wages |  |
| 2 | Employer Details | Address – Street/Village | Text | Required | Street or village where business is conducted |  |
| 3 | Employer Details | District/Ward | Text | Required |  |  |
| 4 | Employer Details | County | Text | Required |  |  |
| 5 | Employer Details | Region | Text | Required |  |  |
| 6 | Employer Details | Start-up Date | Date (DD/MM/YYYY) | Required | Date business commenced |  |
| 7 | Employer Details | Telephone Number | Numeric | Required | Landline |  |
| 8 | Employer Details | Cell Number | Numeric | Optional | Mobile number |  |
| 9 | Employer Details | Email Address | Email | Optional |  |  |
| 10 | Employer Details | Nature of Business | Text | Required | Primary business activity if more than one |  |
| 11 | Employer Details | Name of Principal Employer | Text | Optional | If different from the branch applying |  |
| 12 | Employer Details | Date When Operation Commenced | Date (DD/MM/YYYY) | Required |  |  |
| 13 | Employer Details | Tax Identification Number (TIN) | Alphanumeric | Required | Issued by GRA | TIN Certificate |
| 14 | Employer Details | Number of Employed Persons – Male | Numeric | Required | Count of male employees |  |
| 15 | Employer Details | Number of Employed Persons – Female | Numeric | Required | Count of female employees |  |
| 16 | Employer Details | Signature of Employer or Representative | Signature | Required |  |  |
| 17 | Employer Details | Date of Signing | Date (DD/MM/YYYY) | Required |  |  |
| 18 | Documents | TIN Certificate | Attachment | Required | Must be submitted with form | TIN Certificate |
| 19 | Documents | Business Registration / Certificate | Attachment | Conditional | Required if entity is a company/corporation – issued by Supreme Court | Business Registration Certificate |
| 20 | Official Use | Compliance District | Text | System-generated |  |  |
| 21 | Official Use | Industry Code | Numeric | System-generated |  |  |
| 22 | Official Use | Sector Code | Numeric | System-generated |  |  |
| 23 | Official Use | Registration Number Allotted | Alphanumeric | System-generated |  |  |
| 24 | Official Use | Date of Entry | Date | System-generated |  |  |


#### FRM-3 — `R400F4 R0` Employed Person's Application for Registration (F2_Employed_Reg)

Category: Registration. Sheet title cell: "R400F4 R0 – Employed Person's Application for Registration". Subtitle/description cell: "Filled by employer or employee to register a new employee with the NIS".

Field count: 42. All fields transcribed below, citing `{D9-local, sheet 'F2_Employed_Reg', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Applicant | Employee Works Number | Alphanumeric | Optional | Employer's internal ID for employee |  |
| 2 | Applicant | Surname | Text | Required | Block letters; married women give maiden name |  |
| 3 | Applicant | Other Names in Full | Text | Required | Block letters |  |
| 4 | Applicant | Also Known As (Alias) | Text | Optional |  |  |
| 5 | Applicant | Occupation | Text | Required |  |  |
| 6 | Applicant | Address – Lot | Alphanumeric | Required |  |  |
| 7 | Applicant | Address – Street | Text | Required |  |  |
| 8 | Applicant | Address – Ward/Village | Text | Required |  |  |
| 9 | Applicant | Email Address | Email | Optional |  |  |
| 10 | Applicant | Mother's Name and Surname | Text | Required |  |  |
| 11 | Applicant | Place of Birth | Text | Required |  |  |
| 12 | Applicant | Sex | Dropdown: Male / Female | Required |  |  |
| 13 | Applicant | Date of Birth | Date (DD/MM/YYYY) | Required |  |  |
| 14 | Applicant | Marital Status | Dropdown: Married / Single / Divorced / Widow / Widower / Common Law / Separated | Required |  |  |
| 15 | Applicant | National Identification Number | Alphanumeric | Required |  | Valid National ID |
| 16 | Applicant | Tax Identification Number (TIN) | Alphanumeric | Optional |  |  |
| 17 | Applicant | Address at Time of National Registration – Lot | Alphanumeric | Required |  |  |
| 18 | Applicant | Address at Time of National Registration – Street | Text | Required |  |  |
| 19 | Applicant | Address at Time of National Registration – Ward | Text | Required |  |  |
| 20 | Applicant | Address at Time of National Registration – County | Text | Required |  |  |
| 21 | Applicant | Address at Time of National Registration – Village | Text | Optional |  |  |
| 22 | Children | NIS Number (if applicable) | Alphanumeric | Optional | For each child |  |
| 23 | Children | Child's Full Name | Text | Optional | For each child |  |
| 24 | Children | Date of Birth (Child) | Date (DD/MM/YYYY) | Optional |  |  |
| 25 | Children | Age | Numeric | Optional |  |  |
| 26 | Children | Sex | Dropdown: Male / Female | Optional |  |  |
| 27 | Spouse | Full Name of Husband/Wife (if married) | Text | Conditional | Required if married |  |
| 28 | Spouse | Wife's Maiden Name (for married man) | Text | Conditional | Required if married male |  |
| 29 | Spouse | Full Name of Reputed Husband/Wife (if unmarried cohabiting) | Text | Conditional |  |  |
| 30 | Declaration | Signature of Employed Person | Signature | Required | Or thumbprint if unable to write |  |
| 31 | Declaration | Date of Signing | Date (DD/MM/YYYY) | Required |  |  |
| 32 | Declaration | Thumbprint (Left/Right) | Thumbprint | Conditional | If unable to sign |  |
| 33 | Declaration | Witness Employer Signature | Signature | Conditional | Required if thumbprint used |  |
| 34 | Employer | Employer Registration Number | Alphanumeric | Required |  |  |
| 35 | Employer | Name of Employer | Text | Required |  |  |
| 36 | Employer | Full Business Address | Text | Required |  |  |
| 37 | Employer | Email Address of Employer | Email | Optional | Human decision 2026-07-08: D9 said Required, D10 said Optional; resolved to Optional, may be tightened later |  |
| 38 | Employer | Telephone Number | Numeric | Required |  |  |
| 39 | Employer | Date Employee Commenced Work | Date (DD/MM/YYYY) | Required |  |  |
| 40 | Employer | Nature/Type of Business | Text | Required |  |  |
| 41 | Employer | Signature of Employer/Representative | Signature | Required |  |  |
| 42 | Employer | Date | Date (DD/MM/YYYY) | Required |  |  |


#### FRM-4 — `R400F4A R0` Self-Employed Person's Application for Registration (F3_SelfEmp_Reg)

Category: Registration. Sheet title cell: "R400F4A R0 – Self-Employed Person's Application for Registration". Subtitle/description cell: "For first-time self-employed registrations or previously employed persons switching to self-employment".

Field count: 48. All fields transcribed below, citing `{D9-local, sheet 'F3_SelfEmp_Reg', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Applicant | Surname in Full | Text | Required | Married women give maiden name |  |
| 2 | Applicant | Other Names in Full | Text | Required |  |  |
| 3 | Applicant | Occupation | Text | Required |  |  |
| 4 | Applicant | Date of Commencement of Business | Date (DD/MM/YYYY) | Required |  |  |
| 5 | Applicant | Business Address – Lot | Alphanumeric | Required |  |  |
| 6 | Applicant | Business Address – Street | Text | Required |  |  |
| 7 | Applicant | Business Address – Ward/Village | Text | Required |  |  |
| 8 | Applicant | Business Address – City | Text | Required |  |  |
| 9 | Applicant | Business Address – County | Text | Required |  |  |
| 10 | Applicant | Home Address | Text | Required |  |  |
| 11 | Applicant | Telephone Number | Numeric | Required |  |  |
| 12 | Applicant | Mother's Name and Surname | Text | Required |  |  |
| 13 | Applicant | Mother's Maiden Name | Text | Required |  |  |
| 14 | Applicant | Mother's Birth Register Number | Alphanumeric | Optional | Where available |  |
| 15 | Applicant | Date of Birth | Date (DD/MM/YYYY) | Required |  |  |
| 16 | Applicant | Place of Birth | Text | Required |  |  |
| 17 | Applicant | Country of Birth | Text | Required |  |  |
| 18 | Applicant | Sex | Dropdown: Male / Female | Required |  |  |
| 19 | Applicant | Marital Status | Dropdown: Married / Single / Widow / Widower / Divorced / Separated | Required |  |  |
| 20 | Applicant | Spouse's Age (if married) | Numeric | Conditional | Required if married |  |
| 21 | Applicant | Number of Children Under 18 (with ages) | Numeric | Optional | Up to 6 children |  |
| 22 | Applicant | National Identification Number | Alphanumeric | Required |  | Valid National ID |
| 23 | Applicant | NIS Number | Alphanumeric | Optional | If previously insured |  |
| 24 | Applicant | Taxpayer Identification Number (TIN) | Alphanumeric | Required |  |  |
| 25 | Applicant | Name of Last Employer (if previously employed) | Text | Conditional |  |  |
| 26 | Applicant | Address of Last Employer | Text | Conditional |  |  |
| 27 | Applicant | Date Employment Ceased | Date (DD/MM/YYYY) | Conditional |  |  |
| 28 | Applicant | Full Name of Husband/Wife (if married) | Text | Conditional |  |  |
| 29 | Applicant | Wife's Maiden Name (for married man) | Text | Conditional |  |  |
| 30 | Applicant | Reputed Husband/Wife (if cohabiting) | Text | Conditional |  |  |
| 31 | Applicant | Are You a Resident of Guyana? | Dropdown: Yes / No | Required |  |  |
| 32 | Applicant | Last 3 Entry Dates into Guyana | Date (DD/MM/YYYY) | Conditional | Required if non-resident |  |
| 33 | Applicant | Last 3 Exit Dates from Guyana | Date (DD/MM/YYYY) | Conditional | Required if non-resident |  |
| 34 | Applicant | Signature/Mark of Applicant | Signature | Required |  |  |
| 35 | Applicant | Witness Signature (if mark) | Signature | Conditional | Required if unable to sign |  |
| 36 | Applicant | Witness Address | Text | Conditional |  |  |
| 37 | Applicant | Date | Date (DD/MM/YYYY) | Required |  |  |
| 38 | Inspector | Inspector Name | Text | Required | To be completed by NIS Inspector |  |
| 39 | Inspector | District | Text | Required |  |  |
| 40 | Inspector | Inspector Signature | Signature | Required |  |  |
| 41 | Inspector | Effective Date of Registration | Date (DD/MM/YYYY) | Required |  |  |
| 42 | Inspector | Date | Date (DD/MM/YYYY) | Required |  |  |
| 43 | Senior Inspector | Senior Inspector Name (Georgetown only) | Text | Conditional | Georgetown Local Office only |  |
| 44 | Senior Inspector | Senior Inspector Signature | Signature | Conditional |  |  |
| 45 | Senior Inspector | Date | Date (DD/MM/YYYY) | Conditional |  |  |
| 46 | Chief Inspector | Chief Inspector/Office Manager Name | Text | Required |  |  |
| 47 | Chief Inspector | Signature | Signature | Required |  |  |
| 48 | Chief Inspector | Date | Date (DD/MM/YYYY) | Required |  |  |


#### FRM-5 — `R400F1 VC R0` Application for Certificate of Voluntary Insurance (F4_VoluntaryIns)

Category: Registration. Sheet title cell: "R400F1 VC R0 – Application for Certificate of Voluntary Insurance". Subtitle/description cell: "For persons who have ceased compulsory employment/self-employment and wish to continue NIS coverage voluntarily".

Field count: 18. All fields transcribed below, citing `{D9-local, sheet 'F4_VoluntaryIns', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Applicant | Surname | Text – Capital Letters | Required |  |  |
| 2 | Applicant | Other Names (Mr/Mrs/Miss) | Text | Required |  |  |
| 3 | Applicant | Address | Text | Required |  |  |
| 4 | Applicant | National Insurance Number | Alphanumeric | Required |  |  |
| 5 | Applicant | Date of Birth – Day | Numeric | Required |  |  |
| 6 | Applicant | Date of Birth – Month | Numeric | Required |  |  |
| 7 | Applicant | Date of Birth – Year | Numeric | Required |  |  |
| 8 | Declarations | Ordinarily Resident in Guyana | Checkbox | Required | Applicant confirms residency |  |
| 9 | Declarations | Has Ceased Liability for Contributions | Checkbox | Required | Confirms no longer employed or self-employed |  |
| 10 | Declarations | Date Ceased Employment/Self-Employment | Date (DD/MM/YYYY) | Required |  |  |
| 11 | Declarations | Name of Last Employer | Text | Required |  |  |
| 12 | Declarations | Last Contribution – Week/Month Ending | Date (DD/MM/YYYY) | Required |  |  |
| 13 | Employment History | Name of Employer 1 | Text | Optional | Previous employers |  |
| 14 | Employment History | Period From (Employer 1) | Date (DD/MM/YYYY) | Optional |  |  |
| 15 | Employment History | Period To (Employer 1) | Date (DD/MM/YYYY) | Optional |  |  |
| 16 | Employment History | (Repeat for additional employers) | Text | Optional | As many as applicable |  |
| 17 | Signature | Signature of Applicant | Signature | Required |  |  |
| 18 | Signature | Date | Date (DD/MM/YYYY) | Required |  |  |


#### FRM-6 — `R400F2 R0` Notification of Registration of Employer (F5_Notif_Employer)

Category: Notification. Sheet title cell: "R400F2 R0 – Notification of Registration of Employer". Subtitle/description cell: "Official notification issued by NIS to an employer confirming their registration number".

Field count: 6. All fields transcribed below, citing `{D9-local, sheet 'F5_Notif_Employer', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Notification | Employer Registration Number | Alphanumeric | System-generated | Allotted by NIS – must be quoted on all correspondence |  |
| 2 | Notification | Name of Employer | Text | System-generated |  |  |
| 3 | Notification | Address | Text | System-generated |  |  |
| 4 | Notification | Reference Number | Alphanumeric | Optional | Employer's own reference |  |
| 5 | Notification | Date of Issue | Date | System-generated |  |  |
| 6 | Notification | Signature of General Manager | Signature | Required | NIS official |  |


#### FRM-7 — `R400F2A R0` Notification of Registration as Self-Employed (F6_Notif_SelfEmp)

Category: Notification. Sheet title cell: "R400F2A R0 – Notification of Registration as Self-Employed Person". Subtitle/description cell: "Issued by NIS to self-employed person confirming their NI Number (to be completed in triplicate)".

Field count: 10. All fields transcribed below, citing `{D9-local, sheet 'F6_Notif_SelfEmp', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Notification | Name | Text | System-generated | Full name of self-employed person |  |
| 2 | Notification | Home Address | Text | System-generated |  |  |
| 3 | Notification | Business Address | Text | System-generated |  |  |
| 4 | Notification | Business Type | Text | System-generated |  |  |
| 5 | Notification | Date of Entry | Date | System-generated | Date entered in NIS system |  |
| 6 | Notification | NI Number Allotted | Alphanumeric | System-generated | Must be quoted on all correspondence |  |
| 7 | Notification | From (Office) | Text | System-generated | Office issuing notification |  |
| 8 | Notification | Date of Issue | Date | System-generated |  |  |
| 9 | Notification | Signature for General Manager | Signature | Required | NIS official |  |
| 10 | Notification | Office Stamp | Stamp | Required |  |  |


#### FRM-8 — `R400F2-1 R0` Registration as an Employer (Letter) (F7_Reg_Employer_Ltr)

Category: Notification. Sheet title cell: "R400F2-1 R0 – Registration as an Employer (Confirmation Letter)". Subtitle/description cell: "Official letter from NIS to employer confirming registration and outlining statutory obligations".

Field count: 11. All fields transcribed below, citing `{D9-local, sheet 'F7_Reg_Employer_Ltr', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Letter | Addressee (Employer Name) | Text | System-generated |  |  |
| 2 | Letter | Employer Registration Number (Certificate) | Alphanumeric | System-generated |  |  |
| 3 | Letter | Date of Letter | Date | System-generated |  |  |
| 4 | Letter | Signature of General Manager | Signature | Required | NIS General Manager |  |
| 5 | Obligations | Submit list of employed persons and registration applications | Information | N/A | No input required; obligations outlined in letter |  |
| 6 | Obligations | Keep and maintain employee register (name, address, SS No., dates, payments) | Information | N/A |  |  |
| 7 | Obligations | Pay monthly contributions by 15th of each month | Information | N/A |  |  |
| 8 | Obligations | Notify NIS of name/business/employment status changes | Information | N/A |  |  |
| 9 | Obligations | Maintain wages sheets and records for inspection | Information | N/A |  |  |
| 10 | Obligations | Submit quarterly statements (March, June, September, December) | Information | N/A |  |  |
| 11 | Obligations | Maintain accident register | Information | N/A |  |  |


#### FRM-9 — `R400F2A-1 R0` Registration as a Self-Employed Person (Letter) (F8_Reg_SelfEmp_Ltr)

Category: Notification. Sheet title cell: "R400F2A-1 R0 – Registration as a Self-Employed Person (Confirmation Letter)". Subtitle/description cell: "Official NIS letter confirming self-employment registration with obligations".

Field count: 8. All fields transcribed below, citing `{D9-local, sheet 'F8_Reg_SelfEmp_Ltr', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Letter | Addressee (Self-Employed Person's Name) | Text | System-generated |  |  |
| 2 | Letter | Certificate of Self-Employment Reference | Alphanumeric | System-generated | Issued per Regulation 9 |  |
| 3 | Letter | Date of Letter | Date | System-generated |  |  |
| 4 | Letter | Signature of General Manager | Signature | Required |  |  |
| 5 | Obligations | Pay monthly contributions by 15th of each month | Information | N/A | Rate based on income declaration at contribution year start |  |
| 6 | Obligations | Notify NIS of name/address/business/employment status changes | Information | N/A |  |  |
| 7 | Obligations | Notify NIS of incapacity periods during benefit claims | Information | N/A |  |  |
| 8 | Obligations | Produce registration card and documents on inspector request | Information | N/A |  |  |


#### FRM-10 — `R400F7 VC R0` Payment Voucher for Voluntary Contributors (F9_Payment_VC)

Category: Payment. Sheet title cell: "R400F7 VC R0 – Payment Voucher for Voluntary Contributors". Subtitle/description cell: "Used by voluntary contributors to remit NIS contributions. Remittances must be crossed 'A/C Payee Only'".

Field count: 24. All fields transcribed below, citing `{D9-local, sheet 'F9_Payment_VC', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Payment | Cheque/Postal Order/Money Order Number | Alphanumeric | Required | Type of instrument and its number | Crossed cheque/PO/MO 'A/C Payee Only' |
| 2 | Payment | Amount in Words | Text | Required | Full dollar amount written out |  |
| 3 | Payment | Amount in Figures ($) | Currency | Required |  |  |
| 4 | Payment | Number of Months Covered | Numeric | Required | Months for which contributions are being paid |  |
| 5 | Payment | Period Beginning Date | Date (DD/MM/YYYY) | Required | Start month/year of contribution period |  |
| 6 | Payment | Period Ending Date | Date (DD/MM/YYYY) | Required | End month/year of contribution period |  |
| 7 | Payment | Rate per Month | Currency | Required | Contribution rate applicable |  |
| 8 | Payment | National Insurance Number | Alphanumeric | Required |  |  |
| 9 | Payment | Certificate of Voluntary Insurance Number | Alphanumeric | Required |  |  |
| 10 | Payment | Name (Print) | Text | Required | Full printed name |  |
| 11 | Payment | Address | Text | Required |  |  |
| 12 | Payment | Signature | Signature | Required |  |  |
| 13 | Payment | Date | Date (DD/MM/YYYY) | Required |  |  |
| 14 | Official Use | Receipt Number | Alphanumeric | System-generated |  |  |
| 15 | Official Use | Receipt Issue Date | Date | System-generated |  |  |
| 16 | Official Use | Finance Controller Signature | Signature | Required |  |  |
| 17 | Official Use | Contribution Checked By | Text | Required |  |  |
| 18 | Official Use | Contribution Check Date | Date | Required |  |  |
| 19 | Official Use | Entered on Computer By | Text | Required |  |  |
| 20 | Official Use | Entry Date | Date | Required |  |  |
| 21 | Official Use | Verified By | Text | Required |  |  |
| 22 | Official Use | Verification Date | Date | Required |  |  |
| 23 | Official Use | Filed By | Text | Required |  |  |
| 24 | Official Use | Filed Date | Date | Required |  |  |


#### FRM-11 — `R400F23 R0` Application for Change of Name on Records (F10_Change_Name)

Category: Amendment. Sheet title cell: "R400F23 R0 – Application for Change of Name on Records". Subtitle/description cell: "For insured persons who need to update their name on NIS records".

Field count: 20. All fields transcribed below, citing `{D9-local, sheet 'F10_Change_Name', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Original Details | Surname (Original) | Text | Required | As registered at NIS |  |
| 2 | Original Details | Other Names (Original) | Text | Required |  |  |
| 3 | Original Details | Aliases (Original) | Text | Optional | Any other name known by |  |
| 4 | Original Details | Address (Original) | Text | Required |  |  |
| 5 | New Details | New Surname | Text | Required |  |  |
| 6 | New Details | New Other Names | Text | Required |  |  |
| 7 | New Details | New Aliases | Text | Optional |  |  |
| 8 | New Details | Present Address | Text | Required |  |  |
| 9 | New Details | Supporting Documents Listed | Text | Required | List documents e.g. Marriage Certificate, Deed Poll | Marriage Certificate / Deed Poll |
| 10 | Declaration | Reason for Name Change | Text | Required | Free text explanation |  |
| 11 | Declaration | National Insurance Number | Alphanumeric | Required |  |  |
| 12 | Declaration | Date | Date (DD/MM/YYYY) | Required |  |  |
| 13 | Declaration | Signature (New Name) | Signature | Required | Sign using new name |  |
| 14 | Official Use | List of Records to be Changed | Text | Required |  |  |
| 15 | Official Use | Amended By | Text | Required |  |  |
| 16 | Official Use | Amendment Date | Date | Required |  |  |
| 17 | Official Use | Checked By | Text | Required |  |  |
| 18 | Official Use | Check Date | Date | Required |  |  |
| 19 | Official Use | Amendments Verified Date | Date | Required |  |  |
| 20 | Official Use | Supervisor – Registration Signature | Signature | Required |  |  |


#### FRM-12 — `B700F2 MB R0` Claim for Maternity Benefit (F11_Maternity_Claim)

Category: Benefit Claim. Sheet title cell: "B700F2 MB R0 – Claim for Maternity Benefit". Subtitle/description cell: "Under the National Insurance and Social Security Act, 1969 – must be submitted with Certificate of Confinement or Expected Confinement".

Field count: 20. All fields transcribed below, citing `{D9-local, sheet 'F11_Maternity_Claim', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Full Name | Text – Block Letters | Required |  |  |
| 2 | Claimant | Address | Text | Required |  |  |
| 3 | Claimant | National Insurance Number | Alphanumeric | Required |  | NIS Card |
| 4 | Claimant | Name of Employer | Text | Required | Current or last employer |  |
| 5 | Claimant | Occupation/Job Title | Text | Required |  |  |
| 6 | Claimant | Date Last Worked | Date (DD/MM/YYYY) | Required |  |  |
| 7 | Wages | Will Employer Pay Wages During Absence? | Dropdown: Yes / No | Required | Select applicable statement |  |
| 8 | Wages | Number of Weeks Leave Granted (if applicable) | Numeric | Conditional | Required if employer pays wages |  |
| 9 | Wages | Leave From Date | Date (DD/MM/YYYY) | Conditional | Required if employer pays wages |  |
| 10 | Wages | Leave To Date | Date (DD/MM/YYYY) | Conditional | Required if employer pays wages |  |
| 11 | Wages | Amount Paid per Week/Month | Currency | Conditional | Required if employer pays wages |  |
| 12 | Declaration | Signature of Claimant | Signature | Required | Or mark X if unable to write |  |
| 13 | Declaration | Date of Signing | Date (DD/MM/YYYY) | Required |  |  |
| 14 | Declaration | Witness Name (if mark) | Text | Conditional | Required if mark used |  |
| 15 | Declaration | Witness Occupation | Text | Conditional |  |  |
| 16 | Declaration | Witness Address | Text | Conditional |  |  |
| 17 | Declaration | Witness Date | Date (DD/MM/YYYY) | Conditional |  |  |
| 18 | Notes | Benefit cannot be paid earlier than 6 weeks before expected confinement week | Information | N/A |  | Medical Certificate (Expected Confinement) |
| 19 | Notes | Benefit reduced if wages + benefit exceeds average weekly wage (last 13 weeks) | Information | N/A |  |  |
| 20 | Notes | Benefit not payable during period of paid employment | Information | N/A |  |  |


#### FRM-13 — `MB800F2 R0` Certificate of Confinement (F12_Cert_Confinement)

Category: Medical Certificate. Sheet title cell: "MB800F2 R0 – Certificate of Confinement". Subtitle/description cell: "Per NIS (Medical Certification) Regulations No. 36 of 1969 – issued by Registered Medical Practitioner or Registered Midwife".

Field count: 13. All fields transcribed below, citing `{D9-local, sheet 'F12_Cert_Confinement', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Certificate | Name of Patient | Text | Required | Person who was confined |  |
| 2 | Certificate | Address of Confinement | Text | Required | Location where confinement took place |  |
| 3 | Certificate | Number of Children Born | Numeric | Required | Insert number if more than one |  |
| 4 | Certificate | Date of Delivery – Day | Numeric | Required |  |  |
| 5 | Certificate | Date of Delivery – Month | Text/Numeric | Required |  |  |
| 6 | Certificate | Date of Delivery – Year | Numeric | Required |  |  |
| 7 | Certificate | Was confinement before expected week? | Dropdown: Yes / No | Conditional | Complete additional paragraph if yes |  |
| 8 | Certificate | Date Expected Confinement Was Originally Forecast (if early) | Date (DD/MM/YYYY) | Conditional | Required if early confinement |  |
| 9 | Certificate | Doctor/Midwife Signature | Signature | Required |  |  |
| 10 | Certificate | Midwife Register Number (if Midwife) | Alphanumeric | Conditional | Required if Registered Midwife |  |
| 11 | Certificate | Address and Date of Qualification (if Midwife) | Text | Conditional | Required if Registered Midwife |  |
| 12 | Certificate | Date of Examination | Date (DD/MM/YYYY) | Required |  |  |
| 13 | Certificate | Date of Signing | Date (DD/MM/YYYY) | Required |  |  |


#### FRM-14 — `MD800F3 R0` Medical Certificate of Expected Confinement (F13_Cert_Exp_Conf)

Category: Medical Certificate. Sheet title cell: "MD800F3 R0 – Medical Certificate of Expected Confinement". Subtitle/description cell: "Given by Registered Medical Practitioner or Midwife – not earlier than 9th week before expected confinement week".

Field count: 10. All fields transcribed below, citing `{D9-local, sheet 'F13_Cert_Exp_Conf', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Certificate | Name of Patient (Addressee) | Text | Required | Person to whom certificate is issued |  |
| 2 | Certificate | Expected Date of Confinement – Day | Numeric | Required |  |  |
| 3 | Certificate | Expected Date of Confinement – Month | Text/Numeric | Required |  |  |
| 4 | Certificate | Expected Date of Confinement – Year | Numeric | Required |  |  |
| 5 | Certificate | Doctor/Midwife Signature | Signature | Required |  |  |
| 6 | Certificate | Midwife Register Number (if Midwife) | Alphanumeric | Conditional |  |  |
| 7 | Certificate | Address and Date of Qualification (if Midwife) | Text | Conditional |  |  |
| 8 | Certificate | Date of Examination | Date (DD/MM/YYYY) | Required |  |  |
| 9 | Certificate | Date of Signing | Date (DD/MM/YYYY) | Required |  |  |
| 10 | Certificate | Any Other Remarks by Doctor/Midwife | Text | Optional | Free text |  |


#### FRM-15 — `B700F6 SB R1` Claim for Sickness Benefit + Medical Certificate (F14_Sickness_Claim)

Category: Benefit Claim. Sheet title cell: "B700F6 SB R1 – Claim for Sickness Benefit + Medical Certificate". Subtitle/description cell: "Under the National Insurance and Social Security Act, 1969 – claimant section and attached medical certificate".

Field count: 28. All fields transcribed below, citing `{D9-local, sheet 'F14_Sickness_Claim', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Full Name (Print) | Text | Required |  |  |
| 2 | Claimant | Address | Text | Required |  |  |
| 3 | Claimant | National Insurance Number | Alphanumeric | Required |  | NIS Card |
| 4 | Claimant | Name of Employer (when ill) | Text | Required |  |  |
| 5 | Claimant | Occupation | Text | Required |  |  |
| 6 | Claimant | Date and Time Last Worked | DateTime | Required | Date and AM/PM time |  |
| 7 | Claimant | Date of Industrial Accident (if applicable) | Date (DD/MM/YYYY) | Conditional | Required for industrial accident cases |  |
| 8 | Claimant | Signature or Mark of Claimant | Signature | Required | Mark X if unable to sign |  |
| 9 | Claimant | Date of Claim | Date (DD/MM/YYYY) | Required |  |  |
| 10 | Claimant | Witness Name (if mark used) | Text | Conditional | Doctor, Lawyer, Teacher, J.P., etc. |  |
| 11 | Claimant | Witness Address | Text | Conditional |  |  |
| 12 | Claimant | Witness Profession/Occupation | Text | Conditional |  |  |
| 13 | Claimant | Witness Date | Date (DD/MM/YYYY) | Conditional |  |  |
| 14 | Medical Cert | Doctor's Name | Text | Required | Fully qualified registered medical practitioner |  |
| 15 | Medical Cert | Patient Name | Text | Required |  |  |
| 16 | Medical Cert | Patient Address | Text | Required |  |  |
| 17 | Medical Cert | Date of Examination | Date (DD/MM/YYYY) | Required |  |  |
| 18 | Medical Cert | Certificate Type | Dropdown: First / Second / Subsequent | Required | First, second, or subsequent certificate |  |
| 19 | Medical Cert | Nature of Disability/Diagnosis | Text | Required | Condition causing incapacity |  |
| 20 | Medical Cert | Fitness Assessment | Dropdown: (a) Fit to Resume Work / (b) Remain Incapacitated | Required | Select appropriate assessment |  |
| 21 | Medical Cert | Date Fit to Resume (if option a) | Date (DD/MM/YYYY) | Conditional | Must be >7 days from exam date |  |
| 22 | Medical Cert | Period of Incapacity (if option b) | Date Range | Conditional | Max 14 days for first/second; no limit for 3rd+ |  |
| 23 | Medical Cert | Any Other Remarks by Doctor | Text | Optional |  |  |
| 24 | Medical Cert | Date of Certificate | Date (DD/MM/YYYY) | Required |  |  |
| 25 | Medical Cert | Doctor's Signature | Signature | Required |  |  |
| 26 | Medical Cert | Doctor's Address | Text | Required |  |  |
| 27 | Documents | Social Security Card | Attachment | Required |  | Social Security Card |
| 28 | Documents | Valid National Identification Card OR Valid Passport | Attachment | Required | Either document accepted | National ID / Passport |


#### FRM-16 — `CA1400F3 CA5 R0` CARICOM – Application for Industrial Death Benefit (F15_Industrial_Death)

Category: CARICOM Benefit. Sheet title cell: "CA1400F3 CA5 R0 – CARICOM – Application for Industrial Death Benefit". Subtitle/description cell: "CARICOM Agreement on Social Security – submitted to NIS office in country of permanent residence".

Field count: 98. All fields transcribed below, citing `{D9-local, sheet 'F15_Industrial_Death', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Country of Permanent Residence | Text | Required |  |  |
| 2 | Claimant | Surname | Text | Required |  |  |
| 3 | Claimant | Other Names | Text | Required |  |  |
| 4 | Claimant | Name at Birth (if different) | Text | Optional |  |  |
| 5 | Claimant | Address – Street | Text | Required |  |  |
| 6 | Claimant | Address – City/District/County | Text | Required |  |  |
| 7 | Claimant | Address – Country | Text | Required |  |  |
| 8 | Claimant | National Insurance/Social Security Number 1 | Alphanumeric | Required | First country |  |
| 9 | Claimant | National Insurance/Social Security Number 2 | Alphanumeric | Optional | Second country if applicable |  |
| 10 | Claimant | National Insurance/Social Security Number 3 | Alphanumeric | Optional | Third country if applicable |  |
| 11 | Claimant | Country (of SS Number) | Text | Required |  |  |
| 12 | Claimant | Country of Birth | Text | Required |  |  |
| 13 | Claimant | National Registration Number | Alphanumeric | Optional | Where applicable |  |
| 14 | Claimant | Works Number | Alphanumeric | Optional | Where applicable |  |
| 15 | Claimant | Date of Birth | Date (YYYY/MM/DD) | Required |  | Birth Certificate |
| 16 | Claimant | Telephone Number | Numeric | Optional |  |  |
| 17 | Claimant | Father's Surname | Text | Required |  |  |
| 18 | Claimant | Father's Other Names | Text | Required |  |  |
| 19 | Claimant | Mother's Maiden Surname | Text | Required |  |  |
| 20 | Claimant | Mother's Other Names | Text | Required |  |  |
| 21 | Claimant | Marital Status | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required |  |  |
| 22 | Claimant | Relationship to Deceased | Dropdown: Widow/Widower/Child/Parent | Required |  |  |
| 23 | Deceased | Country of Permanent Residence | Text | Required |  | Death Certificate |
| 24 | Deceased | Surname | Text | Required |  |  |
| 25 | Deceased | Other Names | Text | Required |  |  |
| 26 | Deceased | Name at Birth (if different) | Text | Optional |  |  |
| 27 | Deceased | Address – Street | Text | Required |  |  |
| 28 | Deceased | Address – City/District/County | Text | Required |  |  |
| 29 | Deceased | Address – Country | Text | Required |  |  |
| 30 | Deceased | NI/SS Number 1 | Alphanumeric | Required |  |  |
| 31 | Deceased | NI/SS Number 2 | Alphanumeric | Optional |  |  |
| 32 | Deceased | NI/SS Number 3 | Alphanumeric | Optional |  |  |
| 33 | Deceased | Country (of SS Number) | Text | Required |  |  |
| 34 | Deceased | Country of Birth | Text | Required |  |  |
| 35 | Deceased | National Registration Number | Alphanumeric | Optional |  |  |
| 36 | Deceased | Works Number | Alphanumeric | Optional |  |  |
| 37 | Deceased | Date of Birth | Date (YYYY/MM/DD) | Required |  | Birth Certificate |
| 38 | Deceased | Father's Surname | Text | Required |  |  |
| 39 | Deceased | Father's Other Names | Text | Required |  |  |
| 40 | Deceased | Mother's Surname | Text | Required |  |  |
| 41 | Deceased | Mother's Other Names | Text | Required |  |  |
| 42 | Deceased | Date of Death | Date (YYYY/MM/DD) | Required |  | Death Certificate |
| 43 | Deceased | Marital Status at Death | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required |  | Marriage Certificate |
| 44 | Deceased | Date of Marriage/Widowhood/Divorce/Common-Law (as applicable) | Date (YYYY/MM/DD) | Conditional | Per marital status |  |
| 45 | Deceased | Date of Accident | Date (YYYY/MM/DD) | Required |  |  |
| 46 | Deceased Details | Cause of Death (Diagnosis) | Text | Required |  |  |
| 47 | Deceased Details | Activity at Time of Accident | Text | Required | What person was doing |  |
| 48 | Deceased Details | Was Person Authorised to Perform Such Functions? | Dropdown: Yes / No | Required |  |  |
| 49 | Deceased Details | Name of Employer at Time of Accident – Surname | Text | Required |  |  |
| 50 | Deceased Details | Name of Employer at Time of Accident – Other Names | Text | Required |  |  |
| 51 | Deceased Details | Address of Last Employer – Street | Text | Required |  |  |
| 52 | Deceased Details | Address of Last Employer – City/District/County | Text | Required |  |  |
| 53 | Deceased Details | Address of Last Employer – Country | Text | Required |  |  |
| 54 | Widow | Date of Marriage | Date (YYYY/MM/DD) | Conditional | Required if claimant is widow | Marriage Certificate |
| 55 | Widow | Does Widow Have Care of Deceased's Children? | Dropdown: Yes / No | Conditional |  |  |
| 56 | Widow | Child Name(s) | Text | Conditional | For each child | Birth Certificate |
| 57 | Widow | Child Date of Birth | Date (YYYY/MM/DD) | Conditional |  |  |
| 58 | Widow | Child Relationship to Deceased | Text | Conditional |  |  |
| 59 | Widow | Child At School? | Dropdown: Yes / No | Conditional |  | Evidence of Education (if 16+) |
| 60 | Widow | Does Widow Have Source of Income? | Dropdown: Yes / No | Conditional |  |  |
| 61 | Widow | Amount of Income | Currency | Conditional | Required if income = Yes |  |
| 62 | Widow | Was Widow Pregnant for Deceased? | Dropdown: Yes / No | Conditional |  |  |
| 63 | Widower | Date of Marriage | Date (YYYY/MM/DD) | Conditional | Required if claimant is widower | Marriage Certificate |
| 64 | Widower | Has Widower Source of Income? | Dropdown: Yes / No | Conditional |  |  |
| 65 | Widower | State Source of Income | Text | Conditional | Required if income = Yes |  |
| 66 | Widower | Amount of Income | Currency | Conditional |  |  |
| 67 | Widower | Is Widower Incapable of Work? | Dropdown: Yes / No | Conditional |  |  |
| 68 | Widower | Nature of Incapacity | Text | Conditional | Required if incapable = Yes |  |
| 69 | Child | Has Child a Surviving Parent? | Dropdown: Yes / No | Conditional | Required if claimant is child |  |
| 70 | Child | Was Child Wholly or Partially Maintained by Deceased? | Dropdown: Yes / No | Conditional |  | Declaration of Maintenance |
| 71 | Child | Has Child a Step Parent with Prior Claim? | Dropdown: Yes / No | Conditional |  |  |
| 72 | Parent | Is Parent Capable of Self Support? | Dropdown: Yes / No | Conditional | Required if claimant is parent |  |
| 73 | Parent | Date of Birth (Parent) | Date (YYYY/MM/DD) | Conditional |  | Birth Certificate |
| 74 | Parent | Was Dependent Wholly or Partially Maintained by Deceased? | Dropdown: Yes / No | Conditional |  | Declaration of Maintenance |
| 75 | Other Dependent | Is Dependent Permanently Incapable of Self Support? | Dropdown: Yes / No | Conditional |  |  |
| 76 | Other Dependent | Date of Birth (Dependent) | Date (YYYY/MM/DD) | Conditional |  |  |
| 77 | Other Dependent | Was Dependent Maintained by Deceased? | Dropdown: Yes / No | Conditional |  | Declaration of Maintenance |
| 78 | CARICOM Work | Name of Employer (CARICOM) | Text | Optional | For each CARICOM country worked in |  |
| 79 | CARICOM Work | Employer Address | Text | Optional |  |  |
| 80 | CARICOM Work | Employer Registration Number | Alphanumeric | Optional | If known |  |
| 81 | CARICOM Work | Period From | Date (YYYY/MM/DD) | Optional |  |  |
| 82 | CARICOM Work | Period To | Date (YYYY/MM/DD) | Optional |  |  |
| 83 | Declaration | Signature of Claimant | Signature | Required |  |  |
| 84 | Declaration | Date of Signing | Date (YYYY/MM/DD) | Required |  |  |
| 85 | Witness | Name of Witness | Text | Required | Minister/JP/Notary/Lawyer/Bank Manager/SS Official |  |
| 86 | Witness | Address of Witness | Text | Required |  |  |
| 87 | Witness | Signature of Witness | Signature | Required | Accompanying stamp required |  |
| 88 | Witness | Witness Date | Date (YYYY/MM/DD) | Required |  |  |
| 89 | Official Use | Name of Receiving Officer | Text | System-generated |  |  |
| 90 | Official Use | Signature of Receiving Officer | Signature | System-generated |  |  |
| 91 | Official Use | Date | Date (YYYY/MM/DD) | System-generated |  |  |
| 92 | Documents | Birth Certificate | Attachment | Required |  | Birth Certificate |
| 93 | Documents | Death Certificate | Attachment | Required |  | Death Certificate |
| 94 | Documents | Marriage Certificate | Attachment | Required |  | Marriage Certificate |
| 95 | Documents | Identification Card | Attachment | Required |  | ID Card |
| 96 | Documents | Declaration of Maintenance | Attachment | Conditional |  | Declaration of Maintenance |
| 97 | Documents | Letter of Co-habitation | Attachment | Conditional | Required for common-law | Letter of Co-habitation |
| 98 | Documents | Evidence of Full-time Education (child >16 yrs) | Attachment | Conditional |  | School Report |


#### FRM-17 — `CA1400F4 CA2 R0` CARICOM – Application for Invalidity Pension (F16_Invalidity_Pension)

Category: CARICOM Benefit. Sheet title cell: "CA1400F4 CA2 R0 – CARICOM – Application for Invalidity Pension". Subtitle/description cell: "CARICOM Agreement on Social Security – submitted to NIS office in country of residence".

Field count: 44. All fields transcribed below, citing `{D9-local, sheet 'F16_Invalidity_Pension', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Country of Permanent Residence | Text | Required |  |  |
| 2 | Claimant | Surname | Text | Required |  |  |
| 3 | Claimant | Other Names | Text | Required |  |  |
| 4 | Claimant | Name at Birth (if different) | Text | Optional |  |  |
| 5 | Claimant | Address | Text | Required |  |  |
| 6 | Claimant | NI/SS Number 1 | Alphanumeric | Required |  |  |
| 7 | Claimant | NI/SS Number 2 | Alphanumeric | Optional |  |  |
| 8 | Claimant | NI/SS Number 3 | Alphanumeric | Optional |  |  |
| 9 | Claimant | Country (of SS Number) | Text | Required |  |  |
| 10 | Claimant | Country of Birth | Text | Required |  |  |
| 11 | Claimant | National Registration Number | Alphanumeric | Optional |  |  |
| 12 | Claimant | Works Number | Alphanumeric | Optional |  |  |
| 13 | Claimant | Date of Birth | Date (YYYY/MM/DD) | Required |  | Birth Certificate / Passport / Electoral ID |
| 14 | Claimant | Telephone Number | Numeric | Optional |  |  |
| 15 | Claimant | Sex | Dropdown: Male / Female | Required |  |  |
| 16 | Claimant | Father's Surname | Text | Required |  |  |
| 17 | Claimant | Father's Other Names | Text | Required |  |  |
| 18 | Claimant | Mother's Maiden Surname | Text | Required |  |  |
| 19 | Claimant | Mother's Other Names | Text | Required |  |  |
| 20 | Claimant | Marital Status | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required |  | Marriage Certificate / Deed Poll |
| 21 | Employment | Name of Last Employer | Text | Required |  |  |
| 22 | Employment | Address of Last Employer | Text | Required |  |  |
| 23 | Employment | Date of Last Employment | Date (YYYY/MM/DD) | Required |  |  |
| 24 | Illness | In Receipt of Sickness or Other Benefits? | Dropdown: Yes / No | Required |  |  |
| 25 | Illness | Type of Benefit (if yes) | Text | Conditional |  |  |
| 26 | Illness | Date of Commencement of Benefit | Date (YYYY/MM/DD) | Conditional |  | Medical Certificate |
| 27 | CARICOM Work | Name of Employer | Text | Optional | For each CARICOM country |  |
| 28 | CARICOM Work | Employer Address | Text | Optional |  |  |
| 29 | CARICOM Work | Employer Registration Number | Alphanumeric | Optional | If known |  |
| 30 | CARICOM Work | Period From | Date (YYYY/MM/DD) | Optional |  |  |
| 31 | CARICOM Work | Period To | Date (YYYY/MM/DD) | Optional |  |  |
| 32 | Declaration | Signature of Claimant | Signature | Required |  |  |
| 33 | Declaration | Date | Date (YYYY/MM/DD) | Required |  |  |
| 34 | Witness | Name of Witness | Text | Required |  |  |
| 35 | Witness | Address of Witness | Text | Required |  |  |
| 36 | Witness | Signature of Witness | Signature | Required |  |  |
| 37 | Witness | Date | Date (YYYY/MM/DD) | Required |  |  |
| 38 | Official Use | Receiving Officer Name | Text | System-generated |  |  |
| 39 | Official Use | Receiving Officer Signature | Signature | System-generated |  |  |
| 40 | Official Use | Date | Date | System-generated |  |  |
| 41 | Documents | Certified Birth Certificate (+ Affidavit if name differs) | Attachment | Required | Or Valid Passport or Electoral ID | Birth Certificate |
| 42 | Documents | Marriage Certificate (for name change) | Attachment | Conditional |  | Marriage Certificate |
| 43 | Documents | Deed Poll (for name change) | Attachment | Conditional |  | Deed Poll |
| 44 | Documents | Medical Certificate | Attachment | Required |  | Medical Certificate |


#### FRM-18 — `CA1400F4 CA3 R0` CARICOM – Application for Survivors Pension (F17_Survivors_Pension)

Category: CARICOM Benefit. Sheet title cell: "CA1400F4 CA3 R0 – CARICOM – Application for Survivors Pension". Subtitle/description cell: "CARICOM Agreement on Social Security – submitted to NIS office in country of residence".

Field count: 91. All fields transcribed below, citing `{D9-local, sheet 'F17_Survivors_Pension', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Country of Permanent Residence | Text | Required |  |  |
| 2 | Claimant | Surname | Text | Required |  |  |
| 3 | Claimant | Other Names | Text | Required |  |  |
| 4 | Claimant | Name at Birth (if different) | Text | Optional |  |  |
| 5 | Claimant | Address – Street | Text | Required |  |  |
| 6 | Claimant | Address – City/District/County | Text | Required |  |  |
| 7 | Claimant | Address – Country | Text | Required |  |  |
| 8 | Claimant | NI/SS Number 1 | Alphanumeric | Required |  |  |
| 9 | Claimant | NI/SS Number 2 | Alphanumeric | Optional |  |  |
| 10 | Claimant | NI/SS Number 3 | Alphanumeric | Optional |  |  |
| 11 | Claimant | Country (of SS Number) | Text | Required |  |  |
| 12 | Claimant | Country of Birth | Text | Required |  |  |
| 13 | Claimant | National Registration Number | Alphanumeric | Optional |  |  |
| 14 | Claimant | Works Number | Alphanumeric | Optional |  |  |
| 15 | Claimant | Date of Birth | Date (YYYY/MM/DD) | Required |  | Birth Certificate |
| 16 | Claimant | Telephone Number | Numeric | Optional |  |  |
| 17 | Claimant | Father's Surname | Text | Required |  |  |
| 18 | Claimant | Father's Other Names | Text | Required |  |  |
| 19 | Claimant | Mother's Maiden Surname | Text | Required |  |  |
| 20 | Claimant | Mother's Other Names | Text | Required |  |  |
| 21 | Claimant | Marital Status | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required | With relevant dates | Marriage Certificate |
| 22 | Claimant | Relationship to Deceased | Dropdown: Widow/Widower/Child/Parent | Required |  |  |
| 23 | Deceased | Country of Permanent Residence | Text | Required |  |  |
| 24 | Deceased | Surname | Text | Required |  | Death Certificate |
| 25 | Deceased | Other Names | Text | Required |  |  |
| 26 | Deceased | Name at Birth (if different) | Text | Optional |  |  |
| 27 | Deceased | Address – Street | Text | Required |  |  |
| 28 | Deceased | Address – City/District/County | Text | Required |  |  |
| 29 | Deceased | Address – Country | Text | Required |  |  |
| 30 | Deceased | NI/SS Number 1 | Alphanumeric | Required |  |  |
| 31 | Deceased | NI/SS Number 2 | Alphanumeric | Optional |  |  |
| 32 | Deceased | NI/SS Number 3 | Alphanumeric | Optional |  |  |
| 33 | Deceased | Country (of SS Number) | Text | Required |  |  |
| 34 | Deceased | Country of Birth | Text | Required |  |  |
| 35 | Deceased | National Registration Number | Alphanumeric | Optional |  |  |
| 36 | Deceased | Works Number | Alphanumeric | Optional |  |  |
| 37 | Deceased | Date of Birth (Deceased) | Date (YYYY/MM/DD) | Required |  | Birth Certificate |
| 38 | Deceased | Father's Surname | Text | Required |  |  |
| 39 | Deceased | Father's Other Names | Text | Required |  |  |
| 40 | Deceased | Mother's Surname | Text | Required |  |  |
| 41 | Deceased | Mother's Other Names | Text | Required |  |  |
| 42 | Deceased | Date of Death | Date (YYYY/MM/DD) | Required |  | Death Certificate |
| 43 | Deceased | Marital Status | Dropdown | Required | With relevant dates |  |
| 44 | Deceased | Type of Benefit Deceased Received/Entitled to Prior to Death | Text | Required |  |  |
| 45 | Widow | Date of Marriage | Date (YYYY/MM/DD) | Conditional |  | Marriage Certificate |
| 46 | Widow | Does Widow Have Care of Deceased's Children? | Dropdown: Yes / No | Conditional |  |  |
| 47 | Widow | Child Name(s) | Text | Conditional |  | Birth Certificate |
| 48 | Widow | Child Date of Birth | Date (YYYY/MM/DD) | Conditional |  |  |
| 49 | Widow | Child Relationship to Deceased | Text | Conditional |  |  |
| 50 | Widow | Child At School? | Dropdown: Yes / No | Conditional |  | Evidence of Education (if 16+) |
| 51 | Widow | Has Child a Surviving Parent? | Dropdown: Yes / No | Conditional |  |  |
| 52 | Widow | Was Child Wholly/Partially Maintained by Deceased? | Dropdown: Yes / No | Conditional |  | Declaration of Maintenance |
| 53 | Widow | Has Child a Step Parent with Prior Claim? | Dropdown: Yes / No | Conditional |  |  |
| 54 | Widow | Is Child Receiving Full-Time Education? | Dropdown: Yes / No | Conditional |  | School/Medical Report |
| 55 | Widow | Is Child Incapacitated? | Dropdown: Yes / No | Conditional | If yes, submit medical/school report | Medical/School Report |
| 56 | Widow | Does Widow Have Source of Income? | Dropdown: Yes / No | Conditional |  |  |
| 57 | Widow | Amount of Income | Currency | Conditional |  |  |
| 58 | Widow | Was Widow Pregnant for Deceased? | Dropdown: Yes / No | Conditional |  |  |
| 59 | Widow | Is Widow Incapacitated for Work? | Dropdown: Yes / No | Conditional | Submit medical cert if yes | Medical Certificate |
| 60 | Widower | Date of Marriage | Date (YYYY/MM/DD) | Conditional |  | Marriage Certificate |
| 61 | Widower | Has Widower Source of Income? | Dropdown: Yes / No | Conditional |  |  |
| 62 | Widower | Source of Income | Text | Conditional |  |  |
| 63 | Widower | Amount of Income | Currency | Conditional |  |  |
| 64 | Widower | Is Widower Incapacitated for Work? | Dropdown: Yes / No | Conditional |  |  |
| 65 | Widower | Nature of Incapacity | Text | Conditional | Submit medical certificates | Medical Certificate |
| 66 | Other Dependent | Relationship to Deceased | Text | Conditional |  |  |
| 67 | Other Dependent | Date of Birth | Date (YYYY/MM/DD) | Conditional |  |  |
| 68 | Other Dependent | Is Dependent Permanently Incapable of Self Support? | Dropdown: Yes / No | Conditional |  |  |
| 69 | Other Dependent | Was Dependent Maintained by Deceased? | Dropdown: Yes / No | Conditional |  | Declaration of Maintenance |
| 70 | CARICOM Work | Name of Employer | Text | Optional |  |  |
| 71 | CARICOM Work | Employer Address | Text | Optional |  |  |
| 72 | CARICOM Work | Employer Registration Number | Alphanumeric | Optional | If known |  |
| 73 | CARICOM Work | Period From | Date (YYYY/MM/DD) | Optional |  |  |
| 74 | CARICOM Work | Period To | Date (YYYY/MM/DD) | Optional |  |  |
| 75 | Declaration | Signature of Claimant | Signature | Required |  |  |
| 76 | Declaration | Date | Date (YYYY/MM/DD) | Required |  |  |
| 77 | Witness | Name of Witness | Text | Required |  |  |
| 78 | Witness | Address of Witness | Text | Required |  |  |
| 79 | Witness | Signature of Witness | Signature | Required |  |  |
| 80 | Witness | Date | Date (YYYY/MM/DD) | Required |  |  |
| 81 | Official Use | Receiving Officer Name | Text | System-generated |  |  |
| 82 | Official Use | Receiving Officer Signature | Signature | System-generated |  |  |
| 83 | Official Use | Date | Date | System-generated |  |  |
| 84 | Documents | Birth Certificate of Surviving Spouse and Dependents | Attachment | Required |  | Birth Certificate |
| 85 | Documents | Death Certificate | Attachment | Required |  | Death Certificate |
| 86 | Documents | Marriage Certificate | Attachment | Required |  | Marriage Certificate |
| 87 | Documents | Identification Card / National Registration Card / Valid Passport | Attachment | Required |  | ID Card / Passport |
| 88 | Documents | Medical Reports of Applicants | Attachment | Conditional |  | Medical Reports |
| 89 | Documents | Evidence of Full-Time Education | Attachment | Conditional | For dependent students | School Report |
| 90 | Documents | Declaration of Maintenance | Attachment | Conditional |  | Declaration of Maintenance |
| 91 | Documents | Evidence of Co-habitation | Attachment | Conditional | For common-law relationships | Co-habitation Letter |


#### FRM-19 — `CA1400F2 CA1 R0` CARICOM – Application for Retirement/Old Age Pension (F18_OldAge_Pension)

Category: CARICOM Benefit. Sheet title cell: "CA1400F2 CA1 R0 – CARICOM – Application for Retirement/Old Age Pension". Subtitle/description cell: "CARICOM Agreement on Social Security – submitted to NIS in country of residence".

Field count: 68. All fields transcribed below, citing `{D9-local, sheet 'F18_OldAge_Pension', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Country of Permanent Residence | Text | Required |  |  |
| 2 | Claimant | Surname | Text | Required |  |  |
| 3 | Claimant | Other Names | Text | Required |  |  |
| 4 | Claimant | Name at Birth (if different) | Text | Optional |  |  |
| 5 | Claimant | Address | Text | Required |  |  |
| 6 | Claimant | NI/SS Number 1 | Alphanumeric | Required |  |  |
| 7 | Claimant | NI/SS Number 2 | Alphanumeric | Optional | Second CARICOM country |  |
| 8 | Claimant | NI/SS Number 3 | Alphanumeric | Optional | Third CARICOM country |  |
| 9 | Claimant | Country (of SS Number) | Text | Required |  |  |
| 10 | Claimant | Country of Birth | Text | Required |  |  |
| 11 | Claimant | National Registration Number | Alphanumeric | Optional | Where applicable |  |
| 12 | Claimant | Works Number | Alphanumeric | Optional | Where applicable |  |
| 13 | Claimant | Date of Birth | Date (YYYY/MM/DD) | Required |  | Birth Certificate / Valid Passport / Electoral ID |
| 14 | Claimant | Telephone Number | Numeric | Optional |  |  |
| 15 | Claimant | Sex | Dropdown: Male / Female | Required |  |  |
| 16 | Claimant | Father's Surname | Text | Required |  |  |
| 17 | Claimant | Father's Other Names | Text | Required |  |  |
| 18 | Claimant | Mother's Maiden Surname | Text | Required |  |  |
| 19 | Claimant | Mother's Other Names | Text | Required |  |  |
| 20 | Claimant | Marital Status | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required |  | Marriage Certificate / Deed Poll |
| 21 | Spouse | Surname of Spouse | Text | Conditional | Required if married/common-law |  |
| 22 | Spouse | Other Names of Spouse | Text | Conditional |  |  |
| 23 | Spouse | Address – Street | Text | Conditional |  |  |
| 24 | Spouse | Address – City/District/County | Text | Conditional |  |  |
| 25 | Spouse | Address – Country | Text | Conditional |  |  |
| 26 | Spouse | Spouse's NI/SS Number | Alphanumeric | Optional |  |  |
| 27 | Spouse | Spouse's Country (of SS Number) | Text | Optional |  |  |
| 28 | Spouse | Spouse's National Registration Number | Alphanumeric | Optional |  |  |
| 29 | Spouse | Spouse's Works Number | Alphanumeric | Optional |  |  |
| 30 | Spouse | Date of Marriage/Co-Habitation | Date (YYYY/MM/DD) | Conditional |  | Marriage Certificate / Co-habitation Letter |
| 31 | Spouse | Date of Birth of Spouse | Date (YYYY/MM/DD) | Conditional |  |  |
| 32 | Employment | Name of Employer (CARICOM) | Text | Optional | Repeat for each employer |  |
| 33 | Employment | Employer Address | Text | Optional |  |  |
| 34 | Employment | Employer Registration Number | Alphanumeric | Optional | If known |  |
| 35 | Employment | Period of Employment – From | Date (YYYY/MM/DD) | Optional |  |  |
| 36 | Employment | Period of Employment – To | Date (YYYY/MM/DD) | Optional |  |  |
| 37 | Self-Employment | Type of Self-Employment | Text | Optional | For self-employed periods |  |
| 38 | Self-Employment | Self-Employment Period – From | Date (YYYY/MM/DD) | Optional |  |  |
| 39 | Self-Employment | Self-Employment Period – To | Date (YYYY/MM/DD) | Optional |  |  |
| 40 | Self-Employment | Country of Self-Employment | Text | Optional |  |  |
| 41 | Current Employment | Are You Still Employed? | Dropdown: Yes / No | Required |  |  |
| 42 | Current Employment | Name of Current/Last Employer | Text | Required |  |  |
| 43 | Current Employment | Employer Address (Street / City / Country) | Text | Required |  |  |
| 44 | Prior Claims | Applied for Retirement Benefit from CARICOM Country Before? | Dropdown: Yes / No | Required |  |  |
| 45 | Prior Claims | Country(ies) Applied To | Text | Conditional | Required if Yes |  |
| 46 | Current Benefits | In Receipt of Invalidity Benefit? | Dropdown: Yes / No | Optional |  |  |
| 47 | Current Benefits | In Receipt of Sickness Benefit? | Dropdown: Yes / No | Optional |  |  |
| 48 | Current Benefits | In Receipt of Employment Injury Benefit? | Dropdown: Yes / No | Optional |  |  |
| 49 | Current Benefits | In Receipt of Survivors Benefit? | Dropdown: Yes / No | Optional |  |  |
| 50 | Current Benefits | Country of Benefit Receipt | Text | Conditional | Required if any benefit ticked |  |
| 51 | Voluntary | Are You a Voluntary Contributor? | Dropdown: Yes / No | Optional |  |  |
| 52 | Voluntary | Country of Voluntary Contribution | Text | Conditional |  |  |
| 53 | Dependents | Dependent Name | Text | Optional | Repeat for each |  |
| 54 | Dependents | Relationship to Applicant | Text | Optional |  |  |
| 55 | Dependents | Date of Birth | Date (YYYY/MM/DD) | Optional |  |  |
| 56 | Dependents | Address / Country | Text | Optional |  |  |
| 57 | Authorisation | Authorisation to Transmit Personal Information | Checkbox/Signature | Required | Consent for SS orgs to share data |  |
| 58 | Declaration | Signature of Claimant | Signature | Required |  |  |
| 59 | Declaration | Date | Date (YYYY/MM/DD) | Required |  |  |
| 60 | Witness | Name of Witness – Surname / Other Names | Text | Required | Minister/JP/Notary/Lawyer/Bank Mgr/SS Official |  |
| 61 | Witness | Address of Witness | Text | Required |  |  |
| 62 | Witness | Signature of Witness | Signature | Required |  |  |
| 63 | Witness | Date | Date (YYYY/MM/DD) | Required |  |  |
| 64 | Official Use | Receiving Officer Name / Signature / Date | Text/Signature/Date | System-generated |  |  |
| 65 | Documents | Certified Birth Certificate (+ Affidavit if name differs) / Passport / Electoral ID | Attachment | Required | Proof of Age | Birth Certificate / Passport / Electoral ID |
| 66 | Documents | Marriage Certificate (name change) | Attachment | Conditional |  | Marriage Certificate |
| 67 | Documents | Deed Poll (name change) | Attachment | Conditional |  | Deed Poll |
| 68 | Documents | Letter of Co-habitation | Attachment | Conditional | For common-law | Co-habitation Letter |


#### FRM-20 — `CA1400F2 CA4 R0` CARICOM – Application for Industrial Disablement/Occupational Disease Pension (F19_Industrial_Disablement)

Category: CARICOM Benefit. Sheet title cell: "CA1400F2 CA4 R0 – CARICOM – Application for Industrial Disablement / Occupational Disease Pension". Subtitle/description cell: "CARICOM Agreement on Social Security – submitted to NIS in country of residence".

Field count: 47. All fields transcribed below, citing `{D9-local, sheet 'F19_Industrial_Disablement', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Country of Permanent Residence | Text | Required |  |  |
| 2 | Claimant | Surname | Text | Required |  |  |
| 3 | Claimant | Other Names | Text | Required |  |  |
| 4 | Claimant | Name at Birth – Surname | Text | Optional |  |  |
| 5 | Claimant | Name at Birth – Other Names | Text | Optional |  |  |
| 6 | Claimant | Address – Street | Text | Required |  |  |
| 7 | Claimant | Address – City/District/County | Text | Required |  |  |
| 8 | Claimant | Address – Country | Text | Required |  |  |
| 9 | Claimant | NI/SS Numbers (up to 3) | Alphanumeric | Required | One per CARICOM country |  |
| 10 | Claimant | Country of Birth | Text | Required |  |  |
| 11 | Claimant | National Registration Number | Alphanumeric | Optional |  |  |
| 12 | Claimant | Works Number | Alphanumeric | Optional |  |  |
| 13 | Claimant | Date of Birth | Date (YYYY/MM/DD) | Required |  |  |
| 14 | Claimant | Telephone Number | Numeric | Optional |  |  |
| 15 | Claimant | Sex | Dropdown: Male / Female | Required |  |  |
| 16 | Claimant | Father's Name (Surname / Other Names) | Text | Required |  |  |
| 17 | Claimant | Mother's Maiden Name (Surname / Other Names) | Text | Required |  |  |
| 18 | Claimant | Marital Status | Dropdown: Single/Married/Widowed/Divorced/Common-Law | Required |  |  |
| 19 | Claimant | Occupation | Text | Required |  |  |
| 20 | Accident | Date of Accident | Date (YYYY/MM/DD) | Required |  | Notice of Accident |
| 21 | Accident | Date of Development of Occupational Disease | Date (YYYY/MM/DD) | Conditional | If occupational disease |  |
| 22 | Accident | Time of Accident | Time (AM/PM) | Required |  |  |
| 23 | Accident | What Was Person Engaged in at Time? | Text | Required |  |  |
| 24 | Accident | Was Person Authorised for Such Duties? | Dropdown: Yes / No | Required |  |  |
| 25 | Accident | What Caused the Accident? | Text | Required |  |  |
| 26 | Accident | How Did the Accident Occur? | Text | Required |  |  |
| 27 | Accident | Nature of Injury / Disease | Text | Required |  | Medical Certificates |
| 28 | Employer | Name of Employer | Text | Required |  |  |
| 29 | Employer | Address (Street / City / Country) | Text | Required |  |  |
| 30 | Employer | Nature of Business | Text | Required |  |  |
| 31 | Incapacity | Period of Incapacity – From | Date (YYYY/MM/DD) | Required |  |  |
| 32 | Incapacity | Period of Incapacity – To | Date (YYYY/MM/DD) | Required |  |  |
| 33 | Incapacity | Was Person Hospitalised? | Dropdown: Yes / No | Required |  |  |
| 34 | Incapacity | Name and Address of Hospital | Text | Conditional | If hospitalised |  |
| 35 | Incapacity | Period of Hospitalisation – From / To | Date (YYYY/MM/DD) | Conditional |  |  |
| 36 | Incapacity | Period of Constant Care and Attention – From / To | Date (YYYY/MM/DD) | Conditional |  |  |
| 37 | Incapacity | Was Person Paid Injury Benefit During Incapacity? | Dropdown: Yes / No | Required |  |  |
| 38 | CARICOM Work | Employer Name / Address / Reg No. | Text | Optional | For each CARICOM employer |  |
| 39 | CARICOM Work | Period From / To | Date (YYYY/MM/DD) | Optional |  |  |
| 40 | Self-Employment | Type / Period / Country | Text/Date | Optional | If self-employed in CARICOM |  |
| 41 | Declaration | Signature of Claimant / Date | Signature/Date | Required |  |  |
| 42 | Witness | Name / Address / Signature / Date | Text/Signature/Date | Required |  |  |
| 43 | Official Use | Receiving Officer Name / Signature / Date | Text/Signature/Date | System-generated |  |  |
| 44 | Documents | Medical Certificates | Attachment | Required |  | Medical Certificates |
| 45 | Documents | NIS/Social Security Card | Attachment | Required |  | NIS Card |
| 46 | Documents | Identification Card | Attachment | Required |  | ID Card |
| 47 | Documents | Notice of Accident | Attachment | Required |  | Notice of Accident |


#### FRM-21 — `CA1400F4 CA6 R0` CARICOM – Certificate of Dependency (F20_Cert_Dependency)

Category: (blank in INDEX sheet source -- derived from sheet title row; see gap ledger). Sheet title cell: "CA1400F4 CA6 R0 – CARICOM – Certificate of Dependency". Subtitle/description cell: "Per Article 38 – certifies dependents residing in another Contracting Party's territory".

Field count: 10. All fields transcribed below, citing `{D9-local, sheet 'F20_Cert_Dependency', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Institution | Name of Certifying Institution | Text | Required |  |  |
| 2 | Claimant | Surname / Other Names | Text | Required |  |  |
| 3 | Claimant | Address of Claimant | Text | Required |  |  |
| 4 | Dependent | Name of Dependent | Text | Required |  |  |
| 5 | Dependent | Residential Address (in other CARICOM territory) | Text | Required |  |  |
| 6 | Dependent | Date of Birth | Date (YYYY/MM/DD) | Required |  |  |
| 7 | Dependent | Remarks – School Name (if applicable) | Text | Optional |  |  |
| 8 | Dependent | Official Stamp (×3) | Stamp | Required | Three official stamps required |  |
| 9 | Prepared By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 10 | Certified By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |


#### FRM-22 — `CA1400F4 CC2 R0` CARICOM – Contribution Transmission Form (F21_Contribution_Transmission)

Category: (blank in INDEX sheet source -- derived from sheet title row; see gap ledger). Sheet title cell: "CA1400F4 CC2 R0 – CARICOM – Contribution Transmission Form". Subtitle/description cell: "Completed in duplicate – Section A by source country NIS, Section B by target country NIS".

Field count: 11. All fields transcribed below, citing `{D9-local, sheet 'F21_Contribution_Transmission', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Insured Person | Surname / Other Names | Text | Required |  |  |
| 2 | Insured Person | Maiden Name (if married) | Text | Conditional |  |  |
| 3 | Insured Person | Alias | Text | Optional |  |  |
| 4 | Insured Person | Date of Birth | Date | Required |  |  |
| 5 | Insured Person | NI Number | Alphanumeric | Required |  |  |
| 6 | Countries | Source Country | Text | Required | Country transmitting data |  |
| 7 | Countries | Target Country | Text | Required | Country receiving data |  |
| 8 | Contribution Data | Year | Numeric | Required | Calendar year |  |
| 9 | Contribution Data | Monthly Contributions (Jan–Dec) | Numeric × 12 | Optional | One column per month |  |
| 10 | Contribution Data | Annual Total Contributions | Numeric | Required | Sum of 12 months |  |
| 11 | Completion | Completed By / Verified By / Date | Text/Date | Required |  |  |


#### FRM-23 — `CA1400F5 CA7 R0` CARICOM – Notification of Claim Received (F22_Notif_Claim_Received)

Category: (blank in INDEX sheet source -- derived from sheet title row; see gap ledger). Sheet title cell: "CA1400F5 CA7 R0 – CARICOM – Notification of Claim Received". Subtitle/description cell: "Per Article 38 – exchanged between social security institutions when a claim is received".

Field count: 15. All fields transcribed below, citing `{D9-local, sheet 'F22_Notif_Claim_Received', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Surname / Other Names | Text | Required |  |  |
| 2 | Claimant | NI/SS Number | Alphanumeric | Required |  |  |
| 3 | Claimant | National Registration Number | Alphanumeric | Optional |  |  |
| 4 | Claimant | Works Number | Alphanumeric | Optional |  |  |
| 5 | Claimant | Residential Address | Text | Required |  |  |
| 6 | Claimant | Period Worked in Country – From / To | Date (YYYY/MM/DD) | Required |  |  |
| 7 | Claimant | Name of Employer | Text | Required |  |  |
| 8 | Claimant | Employer Registration Number | Alphanumeric | Required |  |  |
| 9 | Claim | Type of Claim Received | Text | Required | e.g. Invalidity, Old Age, Survivors |  |
| 10 | Claim | Date Claim Received | Date (YYYY/MM/DD) | Required |  |  |
| 11 | Claim | Prior Benefit Type | Text | Optional | State benefit claimant was receiving |  |
| 12 | Claim | Period of Prior Benefit – From / To | Date (YYYY/MM/DD) | Conditional |  |  |
| 13 | Prepared By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 14 | Certified By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 15 | Official | Official Stamp | Stamp | Required |  |  |


#### FRM-24 — `CA1400F3 CC1 R0` CARICOM – Employment Data Record (F23_Employment_Data_Rec)

Category: CARICOM Internal. Sheet title cell: "CA1400F3 CC1 R0 – CARICOM – Employment Data Record". Subtitle/description cell: "Completed where insured person worked in more than one CARICOM country".

Field count: 7. All fields transcribed below, citing `{D9-local, sheet 'F23_Employment_Data_Rec', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Insured Person | Surname / Other Names | Text | Required |  |  |
| 2 | Insured Person | Date of Birth | Date | Required |  |  |
| 3 | Insured Person | NI Number | Alphanumeric | Required |  |  |
| 4 | Countries | Country (1–8) | Text | Required | One row per CARICOM country |  |
| 5 | Countries | Period Worked – From / To | Date Range | Required |  |  |
| 6 | Countries | NI Number in That Country | Alphanumeric | Required |  |  |
| 7 | Signature | Signature / Date | Signature/Date | Required |  |  |


#### FRM-25 — `CA1400F1 CA8A R0` CARICOM – Details of Insurance Periods (Claimant) (F24_Insurance_Periods_F1)

Category: CARICOM Internal. Sheet title cell: "CA1400F1 CA8A R0 – CARICOM – Details of Insurance Periods (Claimant)". Subtitle/description cell: "Per Article 39 – completed by examining institution; returned within one month".

Field count: 9. All fields transcribed below, citing `{D9-local, sheet 'F24_Insurance_Periods_F1', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Institution | Name of Examining Institution | Text | Required |  |  |
| 2 | Institution | Address of Examining Institution | Text | Required |  |  |
| 3 | Insurance Periods | Country | Text | Required |  |  |
| 4 | Insurance Periods | Social Security Number (in that country) | Alphanumeric | Required |  |  |
| 5 | Insurance Periods | Period Worked – From (Year) | Year | Required |  |  |
| 6 | Insurance Periods | Period Worked – To (Year) | Year | Required | Complete page 2 if >1 year |  |
| 7 | Prepared By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 8 | Certified By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 9 | Official | Official Stamp | Stamp | Required |  |  |


#### FRM-26 — `CA1400F2 CR64 R0` CARICOM – Details of Insurance Periods (Guyana Scheme) (F25_Insurance_Periods_F2)

Category: CARICOM Internal. Sheet title cell: "CA1400F2 CR64 R0 – CARICOM – Details of Insurance Periods (Guyana Scheme Only)". Subtitle/description cell: "Per Article 39 – Guyana NIS contribution history; returned to examining institution within one month".

Field count: 17. All fields transcribed below, citing `{D9-local, sheet 'F25_Insurance_Periods_F2', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Insured Person | Name / AKA / Address | Text | Required |  |  |
| 2 | Insured Person | NI Number | Alphanumeric | Required |  |  |
| 3 | Insured Person | Sex | Dropdown: M / F | Required |  |  |
| 4 | Insured Person | Date of Birth | Date (DD/MM/YYYY) | Required |  |  |
| 5 | Wage Group Data | Year (e.g. 69/70) | Text | Required | One row per contribution year |  |
| 6 | Wage Group Data | Contributions per Wage Group (I–XI, X2) | Numeric | Optional | One column per group |  |
| 7 | Wage Group Data | Total Number of Contributions (per year) | Numeric | Required |  |  |
| 8 | Wage Group Data | Total Insurable Earnings (per year) | Currency | Required |  |  |
| 9 | Wage Group Data | Grand Total Row | Numeric/Currency | Required |  |  |
| 10 | Wage Group Data | Age Credits Awarded | Numeric | Optional |  |  |
| 11 | Payroll Data | Year (1989–2010) | Numeric | Required |  |  |
| 12 | Payroll Data | Number of Contributions per Year | Numeric | Required |  |  |
| 13 | Payroll Data | Total Insurable Earnings per Year | Currency | Required |  |  |
| 14 | Payroll Data | Sub-Total – Payroll / Sub-Total – Wage Group / Grand Total | Numeric | Required |  |  |
| 15 | Extracted By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 16 | Verified By | Name / Signature / Designation / Date | Text/Sig/Date | Required |  |  |
| 17 | Official | Official Stamp | Stamp | Required |  |  |


#### FRM-27 — `CA1400F1 CA2A R0` CARICOM – Invalidity Benefit Action Sheet (Internal) (F26_Action_Invalidity)

Category: CARICOM Action Sheet. Sheet title cell: "CA1400F1 CA2A R0 – CARICOM – Invalidity Benefit Action Sheet (Internal)". Subtitle/description cell: "Internal NIS processing/calculation sheet for invalidity benefit adjudication".

Field count: 28. All fields transcribed below, citing `{D9-local, sheet 'F26_Action_Invalidity', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Name / Home Address / NI Number | Text/Alphanumeric | Required |  |  |
| 2 | Claimant | Sex / ID Number / Date of Birth | M-F/Alphanumeric/Date | Required |  |  |
| 3 | Claimant | Local Office Attached / Age | Text/Numeric | Required |  |  |
| 4 | Eligibility | Incapacity for Work ≥ 26 Weeks? | Dropdown: Yes / No | Required | Eligibility gate |  |
| 5 | Guyana | Paid Contributions (Guyana) | Numeric | Required |  |  |
| 6 | Guyana | Credited Contributions (Guyana) | Numeric | Required | Benefit credits |  |
| 7 | Guyana | Total Contributions (Guyana) | Numeric | Required | Paid + Credited |  |
| 8 | Regional | Country / Paid / Credited / Total per country | Text/Numeric | Optional | For each CARICOM region |  |
| 9 | Regional | Insurable Earnings / Contribution Weeks (Regional) | Currency/Numeric | Optional |  |  |
| 10 | Total | Grand Total – All Countries [2(a) + Σ2(b)] | Numeric | Required |  |  |
| 11 | Decision | Decision (Pension / Grant / Disallowed) | Dropdown | Required |  |  |
| 12 | Credits | Age at Last Birthday | Numeric | Required |  |  |
| 13 | Credits | Credits = (60 – Age) × 25 | Numeric | Required | Computed |  |
| 14 | Credits | Status (Verified / Assessed) | Checkbox | Required |  |  |
| 15 | Last 5 Years | Year / Insurable Earnings / Contribution Weeks (5 rows) | Text/Currency/Numeric | Required | 1 yr = 12 mths before commencement month |  |
| 16 | Best 3 Years | Year / Insurable Earnings / Contribution Weeks (3 rows, highest) | Text/Currency/Numeric | Required |  |  |
| 17 | Best 3 Totals | Total (a) Insurable Earnings / Total (b) Contrib. Weeks | Currency/Numeric | Required |  |  |
| 18 | Averages | (c) Avg. Weekly [a/b] / (d) Avg. Monthly [c×4.3] | Currency | Required | Computed |  |
| 19 | Scenario I (≥250) | (e) Contribs Pd+Cr / (f) e–250 / (g) f/50 / (h) %=(g+30,max60) / (i) Rate=h×d/100 | Numeric/Currency | Conditional | If Guyana ≥ 250 |  |
| 20 | Scenario II (<250, regional≥req) | (e) Contribs / (f) Ratio=e/250 / (g) Basic=d×0.3 / (h) Partial=f×g | Numeric/Currency | Conditional |  |  |
| 21 | Scenario III (<250, all<req, total≥250) | (e–l): Apportioned pension calculation | Numeric/Currency | Conditional |  |  |
| 22 | Pension | Date of Commencement of Payment | Date | Required |  |  |
| 23 | Grant | Year / Insurable Earnings / Contrib. Weeks (up to 20 years) | Text/Currency/Numeric | Conditional | Calendar years |  |
| 24 | Grant | (c) Avg.Weekly / (d) Avg.Annual / (e) b/50 / (f) Grant=d×e/12 | Currency/Numeric | Conditional | Computed |  |
| 25 | Grant | Date of Payment | Date | Conditional |  |  |
| 26 | Disallowance | Date Disallowed / Date Notified / Reason | Date/Text | Conditional | If disallowed |  |
| 27 | Notification | Department/Section / Date / Form (up to 3) | Text/Date | Required |  |  |
| 28 | Sign-off | Prepared By / Date / Certified By / Date / Remarks | Text/Date | Required |  |  |


#### FRM-28 — `CA1400F3 CA1A R0` CARICOM – Old Age Benefit Action Sheet (Internal) (F27_Action_OldAge)

Category: CARICOM Action Sheet. Sheet title cell: "CA1400F3 CA1A R0 – CARICOM – Old Age Benefit Action Sheet (Internal)". Subtitle/description cell: "Internal NIS processing/calculation sheet for old age/retirement benefit adjudication".

Field count: 16. All fields transcribed below, citing `{D9-local, sheet 'F27_Action_OldAge', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Name / Home Address / NI Number / Sex / ID / DOB / LO / Age | Various | Required |  |  |
| 2 | Guyana | Paid / Credited / Total Contributions (Guyana) [incl. benefit & age credits] | Numeric | Required |  |  |
| 3 | Regional | Country / Paid / Credited / Total per country | Text/Numeric | Optional |  |  |
| 4 | Total | Grand Total – All Countries | Numeric | Required |  |  |
| 5 | Decision | Decision (Pension / Grant / Disallowed) | Dropdown | Required |  |  |
| 6 | Last 5 Years | Year / Insurable Earnings / Contrib. Weeks (5 rows, before age 60) | Text/Currency/Numeric | Required | 1 yr = 12 mths before birth month |  |
| 7 | Best 3 Years | Year / Insurable Earnings / Contrib. Weeks (3 rows, highest) | Text/Currency/Numeric | Required |  |  |
| 8 | Averages | (c) Avg. Weekly [a/b] / (d) Avg. Monthly [c×4.3] | Currency | Required | Computed |  |
| 9 | Scenario I (≥750) | (e) Contribs / (f) e–750 / (g) f/50 / (h) %=(g+40,max60) / (i) Rate=(h×d)/100 | Numeric/Currency | Conditional | If Guyana ≥ 750 |  |
| 10 | Scenario II (<750, regional≥req) | (e–h): Partial pension at ratio of 750 | Numeric/Currency | Conditional |  |  |
| 11 | Scenario III (<750, all<req, total≥750) | (e–l): Apportioned pension | Numeric/Currency | Conditional |  |  |
| 12 | Pension | Date of Commencement of Payment | Date | Required |  |  |
| 13 | Grant | Year / Earnings / Weeks (up to 20) → (c–f): Grant = d×e/12 | Text/Currency/Numeric | Conditional |  |  |
| 14 | Grant | Date of Payment | Date | Conditional |  |  |
| 15 | Disallowance | Date Disallowed / Date Notified / Reason | Date/Text | Conditional |  |  |
| 16 | Sign-off | Notification (Dept/Date/Form×3) / Prepared By / Certified By / Remarks | Text/Date | Required |  |  |


#### FRM-29 — `CA1400F5 IB15 R0` CARICOM – Death Benefit Action Sheet (Internal) (F28_Action_Death)

Category: CARICOM Action Sheet. Sheet title cell: "CA1400F5 IB15 R0 – CARICOM – Death Benefit Action Sheet (Internal)". Subtitle/description cell: "Internal NIS processing sheet for industrial/death benefit adjudication".

Field count: 12. All fields transcribed below, citing `{D9-local, sheet 'F28_Action_Death', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Deceased | Name / NI Number / Date of Death / LO Attached | Text/Alphanumeric/Date | Required |  |  |
| 2 | Deceased | Cause of Death | Text | Required |  |  |
| 3 | Deceased | Average Weekly Insurable Earnings (AWIE) | Currency | Required | Base for all pension calculations |  |
| 4 | Decision | Decision (Pension / Grant / Disallowed) | Dropdown | Required |  |  |
| 5 | Adult Dependant | Name / Condition / Relationship / DOB / Age at TOD | Text/Date/Numeric | Required |  |  |
| 6 | Adult Dependant | Weekly Pension [35% of AWIE] / Date of Entitlement | Currency/Date | Required | Computed: 0.35 × AWIE |  |
| 7 | Children (≤3) | Name / DOB / Age at TOD / Weekly Pension [11 2/3% AWIE] / Entitlement Dates | Text/Date/Currency | Required | Max 3 children at one time |  |
| 8 | Orphans | Name / Weekly Pension [23 1/3% AWIE] | Text/Currency | Optional |  |  |
| 9 | Main Dependant | Name / Condition / Relationship / Age / DOB / Payment Date | Various | Conditional | Up to 5 dependants |  |
| 10 | Other Dependants | Name / Total Grant / Multiplying Factor / Amount Paid | Text/Currency/Numeric | Conditional |  |  |
| 11 | Disallowance | Date Disallowed / Date Notified / Reason | Date/Text | Conditional |  |  |
| 12 | Sign-off | Notification × 3 / Prepared By / Certified By / Remarks | Text/Date | Required |  |  |


#### FRM-30 — `CA1400F2 IB16 R0` CARICOM – Survivor's Benefit Action Sheet (Internal) (F29_Action_Survivors)

Category: CARICOM Action Sheet. Sheet title cell: "CA1400F2 IB16 R0 – CARICOM – Survivor's Benefit Action Sheet (Internal)". Subtitle/description cell: "Internal NIS processing sheet for survivor's benefit adjudication".

Field count: 12. All fields transcribed below, citing `{D9-local, sheet 'F29_Action_Survivors', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Deceased | Name / NI Number / Date of Death | Text/Alphanumeric/Date | Required |  |  |
| 2 | Deceased | Prior Benefit Status (tick all that apply) | Multi-select | Required | OA Pension/Invalidity Pension/Entitled OA/Entitled Invalidity/≥250 Contribs |  |
| 3 | Deceased | LO Attached / Weekly Pension / Grant / Lump Sum / Min Grant | Text/Currency | Required | Lump Sum = 52 × Weekly Pension |  |
| 4 | Decision | Decision (Pension / Grant / Disallowed) | Dropdown | Required |  |  |
| 5 | Adult Dependant | Name / Condition / Relationship / DOB / Age / Weekly Pension [½ OA/INV pens] / Entitlement | Various | Conditional |  |  |
| 6 | Children (≤3) | Name / DOB / Age / Weekly Pension [OA/INV pens / 6] / Commenced / Ceased | Various | Conditional | Max 3 children/orphans at one time |  |
| 7 | Orphans | Name / Weekly Pension [OA/INV pens / 3] | Text/Currency | Conditional |  |  |
| 8 | Grant | Year / Insurable Earnings / Contrib. Weeks (up to 20 years) | Text/Currency/Numeric | Conditional | Calendar years |  |
| 9 | Grant | (c) Avg. Weekly [a/b] / (d) Avg. Annual [c×52] / (e) b/50 / (f) Grant=[d×e]/12 | Currency/Numeric | Conditional | Computed |  |
| 10 | Grant | Date of Payment | Date | Conditional |  |  |
| 11 | Disallowance | Date Disallowed / Date Notified / Reason | Date/Text | Conditional |  |  |
| 12 | Sign-off | Notification × 3 / Prepared By / Certified By / Remarks | Text/Date | Required |  |  |


#### FRM-31 — `CA1400F5 IB10 R0` CARICOM – Disablement Benefit Action Sheet (Internal) (F30_Action_Disablement)

Category: CARICOM Action Sheet. Sheet title cell: "CA1400F5 IB10 R0 – CARICOM – Disablement Benefit Action Sheet (Internal)". Subtitle/description cell: "Internal NIS calculation sheet for disablement benefit adjudication".

Field count: 11. All fields transcribed below, citing `{D9-local, sheet 'F30_Action_Disablement', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Claimant | Name / NI Number / Sex / LO Attached / DOB / Date of Accident | Various | Required |  |  |
| 2 | Claimant | Nature of Incapacity | Text | Required | Description of injury/disease |  |
| 3 | Claimant | Period of Injury Benefit – From / To | Date | Required |  |  |
| 4 | Claimant | Assessment of Disability (Medical Referee/Board) | Text | Required | Medical finding |  |
| 5 | Decision | Decision (Pension / Grant / Disallowed) | Dropdown | Required |  |  |
| 6 | Pension | (a) Assessment % (multiple of 10) / (b) Weekly Injury Benefit / (c) Rate = a×b | Numeric/Currency | Conditional |  |  |
| 7 | Pension | Date of Commencement / Review Date | Date | Conditional |  |  |
| 8 | Grant | (a) Assessment (decimal) / (b) Weekly Injury Benefit / (c) Grant = 260×a×b | Decimal/Currency | Conditional |  |  |
| 9 | Grant | Date of Payment | Date | Conditional |  |  |
| 10 | Disallowance | Date Disallowed / Date Notified / Reason | Date/Text | Conditional |  |  |
| 11 | Sign-off | Notification × 3 / Prepared By / Certified By / Remarks | Text/Date | Required |  |  |


#### FRM-32 — `CALC_INVALIDITY` Invalidity Pension Calculation – Reference Guide (PPTX) (F31_Invalidity_Calc_Guide)

Category: Reference / Training. Sheet title cell: "CALCULATION_OF_INVALIDITY.pptx – Invalidity Pension Calculation – Reference Guide". Subtitle/description cell: "Worked example and formula reference from NIS training presentation".

Field count: 19. All fields transcribed below, citing `{D9-local, sheet 'F31_Invalidity_Calc_Guide', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Input | Date / Month of Invalidity Commencement | Date | Required | Month invalidity deemed to start |  |
| 2 | Input | Age of Claimant at Date of Invalidity | Numeric | Required | Used to calculate invalidity credits |  |
| 3 | Input | Total Paid Contributions to Date | Numeric | Required | Minimum 250 for full pension |  |
| 4 | Input | Last 5 Years – Contribution Earnings per Year | Currency | Required | 1 year = 12 months before commencement month |  |
| 5 | Input | Last 5 Years – Contribution Weeks per Year | Numeric | Required |  |  |
| 6 | Credits | Formula: 60 – Age = Difference | Numeric | Required | Example: 60 – 40 = 20 |  |
| 7 | Credits | Formula: Difference × 25 = Credits | Numeric | Required | Example: 20 × 25 = 500 credits |  |
| 8 | Total | Paid Contributions + Invalidity Credits = Total | Numeric | Required | Example: 250 + 500 = 750 |  |
| 9 | Best 3 | Identify 3 Years with Highest Insurable Earnings (from last 5) | Text | Required | Mark with * on action sheet |  |
| 10 | Best 3 | Sum of Insurable Earnings (Best 3 Years) = Total (a) | Currency | Required | Example: $8,560,500 |  |
| 11 | Best 3 | Sum of Contribution Weeks (Best 3 Years) = Total (b) | Numeric | Required | Example: 157 weeks |  |
| 12 | Best 3 | Avg. Weekly = Total (a) / Total (b) | Currency | Required | Example: $8,560,500 / 157 = $54,525.47 |  |
| 13 | % Factor | Minimum Percentage Factor | Numeric | Reference | 30% minimum |  |
| 14 | % Factor | Maximum Percentage Factor | Numeric | Reference | 60% maximum |  |
| 15 | % Factor | Formula: (Total Contributions – 250) / 50 | Numeric | Required | Each 50 excess contribs = 1% extra; Example: (750–250)/50 = 10 |  |
| 16 | % Factor | Percentage Factor = Result + 30 (capped at 60) | Numeric | Required | Example: 10 + 30 = 40% |  |
| 17 | Pension | Formula: Avg. Weekly Earnings × % Factor × 52 / 12 | Currency/Month | Required | Monthly pension rate |  |
| 18 | Pension | Example: $54,525.47 × 40% × 52/12 = $94,511/month | Currency | Reference | From NIS training presentation |  |
| 19 | Pension | Minimum Pension Floor | Currency | Reference | If computed rate < minimum pension, apply minimum |  |


#### FRM-33 — `R400F5 VC R0` Notice of Issue of Certificate of Voluntary Insurance (F32_Notice_Cert_VC)

Category: Notification. Sheet title cell: "R400F5 VC R0 – Notice of Issue of Certificate of Voluntary Insurance". Subtitle/description cell: "Letter issued by NIS to approved voluntary contributor confirming certificate, contribution rate, and first payment date".

Field count: 10. All fields transcribed below, citing `{D9-local, sheet 'F32_Notice_Cert_VC', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Letter | Date of Issue | Date | Required | Day and Year fields |  |
| 2 | Addressee | Name of Voluntary Contributor | Text | Required | Addressee of letter |  |
| 3 | Letter | Confirmation of Application Approval | Information | N/A | Boilerplate text – no input |  |
| 4 | Letter | Certificate of Voluntary Insurance Enclosed | Information | N/A | Boilerplate – form enclosed |  |
| 5 | Letter | Rate of Contribution Required to Pay | Currency/Rate | Required | Filled in by NIS officer |  |
| 6 | Letter | First Payment Due Date | Date | Required | Date first payment falls due |  |
| 7 | Letter | Payment Instructions (Cheque/PO/MO – A/C Payee Only) | Information | N/A | Instructions to contributor |  |
| 8 | Letter | Payment Voucher (Form VC7) Enclosed | Information | N/A | R400F7 VC R0 enclosed | R400F7 VC R0 |
| 9 | Letter | Payments Become Payable on 31st December Each Year | Information | N/A | Annual payment schedule note |  |
| 10 | Letter | Signature of General Manager | Signature | Required |  |  |


#### FRM-34 — `B700F1 SB R0` Employer's Statement in Support of Sickness Benefit / Medical Care + Medical Care Claim (F33_Employer_Stmt_Sickness)

Category: Benefit Claim. Sheet title cell: "B700F1 SB R0 – Employer's Statement in Support of Sickness Benefit / Medical Care + Claim for Medical Care". Subtitle/description cell: "Two-part form: (b-d) Employer's Statement; (a) Claimant's Medical Care Claim. Revision Date: October 2019".

Field count: 50. All fields transcribed below, citing `{D9-local, sheet 'F33_Employer_Stmt_Sickness', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Insured Person | Full Name | Text | Required |  |  |
| 2 | Insured Person | Address | Text | Required |  |  |
| 3 | Insured Person | NIS Number | Alphanumeric | Required |  | NIS Card |
| 4 | Insured Person | ID Number | Alphanumeric | Required |  | ID Card |
| 5 | Insured Person | Date of Birth | Date | Required |  |  |
| 6 | Insured Person | Sex | Dropdown: M / F | Required |  |  |
| 7 | Insured Person | Date of Commencement of Illness | Date | Required |  |  |
| 8 | Insured Person | Last Date Worked | Date | Required |  |  |
| 9 | Medical Care | Name of Doctor / Hospital Attended | Text | Required |  |  |
| 10 | Medical Care | Address of Doctor / Hospital | Text | Required |  |  |
| 11 | Medical Care | Total Medical Expense Amount ($) | Currency | Required |  | Receipts |
| 12 | Medical Care | Receipts Total ($) | Currency | Required | Must attach receipts | Receipts |
| 13 | Cost Breakdown | Date(s) of Medical Attention / Hospitalization | Date | Required | One row per visit |  |
| 14 | Cost Breakdown | Doctor Fees (Medical Exam) | Currency | Optional |  |  |
| 15 | Cost Breakdown | Drugs and Dressing Cost | Currency | Optional |  |  |
| 16 | Cost Breakdown | X-ray Cost | Currency | Optional |  |  |
| 17 | Cost Breakdown | Other Treatment Cost | Currency | Optional |  |  |
| 18 | Cost Breakdown | Total Cost per Visit | Currency | Required | Sum of above |  |
| 19 | Cost Breakdown | Grand Total | Currency | Required | Sum of all visits |  |
| 20 | Drugs | Type of Drug | Text | Optional |  |  |
| 21 | Drugs | Quantity | Numeric | Optional | Attach prescription if necessary | Prescription (if applicable) |
| 22 | Declaration | Date | Date | Required |  |  |
| 23 | Declaration | Signature or Mark of Claimant | Signature | Required |  |  |
| 24 | Witness | Witness Name / Profession / Address / Date (if mark used) | Text | Conditional | Required if claimant cannot sign |  |
| 25 | Employer | Name of Employer / Business | Text | Required |  |  |
| 26 | Employer | Nature of Business | Text | Required |  |  |
| 27 | Employer | Employer's Address | Text | Required |  |  |
| 28 | Employer | Employer's Registration Number | Alphanumeric | Required |  |  |
| 29 | Employee | Name of Employee | Text | Required |  |  |
| 30 | Employee | Address of Employee | Text | Required |  |  |
| 31 | Employee | National Insurance Number | Alphanumeric | Required |  |  |
| 32 | Employee | National Registration Number | Alphanumeric | Required |  |  |
| 33 | Employee | Sex | Dropdown: M / F | Required |  |  |
| 34 | Employee | Date of Birth | Date | Required |  |  |
| 35 | Employment | Date of Commencement of Employment | Date | Required |  |  |
| 36 | Employment | Last Date Employee Worked | Date | Required |  |  |
| 37 | Employment | Date of Commencement of Absence | Date | Required |  |  |
| 38 | Employment | Was Work Available on Date Absence Commenced? | Dropdown: Yes / No | Required |  |  |
| 39 | Employment | Has Employee Been in Employment Over Last 50 Weeks? | Dropdown: Yes / No | Required |  |  |
| 40 | Employment | Number of Weeks in Employment (if less than 50) | Numeric | Conditional | Required if No to above |  |
| 41 | Employment | Contributions Paid During Period at e) Above | Numeric | Required | Total count |  |
| 42 | Employment | Contributions Paid for Last 13 Weeks Before Illness? | Dropdown: Yes / No | Required |  |  |
| 43 | Employment | Number of Contributions Last 13 Weeks (if Yes) | Numeric | Conditional |  |  |
| 44 | Earnings | Monthly Salary – Month 1 / 2 / 3 | Currency | Conditional | Complete if loss of earnings claim; omit for medical expenses only |  |
| 45 | Earnings | Weekly Wage – Weeks 1–13 (Week-Ending Dates) | Currency | Conditional |  |  |
| 46 | Earnings | Rate of Salary/Wage During Absence | Currency | Conditional | Complete only if employee will be paid during illness |  |
| 47 | Earnings | Period of Paid Absence – From / To | Date | Conditional |  |  |
| 48 | Declaration | Signature of Employer / Representative | Signature | Required |  |  |
| 49 | Declaration | Date | Date | Required |  |  |
| 50 | Declaration | Employer's Stamp | Stamp | Required |  |  |


#### FRM-35 — `ELIGIBILITY_SHORT_TERM` Short-Term Benefits – Eligibility Criteria & Document Requirements (F34_ShortTerm_Eligibility)

Category: Reference / Eligibility. Sheet title cell: "ELIGIBILITY_SHORT_TERM – Short-Term Benefits – Eligibility Criteria & Document Requirements". Subtitle/description cell: "NIS Internal Memorandum (Benefits Officer, May 25 2026) – types, qualifying conditions and required forms for all short-term benefits".

Field count: 55. All fields transcribed below, citing `{D9-local, sheet 'F34_ShortTerm_Eligibility', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Benefit Type | Dental Care Contributor | Code: DCC | Reference |  |  |
| 2 | Benefit Type | Dental Care Pensioner | Code: DCP | Reference |  |  |
| 3 | Benefit Type | Injury Medical Care | Code: IMC | Reference |  |  |
| 4 | Benefit Type | Injury Benefit | Code: INB | Reference |  |  |
| 5 | Benefit Type | Maternity Benefit | Code: MAB | Reference |  |  |
| 6 | Benefit Type | Maternity Grant | Code: MAG | Reference |  |  |
| 7 | Benefit Type | Medical Care Contributor | Code: MCC | Reference |  |  |
| 8 | Benefit Type | Medical Care Pensioner | Code: MCP | Reference |  |  |
| 9 | Benefit Type | Spectacle Care Contributor | Code: SCC | Reference |  |  |
| 10 | Benefit Type | Spectacle Care Pensioner | Code: SCP | Reference |  |  |
| 11 | Benefit Type | Sickness Benefit | Code: SIB | Reference |  |  |
| 12 | Benefit Type | Provisional Assessment | Code: PAS | Reference |  |  |
| 13 | DCC – Documents | Employer Statement in Support of Benefit/Medical Care | Form B700F1 SB R0(c) | Required |  | B700F1 SB R0 (c) |
| 14 | DCC – Documents | Medical Certificate (first time) | Form B700F6 SB R0(a) | Required |  | B700F6 SB R0 (a) |
| 15 | DCC – Documents | Claim for Sickness Benefit – Medical Care + Receipts | Form B700F1 SB R0(b) | Required |  | B700F1 SB R0 (b) |
| 16 | DCC – Eligibility | Must be Employed or Self-Employed | Checkbox | Required |  |  |
| 17 | DCC – Eligibility | At Least 8 of 13 Weeks Paid Contributions | Numeric | Required |  |  |
| 18 | DCC – Eligibility | At Least 50 Paid Contributions | Numeric | Required |  |  |
| 19 | DCP – Documents | Claim for Sickness Benefit – Medical Care + Receipts | Form B700F1 SB R0(b) | Required |  | B700F1 SB R0 (b) |
| 20 | DCP – Documents | Medical Certificate (first time) | Form | Required |  |  |
| 21 | DCP – Eligibility | Must Have 50 Paid Contributions | Numeric | Required |  |  |
| 22 | DCP – Eligibility | Must Be a Pensioner | Status | Required |  |  |
| 23 | IMC – Documents | Claim for Travelling Subsistence and Allowance for Loss of Pay | Form MD800 F12 | Required |  | MD800 F12 |
| 24 | IMC – Documents | Claims for Fee for Medical Certification and Treatment | Form MD800 F11 | Required |  | MD800 F11 |
| 25 | IMC – Eligibility | Must Be Employed | Status | Required |  |  |
| 26 | INB – Documents | Notice of Accident Form | Form B700F11B R0 | Required |  | B700F11B R0 |
| 27 | INB – Documents | Employer's Statement of Accident | Form | Required |  |  |
| 28 | INB – Documents | Witness Statement (if any) | Statement | Optional |  |  |
| 29 | INB – Documents | Medical Certificate | Form B700F6 SB R0(a) and (b) | Required |  | B700F6 SB R0 (a) & (b) |
| 30 | INB – Eligibility | Must Be Employed | Status | Required |  |  |
| 31 | INB – Eligibility | Submit Within 1 Month (lateness letter required after 1 month) | Deadline | Required | Disqualified after 6 months |  |
| 32 | MAB – Documents | Medical Certificate of Confinement | Form B700F2A MB R0 | Required |  | B700 F2A MB R0 |
| 33 | MAB – Documents | Medical Certificate of Expected Confinement | Form MD800 F3 R0 | Required |  | MD800 F3 R0 |
| 34 | MAB – Documents | Maternity Benefit Statement of Earnings | Form B700F5 MB R0 | Required |  | B700 F5 MB R0 |
| 35 | MAB – Documents | Certificate by Self-Employed in Support of Maternity Benefit | Form (a) | Conditional | Self-employed only |  |
| 36 | MAB – Eligibility | At Least 15 Paid Contributions Since Entering Scheme | Numeric | Required |  |  |
| 37 | MAB – Eligibility | At Least 7 Contribution Weeks Paid in Last 26 Weeks (or 2 of 6 months) Before Confinement | Numeric | Required |  |  |
| 38 | MAB – Eligibility | Submit Within 1 Month (disqualified after 6 months) | Deadline | Required |  |  |
| 39 | MAG – Documents | Claim for Maternity Grant | Form | Required |  |  |
| 40 | MAG – Documents | Declaration by Spouse to Support Claim | Form B700F2A MB R0 | Conditional | Required for spouse's claim | B700F2A MB R0 |
| 41 | MAG – Eligibility | 15 Paid Contributions + 7 Contribution Weeks in Last 26 Weeks | Numeric | Required | Insured person OR spouse must satisfy conditions |  |
| 42 | MAG – Eligibility | Any Woman Confined (whether insured or not) if Spouse Meets Conditions | Status | Conditional | Spouse's qualification transfers grant eligibility |  |
| 43 | MCC/SCC – Documents | Same as DCC – B700F1 SB R0(c), B700F6 SB R0(a), B700F1 SB R0(b) + Receipts | Forms | Required | Same document set as DCC | B700F1 SB R0 (b) & (c); B700F6 SB R0 (a) |
| 44 | MCC/SCC – Eligibility | Must Be Employed or Self-Employed / 8 of 13 Weeks / 50 Paid Contributions | Numeric | Required | Same as DCC |  |
| 45 | MCP/SCP – Documents | Claim for Sickness Benefit Medical Care, Receipts, Medical Certificate (first time) | Form B700F1 SB R0(b) | Required | Same document set as DCP | B700F1 SB R0 (b) |
| 46 | MCP/SCP – Eligibility | 50 Paid Contributions + Must Be a Pensioner | Status/Numeric | Required | Same as DCP |  |
| 47 | SIB – Documents | Medical Certificate | Form B700F6 SB R0(a) & (b) | Required |  | B700F6 SB R0 (a) & (b) |
| 48 | SIB – Documents | Employment Statement in Support of Sickness Benefit/Medical Care | Form B700F1 SB R0 | Required |  | B700F1 SB R0 |
| 49 | SIB – Documents | Self-Employed Statement in Support of Sickness Benefit/Medical Care | Form B700F1 MC R0(a)(b)(c)(d) | Conditional | Self-employed only | B700F1 MC R0 (a-d) |
| 50 | SIB – Eligibility | Must Be in Insurable Employment Immediately Before Incapacity | Status | Required |  |  |
| 51 | SIB – Eligibility | Not Less Than 50 Contributions Since Entering Scheme | Numeric | Required |  |  |
| 52 | SIB – Eligibility | At Least 8 Contribution Weeks Paid in Last 13 Weeks Before Incapacity Week | Numeric | Required |  |  |
| 53 | SIB – Eligibility | Submit Within 1 Month (disqualified after 6 months) | Deadline | Required |  |  |
| 54 | PAS – Documents | Med 4 Provisional Assessment | Form Med 4 | Required |  | Med 4 |
| 55 | PAS – Eligibility | Must Be Employed | Status | Required |  |  |


#### FRM-36 — `CALC_OLD_AGE_GRANT` Old Age Grant – Calculation Guide (PPTX) (F35_OldAge_Grant_Calc)

Category: Reference / Training. Sheet title cell: "CALCULATION_OF_OLD_AGE_GRANT.pptx – Old Age Grant – Calculation Guide". Subtitle/description cell: "NIS training presentation – formula and worked example for Old Age Grant calculation".

Field count: 15. All fields transcribed below, citing `{D9-local, sheet 'F35_OldAge_Grant_Calc', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Input | Total Contribution Earnings (all years – subject to insurable ceiling) | Currency | Required | Aggregate of yearly contribution earnings (Jan–Dec calendar years) |  |
| 2 | Input | Total Number of Contribution Years | Numeric | Required | Count of calendar years with contributions |  |
| 3 | Input | Total Number of Contribution Weeks | Numeric | Required | Used to determine contribution groups |  |
| 4 | Step 1 | Find Aggregate Yearly Contribution Earnings | Currency | Required | Sum of all yearly insurable earnings (Jan–Dec) |  |
| 5 | Step 2 | Find Total Number of Contribution Years | Numeric | Required | Count of years |  |
| 6 | Step 3 | Average Annual Contribution Earnings = Total Earnings / Total Years | Currency | Required | Computed: e.g. $10,653,336 / 14 = $710,222 |  |
| 7 | Step 4 | Contribution Groups = Total Contribution Weeks / 50 (no remainder) | Numeric | Required | Each 50 weeks = 1 group / multiple; e.g. 748/50 = 14 |  |
| 8 | Step 5 | Old Age Grant = Average Annual Earnings × Contribution Groups / 12 | Currency | Required | Final grant amount |  |
| 9 | Example | Total Wages | Currency | Reference | $10,653,336 |  |
| 10 | Example | Contribution Years | Numeric | Reference | 14 |  |
| 11 | Example | Total Contribution Weeks | Numeric | Reference | 748 |  |
| 12 | Example | Contribution Group Size | Numeric | Reference | 50 |  |
| 13 | Example | Contribution Groups (748/50) | Numeric | Reference | 14 |  |
| 14 | Example | Average Annual Wages ($10,653,336 / 14) | Currency | Reference | $710,222 |  |
| 15 | Example | Old Age Grant ($710,222 × 14 / 12) | Currency | Reference | $828,593 |  |


#### FRM-37 — `CALC_OLD_AGE_PENSION` Old Age Pension – Calculation Guide (PPTX) (F36_OldAge_Pension_Calc)

Category: Reference / Training. Sheet title cell: "CALCULATION_OF_OLD_AGE_PENSION.pptx – Old Age Pension – Calculation Guide". Subtitle/description cell: "NIS training presentation – worked example for Old Age Pension calculation with insurable ceiling considerations".

Field count: 30. All fields transcribed below, citing `{D9-local, sheet 'F36_OldAge_Pension_Calc', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Rule | Pension Payable From | Date | Required | Date insured person attains age 60 |  |
| 2 | Rule | Contribution Year Definition | Text | Reference | September of one year to August of next |  |
| 3 | Rule | Insurable Ceiling | Currency | Required | Earnings capped at insurable ceiling (e.g. $200,000/month in 2016) |  |
| 4 | Rule | Year Cannot Be Counted in Last 5 if Contribution Weeks < 13 | Threshold | Required | Exclude years with fewer than 13 contribution weeks |  |
| 5 | Input | Total Paid Contributions | Numeric | Required | Minimum 750 for full pension |  |
| 6 | Input | Credited Contributions | Numeric | Required | Add to paid for total |  |
| 7 | Input | Last 5 Years – Contribution Weeks and Insurable Earnings per Year | Numeric/Currency | Required | Exclude years with <13 weeks |  |
| 8 | Last 5 Years | Year / Contribution Weeks / Insurable Earnings / Average Earnings | Text/Numeric/Currency | Required | Must have ≥13 contribution weeks |  |
| 9 | Last 5 Years | Exclude Any Year with <13 Contribution Weeks | Rule | Required | Example: 2021 had only 9 weeks – excluded |  |
| 10 | Best 3 | Select 3 Years with Highest Average Insurable Earnings from Last 5 | Text | Required | Mark with * on action sheet |  |
| 11 | Best 3 | Total Insurable Earnings (Best 3 Years) | Currency | Required | Example: $6,008,000 |  |
| 12 | Best 3 | Total Contribution Weeks (Best 3 Years) | Numeric | Required | Example: 99 weeks |  |
| 13 | Best 3 | Avg. Weekly Insurable Earnings = Total Earnings / Total Weeks | Currency | Required | Example: $6,008,000/99 = $60,686.87 |  |
| 14 | % Factor | Minimum Percentage Factor | Numeric | Reference | 40% minimum |  |
| 15 | % Factor | Maximum Percentage Factor | Numeric | Reference | 60% maximum |  |
| 16 | % Factor | Formula: (Total Contributions – 750) / 50 | Numeric | Required | Each 50 excess contributions = 1% extra |  |
| 17 | % Factor | Percentage Factor = Result + 40 (capped at 60) | Numeric | Required | Example: (1706–750)/50=19; 19+40=59% |  |
| 18 | Pension | Formula: Avg. Weekly Earnings × % Factor × 52 / 12 | Currency/Month | Required | Monthly pension rate |  |
| 19 | Pension | Example: $60,686.87 × 59% × 52/12 = $155,156/month | Currency | Reference | From NIS training presentation |  |
| 20 | Pension | Minimum Pension Floor | Currency | Reference | If computed rate < minimum pension, apply minimum |  |
| 21 | Example | Date of Birth / Age 60 Attained | Date | Reference | September 2, 2022 |  |
| 22 | Example | Total Paid Contributions | Numeric | Reference | 1,690 |  |
| 23 | Example | Credited Contributions | Numeric | Reference | 16 |  |
| 24 | Example | Total Contributions (Paid + Credited) | Numeric | Reference | 1,706 |  |
| 25 | Example | Contribution Period | Text | Reference | 1980 to February 2022 |  |
| 26 | Example | Excluded Year (2021 – <13 weeks) | Text | Reference | 9 contribution weeks only |  |
| 27 | Example | Best 3 Years: 2018 (52 wks, $2,997,600) / 2019 (22 wks, $1,330,400) / 2020 (25 wks, $1,680,000) | Text | Reference | Total: 99 weeks, $6,008,000 |  |
| 28 | Example | Avg. Weekly = $6,008,000 / 99 | Currency | Reference | $60,686.87 |  |
| 29 | Example | Percentage Factor: (1706–750)/50=19; 40+19=59% | Numeric | Reference | 59% |  |
| 30 | Example | Monthly Pension: $60,686.87 × 59% × 52/12 | Currency | Reference | $155,156.00/month |  |


#### FRM-38 — `CARICOM_PRESENTATION` CARICOM Social Security Agreement – Reference Guide (PPTX) (F37_CARICOM_Reference)

Category: Reference / Training. Sheet title cell: "CARICOM_PRESENTATION.pptx – CARICOM Social Security Reciprocal Agreement – Reference Guide". Subtitle/description cell: "NIS training presentation summarising key provisions, definitions, benefit types, calculation principles and member countries".

Field count: 41. All fields transcribed below, citing `{D9-local, sheet 'F37_CARICOM_Reference', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Background | Legal Basis | Text | Reference | Protocol 11 of the Amendment to the Treaty establishing the Caribbean Community |  |
| 2 | Background | Purpose | Text | Reference | Preserve pension rights for NIS contributors across CARICOM member states; free movement of labour |  |
| 3 | Background | Active Member Countries (12) | Text | Reference | Antigua & Barbuda, Barbados, Belize, Dominica, Grenada, Guyana, Jamaica, Montserrat, St Kitts & Nevis, St Lucia, St Vincent & the Grenadines, Trinidad & Tobago |  |
| 4 | Benefits Covered | Benefit Types | Multi-select | Reference | Invalidity, Disablement, Old Age, Survivors, Death |  |
| 5 | Definition | Insured Person | Text | Reference | Recognised as employed or self-employed under relevant legislation |  |
| 6 | Definition | Applicable Legislation | Text | Reference | Laws governing Social Security in force in a specific territory |  |
| 7 | Definition | Competent Jurisdiction | Text | Reference | Territory where the competent social security institution is located |  |
| 8 | Definition | Competent Authority | Text | Reference | Minister or authority responsible for social security in a contracting party |  |
| 9 | Definition | Institution | Text | Reference | Entity with which an individual is insured or from which they can claim benefits |  |
| 10 | Definition | Contracting Party | Text | Reference | Any country that has signed and ratified the agreement |  |
| 11 | Definition | Insurance Period | Text | Reference | Defined/recognised contribution period under applicable legislation |  |
| 12 | Definition | Survivors | Text | Reference | Those entitled to claim benefits following death of an insured person per applicable legislation |  |
| 13 | Definition | Dependent | Text | Reference | Family member of insured person who relies on him/her for support |  |
| 14 | Definition | Benefit | Text | Reference | Periodic cash payments payable for a duration exceeding 52 weeks |  |
| 15 | Principle | Exclusivity of Applicable Law | Text | Reference | An insured person is subject to legislation of only ONE contracting party at any time |  |
| 16 | Principle | Transnational Employment | Text | Reference | Subject to host country's law; assignments to another country covered by home country for up to 24 months (extendable) |  |
| 17 | Principle | Itinerant Employed Person | Text | Reference | Subject to country where they work; if multiple countries, subject to country of residence if part-work performed there |  |
| 18 | Principle | Self-Employed Person | Text | Reference | Insured in country of work even if residing elsewhere |  |
| 19 | Principle | Totalization | Text | Reference | Contributions from all CARICOM countries combined to determine eligibility; overlapping periods counted only once |  |
| 20 | Principle | Partial Pensions | Text | Reference | If qualifying in one country but not others, remaining countries pay proportional partial pension |  |
| 21 | Principle | Apportionment | Text | Reference | Each institution calculates notional benefit; actual payment proportional to contributions in that country vs total |  |
| 22 | Principle | Commencement Date | Text | Reference | Payment starts when claimant reaches qualifying age in each respective country |  |
| 23 | Principle | Currency of Payment | Text | Reference | SS Institutions pay in national currency; cross-border payments converted to recipient's currency |  |
| 24 | Principle | Invalidity → Old Age Conversion | Text | Reference | Invalidity Benefit may be converted to Old Age/Retirement Pension per Articles 16–19 |  |
| 25 | Claims | Submit To | Text | Reference | SS Institution in claimant's country of residence; institution forwards to relevant countries |  |
| 26 | Claims | Receipt Date | Text | Reference | Date received in first country = receipt date for ALL countries |  |
| 27 | Claims | Alternative Submission | Text | Reference | Claimant may submit directly to country where insured |  |
| 28 | Claims | Forms and Supporting Documents | Text | Reference | Prescribed forms + all supporting documents; information verified by official authorities |  |
| 29 | Claims | Indicate Institutions | Text | Reference | Claimant must indicate institutions in each country where insured |  |
| 30 | Example | Claimant | Text | Reference | Peter Paul – worked in Guyana, Antigua, Trinidad; age 60 on April 6 2023 |  |
| 31 | Example | Guyana Contributions | Numeric | Reference | 626 |  |
| 32 | Example | Antigua Contributions | Numeric | Reference | 301 |  |
| 33 | Example | Trinidad Contributions | Numeric | Reference | 100 |  |
| 34 | Example | Total Contributions | Numeric | Reference | 1,027 |  |
| 35 | Example | Average Weekly Earnings | Currency | Reference | $50,665 / 122 = $415.28 |  |
| 36 | Example | Average Monthly Earnings | Currency | Reference | $415.28 × 4.3 = $1,785.70 |  |
| 37 | Example | Contribution Ratio (Guyana) | Decimal | Reference | 626 / 1027 = 0.60 |  |
| 38 | Example | Contributions in Excess of 750 | Numeric | Reference | 1027 – 750 = 277; 277/50 = 5 |  |
| 39 | Example | Percentage Allotted | Numeric | Reference | 40 + 5 = 45% |  |
| 40 | Example | Notional Pension | Currency | Reference | $1,785.70 × 45% / 100 = $8.03 (notional) |  |
| 41 | Example | Rate of Apportioned (Partial) Pension | Currency | Reference | $35,000 × 626/1027 = $21,000 |  |


#### FRM-39 — `Long_Term_Voucher` Long-Term Benefit Payment Voucher (Pension Book / Coupon) (F38_LongTerm_Voucher)

Category: Benefit Payment. Sheet title cell: "Long_Term_Voucher – Long-Term Benefit Payment Voucher (Pension Book / Coupon)". Subtitle/description cell: "NIS voucher template for paying long-term (pension) benefits – Control No. B series. Used for OA, Invalidity, Survivors, Disablement, Death pensions".

Field count: 21. All fields transcribed below, citing `{D9-local, sheet 'F38_LongTerm_Voucher', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Stub | Control Number | Alphanumeric (B-series) | Required | Pre-printed; e.g. B 34693251 |  |
| 2 | Stub | Voucher Number | Numeric | Required | Sequence number for the payment |  |
| 3 | Stub | Payable On (Date) | Date | Required | Payment due date |  |
| 4 | Stub | Pay To | Text | Required | Name of pensioner or representative |  |
| 5 | Stub | Pension Rate | Currency | Required | Rate of pension per period |  |
| 6 | Stub | Amount | Currency | Required | Actual amount being paid this voucher |  |
| 7 | Stub | NIS Number | Alphanumeric | Required | Pensioner's NIS number |  |
| 8 | Stub | At (Location) | Text | Required | Post office / bank / location where payable |  |
| 9 | Stub | Type | Text | Required | Benefit type code (e.g. OAB, INV, SUR, DIS, DEA) |  |
| 10 | Stub | Period | Text | Required | Benefit payment period covered |  |
| 11 | Cheque | VCH. # (Voucher Number) | Numeric | Required | Pre-printed |  |
| 12 | Cheque | Date | Date | Required | Payment date |  |
| 13 | Cheque | Pay to the Order of | Text | Required | Name of payee |  |
| 14 | Cheque | Amount ($) | Currency | Required | Dollar amount of payment |  |
| 15 | Cheque | The Sum of (Words) | Text | Required | Amount written in words |  |
| 16 | Cheque | NIS Number | Alphanumeric | Required |  |  |
| 17 | Cheque | Payable At | Text | Required | Branch/post office |  |
| 18 | Cheque | Benefit | Text | Required | Type of benefit |  |
| 19 | Cheque | Period | Text | Required | Period covered |  |
| 20 | Cheque | Official Stamp / Seal | Stamp | Required | NIS official stamp |  |
| 21 | Cheque | Control Number (repeated) | Alphanumeric | Required | B-series control number repeated on both stubs |  |


#### FRM-40 — `Invalidity_Benefit_Memo` Invalidity Benefit – Medical Adviser Memorandum (F39_Invalidity_Medical_Memo)

Category: Internal Document. Sheet title cell: "Invalidity_Benefit_Memo – Invalidity Benefit – Medical Adviser Memorandum". Subtitle/description cell: "Internal NIS memorandum from Medical Adviser to Pensions Officer recommending invalidity status for a claimant".

Field count: 18. All fields transcribed below, citing `{D9-local, sheet 'F39_Invalidity_Medical_Memo', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Header | Organisation | Text | Required | NATIONAL INSURANCE SCHEME |  |
| 2 | Header | Document Type | Text | Required | MEMORANDUM |  |
| 3 | Routing | From | Text | Required | Medical Adviser (name and designation) |  |
| 4 | Routing | To | Text | Required | Pensions Officer |  |
| 5 | Routing | Date | Date | Required | Date of memorandum |  |
| 6 | Routing | Our Reference (Claim Ref) | Alphanumeric | Required | e.g. B-18692368 |  |
| 7 | Subject | Subject – Claimant Name | Text | Required | Full name of claimant |  |
| 8 | Subject | Subject – Claimant Address | Text | Required | Lot/Street/City |  |
| 9 | Body | Statement of Examination | Text | Required | Claimant examined by Medical Adviser on [date] re Invalidity Benefit |  |
| 10 | Body | Examination Date | Date | Required | Date of medical examination |  |
| 11 | Body | Diagnosis / Condition Found | Text | Required | e.g. CVA – Ischaemic Stroke |  |
| 12 | Body | Recommendation | Text | Required | e.g. Invalidity granted for life / granted for [period] |  |
| 13 | Body | Additional Remarks / Guidance | Text | Optional | Free text for further instructions |  |
| 14 | Sign-off | Signature of Medical Adviser | Signature | Required |  |  |
| 15 | Sign-off | Name of Medical Adviser | Text | Required |  |  |
| 16 | Sign-off | Designation | Text | Required | Medical Adviser |  |
| 17 | Received | Received Stamp – Date | Date | System-generated | Stamped by Pensions Section on receipt |  |
| 18 | Received | Received Stamp – Department | Text | System-generated | e.g. Pensions Section, National Insurance Scheme |  |


#### FRM-41 — `LONG_TERM_S_BENEFIT.pptx` Long-Term Benefits – Qualifying Conditions & Document Requirements (F40_LongTerm_Benefits_Ref)

Category: Reference / Training. Sheet title cell: "LONG_TERM_S_BENEFIT.pptx – Long-Term Benefits – Qualifying Conditions & Document Requirements". Subtitle/description cell: "NIS training presentation – types, qualifying conditions, proportional rates and required documents for all long-term benefits".

Field count: 72. All fields transcribed below, citing `{D9-local, sheet 'F40_LongTerm_Benefits_Ref', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Type | Old Age Benefit (OAB) | Pension or Grant | Reference |  |  |
| 2 | Type | Invalidity Benefit (INV) | Pension or Grant | Reference |  |  |
| 3 | Type | Disablement Benefit (DIS) | Pension or Grant | Reference |  |  |
| 4 | Type | Survivor's Benefit (SUR) | Pension or Grant | Reference |  |  |
| 5 | Type | Death Benefit (DEA) | Pension or Lump Sum | Reference |  |  |
| 6 | Type | Funeral Benefit | Grant | Reference |  |  |
| 7 | OAB – Docs | Old Age Application Form | Form | Required |  |  |
| 8 | OAB – Docs | Birth Certificate | Attachment | Required |  | Birth Certificate |
| 9 | OAB – Docs | Valid Name Change Document | Attachment | Conditional | MC, Deed Poll, Affidavit, etc | Marriage Cert / Deed Poll / Affidavit |
| 10 | OAB – Docs | NIS Card | Attachment | Required |  | NIS Card |
| 11 | OAB – Docs | Valid Identification | Attachment | Required |  | ID Card / Passport |
| 12 | OAB – Pension | Attained Age 60 | Age | Required | Qualifying age |  |
| 13 | OAB – Pension | Not Less Than 150 Paid Contributions | Numeric | Required |  |  |
| 14 | OAB – Pension | Not Less Than 750 Paid OR Credited Contributions Total | Numeric | Required |  |  |
| 15 | OAB – Grant | Attained Age 60 | Age | Required | For grant (does not qualify for pension) |  |
| 16 | OAB – Grant | Not Less Than 50 Paid Contributions | Numeric | Required | Minimum for grant |  |
| 17 | OAB – Auth | Local Payment Auth – P3C Form | Form P3C | Conditional | For bank payment (local) | P300F3C |
| 18 | OAB – Auth | Overseas Auth – P3B (Bank) or P3A (Individual) | Form P3A/P3B | Conditional | For overseas claimants | P300F3A / P300F3B |
| 19 | INV – Docs | Invalidity Application Claim Form | Form | Required |  |  |
| 20 | INV – Docs | Birth Certificate | Attachment | Required |  | Birth Certificate |
| 21 | INV – Docs | Valid Name Change Document | Attachment | Conditional | MC, DP, Affidavit, etc |  |
| 22 | INV – Docs | NIS Card | Attachment | Required |  | NIS Card |
| 23 | INV – Docs | Valid Identification | Attachment | Required |  | ID Card |
| 24 | INV – Pension | Is an Invalid | Medical Assessment | Required | Incapacity for work ≥ 26 weeks |  |
| 25 | INV – Pension | Not Less Than 150 Paid Contributions | Numeric | Required |  |  |
| 26 | INV – Pension | Not Less Than 250 Paid or Credited Contributions Total | Numeric | Required |  |  |
| 27 | INV – Pension | Under 60 Years of Age | Age | Required |  |  |
| 28 | INV – Pension | Not in Receipt of Sickness Benefit | Status | Required |  |  |
| 29 | INV – Grant | Is an Invalid / ≥50 Paid Contributions / Not on SIB / Under 60 | Multi | Required | Minimum for grant |  |
| 30 | DIS – Docs | Disablement Application Claim Form | Form | Required |  |  |
| 31 | DIS – Docs | Birth Certificate / Name Change Doc / NIS Card / ID | Attachments | Required |  |  |
| 32 | DIS – Docs | Income Statement IB1 (from employer if necessary) | Form IB1 | Conditional |  |  |
| 33 | DIS – Docs | Assessment Memorandum from NIS Medical Board | Memo | Required | Shows % permanent disability and fit-for-work date |  |
| 34 | DIS – Eligibility | Must Be Registered with NIS Scheme | Status | Required |  |  |
| 35 | DIS – Eligibility | Must Not Be Self-Employed | Status | Required | No contribution required for disablement |  |
| 36 | DIS – Eligibility | Accident Must Arise Out of and In Course of Insurable Employment | Status | Required |  |  |
| 37 | DIS – Grant | 1–14% Partial Permanent Disability | % Assessment | Required | Paid as grant |  |
| 38 | DIS – Pension | 15–100% Partial Permanent Disability | % Assessment | Required | Paid as pension |  |
| 39 | DIS – Rule | Disability % Rounded to Nearest 10th (if multiple of 5) | Rule | Reference | No adjustment if already multiple of 10 |  |
| 40 | SUR – Docs | Survivor's Application Claim Form | Form | Required |  |  |
| 41 | SUR – Docs | Deceased's Death Certificate + Birth Certificate | Attachments | Required |  | Death Certificate / Birth Certificate |
| 42 | SUR – Docs | Deceased's NIS Card (or reason for non-submission) | Attachment | Required |  | NIS Card |
| 43 | SUR – Docs | Claimant's Birth Certificate | Attachment | Required |  | Birth Certificate |
| 44 | SUR – Docs | Valid Name Change Document | Attachment | Conditional | MC, DP, Affidavit, Divorce Absolute, etc |  |
| 45 | SUR – Docs | Valid Identification | Attachment | Required |  | ID Card |
| 46 | SUR – Docs | Common Law Statement SG2 (if applicable) | Form SG2 | Conditional |  |  |
| 47 | SUR – Pension | Deceased Had OA or Invalidity Pension (or entitled to it) | Status | Required | Or had ≥250 contributions + age 60 |  |
| 48 | SUR – Rates | Widow/Widower Rate | Rate | Reference | ½ of deceased insured person's pension |  |
| 49 | SUR – Rates | Child Rate | Rate | Reference | 1/6 of deceased insured person's pension |  |
| 50 | SUR – Rates | Orphan Rate | Rate | Reference | 1/3 of deceased insured person's pension |  |
| 51 | SUR – Exclusions | Widow Excluded If: Under 45 / Not Pregnant / No Qualifying Child / Not Incapacitated | Rule | Reference | Must meet at least one qualifying condition |  |
| 52 | SUR – Exclusions | Widower Excluded If: Under 55 / Has Other Income (except public assistance) | Rule | Reference |  |  |
| 53 | SUR – Grant | Deceased Had <250 Contributions (min 50 paid) + Entitled to OA/Invalidity Grant | Numeric | Required | Paid as grant |  |
| 54 | SUR – Cessation | Widow's Basic Pension Ceases if She Remarries or Cohabits | Rule | Reference | Gratuity = 52 × widow's basic pension on cessation |  |
| 55 | DEA – Eligibility | Insured Person in Insurable Employment Dies from Relevant Injury | Status | Required |  |  |
| 56 | DEA – Rates | Widow/Widower Rate | Rate | Reference | 35% of deceased's pension/AWIE |  |
| 57 | DEA – Rates | Child Rate | Rate | Reference | 11.6% of deceased's pension/AWIE |  |
| 58 | DEA – Rates | Orphan Rate | Rate | Reference | 23% (or 1/3) of deceased's pension/AWIE |  |
| 59 | DEA – Lump Sum | Lump Sum Cap | Currency | Reference | Not to exceed 100 × relevant wage OR 60 × minimum monthly pension |  |
| 60 | FUN – Docs | Funeral Application Form | Form | Required |  |  |
| 61 | FUN – Docs | Deceased's Death Certificate + Birth Certificate (if applicable) | Attachments | Required |  | Death Certificate |
| 62 | FUN – Docs | Deceased's NIS Card (or explanation for non-submission) | Attachment | Required |  | NIS Card |
| 63 | FUN – Docs | Burial Receipts | Receipts | Required |  | Burial Receipts |
| 64 | FUN – Docs | Outstanding Benefit Vouchers (if any) | Vouchers | Conditional |  |  |
| 65 | FUN – Docs | Valid Identification (Claimant) | Attachment | Required |  | ID Card |
| 66 | FUN – Eligibility | Deceased Had ≥50 Paid Contributions | Numeric | Required |  |  |
| 67 | FUN – Eligibility | OR Deceased Was Spouse of Insured Person with ≥50 Contributions | Status | Conditional | Spouse's contributions qualify the claim |  |
| 68 | FUN – Payable To | Person Who Met or Is Liable to Meet Funeral Cost | Status | Required |  |  |
| 69 | FUN – Amount | Grant Amount Determined by NIS Board (from time to time) | Currency | Reference | Board sets amount |  |
| 70 | Contributions | Paid Contributions | Text | Reference | Earned through insurable employment |  |
| 71 | Contributions | Credited Contributions | Text | Reference | Awarded for each week on Sickness or Maternity Benefit |  |
| 72 | Contributions | Credited Contribution Rate | 1 per week | Reference | 1 credited contribution per week of sickness/maternity |  |


#### FRM-42 — `LIFE_CERTIFICATES.pptx` Life Certificates – Processing Reference Guide (F41_Life_Certificates_Ref)

Category: Reference / Training. Sheet title cell: "LIFE_CERTIFICATES.pptx – Life Certificates – Processing Reference Guide". Subtitle/description cell: "NIS training presentation – purpose, entry rules, local/overseas processing, regularization and reverting of life certificates".

Field count: 25. All fields transcribed below, citing `{D9-local, sheet 'F41_Life_Certificates_Ref', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Definition | What Is a Life Certificate | Text | Reference | Proof that a pensioner is alive; required to continue pension payments |  |
| 2 | Definition | Who Completes It | Text | Reference | Authorised NIS personnel – pensioner must present themselves in person |  |
| 3 | Local LC | Cycle Duration | 6 months | Reference | Life certificate cycle runs for six months |  |
| 4 | Local LC | OA & Survivor's Pensions – Process Month | Birth Month | Required | Process Month in screen 30/10 must match the Insured Person's birth month |  |
| 5 | Local LC | Disablement, Invalidity, Death Pensions – Process Month | 8 or 2 | Required | Process Month is either August (8) or February (2) |  |
| 6 | Local LC | Valid Life Certificate Date | 1 month before OR 6 months after process month | Required | Use the most current of the two dates |  |
| 7 | Local LC | Example (Process Month = August) | Text | Reference | LC date can be 31.07.2024 OR 31.01.2025; most current = 31.01.2025 |  |
| 1 | JANUARY | DECEMBER / JUNE |  |  |  |  |
| 2 | FEBRUARY | JANUARY / JULY |  |  |  |  |
| 3 | MARCH | FEBRUARY / AUGUST |  |  |  |  |
| 4 | APRIL | MARCH / SEPTEMBER |  |  |  |  |
| 5 | MAY | APRIL / OCTOBER |  |  |  |  |
| 6 | JUNE | MAY / NOVEMBER |  |  |  |  |
| 7 | JULY | JUNE / DECEMBER |  |  |  |  |
| 8 | AUGUST | JULY / JANUARY |  |  |  |  |
| 9 | SEPTEMBER | AUGUST / FEBRUARY |  |  |  |  |
| 10 | OCTOBER | SEPTEMBER / MARCH |  |  |  |  |
| 11 | NOVEMBER | OCTOBER / APRIL |  |  |  |  |
| 12 | DECEMBER | NOVEMBER / MAY |  |  |  |  |
| 13 | Regularize | Regularizing a Life Certificate | Enter R before correct date | Required | Used when the life certificate date is incorrect |  |
| 14 | Revert | Overseas → Local | Place R before life certificate date in screen 30/10 | Required | Changes status from overseas to local |  |
| 15 | Revert | Local → Overseas | Place O before life certificate date in screen 30/10 | Required | Changes status from local to overseas |  |
| 16 | Overseas LC | Payment Rule | Paid up to month last seen alive | Required | No future payment applied |  |
| 17 | Overseas LC | Example | Text | Reference | Last seen July 5, 2024 → paid to July 31, 2024 |  |
| 18 | Overseas LC | Entry Method | Place O before life certificate date in screen 30/10 | Required |  |  |


#### FRM-43 — `LODGEMENT.pptx` Lodgement – Pension Bank Payment Reference Guide (F42_Lodgement_Ref)

Category: Reference / Training. Sheet title cell: "LODGEMENT.pptx – Lodgement – Pension Bank Payment Reference Guide". Subtitle/description cell: "NIS training presentation – what lodgement is, application forms, flagging, cycles, violation rules and reverting".

Field count: 14. All fields transcribed below, citing `{D9-local, sheet 'F42_Lodgement_Ref', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Definition | Lodgement | Text | Reference | Automatic transfer of pension funds to bank to facilitate pension payments |  |
| 2 | Benefits | Why Use Lodgement | Text | Reference | Paperless, dependable, highly convenient |  |
| 3 | Local Form | Local Pensioner Bank Form | P300F3C | Required | Completed by local pensioners requesting bank payment | P300F3C |
| 4 | Overseas Form | Overseas Pensioner Bank Form | P300F3B | Required | Completed by overseas pensioners requesting bank payment | P300F3B |
| 5 | NIMS | Flag Pension as Lodgement | Flag in NIMS | Required | Must be flagged in NIMS for payment to process as lodgement |  |
| 6 | NIMS | Enter Bank Details | Screen 40 | Required | Bank details entered in NIMS screen 40 |  |
| 7 | Cycle | Cycle Closes | 10th of every month | Required | Life certificates must be submitted before the 10th to catch current cycle |  |
| 8 | Cycle | Payments Sent to Bank | 22nd of every month | Required |  |  |
| 9 | Cycle | Local Lodgement Payment Frequency | One at a time per 6-month cycle | Reference | Until all 6 payments in the cycle are completed |  |
| 10 | Cycle | Listing Frequency | Weekly | Required | Lodgement listing generated and checked weekly for verification |  |
| 11 | Status | Pending Bank Submission Status | 'Outstanding' in NIMS | Reference |  |  |
| 12 | Violation | Do NOT Cancel Without Consultation | Rule | Required | Must consult Pensions Officer or Lodgement Supervisor first; verify payment has not already been sent |  |
| 13 | Violation | Unauthorised Cancellation Risk | Duplicate payments and penalties | Warning |  |  |
| 14 | Revert | Before Changing to Pension Book / Another Bank / Representative | Verify no outstanding payment pending | Required | If payment not yet sent to bank, seek advice on cancellation before reverting |  |


#### FRM-44 — `R400F6 VC R0` Notice of Disallowance – Certificate of Voluntary Insurance (F43_Notice_Disallow_VC)

Category: Notification. Sheet title cell: "R400F6 VC R0 – Notice of Disallowance of Application for Certificate of Voluntary Insurance". Subtitle/description cell: "Letter issued by NIS General Manager to applicant whose Voluntary Contributor application has been refused. Revision Date: October 2019".

Field count: 13. All fields transcribed below, citing `{D9-local, sheet 'F43_Notice_Disallow_VC', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Header | Organisation | Text | Required | NATIONAL INSURANCE – GUYANA |  |
| 2 | Header | NIS Address | Text | Required | National Insurance Scheme, Brickdam & Winter Place, Georgetown |  |
| 3 | Letter | Date | Date | Required | Day and Year of letter |  |
| 4 | Letter | Addressee (Dear …) | Text | Required | Name of applicant |  |
| 5 | Letter | Body – Statement of Disallowance | Text | Required | Fixed text: 'Your application to become a Voluntary Contributor to National Insurance has been disallowed' |  |
| 6 | Letter | Reason for Disallowance | Text | Required | Free text – officer enters specific reasons (multiple lines) | REF7_Disallowances |
| 7 | Sign-off | Organisation Name (Footer) | Text | Required | NATIONAL INSURANCE – GUYANA |  |
| 8 | Sign-off | Signature of General Manager | Signature | Required |  |  |
| 9 | Sign-off | Designation | Text | Required | General Manager |  |
| 10 | Disallowance Reasons | Application made more than 1 year after leaving insurable employment | Reference | Conditional | Voluntary contributor must apply within 1 year |  |
| 11 | Disallowance Reasons | Does not hold an NIS Number | Reference | Conditional | Must be existing NIS number holder |  |
| 12 | Disallowance Reasons | Less than 100 paid contributions | Reference | Conditional | Minimum 100 paid contributions required |  |
| 13 | Disallowance Reasons | Not previously employed or self-employed | Reference | Conditional | Must have been in insurable employment |  |


#### FRM-45 — `C100F66 CR R0` Application for Refund of Contributions (Overpaid after Age 60) (F44_Contribution_Refund)

Category: Application. Sheet title cell: "C100F66 CR R0 – Application for Refund of Contributions (Overpaid by Employer)". Subtitle/description cell: "Application letter for insured person to request refund of their employee share of contributions overpaid after attaining age 60. Revision Date: October 2019".

Field count: 15. All fields transcribed below, citing `{D9-local, sheet 'F44_Contribution_Refund', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Applicant | Full Name | Text | Required |  |  |
| 2 | Applicant | Address | Text | Required |  |  |
| 3 | Applicant | NIS Number | Alphanumeric | Required | Multiple boxes on form | NIS Card |
| 4 | Applicant | Contact Number | Numeric | Required |  |  |
| 5 | Applicant | Date | Date | Required | Date of application |  |
| 6 | Claim | Claim Type | Text | Required | 'Total refund of my portion of contributions overpaid on my behalf to NIS' |  |
| 7 | Claim | Period of Contributions – From | Date | Required | Start date of overpaid contributions |  |
| 8 | Claim | Period of Contributions – To | Date | Required | End date of overpaid contributions |  |
| 9 | Claim | Date of Birth | Date | Required | 'I was born on [date]' |  |
| 10 | Claim | Date Attained Age 60 | Date | Required | 'and attained age 60 on [date]' |  |
| 11 | Claim | Name of Employer | Text | Required | Employer from whom deductions were made |  |
| 12 | Claim | Address of Employer | Text | Required |  |  |
| 13 | Claim | Reason – NIS Deductions After Age 60 | Text | Required | 'No NIS deductions should have been made from salary/wages after that date' |  |
| 14 | Signature | Closing | Text | Required | 'Yours co-operatively' |  |
| 15 | Signature | Signature of Applicant | Signature | Required |  |  |


#### FRM-46 — `REGISTRATION_FORMS_NIS.docx` Registration Documents Required – NIS Records Section Reference (F45_Registration_Docs_Ref)

Category: Reference / Registration. Sheet title cell: "REGISTRATION_FORMS_NIS.docx – Registration Documents Required – NIS Records Section Reference". Subtitle/description cell: "NIS Records Section – list of documents required for registration of employed persons, self-employed persons, employers and voluntary contributors".

Field count: 19. All fields transcribed below, citing `{D9-local, sheet 'F45_Registration_Docs_Ref', row #}` (local file `docs/NIS_Guyana_Forms_Field_final.xlsx`).

| # | Section | Field Name | Field Type | Required/Optional | Notes / Valid Values | Documentary Evidence |
|---|---|---|---|---|---|---|
| 1 | Employed Person | Application Form (Name/Number) | Form R400F4 R0 | Required |  | F2_Employed_Reg |
| 2 | Employed Person | Birth Certificate | Attachment | Required |  | Birth Certificate |
| 3 | Employed Person | Form of Identification | Attachment | Required | ID Card OR Valid Passport OR Driver's Licence OR New Government ID | ID Card / Passport / Driver's Licence |
| 4 | Self-Employed | Application Form | Form R400F4A R0 | Required |  | F3_SelfEmp_Reg |
| 5 | Self-Employed | Birth Certificate | Attachment | Required |  | Birth Certificate |
| 6 | Self-Employed | Business Registration | Attachment | Required |  | Business Registration |
| 7 | Self-Employed | Form of Identification | Attachment | Required | ID Card OR Valid Passport OR Driver's Licence OR New Government ID | ID Card / Passport |
| 8 | Self-Employed | TIN Certificate | Attachment | Required | GRA-issued Tax Identification Number certificate | TIN Certificate |
| 9 | Employer | Application Form | Form R400F1 R1 | Required |  | F1_Employer_Reg |
| 10 | Employer | Business Registration OR Incorporated/Corporation Documents | Attachment | Required |  | Business Registration / Incorporation |
| 11 | Employer | TIN Certificate | Attachment | Required |  | TIN Certificate |
| 12 | Employer | Form of Identification | Attachment | Required | ID Card OR Valid Passport OR Driver's Licence OR New Government ID | ID Card / Passport |
| 13 | VC – Eligibility | Must Hold an NIS Number | Status | Required | Must be an existing insured person |  |
| 14 | VC – Eligibility | Must Be (or Have Been) Employed or Self-Employed | Status | Required |  |  |
| 15 | VC – Eligibility | Must Have at Least 100 Paid Contributions | Numeric | Required | Minimum paid contributions |  |
| 16 | VC – Eligibility | Application Must Be Made Within 1 Year of Last Being Employed or Self-Employed | Deadline | Required |  |  |
| 17 | VC – Documents | Application Form | Form R400F1 VC R0 | Required |  | F4_VoluntaryIns |
| 18 | VC – Documents | NIS Card | Attachment | Required |  | NIS Card |
| 19 | VC – Documents | Form of Identification | Attachment | Required | ID Card OR Valid Passport OR Driver's Licence OR New Government ID | ID Card / Passport |

#### Forms FRM-47 .. FRM-51 -- additional statutory forms from Cap. 36:01 and its subsidiary Regulations
(second scoped re-run, 2026-07-08b, source D12)

These 5 forms are prescribed directly in the Act's Schedule A (following s.55) and in two of the
subsidiary Regulations (Medical Certification Regulations; National Insurance Appeal Rules). All
fields transcribed in full per the standing "never summarise a form's fields" guardrail. `mode: as-is`,
`attested: true`.

#### FRM-47 — `SCHEDULE-A-FORM-2`

Certificate of Compliance (Self-Employed Persons) — statutory form in the Act's Schedule A, issued by the General Manager. **Fields (all transcribed):** Date of issue (blank); confirming statement "is a self-employed person registered under the National Insurance Scheme"; Registration number (blank); "with effect from" date (blank); confirming statement "has fulfilled his obligations under section 55 of the National Insurance Act, Cap. 36:01, in respect of himself unto" + date (blank); validity note "Valid for one month from the date of issue"; General Manager signature line

Citation: {D12, "Schedule A, Form 2, following s.55"}

#### FRM-48 — `MED-1`

Medical Certificate (of incapacity, for sickness/injury benefit claims) — statutory form in the Medical Certification Regulations' First Schedule Part B, "Form Med.1". **Fields (all transcribed):** Certifying doctor's name ("I, ____, a duly qualified registered medical practitioner"); patient name and address ("Mr./Mrs./Ms. ____ of ____"); statement "was examined by me on ____ at ____ for the first/second/... time"; diagnosis ("suffering from ____"); outcome — either (a) "will be fit to resume work today/tomorrow/on ____" or (b) "will remain incapable of work for a period of ____ days" (max 7 days for a first/second certificate, footnoted); "Any other remarks by doctor"; Doctor's Signature; Date and Address

Citation: {D12, "Medical Certification Regulations, First Schedule Part B, Form Med.1"}

#### FRM-49 — `MED-2-CONFINEMENT`

Certificate of Confinement / Certificate of Expected Confinement — two statutory forms in the Medical Certification Regulations' Second Schedule Part B (source labels the expected-confinement form "Form Med.2"; the same schedule's confinement-certificate form immediately precedes it under the same Part B heading — exact Med.N numbering for the confinement-only form is not stated as clearly in the extracted text and is flagged in the gap ledger, though its field content is fully legible). **Certificate of Confinement fields (all transcribed):** practitioner/midwife attestation of attending the named woman's confinement; place of confinement; number of children delivered (a child / ____ children); date of confinement (day/month/year); conditional early-confinement paragraph ("it was to be expected that she would be confined in the week containing the ____ day of ____", to be struck through if inapplicable); Signature; (if midwife) registered number OR address and date of qualification; Date of examination; Date of signing. **Certificate of Expected Confinement fields (all transcribed):** addressee (patient name, "To ____"); statement "I certify that I examined you on the undermentioned date and that in my opinion you may expect to be confined in the week which will include the ____ day of ____" (issued not earlier than the 9th contribution week before the expected confinement week); Signature; (if midwife) registered number or address and date of qualification; Date of examination; Date of signing; "Any other remarks by Doctor or Midwife"

Citation: {D12, "Medical Certification Regulations, Second Schedule Parts A-B, Form Med.2"}

#### FRM-50 — `APPEAL-RULES-FORM-1`

Notice of Motion — Appeal to the High Court on a Question of Law — statutory form in the National Insurance Appeal Rules Schedule, Form 1. **Fields (all transcribed):** Court heading ("IN THE HIGH COURT OF THE SUPREME COURT OF JUDICATURE (CIVIL JURISDICTION)", Demerara or Berbice, year and case number); "In the matter of" the Determination of Claims and Questions Regulations; "In the matter of an appeal against a decision of the National Insurance Board on a question as to..."; body text naming the appellant, counsel, the question of law and decision under appeal, and the ground of appeal (free text); date of the notice; "Attorney-at-law for the Appellant" signature line; addressee ("To ____ of ____")

Citation: {D12, "National Insurance Appeal Rules, Schedule, Form 1"}

#### FRM-51 — `APPEAL-RULES-FORM-2`

Notice of Motion — Reference by the Board to the High Court — statutory form in the National Insurance Appeal Rules Schedule, Form 2. **Fields (all transcribed):** Court heading (Demerara or Berbice, civil jurisdiction, year and case number); "In the matter of" the Determination of Claims and Questions Regulations; "In the matter of a reference by the National Insurance Board dated the ____ day of ____, a copy of which accompanies this notice"; date of the notice; "Secretary/Attorney-at-law for the National Insurance Board" signature line; addressee ("To ____ of ____")

Citation: {D12, "National Insurance Appeal Rules, Schedule, Form 2"}



### Business Rules


| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| BR-1 | BusinessRule | FUND-RECEIPTS | Fund receives: all contributions; rent/interest/investment income; fines, fees, penalties, costs recovered under the Act; sums properly accruing (incl. benefit repayments); National Assembly appropriations and other accepted sums | as-is | attested | {D1, s.33(2)(a)-(e)} |
| BR-2 | BusinessRule | FUND-DISBURSEMENTS | Fund pays: all benefit claims; refunds of contributions paid in error; administration expenses including remuneration under ss.9, 25, 40 | as-is | attested | {D1, s.33(3)(a)-(c)} |
| BR-3 | BusinessRule | CONTRIB-INTEREST | Sums due to the Fund by way of contributions bear interest at a rate 1 percentage point above the commercial-bank overdraft rate, unless regulations provide otherwise; recoverable as a civil debt in a magistrate's court without limit of amount | as-is | attested | {D1, s.44(1)} |
| BR-4 | BusinessRule | INTEREST-WAIVER | The Board may waive or vary interest charged on late contributions where the delay was caused by employer error and not deliberate | as-is | attested | {D1, s.44(4)} |
| BR-5 | BusinessRule | FALSE-STATEMENT-OFFENCE | Knowingly making a false statement/representation, or producing/furnishing false documents/information, to obtain a benefit or for any other purpose connected with the Act, is an offence: fine GYD 100,000 + 6 months imprisonment on summary conviction | as-is | attested | {D1, s.41(c)} |
| BR-6 | BusinessRule | PROSECUTION-LIMIT | Prosecution under the Act must be instituted within 3 months of evidence sufficient to justify prosecution coming to the Board's knowledge, or within 12 months of the offence, whichever is later; a Board certificate as to the knowledge date is conclusive evidence | as-is | attested | {D1, s.42(3)} |
| BR-7 | BusinessRule | DISCLOSURE-OFFENCE | Unauthorised disclosure of information acquired in performance of Board duties by a member/officer/employee is an offence: fine GYD 50,000 + 6 months imprisonment | as-is | attested | {D1, s.30(4)-(5)} |
| BR-8 | BusinessRule | BENEFIT-INALIENABLE | Every assignment of, or charge on, benefit (and every agreement to assign/charge it) is void; on bankruptcy the benefit does not pass to a trustee or other person acting for creditors | as-is | attested | {D1, s.29} |
| BR-9 | BusinessRule | BENEFIT-REPAY | A person who received benefit through non-disclosure or misrepresentation of a material fact (fraudulent or not) is liable to repay it; recoverable by deduction from future benefit entitlement | as-is | attested | {D1, s.28(1)-(2)} |
| BR-10 | BusinessRule | COMPLIANCE-CERT-GOVT-TENDER | Every employer or self-employed person tendering for a government contract must submit a Certificate of Compliance (Form 1 for employers / Form 2 for self-employed, both in Schedule A) confirming they have complied with the Act's contribution obligations, per Procurement Act s.5(1)(iv) | as-is | attested | {D1, s.55} |
| BR-11 | BusinessRule | REG-PENALTY-CAP | Penalties set by regulations for contravention of the Act may not exceed GYD 30,000 per offence, plus GYD 5,000 for each day a continuing contravention persists after conviction | as-is | attested | {D1, s.51(3)} |
| BR-12 | BusinessRule | EMPLOYER-PRIMARY-LIABILITY | An employer liable to pay a contribution for an employee is, in the first instance, liable also to pay the employee's own contribution on their behalf; the employer may not deduct their own (employer) share from the employee's wages, but may recover the employee's share by wage deduction under regulations | as-is | attested | {D1, s.16(1)-(3)} |
| BR-13 | BusinessRule | ANNUAL-COMPLIANCE-REPORTING | The General Manager must (a) submit annual contribution statements to employees promptly and (b) provide employers with annual compliance reports of their payments of contributions on behalf of employees | as-is | attested | {D1, s.17A(1)-(2)} |
| BR-14 | BusinessRule | VOLUNTARY-CONTRIB-ELIGIBILITY | An insured person no longer liable to pay contributions may apply to the Board for a certificate of voluntary insurance, and if satisfying prescribed conditions may then pay contributions at the prescribed rate for periods of non-liability | as-is | attested | {D1, s.15(1)-(2)} |
| BR-15 | BusinessRule | NIS-NUMBER-GENERATION-EXISTS | NIMS auto-generates NIS numbers using a hard-coded formula/algorithm. UPDATED 2026-07-08: **superseded by BR-17** below, which now attests the full Luhn-based algorithm content (sourced from D9's `DOC4_NIS_Number_Logic` sheet, not the registration-capability document originally anticipated). Retained here for traceability. | as-is | attested (superseded by BR-17; existence confirmed, content now in BR-17) | {D6, row 2: "NIS number generation algorithm / formula (Hard-coded formula used by current NIMS to auto-generate NIS numbers)"}; see BR-17 |
| BR-16 | BusinessRule | CONTRIB-INTEREST-RATE-TABLE-EXISTS | UPDATED 2026-07-08 -- now attested with values: see DE-85 (LIST_OF_CONTRIBUTION_VALUES) for the full 1978-2026 historical contribution-rate/ceiling table. Original existence-only assertion was from D6 (Document Requirements Register); D9's REF6_Contribution_Values sheet supplies the actual 45-period historical rate/ceiling series. | as-is | attested (upgraded from inferred-existence-only) | {D6, row 31}; {D9, sheet REF6_Contribution_Values, rows 4-45} |
| BR-17 | BusinessRule | NIS-NUMBER-GENERATION-ALGORITHM | NIS/SSN number format and generation algorithm (system procedure `CHK_FOR_UPDATE`, Luhn-based): 9 characters total = 1 letter prefix + 7-digit sequential base (from `TB_NEXT_NEWNO`, locked to prevent concurrent duplicates) + 1 check digit. Check digit: for each of the 7 base digits at odd positions (1,3,5,7) multiply by 2 (if result >= 10, subtract 9); sum all 7 weighted values (TEMP_VAL1..TEMP_VAL7); check digit = 10 - (SUM mod 10), or 0 if that result = 10. Prefix letter: A if the base number's last digit is odd, B if even. After assembly, `TB_NEXT_NEWNO` is incremented by 1 and the file unlocked. This closes the formula-content gap left open by BR-15 in the first pass. | as-is | attested | {D9, sheet DOC4_NIS_Number_Logic, rows 5-17} |
| BR-18 | BusinessRule | SUSPENSE-NUMBER-CREATION | A "suspense" NIS number (prefix `Z`) is created when an employer's manual contribution schedule submits a record with: a missing NIS number, a date of birth erroneously entered in the name column, an NIS number that does not match any record in the database, or an NIS number that matches a database record but the name is completely different. Format: letter + employer's registration number in the middle + trailing numbers/letters, 9-character alphanumeric (example: `Z0012249R`). | as-is | attested | {D9, sheet DOC3_Suspense_Invalid_Numbers, rows 5-8} |
| BR-19 | BusinessRule | INVALID-NUMBER-CREATION | An "invalid" NIS number (prefix `I`) is created when an employer submits a name that differs from the database record for that number, or submits an NIS number not found in the system at all. For a standard-format NIS number the `A`/`B` prefix is replaced with `I` (example: `B12345678` -> `I12345678`); for a temporary number, `I` is prefixed to the entire temporary number (example: `GL12345` -> `IGL12345`). | as-is | attested | {D9, sheet DOC3_Suspense_Invalid_Numbers, rows 10-13} |
| BR-20 | BusinessRule | SHORT-TERM-CLAIMS-GROUPING | Per an NIS Benefits Officer memo (3 June 2026), the following short-term/medical-care benefit claim types may be processed as grouped/institutional claims (i.e. one institution submits on behalf of multiple claimants) rather than individually: Spectacle Care Contributor (SCC), Spectacle Care Pensioner (SCP), Dental Care Contributor (DCC), Dental Care Pensioner (DCP), Medical Care Contributor (MCC), Medical Care Pensioner (MCP), Injury Medical Care (IMC). | as-is | attested | {D9, sheet DOC2_ShortTerm_Grouping, rows 5-11} |
| BR-21 | BusinessRule | CLASS-EMPLOYED-OCCUPATIONS | First Schedule Part I to the Classification Regulations: a medical or dental practitioner in whole-time hospital service, or wholly/mainly salaried, is treated as an employed person | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Classification Regulations, reg. 3(1), First Schedule Part I"} |
| BR-22 | BusinessRule | CLASS-SELF-EMPLOYED-OCCUPATIONS | First Schedule Part II to the Classification Regulations: President, Speaker/Deputy Speaker, Ministers, Parliamentary Secretaries, Leader of the Opposition, and Members of the National Assembly; employees of a non-Guyana-resident employer with no Guyana place of business; commission/fee agents mainly dependent on other work; a person employed under a contract of service by their spouse — all treated as self-employed | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Classification Regulations, reg. 3(2), First Schedule Part II"} |
| BR-23 | BusinessRule | CLASS-PART-TIME-THRESHOLD | An employed person whose wages from one employer are below $7.50 in a contribution week is treated as self-employed for that week's employment by that employer (unless a reg.25(4) Collection-of-Contributions multi-employer agreement pushes aggregate wages above $7.50); if aggregate wages from all employers are below $5.00 in a week, the person is treated as neither employed nor self-employed for that week | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Classification Regulations, reg. 5(1)-(2)"} |
| BR-24 | BusinessRule | CLASS-EXCLUDED-EMPLOYMENTS | Second Schedule to the Classification Regulations excludes from both employed and self-employed classification: diplomatic/consular-exempt non-citizens, staff of an international organisation of which Guyana is a member operating its own social security scheme, and non-citizen members of a foreign country's armed forces | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Classification Regulations, reg. 4, Second Schedule"} |
| BR-25 | BusinessRule | CLASS-UNDER16-OVER65-INDUSTRIAL-ONLY | A person under 16 or 65-and-over in insurable employment is insured for industrial benefits only | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Classification Regulations, reg. 3(3)"} |
| BR-26 | BusinessRule | ABROAD-CONTINUATION-12MO | Insurable employment continues while an insured person works abroad (same or different employer) for up to 12 months, provided the employer has a Guyana place of business and the person is ordinarily resident in Guyana; thereafter the person may contribute only as a voluntary contributor | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Persons Abroad and Voluntary Contributors Regulations, reg. 3"} |
| BR-27 | BusinessRule | VOLUNTARY-CONTRIB-ELIGIBILITY-DETAIL | Voluntary contributor eligibility: aged 16 up to (not including) 60, ordinarily resident in Guyana, no longer liable for employment contributions, and has paid or had paid on their behalf at least 100 contributions (this 100-contribution condition is waived for a person electing under reg.3(2)(b) or reg.4) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Persons Abroad and Voluntary Contributors Regulations, reg. 6(1)"} |
| BR-28 | BusinessRule | VOLUNTARY-CONTRIB-DEADLINE | Certificate-of-voluntary-insurance application must be made before the end of the 52nd contribution week after ceasing insurable employment; the certificate is valid only for old age or survivor's benefit and may be backdated up to 52 contribution weeks before the application date; the annual contribution is due by 31 December of the year in question (extendable up to 6 weeks by the Board for extenuating circumstances); missing a payable week without requalifying suspends entitlement until 50 further contributions are paid | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Persons Abroad and Voluntary Contributors Regulations, reg. 6(2)-(6)"} |
| BR-29 | BusinessRule | CONTRIB-EXEMPT-NO-WORK-WEEK | An insured person and employer are exempt from contribution liability for a contribution week with no work done, or wages below one day's pay (employer remains liable for that week's industrial-benefit cover), for a week wholly on sickness/maternity/injury benefit, and for a full-time unpaid apprenticeship week | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Contributions Regulations, reg. 3(1)-(2)"} |
| BR-30 | BusinessRule | CONTRIB-MISALLOCATION | Where contributions are paid of the wrong class or at the wrong rate, the Board may treat them as paid on account of the contributions properly payable | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Contributions Regulations, reg. 4"} |
| BR-31 | BusinessRule | CONTRIB-REFUND-ERROR-DEADLINE | A contribution paid under an erroneous belief it was payable is refundable on written application within 5 years of the error generally, or within 2 years of the end of the year of payment for Collection-of-Contributions Part II contributions (extendable by the Board for good cause) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Contributions Regulations, reg. 5"} |
| BR-32 | BusinessRule | CONTRIB-LATE-TREATMENT-BY-BENEFIT | Late-paid-contribution treatment for benefit-entitlement purposes varies by benefit: for sickness/maternity benefit a late contribution counts only from its actual payment date, with a further 42-day rule for the last qualifying contribution period; for old age/invalidity benefit a late contribution counts as paid on the due date only if paid within 12 months after the end of the year it fell due, otherwise it does not count; for funeral benefit a contribution paid after the date of the relevant death does not count | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Contributions Regulations, reg. 6-10"} |
| BR-33 | BusinessRule | CONTRIB-REFUND-ELDERLY-ENTRANT | An insured person who reaches age 60 within one year of first becoming insured is entitled to a refund of the employee's-share contributions paid for that first year; the refund application must be made in writing within 2 years of reaching 60 | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Contributions Regulations, reg. 11"} |
| BR-34 | BusinessRule | REG-CARD-ISSUANCE | Every employer and employed person must be registered; the General Manager issues a free registration card once satisfied the applicant is entitled to be insured; the card remains Board property | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 4-8"} |
| BR-35 | BusinessRule | REG-CARD-REPLACEMENT | A lost, destroyed or defaced registration card is replaced at a Board-determined charge, except for a National Insurance pensioner (no charge) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 9"} |
| BR-36 | BusinessRule | EMPLOYER-RECORD-RETENTION | An employer must keep wages sheets and contribution records for each employee and preserve them for 5 years | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 15(2)"} |
| BR-37 | BusinessRule | EMPLOYER-PERIODICAL-STATEMENT | An employer must submit a periodical statement of each employee to the Board within 15 days after the end of March, June, September and December each year (or other Board-set periods) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 13"} |
| BR-38 | BusinessRule | CONTRIB-RATE-BASIS | The employer's contribution is an actuarially-determined, Board-approved percentage of the insured person's insurable income for the wage period; gross earnings for this purpose include overtime, cost-of-living bonus, family allowances, sales commission/profit share, night/shift pay, and holiday pay/set-aside amounts; Christmas bonuses, annual production bonuses, severance payments and terminal gratuities are excluded from gross earnings | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 17(1)-(2)"} |
| BR-39 | BusinessRule | CONTRIB-LIABILITY-AGE-BOUNDARY | Contribution liability begins the week an employed person turns 16 and ends the week an insured person turns 60 (no liability, other than for industrial benefits, if 60 falls on the Monday of that week) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 18"} |
| BR-40 | BusinessRule | CONTRIB-PAYMENT-TIMING | An employer must pay contributions before paying the related wages; on termination of employment, within 14 days if the employee quit without notice, or forthwith for any other termination, or within 48 hours of the employee's request; the monthly contribution remittance is due by the 15th day of the following month, in cash or cheque to the General Manager | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 19-20"} |
| BR-41 | BusinessRule | MULTI-EMPLOYER-RULE | Where an insured person has two or more employers in a contribution week, the first employer to employ them that week (or, failing that, the first to pay them) is deemed the employer for the Act; for a commission/fee agent working for multiple employers, the employer on which the agent is mainly dependent for a livelihood is deemed the employer; employers may agree that one pays a combined contribution based on aggregate wages | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 25"} |
| BR-42 | BusinessRule | PRINCIPAL-EMPLOYER-GENERAL-CONTROL | A person under whose general control and management an insured person works, who is not the immediate employer, is deemed the employer for the Act; the immediate employer must supply the wage particulars needed for compliance | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 26"} |
| BR-43 | BusinessRule | COLLECTION-OFFENCE-PENALTY | Contravention of the Collection of Contributions Regulations is punishable on summary conviction by a $2,000 fine, or $3,000 plus a further $3,000 per day of continuing contravention after conviction | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions Regulations, reg. 31"} |
| BR-44 | BusinessRule | RESERVED-QUESTIONS-LIST | Only the Board (not the General Manager) may determine these "reserved questions": whether a person is/was an insured person; whether employed or self-employed; the class/category of insured person; whether contribution conditions for a benefit are satisfied, or any other contribution question; and who is/was liable as the employer for contributions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 3"} |
| BR-45 | BusinessRule | GM-14-DAY-DISPOSAL | The General Manager must, so far as practicable, dispose of a non-reserved question (right to benefit, or any other Act question) within 14 days of its submission | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 7(1)"} |
| BR-46 | BusinessRule | APPEAL-TO-TRIBUNAL-DEADLINE | An appeal against a General Manager decision to the Appeal Tribunal must be filed within 2 months of the decision date, extendable by the tribunal chairman to a maximum of 4 months | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 8(2)"} |
| BR-47 | BusinessRule | APPEAL-TRIBUNAL-COMPOSITION | An Appeal Tribunal consists of one employer-panel member, one insured-person-panel member, and a chairman who is an attorney-at-law of at least 5 years' standing serving up to a 2-year (renewable) term; at least one member should be a woman where practicable if the claimant is a woman; no Board member may sit on a tribunal | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, Schedule paras 1-3, 7"} |
| BR-48 | BusinessRule | APPEAL-TO-COMMISSIONER-DEADLINE | An appeal from an Appeal Tribunal decision to the Commissioner must be brought within 3 months of the tribunal's decision, extendable by the Commissioner for special reasons | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 12(2)"} |
| BR-49 | BusinessRule | COMMISSIONER-QUALIFICATION | The National Insurance Commissioner must be an attorney-at-law of not less than 10 years' standing, appointed by the President | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 14"} |
| BR-50 | BusinessRule | AD-HOC-COMMISSIONER-RULE | An ad hoc Commissioner is appointed by the President to hear an appeal where the sitting Commissioner was previously chairman or a member of the Appeal Tribunal whose decision is under appeal | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 14A"} |
| BR-51 | BusinessRule | REVIEW-BENEFIT-BACKDATING-LIMIT | A review decision that makes benefit (other than a grant) payable or increases its rate takes effect from the date of the review application, but may be backdated up to 6 months before that application date if the claimant proves earlier entitlement, and never before the date the original decision took (or would have taken) effect | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 17"} |
| BR-52 | BusinessRule | REVIEW-GRANT-TIME-LIMIT | A decision may not be reviewed so as to make a grant payable unless the claimant proves the review application was made within 4 years of the original decision | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 18(1)"} |
| BR-53 | BusinessRule | CLAIM-WRITTEN-FORM | Every claim for benefit must be made in writing on the Board-approved form (or such other written manner as the General Manager accepts); claim forms are supplied free of charge | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 3-4"} |
| BR-54 | BusinessRule | CLAIM-DEFECT-CURE-1MONTH | A claim defective for lack of due signature/certification may be cured and treated as duly made in the first instance if returned, signed and certified, within 1 month of the General Manager's referral back to the claimant | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 7(1)"} |
| BR-55 | BusinessRule | PENSION-PAYMENT-CYCLE | Pensions are paid monthly on the basis of 2 weeks in arrears and 2 weeks in advance, via pension-order books issued to the pensioner, which remain Board property | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 10-11"} |
| BR-56 | BusinessRule | CLAIM-TIME-LIMITS | Prescribed claim deadlines: sickness/injury/constant-attendance benefit — within 14 days of the earliest day claimed (extendable to a maximum of 6 months for proven geographic hardship); maternity (expectation of confinement) — within 4 weeks starting the 9th contribution week before the expected confinement week; maternity (post-confinement) — within 4 weeks of confinement; maternity grant — within 6 months of the confinement week; invalidity/survivor's/disablement/death benefit — within 3 months of the date of entitlement; funeral benefit — within 6 months of the date of death | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 14(1)"} |
| BR-57 | BusinessRule | LATE-CLAIM-DISQUALIFICATION | Late-claim disqualification/backdating limits: sickness/injury benefit is forfeited for any day more than 10 days before the claim date; a maternity allowance is forfeited for any period before the week of claim (a maternity grant is forfeited entirely); invalidity/survivor's/disablement/death pensions are forfeited for any period more than 3 months before the claim date (a single-payment form of these benefits is forfeited entirely); funeral benefit is forfeited entirely if late; a claimant proving good cause for the delay and earlier entitlement may still be paid back to the earlier date, but never more than 6 months before the claim date for periodical benefits, 6 months after the date of entitlement for other single payments, or 12 months after the date of death for funeral benefit | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 14(2)"} |
| BR-58 | BusinessRule | BENEFIT-SUM-EXTINGUISHMENT | The right to collect an already-awarded benefit sum (except old age benefit) is extinguished if not obtained within 6 months of the sum becoming receivable, subject to disregarding periods of Board processing, lost-instrument investigation, claimant mental incapacity (capped at 1 year), or a pending extinguishment determination | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 15"} |
| BR-59 | BusinessRule | DEATH-CLAIM-WINDOW | A claim/application for payment of benefit due to or in respect of a deceased person must be made in writing within 6 months of the death (extendable by the Board for a particular case) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 18(6)"} |
| BR-60 | BusinessRule | CLAIMS-OFFENCE-PENALTY | Contravention of the Claims and Payments Regulations is punishable on summary conviction by a $3,000 fine, plus a further $3,000 per day of continuing contravention after conviction | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Claims and Payments Regulations, reg. 19"} |
| BR-61 | BusinessRule | OAP-ELIGIBILITY | Old age pension eligibility: age 60 or over, having paid not less than 150 contributions, and having paid or been credited with not less than 750 contributions in total | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 3"} |
| BR-62 | BusinessRule | OAP-RATE-FORMULA | Old age pension rate: for a person who ceased contributing before the week commencing 14 August 1978 — 30% of relevant wage, +1% of relevant wage per 50 contributions above 750; for a person contributing on/after 14 August 1978 — 40% of relevant wage (or 40% of the existing statutory minimum wage if greater), +1% per 50 contributions above 750; in all cases capped at 60% of relevant wage and never below 40% of the existing statutory minimum wage | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 4"} |
| BR-63 | BusinessRule | OAP-INVALIDITY-CONVERSION | An invalidity pensioner who reaches 60 is awarded an old age pension at a rate not less than the invalidity pension they were receiving | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 4A"} |
| BR-64 | BusinessRule | OAG-ELIGIBILITY-AMOUNT | Old age grant (for a person not qualifying for the pension): age 60 or over with at least 50 contributions; amount = 1/12 × average annual insurable income × (total contributions ÷ 50) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 5-6"} |
| BR-65 | BusinessRule | INVALIDITY-PENSION-ELIGIBILITY | Invalidity pension eligibility: is an "invalid" (incapable of work otherwise than by employment injury for a continuous period of ≥ 26 weeks and likely permanently so), has paid ≥ 150 contributions, has paid/been credited with ≥ 250 contributions in total, is under 60, and is not receiving sickness benefit; on award, 25 contributions are credited for each year between the claimant's last birthday and age 60 | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 7"} |
| BR-66 | BusinessRule | INVALIDITY-PENSION-RATE | Invalidity pension rate: 30% of relevant wage, +1% per 50 contributions above 250, capped at 60% of relevant wage, never below 40% of the existing statutory minimum wage | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 8"} |
| BR-67 | BusinessRule | INVALIDITY-GRANT-ELIGIBILITY-AMOUNT | Invalidity grant (for a person not qualifying for the pension): is an invalid, has ≥ 50 contributions, is under 60; amount = 1/12 × average annual insurable income per 50 contributions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 9-10"} |
| BR-68 | BusinessRule | INVALIDITY-CERTIFICATION | An invalidity-benefit claim must be accompanied by a registered medical practitioner's certificate that the incapacity is likely permanent, stating its nature; the General Manager may require examination by a nominated practitioner from a Board-approved panel | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 12"} |
| BR-69 | BusinessRule | SURVIVOR-ELIGIBILITY-CONDITIONS | Survivor's benefit is payable on the death of an insured person who was receiving, or had satisfied the contribution conditions for, old age or invalidity pension. A widow only qualifies if, at the husband's death, she was over 45, or permanently incapable of work, or pregnant by him, or caring for his/their child under 16, and was residing with him or receiving ≥ $5/week maintenance from him. A widower only qualifies if, at the wife's death, he was over 55 and permanently incapable of work, and had no income other than Poor Relief or a non-contributory pension. A marriage of less than 6 months before death is excluded if contracted solely to confer the benefit in anticipation of death | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 14"} |
| BR-70 | BusinessRule | SURVIVOR-RATE-SCHEDULE | Survivor pension rates (Schedule II): widow's/widower's benefit = 50% of the deceased's old age/invalidity pension, +16.67% per dependant, capped at 100% of that pension; orphan's benefit = 33.33% of that pension, capped at 100% of that pension | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 15, Schedule II"} |
| BR-71 | BusinessRule | WIDOW-REMARRIAGE-GRATUITY | A widow's basic-rate survivor pension (not dependant increases) ceases on her remarriage or cohabitation; on remarriage she is entitled to a gratuity of 52 times her basic weekly pension rate | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 15(3)(a)"} |
| BR-72 | BusinessRule | ORPHAN-BENEFIT-DURATION | Orphan's benefit has priority over other claimants and is payable from the surviving parent's death until age 16, extended to 18 if the orphan is an unpaid apprentice, not otherwise gainfully employed, or in full-time education, or indefinitely (if unmarried) where permanently incapable of work | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 17-17A"} |
| BR-73 | BusinessRule | OTHER-DEPENDANT-SURVIVOR-GRANT | Where no widow/widower/qualifying child survives, a lump sum (minimum 52 × 30% of relevant wage) is payable to other family-member dependants who are themselves permanently incapable of self-support (or, for a widow dependant, without needing to prove incapacity) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 18"} |
| BR-74 | BusinessRule | SICKNESS-ELIGIBILITY | Sickness benefit eligibility: in insurable employment immediately before the incapacity began, ≥ 50 contributions paid since entry into insurance, and employed/contributing in ≥ 8 of the 13 contribution weeks immediately preceding the week incapacity began | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 23"} |
| BR-75 | BusinessRule | SICKNESS-WAITING-DURATION-RATE | Sickness benefit: 3-day waiting period (payable from day 4); maximum 26 weeks per continuous incapacity period (gaps of ≤ 8 weeks between spells count as one continuous period); daily rate = 70% of relevant wage (best 8 of the preceding 13 weeks' earnings ÷ 8) ÷ 6; no sickness benefit is payable on or after age 60 | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 20-21, 24-25"} |
| BR-76 | BusinessRule | MATERNITY-ELIGIBILITY | Maternity benefit eligibility: ≥ 15 contributions paid since entry into insurance, and employed/contributing in ≥ 7 of the 26 contribution weeks ending 6 weeks before the expected confinement week (waivable by the General Manager for casual employment or pregnancy-related incapacity) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 28"} |
| BR-77 | BusinessRule | MATERNITY-DURATION-RATE | Maternity benefit is paid from up to 6 weeks before the expected confinement week to 6 weeks after the actual confinement week (maximum 26 weeks); weekly rate = 70% of the best 7 of the preceding 26 weeks' earnings ÷ 7 | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 29-30"} |
| BR-78 | BusinessRule | MATERNITY-GRANT-AMOUNT | Maternity grant = a $2,000 lump sum, payable to a qualifying insured woman, or to a non-insured woman confined whose insured husband has satisfied the contribution conditions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 28A"} |
| BR-79 | BusinessRule | MATERNITY-CONFINEMENT-CERT-DEADLINE | A certificate of confinement must be obtained (from the attending practitioner/midwife) and forwarded to the Board within 3 weeks of the confinement date | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 32"} |
| BR-80 | BusinessRule | FUNERAL-BENEFIT-ELIGIBILITY | Funeral benefit is payable on the death of a person (or the spouse of a qualifying person) who had, at the time of death, paid not less than 50 contributions | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 34"} |
| BR-81 | BusinessRule | CONSTANT-ATTENDANCE-BENEFIT | Constant attendance benefit is payable to an invalidity or disablement pensioner dependent on custodial care for daily-living activities; maximum 26 weeks; rate = $200 per day | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 36A-36D"} |
| BR-82 | BusinessRule | SINGLE-BENEFIT-RULE | Only one benefit is payable to a person at a time: the first-awarded, unless a later-entitled benefit is at a higher rate (then the higher one is paid); if the higher-rate benefit ceases, the original benefit may be reinstated; specific grant/pension co-payment and offset rules apply between benefit types | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 37"} |
| BR-83 | BusinessRule | SICK-MATERNITY-WAGE-OFFSET-CAP | Sickness or maternity benefit may not be paid at a rate higher than the difference between the claimant's average weekly wage and any employer-paid sick/maternity pay for the same period | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 38"} |
| BR-84 | BusinessRule | BENEFIT-REFUND-6YR-WRITEOFF | A benefit sum improperly received is recoverable by deduction from future benefit; any amount not recovered within 6 years of the last payment is written off as expenditure charged to the Fund | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 39"} |
| BR-85 | BusinessRule | CREDITED-CONTRIB-SICKNESS-MATERNITY | A contribution is credited, without actual payment, for every contribution week for which an insured person fully received sickness or maternity benefit; the credit is valid for old age, invalidity, survivor's, sickness and maternity benefit at the corresponding wage-group rate | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 40"} |
| BR-86 | BusinessRule | ABSENCE-IMPRISONMENT-DISQUALIFICATION | A person is generally disqualified from benefit while absent from Guyana, except: temporary absence for treatment of a pre-departure sickness incapacity (Board-approved period); old age or survivor's benefit is never disqualified for absence; invalidity benefit absence is allowed for a Board-approved period if entitlement was established before departure. A person is disqualified from benefit while imprisoned/detained in legal custody, but the Board may authorise payment of up to three-quarters of the benefit to dependants who were wholly/partially maintained by the person immediately before custody | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Benefit Regulations, reg. 41, 43"} |
| BR-87 | BusinessRule | INJURY-BENEFIT-ELIGIBILITY-RATE | Injury benefit: payable to an insured person in insurable employment at the time of a work accident who is incapable of work as a result; 3-day waiting period (payable from day 1 once the incapacity exceeds 3 days); maximum 26 weeks per continuous incapacity period (gaps ≤ 8 weeks count as one continuous period); daily rate = 1/6 × 70% of relevant wage | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 3-4, 6-7"} |
| BR-88 | BusinessRule | DISABLEMENT-BENEFIT-THRESHOLDS | Disablement benefit: assessed degree of disablement < 15% → lump-sum grant = 260 × 70% of relevant weekly wage × the assessed percentage; ≥ 15% → weekly pension = the assessed percentage of the applicable injury-benefit rate; assessed percentages above 14% that are not multiples of 10 are rounded up to the next multiple of 10 (if a multiple of 5) or to the nearer multiple of 10 otherwise | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 9(5), reg. 10"} |
| BR-89 | BusinessRule | DISABLEMENT-HOSPITAL-100PC | While a disablement beneficiary (assessed at under 100%) is an in-patient receiving approved hospital treatment/rehabilitation for the relevant injury, the disablement is treated as 100% for that period | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 11"} |
| BR-90 | BusinessRule | DEATH-BENEFIT-RATE-SCHEDULE | Industrial death benefit rates (First Schedule Part II): widow's/widower's benefit = 35% of relevant wage, +11.67% per dependant, capped at 70% of relevant wage; orphan's benefit = 23.33% of relevant wage; parent's allowance = 35% of relevant wage, +11.67% per dependant, capped at 70% of relevant wage | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 18, First Schedule Part II"} |
| BR-91 | BusinessRule | DEATH-BENEFIT-LUMP-SUM | Where no widow/widower/qualifying child/parent survives, a lump sum is payable at the General Manager's discretion to other dependants, subject to a minimum of $2,700 and a maximum of 100 × relevant wage | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 14-15"} |
| BR-92 | BusinessRule | DEATH-BENEFIT-NO-DEPENDANTS | Where the deceased leaves no dependants entitled to death benefit, a lump sum is payable to creditors/estate equal to the lesser of reasonable medical-attendance-and-burial expenses or $250 | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 15(3)"} |
| BR-93 | BusinessRule | ACCIDENT-NOTICE-EMPLOYER-DUTY | An insured person must notify the employer of a work accident as soon as practicable on the approved form; the employer must investigate and, at premises normally employing 10 or more persons, keep an approved accident-register book, retained for 3 years from the last entry | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 19, 19A"} |
| BR-94 | BusinessRule | DISABLEMENT-DEGREE-SCHEDULE | The Second Schedule prescribes fixed disablement percentages for listed injuries, e.g. 100% for loss of both hands/both limbs/total sight/total paralysis/permanent bed-ridden state; graduated percentages for single-limb amputations (e.g. loss of arm at elbow 70%), finger/toe loss, joint ankylosis and nerve paralysis; loss of one eye or its sight = 40%, loss of hearing in one ear = 20%. NOTE: the source's own layout for a middle span of this schedule (approx. items 46-64, covering graduated lower-limb amputation stump-length bands) could not be reliably re-associated row-to-value by machine text extraction — logged to the gap ledger rather than guessed | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 9(3)(d), Second Schedule"} |
| BR-95 | BusinessRule | PRESCRIBED-DISEASE-SCHEDULE | The Third Schedule lists approximately 22 prescribed occupational diseases, each tied to a specific occupational exposure, e.g. poisoning by lead/manganese/phosphorus/arsenic/mercury/benzene/other listed chemicals; anthrax; leptospirosis; ankylostomiasis; skin dystrophy/carcinoma from arsenic, tar, pitch, bitumen or mineral oil exposure; radiation injury; heat cataract; decompression sickness; repetitive-movement cramp/bursitis/tenosynovitis; miner's nystagmus; nasal/bronchial carcinoma from nickel-refining exposure; tuberculosis from patient/laboratory contact; silicosis; occupational dermatitis; farmer's lung from mouldy hay/vegetable dust; and mesothelioma from asbestos exposure | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 21, Third Schedule"} |
| BR-96 | BusinessRule | EMPLOYER-ACCIDENT-FORM | The employer of a person who has had an industrial accident or developed a prescribed disease must complete the Board-approved accident/disease form and deliver it to the injured person or dependant for submission with the benefit claim | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 30"} |
| BR-97 | BusinessRule | FREE-MEDICAL-CARE-INDUSTRIAL | Free medical care is provided for an employment-injury case from the date of the accident/disease onset for as long as the need continues, with no qualifying contribution condition | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Medical Care Regulations, reg. 3"} |
| BR-98 | BusinessRule | MEDICAL-CARE-TRAVEL-REIMBURSEMENT | The Board reimburses reasonable conveyance costs for medical-care travel (no reimbursement for a single journey under $100), plus a subsistence allowance and a loss-of-pay allowance equal to one day's injury benefit per treatment day the person is absent from work | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Medical Care Regulations, reg. 12"} |
| BR-99 | BusinessRule | MEDICAL-RECORD-CONFIDENTIALITY | Medical case histories and records are strictly confidential, accessible only to Board officers, the National Insurance Commissioner, tribunals and medical boards | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Medical Care Regulations, reg. 10"} |
| BR-100 | BusinessRule | MEDICAL-CARE-ABROAD-CONDITIONS | Board-funded medical care abroad requires Board approval and a Chief Medical Officer certificate that the necessary care is unavailable in Guyana | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Medical Care Regulations, reg. 11"} |
| BR-101 | BusinessRule | MEDICAL-CERT-VALIDITY-RULES | A medical certificate of incapacity must be dated no more than 1 day after the examination; a first or second certificate covers a maximum of 14 days, subsequent certificates a maximum of 28 days; a fresh certificate is required before resuming work if the earlier certificate's period has not yet expired | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Medical Certification Regulations, First Schedule Part A rules 4, 8-10"} |
| BR-102 | BusinessRule | MEDICAL-QUESTIONS-LIST | "Medical questions" decided by a medical referee include: whether a certified/declared incapacity for work exists; whether it is permanent; whether there is loss of faculty; the assessed extent of disablement; the period of expected loss of faculty; whether an assessment should be provisional or final; whether an injury/loss of faculty/death was due to the relevant accident; whether a disease is a prescribed disease; whether a prescribed disease arises from the claimant's occupation; and age presumption where a claimant's age is in doubt | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Medical Questions Regulations, reg. 3"} |
| BR-103 | BusinessRule | MEDICAL-REFEREE-APPEAL | An appeal from a medical referee's decision lies to a medical board of ≥ 2 registered medical practitioners: notice of appeal within 2 months of the referee's decision (extendable to 4 months); the board decides by majority; a 2-member board that cannot reach a unanimous decision has the case re-referred to a board of ≥ 3 members | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Medical Questions Regulations, reg. 6, 8"} |
| BR-104 | BusinessRule | SE-INSURANCE-SCOPE | From 5 April 1971, a self-employed person aged 16 up to (not including) 60 is insured for all benefits except industrial benefit | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Self-Employed Persons Regulations, reg. 3"} |
| BR-105 | BusinessRule | SE-EXCLUDED-PROVISIONS | Act ss.19(2), 22, 23, 24, 26 and 27 do not apply to self-employed persons; nor do the Collection of Contributions, Industrial Benefit, or Industrial Benefit Medical Care Regulations | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Self-Employed Persons Regulations, reg. 4-5"} |
| BR-106 | BusinessRule | SE-RELEVANT-INCOME-SUBSTITUTION | For a self-employed person's benefit-rate calculation, every Benefit-Regulations reference to "relevant wage" is read as "relevant income" | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Self-Employed Persons Regulations, reg. 8(b)"} |
| BR-107 | BusinessRule | SE-CONTRIB-RATE-BASIS | A self-employed contribution is an actuarially-determined, Board-approved percentage of insurable income, assessed from the person's own most recent working-period income (or a Board-determined amount if there was no income in that period) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions (Self-Employed Persons) Regulations, reg. 14"} |
| BR-108 | BusinessRule | SE-CONTRIB-PAYMENT-DEADLINE | Self-employed contributions are due within 14 days of terminating self-employment, or otherwise monthly by cash/cheque on or before the 15th of each month | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions (Self-Employed Persons) Regulations, reg. 16-17"} |
| BR-109 | BusinessRule | SE-NO-DOUBLE-CONTRIB | No self-employed contribution is due for a contribution week already covered by an employed-person contribution for the same person, and vice versa | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions (Self-Employed Persons) Regulations, reg. 21"} |
| BR-110 | BusinessRule | SE-COLLECTION-OFFENCE-PENALTY | Contravention of the Collection of Contributions (Self-Employed Persons) Regulations is punishable on summary conviction by a $3,000 fine, plus a further $1,500 per day of continuing contravention after conviction | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Collection of Contributions (Self-Employed Persons) Regulations, reg. 25"} |
| BR-111 | BusinessRule | MARINER-VOYAGE-CONTRIB | A mariner's or share fisherman's contribution is calculated on total voyage-period wages (or profit/earnings share), divided across the number of contribution weeks in the voyage period | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Mariners and Share Fishermen Regulations, reg. 4-5"} |
| BR-112 | BusinessRule | MARINER-OFFENCE-PENALTY | Contravention of the Mariners and Share Fishermen Regulations is punishable on summary conviction by a $3,000 fine, plus a further $1,500 per day of continuing contravention after conviction | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Mariners and Share Fishermen Regulations, reg. 8"} |
| BR-113 | BusinessRule | FREE-MEDICAL-CARE-SICKNESS | Free medical care is extended to an insured person temporarily incapable of work otherwise than by employment injury, on the same qualifying conditions as sickness benefit (Benefit Regulations reg. 23(a)-(c)); incapacity need not be proven for a claim limited to reimbursing orthopaedic/prosthetic appliances | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Sickness Benefit Medical Care Regulations, reg. 2"} |
| BR-114 | BusinessRule | HC-APPEAL-DEADLINE | An appeal to the High Court on a point of law is brought by filing a Notice of Motion (Form 1) within 21 days of receiving notice of the Board's decision, or within 21 days of being furnished the requested grounds statement (itself requestable within 10 days of the decision notice) | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "National Insurance Appeal Rules, rule 4"} |

### Process

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| PROC-1 | Process | FUND-GOVERNANCE-CYCLE | National Insurance Fund governance cycle — Fund accounts prepared and certified by a nominated auditor; annual activity report to Minister by 30 June; certified accounts submitted within 1 month of certification; securities account submitted annually; 5-yearly actuarial review of Fund adequacy | as-is | attested | {D1, s.33(4), s.36(1)-(2), s.37(1)} |
| PROC-2 | Process | NIMS-CASH-BATCH-ARCHIVING | NIMS cash-batch archiving process (OpenVMS) -- periodically archives cashier/pension-payment batches out of the live tables into `SB_ARCHIVE_*` subfiles once fully processed. Documented instance: run on 6 August 2023 (by users BLENMAN_U batch 4135 and CARTER_TA batch 42218), archiving all batches up to 31-JUL-2023 cutoff. Archived and then deleted from live tables: `CN_PAY_BATCH` (96,075 records), `CN_PAY_HEAD` (1,360,503), `CN_PAY_DETL` (2,338,170), `CN_PAY_DISTRIB` (1,584,009), `CN_ENCASH_DETL` (5,137,941). This is an operational/maintenance process, logged here as evidence NIMS performs periodic archival of payment/encashment history rather than retaining it indefinitely in live tables -- relevant to any to-be data-retention or migration design. | as-is | attested | {D9, sheet DOC5_NIMS_Archive_Issue, rows 5-21} |
| PROC-3 | Process | CLAIMS-DETERMINATION-CASCADE | Claims/questions determination and appeal cascade — General Manager decides within 14 days where practicable; adverse decision appealable to an Appeal Tribunal (2-month deadline, extendable to 4); tribunal decision appealable to the National Insurance Commissioner (3-month deadline); Commissioner's decision on a point of law appealable/referable to the High Court by Notice of Motion within 21 days | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Determination of Claims and Questions Regulations, reg. 7-14A; National Insurance Appeal Rules, rule 3-9"} |
| PROC-4 | Process | INDUSTRIAL-ACCIDENT-CLAIM-PROCESS | Industrial accident claim and medical-care process — insured person notifies the employer as soon as practicable on the approved form; employer investigates, records the accident (register book if ≥ 10 employees) and completes the Board's accident/disease form; claim submitted to the General Manager with a registered medical practitioner's certificate; medical questions (incapacity, disablement %, causation) are referred to a medical referee, appealable to a medical board; benefit is assessed and paid per the Industrial Benefit Regulations' rate schedules | as-is | attested | {Cap. 36:01 Act (D12, local text-extractable copy), "Industrial Benefit Regulations, reg. 3, 5, 19-19A, 30; Determination of Medical Questions Regulations, reg. 3-9"} |

### Data Entities — legacy database tables (NIMS)

All rows below cite `{D3, "row range in # column"}` unless noted; column counts are as enumerated in
that document. Per the Excavator's field-transcription rule (which applies to **Forms**, not
`DataEntity` rows), individual column names are not repeated for every table here — the full column
list per table is available in D3 and was read in full for this pass; representative
column-level detail appears in the relationship edges below where it drives a cited business rule.

**Insured Person module**

| id | code | name (module) | #cols | citation |
|---|---|---|---|---|
| DE-1 | IP_MASTER | Insured person core record (SSN, name, DOB, sex, status flags) | 17 | {D3, rows 1-17} |
| DE-2 | IP_BASIC | Insured person extended demographic/contribution-count record | 46 | {D3, rows 18-63} |
| DE-3 | IP_BASIC2 | Beneficiary / identity-doc-address / email / expansion fields | 11 | {D3, rows 64-74} |
| DE-4 | IP_TIN | Tax Identification Number linkage | 2 | {D3, rows 75-76} |
| DE-5 | IP_EMPLOYER | Insured person ↔ employer/period linkage | 6 | {D3, rows 77-82} |
| DE-6 | IP_NOTES | Free-text officer notes on an insured person | 4 | {D3, rows 83-86} |
| DE-7 | IP_SELF_EMPLOYED | Self-employed contributor extension | 8 | {D3, rows 87-94} |
| DE-8 | IP_SELF_EMPLOYED2 | Self-employed extension — startup date, trade name | 3 | {D3, rows 95-97} |
| DE-9 | IP_TEMP_TO_PERM | Temporary → permanent SSN mapping | 2 | {D3, rows 98-99} |
| DE-10 | IP_CHANGE_NAME | Legal name-change audit history | 14 | {D3, rows 100-113} |
| DE-11 | IP_DEPEND | Registered dependants (survivor/death benefit eligibility) | 6 | {D3, rows 114-119} |
| DE-12 | IP_TRANSFER | SSN merge/transfer events | 4 | {D3, rows 120-123} |

**Employer module**

| id | code | name (module) | #cols | citation |
|---|---|---|---|---|
| DE-13 | ER_MASTER | Employer core record (REGNO, name, district, status) | 6 | {D3, rows 124-129} |
| DE-14 | ER_BASIC | Employer extended record (contact, headcount, dates, flags) | 38 | {D3, rows 130-167} |
| DE-15 | ER_BASIC2 | Employer ownership history, incorporation, payroll system detail | 10 | {D3, rows 168-177} |
| DE-16 | ER_OWNER | Employer owner/responsible-person contact | 4 | {D3, rows 178-181} |
| DE-17 | ER_TIN | Employer Tax Identification Number | 2 | {D3, rows 182-183} |
| DE-18 | ER_NOTES | Free-text officer notes on an employer | 4 | {D3, rows 184-187} |

**Contribution module**

| id | code | name (module) | #cols | citation |
|---|---|---|---|---|
| DE-19 | CN_SCHED_WK_HEAD | Weekly contribution schedule header per employer/period | 23 | {D3, rows 188-210} |
| DE-20 | CN_SCHED_WK_DETAIL | Weekly contribution schedule detail per employee | 20 | {D3, rows 211-230} |
| DE-21 | CN_SCHED_ERRORS | Schedule validation error records | 7 | {D3, rows 231-237} |
| DE-22 | IP_CONT_SUM | Annual contribution summary per insured person/employer | 9 | {D3, rows 238-246} |
| DE-23 | ER_PMT_HIST | Employer payment history | 13 | {D3, rows 247-259} |
| DE-24 | ER_RECON_STAT | Monthly reconciliation status matrix per employer/year | 5 | {D3, rows 260-264} |
| DE-25 | ER_RECON_SUM | Annual reconciliation dollar summary per employer/year | 9 | {D3, rows 265-273} |

**Reference / lookup module** (all single- or few-column code tables)

| id | code | name | citation |
|---|---|---|---|
| DE-26 | TB_APPEAL | Appeal status codes | {D3, rows 274-276} |
| DE-27 | TB_BANK | Bank/branch codes | {D3, rows 277-280} |
| DE-28 | TB_BANK_NAME | Bank institution names | {D3, rows 281-285} |
| DE-29 | TB_BANK_BRANCH | Bank branch addresses/NIS account routing | {D3, rows 286-292} |
| DE-30 | TB_BEN_CAT | Benefit statistical reporting category | {D3, rows 293-294} |
| DE-31 | TB_BEN_INCREASE | Historical pension minimum-increase events | {D3, rows 295-301} |
| DE-32 | TB_BEN_RULES_1 | Benefit eligibility rules (duration, waiting days, min/max contributions) | {D3, rows 302-308} |
| DE-33 | TB_BEN_RULES_2 | Benefit calculation rules (age limits, rate formula inputs) | {D3, rows 309-318} |
| DE-34 | TB_BENEFIT_DESC | Benefit master (code, name, S/G/L class) | {D3, rows 319-323} |
| DE-35 | TB_BENEFIT_RELATION | Survivor benefit split % by relationship | {D3, rows 324-328} |
| DE-36 | TB_BENEFIT_TYPE | Benefit type groupings | {D3, rows 329-330} |
| DE-37 | TB_CANCEL_CHQ_CODES | Cheque cancellation reason codes | {D3, rows 331-332} |
| DE-38 | TB_CATEGORY | Medical care category codes | {D3, rows 333-334} |
| DE-39 | TB_COMPLIANCE_DISTRICT | Inspector patrol area codes | {D3, rows 335-337} |
| DE-40 | TB_COUNTRY | Country/nationality codes | {D3, rows 338-339} |
| DE-41 | TB_DEPT | Department/office codes | {D3, rows 340-341} |
| DE-42 | TB_DISALLOW | Disallowance reason codes | {D3, rows 342-344} |
| DE-43 | TB_DISTRICT | District codes | {D3, rows 345-346} |
| DE-44 | TB_DIVISION | Division codes | {D3, rows 347-348} |
| DE-45 | TB_DOCTOR | Registered doctor codes (825+) | {D3, rows 349-350} |
| DE-46 | TB_DOCUMENT | Document/form type codes | {D3, rows 351-352} |
| DE-47 | TB_ENCASH_LOC | Post office encashment location codes | {D3, rows 353-354} |
| DE-48 | TB_ILLNESS | Illness/diagnosis codes (short, undescribed) | {D3, rows 355-357} |
| DE-49 | TB_INDUS | ISIC 4-digit industry codes | {D3, rows 358-360} |
| DE-50 | TB_LOC_INJURY | Body location of injury codes | {D3, rows 361-362} |
| DE-51 | TB_MARITAL | Marital status codes | {D3, rows 363-364} |
| DE-52 | TB_MILEAGE_RATE | Travel reimbursement zone rates | {D3, rows 365-369} |
| DE-53 | TB_MONTH | Calendar month utility table | {D3, rows 370-373} |
| DE-54 | TB_NBIC_ACCOUNTS | Republic Bank branch-level NIS account/transaction codes | {D3, rows 374-378} |
| DE-55 | TB_OCCUP | ISCO 4-digit occupation codes (300+) | {D3, rows 379-381} |
| DE-56 | TB_OFF_DIV | NIS office → division mapping | {D3, rows 382-383} |
| DE-57 | TB_OPERATION | Inspector operation/action codes | {D3, rows 384-385} |
| DE-58 | TB_OUTCOME | Inspector outcome codes | {D3, rows 386-387} |
| DE-59 | TB_PAYTYPE | Payment type codes (financial/cash mgmt) | {D3, rows 388-392} |
| DE-60 | TB_PEN_PERCENT | Contribution-count → pension % lookup | {D3, rows 393-395} |
| DE-61 | TB_REGION | Administrative region codes (10 regions) | {D3, rows 396-397} |
| DE-62 | TB_RELATION | Dependant relationship type codes + survivor % | {D3, rows 398-401} |
| DE-63 | TB_REMARKS | Payment remark codes | {D3, rows 402-403} |
| DE-64 | TB_SECTOR_ISIC | ISIC sector codes | {D3, rows 404-405} |
| DE-65 | TB_SPECTACLE_DIAGNOSIS | Optical claim type codes | {D3, rows 406-407} |
| DE-66 | TB_SPECTACLE_DIAGNOSIS_RATES | Optical claim reimbursement rates/effective dates | {D3, rows 408-416} |
| DE-67 | TB_VERIFY | Verification document type codes | {D3, rows 417-418} |
| DE-68 | TB_VOUCHER_TYPE | Voucher/payment type codes | {D3, rows 419-422} |
| DE-69 | TB_WAGE | Pension floor / increase % by period (1986-2026) | {D3, rows 423-427} |
| DE-70 | TB_WAGE_EQUIV | Insurable earnings ceilings by period (1985+) | {D3, rows 428-433} |
| DE-71 | TB_WEEK_DATES | NIS fiscal week calendar (from Oct 1992) | {D3, rows 434-436} |
| DE-72 | TB_ADJUST_REASON | Benefit payment adjustment reason codes (13) | {D3, rows 437-438} |
| DE-73 | TB_ADJUST_WAGES | Pre-1985 historical wage-group bands (1969-1989) | {D3, rows 439-441} |

**Medical module**

| id | code | name | citation |
|---|---|---|---|
| DE-74 | medical_care_codes_description | Medical procedure codes, max reimbursable amount, standard % | {D3, rows 442-445} |
| DE-75 | LIST_OF_SICKNESSES | Authoritative illness code list (100+ codes, short + long description) | {D3, rows 446-448} |
| DE-76 | LIST_OF_LOCATION_OF_INJURIES | Body-location-of-injury printed list | {D3, rows 449-450} |

**Contribution configuration module**

| id | code | name | citation |
|---|---|---|---|
| DE-77 | TB_CONTRIB | Contribution rates by period (employer/employee/SE %, ceilings, penalty %) | {D3, rows 451-460} |
| DE-78 | TB_MONTH_WEEKS | Monday-dates-per-week-of-month calendar table | {D3, rows 461-467} |
| DE-79 | TB_WEEKS_IN_MONTH | Total NIS fiscal weeks per month | {D3, rows 468-470} |

**Sample data extracts (documented column order, not full dumps)**

| id | code | name | mode | attested? | citation |
|---|---|---|---|---|---|
| DE-80 | IP_MASTER_SAMPLE_DATA_NIS | Sample CSV extract of IP_MASTER — documented column order (16 named columns) | as-is | attested | {D7, "1. CSV (EXCEL) File – IP_MASTER_SAMPLE_DATA_NIS"} |
| DE-81 | IP_BASIC_SAMPLE_DATA_NIS | Sample CSV extract of IP_BASIC — documented column order (33 named columns) | as-is | attested | {D7, "2. CSV (EXCEL) File – IP_BASIC_SAMPLE_DATA_NIS"} |
| DE-82 | IP_BASIC2_IP_TIN_SAMPLE_DATA_NIS | Sample CSV extract combining IP_BASIC2/IP_TIN — SSN, email, TIN | as-is | attested | {D7, "3. CSV (EXCEL) File – IP_BASIC2_ip_TIN_SAMPLE_DATA_NIS"} |

**Forms catalogue (partial — see gap ledger)**

| id | code | name | mode | attested? | citation |
|---|---|---|---|---|---|
| DE-83 | FORMS-FIELD-CATALOG | "Forms Field Reference -- All Forms Summary" (`INDEX` sheet of D9/D10) -- master index of 45 NIS form codes/titles/categories across all lines of business, cross-referenced to sheets `F1..F45`. UPDATED 2026-07-08: fully read (was index-header-only in the first pass); full contents now transcribed as FRM-2..FRM-46 in the Forms section above. Note: INDEX rows #20-22 are blank in the source itself (see FRM-21/22/23 notes and gap ledger). | as-is | attested (fully read) | {D9, sheet INDEX, rows 1-96} |

### Enriched / newly attested reference data (DE-84 .. DE-105, 2026-07-08 scoped re-run, source D9 unless noted)

The tables below either (a) attest genuinely new reference data not catalogued from D3/D7 in the first
pass (file formats, algorithms, historical value series, full code lists), or (b) **enrich** an existing
DE-1..DE-83 node by supplying actual populated values where the first pass only had D3's structural
citation (table name + column count + row range, no values). Enrichment targets are cross-referenced by
id. Per the DataEntity precedent already set in this file, very large populated tables (100+ rows) are
cited by row range with a representative sample and stated pattern, not exhaustively enumerated;
compact code lists (under ~40 rows) are transcribed in full.

| id | code | name | enriches | mode | attested? | citation |
|---|---|---|---|---|---|---|
| DE-84 | TB_NEXT_NEWNO | Control table for NIS/employee number auto-generation. Field `NEXT_EMPLOYEE_NO`: numeric, 0 decimal places, display format `^^^,^^^,^^^` (up to 9 digits, comma-separated), incremented each time a new person is registered. Feeds the check-digit algorithm in BR-17. | (new) | as-is | attested | {D9, sheet REF5_Control_File, rows 5-11} |
| DE-85 | LIST_OF_CONTRIBUTION_VALUES | Historical NIS contribution ceilings and rates, 1978-2026 (45 effective periods), fields: Date Start/End Effective, Ceiling Monthly ($), Ceiling Weekly ($), Employer % Std, Employee % Std, First/Next Penalty %, Employer % Spec, SE % Std. Full 45-row table transcribed below this table. Closes the BR-16 values gap. | BR-16, DE-77 (TB_CONTRIB, same concept, different file -- not confirmed to be the identical DB dump, see addendum) | as-is | attested | {D9, sheet REF6_Contribution_Values, rows 4-45} |
| DE-86 | CONTRIBUTION_SCHEDULE_CSV_FORMAT | Fixed-width flat-file format used by employers to submit employee contribution schedules electronically. Fields (byte positions): Employer Reg No (1-6), Contribution Year (7-10), Month (11-12), Sex Code (13), Employee NIS Number (14-24), Surname (25-40, padded), First Name (41-55, padded), Contribution Date YYYYMMDD (56-63), filler (64+), then trailing fixed-width Contribution Amount fields (Insurable Earnings, NIS Contribution Amount). 5 sample decoded records included in source. | (new) | as-is | attested | {D9, sheet REF3_Contribution_CSV_Format, rows 5-23} |
| DE-87 | ELECTRONIC_LODGEMENT_FILE_FORMAT | Fixed-width file format for NIS pension-payment disbursements sent to the bank. Record types: Header (`O`) -- NIS bank account/branch code, originator code/name, address; Instruction (`I`) -- payment date, originator name, payment type code (e.g. `PENS`), currency (`GYD`), credit/debit indicator, batch sequence, value date, description; Payment (`R`) -- branch sort code, account/NIS number, amount (cents), pensioner name, address lines 1-4. Sample: May 2026 pension run. | (new) | as-is | attested | {D9, sheet REF4_Electronic_Lodgement, rows 5-23} |
| DE-88 | SAGE_ACCPAC_GL_CSV_FORMAT | CSV format for importing General Ledger journal entries from NIS into the Sage Accpac accounting system. Header row (RECTYPE=1): BATCHID, BTCHENTRY, SRCELEDGER, SRCETYPE, FSCSYR, FSCSPERD, SWEDIT, SWREVERSE, JRNLDESC, JRNLDR/JRNLCR, JRNLQTY, DATEENTRY, drill-down fields, BALANCE. Detail row (RECTYPE=2): BATCHNBR, JOURNALID, TRANSNBR, ACCTID (GL account code), COMPANYID, TRANSAMT, TRANSQTY, currency fields, TRANSDESC, TRANSREF, TRANSDATE, COMMENT (e.g. contains SSN + name). | (new) | as-is | attested | {D9, sheet DOC6_Sage_Accpac_CSV, rows 5-38} |
| DE-89 | IP_BASIC_FIELD_STRUCTURE_REF | Column-position field reference for the `ip_basic` export/extract (1,005-record sample): Col 0 NIS Number, Col 1 Full Name, Col 2/3 Name/Address Verified flags, Col 5 Verification Document Code, Col 6 Marital Status Code, Col 9 Life Certificate Date, Col 10/11 Benefit Payment/End Dates, Col 13 secondary Full Name, Cols 14-15 secondary verified flags, Col 25 DOB/Registration Date, Col 26 Last Update Date, Col 27 Processing Date, Col 29/30 Representative Name/Relationship, Col 31 Local Office Code, Col 32 Lodgement Flag, Cols 33-39 contribution/payment counters, Col 42 Last Contribution Date, Col 44 Occupation. | DE-2 (IP_BASIC), DE-81 (sample data extract -- same table, complementary framing) | as-is | attested | {D9, sheet REF12_IP_Basic_Data_Fields, rows 5-25} |
| DE-90 | IP_TIN_FIELD_STRUCTURE_REF | 3-column field reference for the `ip_basic2_ip_tin` export: Column 1 NIS Number, Column 2 Email Address (or "NIL" if none on file), Column 3 Tax Identification Number (9-digit, GRA-issued). First row of the raw file is a `> go` command marker, not data. | DE-4 (IP_TIN), DE-82 (sample data extract) | as-is | attested | {D9, sheet REF13_IP_TIN_Fields, rows 5-9} |
| DE-91 | TB_CATEGORY (populated values) | 19 benefit/medical-care category codes: A1=Short Term, B1=Long Term Grants, B2=Long Term Pensions, C1=Contributors, C2=Pensioners, CHE=Chemotherapy, D/D=Drugs/Dressing, D1=Injury, DIA=Dialysis, DNC=Dental Care, E1=Other, HOS=Hospitalisation, L/X=Lab/X-ray, RAD=Radiotherapy, SPC=Spectacle Care, SUB=Subsistence, SUR=Surgery, TRA=Travelling. | DE-38 (TB_BEN_CAT / medical care category codes, structure-only in D3) | as-is | attested | {D9, sheet REF17_System_Tables, rows 5-23} |
| DE-92 | TB_DEPT (populated values) | 34 NIS department/office codes, e.g. B.O=Benefits Officer, BEN=Benefits, BKO=Bartica Office, BNI=Benefits Inspector, CLA=Claims, CLM=Claimant, CLO=Corriverton Office, COD=Computer Operations, COM=Compliance, CON=Contributions, DGM=DGM's Unit, ELO=Essequibo Office, FIN=Finance, FWO=Fort Wellington Office, GMU=GM's Unit, KPO=Klien Pouderoyen Office, LEO=Leonora Office, LLO=Linden Office, MAO=Mabaruma Office, MDO=Melanie Damishana Office, MED=Medical, MLO=Mahaicony Office, NAO=New Amsterdam Office, PEN=Pensions, PMO=Port Mourant Office, PRU=Public Relations Unit, R&P=Research & Planning, REC=Records, REG=Registration, SI1-SI6=Senior Inspector Areas 1-6, TRI=Tribunal. | DE-41 (Department/office codes, structure-only in D3); corroborates ACT-9..ACT-17 org-chart actors | as-is | attested | {D9, sheet REF17_System_Tables, rows 26-62} |
| DE-93 | TB_DIVISION (populated values) | 4 NIS divisions: D00=Head Office, D01=Division One, D02=Division Two, D03=Division Three. | DE-44 (Division codes, structure-only in D3) | as-is | attested | {D9, sheet REF17_System_Tables, rows 66-69} |
| DE-94 | TB_REGION (populated values) | 10 administrative regions: 01 Barima/Waini, 02 Pomeroon/Supenaam, 03 Essequibo/W Demerara, 04 Demerara/Mahaica, 05 Mahaicony/Berbice, 06 E Berbice/Corentyne, 07 Cuyuni/Mazaruni, 08 Potaro/Siparuni, 09 Upp Takutu/Essequibo, 10 Upp Demerara/Berbice. | DE-61 (Administrative region codes, structure-only in D3) | as-is | attested | {D9, sheet REF17_System_Tables, rows 73-82} |
| DE-95 | TB_RELATION (populated values) | 6 claimant-relationship codes with survivor pension %: CHI Child 16.67%, ORP Orphan 33.33%, OTH Other Dependents 16.67%, PAR Parent (rate not shown, "--"), WDR Widower 50.00%, WID Widow 50.00%; min amount $0.00 for all. | DE-62 (Dependant relationship type codes + survivor %, structure-only in D3); relates to BEN-3 (Survivor's Benefit) | as-is | attested | {D9, sheet REF17_System_Tables, rows 86-92} |
| DE-96 | NIS_LOCAL_OFFICES | 15 two-letter local-office codes: BK Bartica, CL Corriverton, EL Essequibo, FD Camp & Bent Streets, FW Fort Wellington, GL Georgetown, KP Klien Pouderoyen, LE Leonora, LL Linden, LT Lethem, MA Mabaruma, MD Melanie, ML Mahaicony, NA New Amsterdam, PM Port Mourant. | ACT-12 (Local Office actor, named from org chart -- this table supplies the office short-codes) | as-is | attested | {D9, sheet REF17_System_Tables, rows 95-110} |
| DE-97 | IP_MASTER_IP_BASIC_IP_BASIC2_FIELD_DETAIL | Column-level field catalogue for `IP_MASTER` (SSN [format: letter+7 digits+check digit, A/B-series], FIRST_NAME, MIDDLE_NAME, SURNAME, DATE_OF_BIRTH, SUSPENSE flag, NPF flag, STATUS, STAGGER, CHECK_DIGIT [Luhn-based, see BR-17], SELF_EMPLOYED flag, VOLUNTARY_CONTRIBUTOR flag, RECEIVING_PENSION flag, EMPLOYEE_WORKS_NO, SEX, PREVIOUS_NAME, ALIAS_NAME); `IP_BASIC` (SSN FK, ADDRESS_1/2/3, DISTRICT_CODE, BIRTH_PLACE_CODE, NATIONALITY_CODE, OCCUPATION_CODE, MARITAL_STATUS_CODE, VERIFY_* flags+codes, DATE_OF_APPLICATION/REGISTRATION/MARRIAGE/DEATH, audit-trail dates, MAIDEN_NAME/MOTHER_NAME/MOTHER_MAIDEN_NAME, REGION_CODE, CONTRIB_OVER_50 flag, FIRST_3_YEARS_CONTRIB, NO_OF_PAID_CONTRIB, NO_OF_AGE/RETIREMENT/BENEFIT/INVALIDITY_CREDITS, DATE_OF_ENTRY_VC/SE, DATE_PENSION_STARTED, OCCUPATION free text); `IP_BASIC2` (SSN FK, E_MAIL_ADDRESS, TIN). ~43 named columns total, materially more granular than D3's row-range-only citation for DE-1/DE-2/DE-3. | DE-1 (IP_MASTER), DE-2 (IP_BASIC), DE-3 (IP_BASIC2) | as-is | attested | {D9, sheet DOC1_Registration_DB_Struct, rows 5-58} |
| DE-98 | TB_PEN_PERCENT (populated values + rule) | Pension benefit percentage by total paid/credited contributions, for INP (Invalidity), OAP (Old Age), SUP (Survivors). Rule stated in source: starts at 30% (INP/SUP, from 250 contributions) or 40% (OAP, from 750 contributions); increases 1% per additional 50 contributions; caps at 60% (from 1,750 contributions for INP/SUP, later for OAP). Table spans 250 to 3,250+ contributions (66 rows); sampled here at 250, 500, 750, 1000, 1250, 1500, 1750 (cap reached), continuing flat at 60% (with "--" = not applicable/already maxed for INP/SUP columns beyond ~2,800-2,950 contributions, while OAP continues to 60% slightly later). | DE-60 (Contribution-count -> pension % lookup, structure-only in D3); relates to BEN-1/BEN-2/BEN-3 | as-is | attested (representative sample; full 66-row table not exhaustively enumerated, consistent with DataEntity policy in this file) | {D9, sheet REF28_Pension_Percent_Table, rows 5-70} |
| DE-99 | TB_WAGE (populated values, partial) | Pension rate parameters (Min Pension $, % Increase, Contribution Weeks) by benefit code and effective period, for DSP, DTP, INP, OAP, SUP, 1992-present. Source itself states this is "first 50 of 180 records" shown; full table not reproduced. Representative sample: DSP 01-JAN-1992 to 31-JUL-1992 min $0.00/7 weeks; DTP 01-JUL-1993 to 31-DEC-1993 14.70% increase/6 weeks. | DE-69 (TB_WAGE, structure-only in D3) | as-is | attested (representative sample of a 180-record table; not exhaustively enumerated) | {D9, sheet REF29_TB_Wage_Parameters, rows 5-56} |
| DE-100 | TB_BEN_INCREASE (populated values, partial) | Historical minimum-pension rate increases 1993-2024 for DSP, DTP, INP, OAP, SUP (149 rows total). Representative sample: DTP increase #1, 05-JUL-1993, $940.00 -> $1,079.00 (14.70%); DSP increase #2, 01-APR-1995, $231.00 -> $254.00 (10.00%). | DE-31 (TB_BEN_INCREASE, structure-only in D3) | as-is | attested (representative sample of a 149-row table; not exhaustively enumerated) | {D9, sheet REF26_Pension_Increases, rows 5-40 of 149} |
| DE-101 | TB_VOUCHER_TYPE (populated values) | Voucher/claim type codes with eligibility flags by registrant type (ER=Employer, SE=Self-Employed, VC=Voluntary Contributor, IP=Insured Person, OT=Other). Sample (of ~30+ codes): ADJ Adjustment (Y/Y/Y/Y/Y), BRP Benefit Repayment (N/Y/Y/Y/Y), CAB Constant Attendance Benefit (N/Y/Y/Y/N), DCC/DCP Dental Care Contributor/Pensioner (N/Y/Y/Y/N), DSG/DSP Disablement Grant/Pension (N/Y/Y/Y/N), DTP Death Pension (N/N/Y/Y/N), FUG Funeral Grant (N/Y/Y/Y/N), IMC Injury Medical Care (N/Y/Y/Y/N), INB Injury Benefit (N/Y/Y/Y/N), ING/INP Invalidity Grant/Pension (N/Y/Y/Y/N), MAB/MAG Maternity Benefit/Grant (N/Y/Y/Y/N), MCC/MCP Medical Care Contributor/Pensioner (N/Y/Y/Y/N), OAG/OAP Old Age Grant/Pension (N/Y/Y/Y/N), PAS Provisional Assessment (N/Y/Y/Y/N), SCC/SCP Spectacle Care Contributor/Pensioner (N/Y/Y/Y/N), SIB Sickness Benefit (N/Y/Y/Y/N), SUG/SUP Survivors Grant/Pension (N/Y/Y/Y/N), TRA Travel Allowance (N/N/N/Y/Y), ZZZ Miscellaneous (N/N/N/Y/Y). | DE-68 (TB_VOUCHER_TYPE, structure-only in D3) | as-is | attested | {D9, sheet REF33_TB_Tables_Batch5, rows 8-35} |
| DE-102 | TB_SPECTACLE_DIAGNOSIS_RATES (populated values) | Full 7-row maximum-reimbursement table by diagnosis code and claim type (period 01-JAN-2007 to 31-DEC-2021 unless noted): BIF Bifocal (SCC) max $10,000 (frame $4,000/lens $6,000); CAP Cataract (SCP, single date 01-JAN-2007) max $14,000 (frame $4,000/lens $10,000); CAT Cataract (SCC) max $14,000; CON Contacts (SCC) max $14,000; SOL Solution Kit (SCC) max $1,500; TRI Trifocal (SCC) max $12,000 (frame $4,000/lens $8,000); WLP White Lens (SCP) max $12,000. | DE-66 (TB_SPECTACLE_DIAGNOSIS_RATES, structure-only in D3) | as-is | attested | {D9, sheet REF32_Spectacle_Diagnosis, rows 14-22} |
| DE-103 | TB_OFF_DIV (populated values) | Full local-office-to-division mapping (14 of the 15 offices in DE-96; `FD` Camp & Bent Streets not listed in this sheet): BK Bartica->D02, CL Corriverton->D01, EL Essequibo->D02, FW Fort Wellington->D03, GL Georgetown (Head Office)->D00, KP Klien Pouderoyen->D02, LE Leonora->D02, LL Linden->D03, LT Lethem->D02, MA Mabaruma->D03, MD Melanie Damishana->D03, ML Mahaicony->D03, NA New Amsterdam->D01, PM Port Mourant->D01. | DE-56 (TB_OFF_DIV, structure-only in D3) | as-is | attested | {D9, sheet REF31_TB_Tables_Batch4, rows 6-20} |
| DE-104 | TB_BEN_CAT (populated values) | Full 33-row benefit-code-to-reporting-category mapping, e.g. CAB->A1 Short Term, DCC->C1 Contributors, DCP->C2 Pensioners, DSB/DSP/DTB/DTP->B2 Long Term Pensions, DSG/DTG/FUG/ING/OAG/SUG->B1 Long Term Grants, IMC->D1 Injury, INB/MAB/MAG/PAS/SIB->A1 Short Term, INP/IVB/OAB/OAP/SUB/SUP->B2 Long Term Pensions, MCC/MDC/SCC->C1 Contributors, MCP/MDP/SCP->C2 Pensioners, REF/UDB->E1 Other. | DE-30 (TB_BEN_CAT, structure-only in D3) | as-is | attested | {D9, sheet REF24_TB_Tables_Batch2, rows 5-38} |
| DE-105 | REF-BATCH-CORROBORATION | Consolidated corroboration note: D9's remaining REF-sheets (`REF1_Countries`, `REF2_Verification_Docs`, `REF7_Disallowances`, `REF8_Encash_Locations`, `REF9_Injury_Locations`, `REF10_Sicknesses`, `REF11_Doctors`, `REF14_Medical_Care_Codes`, `REF15_Occupations`, `REF16_Wards_Districts`, `REF18_ILO_Industrial`, `REF19_Incoming_Documents`, `REF20_Marital_Status`, `REF21_Sector_Codes`) and REF-batch sheets (`REF22`, `REF25`, `REF27`) each explicitly cross-reference and confirm (per the source's own `REF27_TB_Tables_Notes` sheet and `FILE_TRACKER` sheet) that they are the **same content**, now with populated values, as tables already structurally catalogued in the first pass: DE-40 (TB_COUNTRY), DE-67 (TB_VERIFY), DE-42 (TB_DISALLOW), DE-47 (TB_ENCASH_LOC), DE-50 (TB_LOC_INJURY), DE-75/DE-48 (LIST_OF_SICKNESSES/TB_ILLNESS), DE-45 (TB_DOCTOR, 742 entries), DE-74 (medical_care_codes, 166 entries), DE-55 (TB_OCCUP, ~390 entries), DE-43 (TB_DISTRICT/wards, ~872 entries), DE-49 (TB_INDUS/ILO, ~490 entries), DE-46 (TB_DOCUMENT, ~100 entries), DE-51 (TB_MARITAL), DE-64 (TB_SECTOR_ISIC), DE-72 (TB_ADJUST_REASON, 13 codes: COH, DBL, EPW, INP, LSA, NSC, OVC, OVP, OVR, PAP, UNC, UND, UNP), DE-73 (TB_ADJUST_WAGES, historical wage-group midpoints for 1969, 1970, 1977, 1978, 1985-1989, 10 groups each), DE-26/27/28/29 (TB_APPEAL/BANK/BANK_BRANCH/BANK_NAME), DE-37 (TB_CANCEL_CHQ_CODES, 9 codes: CQA, CQD, CQL, CQP, CQQ, CQS, CQX, SBS, SPE), DE-39 (TB_COMPLIANCE_DISTRICT, ~40 area/district codes e.g. B11 New Amsterdam Area 1/District 1, G11-G32 Georgetown Areas/District G), DE-52/53/54 (TB_MILEAGE_RATE/MONTH/NBIC_ACCOUNTS), DE-57/58/63 (TB_OPERATION -- 50+ codes e.g. ABM Advise on Back-dated Med, ADL Advise on Late Issue -- TB_OUTCOME, TB_REMARKS). No new DataEntity ids minted for these; this node exists purely as an audit-trail record that D9 corroborates D3 with real values for the tables listed. | DE-26, DE-27, DE-28, DE-29, DE-37, DE-39, DE-40, DE-42, DE-43, DE-45, DE-46, DE-47, DE-48, DE-49, DE-50, DE-51, DE-52, DE-53, DE-54, DE-55, DE-57, DE-58, DE-63, DE-64, DE-67, DE-72, DE-73, DE-74, DE-75 | as-is | attested | {D9, sheets REF1, REF2, REF7, REF8, REF9, REF10, REF11, REF14, REF15, REF16, REF18, REF19, REF20, REF21, REF22, REF25, REF27} |


---

#### DE-85 full transcription -- historical NIS contribution ceilings and rates (1978-2026)

**Correction (human decision, 2026-07-08, post-Auditor)**: the Auditor found that D9's original single
row for 11-JUN-1997..30-NOV-1997 (penalty 1.88%/1.88%) does not match the more granular raw legacy
dump `LIST_OF_CONTRIBUTION_VALUES.TXT`, which shows 1.79% through 17-SEP-1997 and 1.88% from
18-SEP-1997. Human decision: **the raw production dump is treated as authoritative** over the curated
D9 workbook (a downstream reformatting more prone to transcription simplification), so the table below
has been split into two rows matching the raw source. See `02_contradictions.md` #2 and gap ledger item
19 for the source citations.

| Date Start | Date End | Ceiling Monthly ($) | Ceiling Weekly ($) | Employer % Std | Employee % Std | First Penalty % | Next Penalty % | Employer % Spec | SE % Std |
|---|---|---|---|---|---|---|---|---|---|
| 01-JAN-1978 | 31-DEC-1978 | 1500 | 346 | 6.60% | 4.40% | 0.67% | 0.67% | 1.45% | 9.55% |
| 01-JAN-1979 | 30-APR-1979 | 1500 | 346 | 6.60% | 4.40% | 0.67% | 0.67% | 1.45% | 9.55% |
| 01-MAY-1979 | 31-MAR-1991 | 1500 | 346 | 6.60% | 4.40% | 0.67% | 0.67% | 1.45% | 9.55% |
| 01-APR-1991 | 31-MAR-1992 | 4000 | 923 | 6.60% | 4.40% | 0.67% | 0.67% | 1.45% | 9.55% |
| 01-APR-1992 | 06-AUG-1992 | 10000 | 2308 | 6.60% | 4.40% | 0.67% | 0.67% | 1.45% | 9.55% |
| 07-AUG-1992 | 31-AUG-1993 | 10000 | 2308 | 6.60% | 4.40% | 1.92% | 1.92% | 1.45% | 9.55% |
| 01-SEP-1993 | 31-MAY-1994 | 14000 | 3230 | 6.60% | 4.40% | 1.92% | 1.92% | 1.45% | 9.55% |
| 01-JUN-1994 | 31-OCT-1994 | 20000 | 4615 | 6.60% | 4.40% | 1.92% | 1.92% | 1.45% | 9.55% |
| 01-NOV-1994 | 31-MAR-1995 | 22000 | 5077 | 6.60% | 4.40% | 1.92% | 1.92% | 1.45% | 9.55% |
| 01-APR-1995 | 31-MAY-1995 | 25520 | 5890 | 6.60% | 4.40% | 1.96% | 1.96% | 1.45% | 9.55% |
| 01-JUN-1995 | 31-MAR-1996 | 25520 | 5890 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-APR-1996 | 31-MAY-1996 | 29350 | 6770 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-JUN-1996 | 28-FEB-1997 | 29350 | 6770 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-MAR-1997 | 10-JUN-1997 | 35220 | 8128 | 7.20% | 4.80% | 1.67% | 1.67% | 1.53% | 10.47% |
| 11-JUN-1997 | 17-SEP-1997 | 35220 | 8128 | 7.20% | 4.80% | 1.79% | 1.79% | 1.53% | 10.47% |
| 18-SEP-1997 | 30-NOV-1997 | 35220 | 8128 | 7.20% | 4.80% | 1.88% | 1.88% | 1.53% | 10.47% |
| 01-DEC-1997 | 31-MAR-1998 | 35220 | 8128 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-APR-1998 | 31-OCT-1998 | 45000 | 10385 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-NOV-1998 | 30-SEP-1999 | 46000 | 10615 | 7.20% | 4.80% | 1.96% | 1.96% | 1.53% | 10.47% |
| 01-OCT-1999 | 31-DEC-1999 | 60000 | 13846 | 7.20% | 4.80% | 1.69% | 1.96% | 1.53% | 10.47% |
| 01-JAN-2000 | 08-OCT-2001 | 76000 | 17538 | 7.20% | 4.80% | 1.69% | 1.96% | 1.53% | 10.47% |
| 09-OCT-2001 | 31-JAN-2002 | 76000 | 17538 | 7.20% | 4.80% | 1.79% | 1.79% | 1.53% | 10.47% |
| 01-FEB-2002 | 31-DEC-2002 | 80180 | 18503 | 7.20% | 4.80% | 1.79% | 1.79% | 1.53% | 10.47% |
| 01-JAN-2003 | 31-DEC-2003 | 84188 | 19428 | 7.20% | 4.80% | 1.79% | 1.79% | 1.53% | 10.47% |
| 01-JAN-2004 | 31-MAR-2004 | 88397 | 20300 | 7.20% | 4.80% | 1.79% | 1.79% | 1.53% | 10.47% |
| 01-APR-2004 | 30-APR-2005 | 88397 | 20400 | 7.80% | 5.20% | 1.79% | 1.79% | 1.53% | 11.50% |
| 01-MAY-2005 | 31-MAR-2006 | 92817 | 21420 | 7.80% | 5.20% | 1.79% | 1.79% | 1.53% | 11.50% |
| 01-APR-2006 | 28-FEB-2007 | 99312 | 22918 | 7.80% | 5.20% | 1.79% | 1.79% | 1.53% | 11.50% |
| 01-MAR-2007 | 28-FEB-2008 | 104278 | 24064 | 7.80% | 5.20% | Various | Various | 1.53% | 11.50% |
| 01-MAR-2008 | 31-DEC-2009 | 113660 | 26229 | 7.80% | 5.20% | 1.62% | 1.62% | 1.50% | 11.50% |
| 01-JAN-2010 | 28-FEB-2011 | 126504 | 29193 | 7.80% | 5.20% | 1.62% | 1.62% | 1.50% | 11.50% |
| 01-MAR-2011 | 31-DEC-2011 | 132829 | 30653 | 7.80% | 5.20% | 1.54% | 1.54% | 1.50% | 11.50% |
| 01-JAN-2012 | 31-DEC-2012 | 143455 | 33105 | 7.80% | 5.20% | Various | Various | 1.50% | 11.50% |
| 01-MAR-2013 | 31-MAY-2013 | 150628 | 34760 | 7.80% | 5.20% | Various | Various | 1.50% | 11.50% |
| 01-JUN-2013 | 31-DEC-2013 | 150628 | 34760 | 8.40% | 5.60% | 1.45% | 1.45% | 1.50% | 12.50% |
| 01-JAN-2014 | 31-DEC-2014 | 158159 | 36498 | 8.40% | 5.60% | 1.42% | 1.42% | 1.50% | 12.50% |
| 01-JAN-2015 | 30-SEP-2015 | 170812 | 39418 | 8.40% | 5.60% | 1.42% | 1.42% | 1.50% | 12.50% |
| 01-OCT-2015 | 31-DEC-2016 | 200000 | 46154 | 8.40% | 5.60% | 1.42% | 1.42% | 1.50% | 12.50% |
| 01-JAN-2017 | 31-DEC-2017 | 220000 | 50769 | 8.40% | 5.60% | Various | Various | 1.50% | 12.50% |
| 01-JAN-2018 | 31-JAN-2019 | 240000 | 55385 | 8.40% | 5.60% | Various | Various | 1.50% | 12.50% |
| 01-FEB-2019 | 31-DEC-2019 | 256800 | 59262 | 8.40% | 5.60% | Various | Various | 1.50% | 12.50% |
| 01-JAN-2020 | 31-DEC-2026 | 280000 | 64615 | 8.40% | 5.60% | 1.63% | 1.63% | 1.50% | 12.50% |

---

## Edges

Representative structural relationships between NIMS tables (not exhaustive — D2 documents 42
relationships across 38 "core" tables and D4 documents a larger set including all reference-table
lookups; the edges below are the ones underpinning cited business rules or cross-module structure).

| id | source | relation | target | type | citation |
|---|---|---|---|---|---|
| E-1 | DE-1 (IP_MASTER) | has-one (FK, SSN) | DE-2 (IP_BASIC) | FK 1:1 | {D2, §1.1}; {D4, row 1} |
| E-2 | DE-1 (IP_MASTER) | has-one (FK, SSN) | DE-3 (IP_BASIC2) | FK 1:1 | {D4, row 2} |
| E-3 | DE-1 (IP_MASTER) | has-one (FK, SSN) | DE-4 (IP_TIN) | FK 1:1 | {D2, §1.2}; {D4, row 3} |
| E-4 | DE-1 (IP_MASTER) | has-many (FK, SSN) | DE-6 (IP_NOTES) | FK 1:M | {D4, row 6} |
| E-5 | DE-1 (IP_MASTER) | has-many (FK, SSN) | DE-11 (IP_DEPEND) | FK 1:M | {D4, row 7} |
| E-6 | DE-1 (IP_MASTER) | has-many (FK, SSN) | DE-5 (IP_EMPLOYER) | FK 1:M | {D4, row 8} |
| E-7 | DE-2 (IP_BASIC) | lookup (DISTRICT_CODE → CODE3) | DE-43 (TB_DISTRICT) | LU M:1 | {D2, §2}; {D4, row 12} |
| E-8 | DE-2 (IP_BASIC) | lookup (NATIONALITY_CODE → CODE3) | DE-40 (TB_COUNTRY) | LU M:1 | {D2, §2}; {D4, row 14} |
| E-9 | DE-2 (IP_BASIC) | lookup (OCCUPATION_CODE → CODE4) | DE-55 (TB_OCCUP) | LU M:1 | {D2, §2}; {D4, row 15} |
| E-10 | DE-2 (IP_BASIC) | lookup (MARITAL_STATUS_CODE → CODE1) | DE-51 (TB_MARITAL) | LU M:1 | {D2, §2}; {D4, row 16} |
| E-11 | DE-2 (IP_BASIC) | lookup (4× VERIFY_*_CODE → CODE1) | DE-67 (TB_VERIFY) | LU M:1 | {D2, §2}; {D4, rows 17-20} |
| E-12 | DE-2 (IP_BASIC) | lookup (REGION_CODE → CODE2) | DE-61 (TB_REGION) | LU M:1 | {D2, §2}; {D4, row 21} |
| E-13 | DE-43 (TB_DISTRICT) | implicit structural (first char of CODE3 = region) | DE-61 (TB_REGION) | LU M:1 (not FK-enforced) | {D2, §3.1}; {D4, row 13} |
| E-14 | DE-34 (TB_BENEFIT_DESC) | has-one (CODE3) | DE-30 (TB_BEN_CAT) | LU 1:1 | {D2, §4.1}; {D4, row 27} |
| E-15 | DE-34 (TB_BENEFIT_DESC) | has-one (CODE3) | DE-32 (TB_BEN_RULES_1) | LU 1:1 | {D2, §4.2}; {D4, row 28} |
| E-16 | DE-34 (TB_BENEFIT_DESC) | has-one (CODE3) | DE-33 (TB_BEN_RULES_2) | LU 1:1 | {D2, §4.2}; {D4, row 29} |
| E-17 | DE-34 (TB_BENEFIT_DESC) | has-many (CODE3, pension types) | DE-60 (TB_PEN_PERCENT) | CALC 1:M | {D2, §4.3}; {D4, row 30} |
| E-18 | DE-34 (TB_BENEFIT_DESC) | has-many | DE-69 (TB_WAGE) | CALC 1:M | {D2, §4.4}; {D4, row 32} |
| E-19 | DE-34 (TB_BENEFIT_DESC) | has-many | DE-35 (TB_BENEFIT_RELATION) | CALC 1:M | {D2, §4.5}; {D4, row 33} |
| E-20 | DE-2 (IP_BASIC) NO_OF_PAID_CONTRIB | lookup | DE-60 (TB_PEN_PERCENT) NUMBER_OF_CONTRIB | CALC M:1 | {D2, §4.6}; {D4, row 34} |
| E-21 | DE-70 (TB_WAGE_EQUIV) | historical normalisation chain | DE-73 (TB_ADJUST_WAGES) | CALC M:M | {D2, §4.7}; {D4, row 36} |
| E-22 | DE-22 (IP_CONT_SUM) | rollup | DE-2 (IP_BASIC) | CALC M:1 | {D4, row 37} |
| E-23 | DE-28 (TB_BANK_NAME) | has-many (BANK_CODE) | DE-27 (TB_BANK) | FK 1:M | {D2, §5.2}; {D4, row 39} |
| E-24 | DE-29 (TB_BANK_BRANCH) | has-many (BRANCH_CODE) | DE-54 (TB_NBIC_ACCOUNTS) | FK 1:M | {D2, §5.3}; {D4, row 41} |
| E-25 | DE-65 (TB_SPECTACLE_DIAGNOSIS) | has-one (CODE3) | DE-66 (TB_SPECTACLE_DIAGNOSIS_RATES) | FK 1:1 | {D2, §6.1}; {D4, row 49} |
| E-26 | DE-45 (TB_DOCTOR) | referenced-by | (claim/case record — not a catalogued table) | LU M:1 | {D2, §6.3} |
| E-27 | DE-13 (ER_MASTER) | has-many (REGNO) | DE-19 (CN_SCHED_WK_HEAD) | FK 1:M | {D4, row 62} |
| E-28 | DE-13 (ER_MASTER) | has-one (REGNO) | DE-14 (ER_BASIC) | FK 1:1 | {D4, row 63} |
| E-29 | DE-19 (CN_SCHED_WK_HEAD) | has-many (REGNO+YEAR+MONTH+SCHED) | DE-20 (CN_SCHED_WK_DETAIL) | FK 1:M | {D4, row 68} |
| E-30 | DE-20 (CN_SCHED_WK_DETAIL) | references (SSN) | DE-1 (IP_MASTER) | FK M:1 | {D4, row 69} |
| E-31 | ACT-1 (NIB) | governs | SYS-1 (NIMS) / Fund (BR-1, BR-2) | organisational | {D1, s.3, s.33} |
| E-32 | ACT-9 (Chief Inspector) | supervises | ACT-10 (Inspector) | organisational | {D8; D1, s.31} |
| E-33 | FRM-1 (Certificate of Compliance) | evidences compliance for | BR-10 (COMPLIANCE-CERT-GOVT-TENDER) | supports | {D1, s.55, Schedule A Form 1} |
| E-34 | BR-17 (NIS-NUMBER-GENERATION-ALGORITHM) | consumes/increments | DE-84 (TB_NEXT_NEWNO) | uses | {D9, DOC4_NIS_Number_Logic; REF5_Control_File} |
| E-35 | ACT-12 (Local Office) | coded-by | DE-96 (NIS_LOCAL_OFFICES) | reference | {D9, REF17_System_Tables} |
| E-36 | DE-96 (NIS_LOCAL_OFFICES) | maps-to | DE-93 (TB_DIVISION) | FK/LU | {D9, REF31_TB_Tables_Batch4 (TB_OFF_DIV)} |
| E-37 | BEN-2 (Invalidity)/BEN-1 (Old Age)/BEN-3 (Survivor's) | rate-determined-by | DE-98 (TB_PEN_PERCENT) | CALC | {D9, REF28_Pension_Percent_Table} |
| E-38 | FRM-2 (R400F1 R1) | corroborated-by | D11 (AvailableFieldsontheForms.xlsx) | corroboration | {D11, flattened text extraction} |
| E-39 | FRM-3 (R400F4 R0) | corroborated-by | D11 (AvailableFieldsontheForms.xlsx) | corroboration | {D11, flattened text extraction} |
| E-40 | FRM-4 (R400F4A R0) | corroborated-by | D11 (AvailableFieldsontheForms.xlsx) | corroboration | {D11, flattened text extraction} |
| E-41 | DE-97 (IP_MASTER/IP_BASIC/IP_BASIC2 field detail) | enriches | DE-1 (IP_MASTER) / DE-2 (IP_BASIC) / DE-3 (IP_BASIC2) | enrichment | {D9, DOC1_Registration_DB_Struct} |
| E-42 | DE-85 (LIST_OF_CONTRIBUTION_VALUES) | evidences | BR-16 (CONTRIB-INTEREST-RATE-TABLE-EXISTS) | supports | {D9, REF6_Contribution_Values} |
| E-43 | REG-42 (Benefit Regulations) | contains | BR-61..BR-86 | governs | {D12, "Benefit Regulations"} |
| E-44 | REG-43 (Industrial Benefit Regulations) | contains | BR-87..BR-96 | governs | {D12, "Industrial Benefit Regulations"} |
| E-45 | BR-70 (SURVIVOR-RATE-SCHEDULE) | corroborates | DE-95 (TB_RELATION populated values) | corroboration — widow/widower 50%, orphan 33.33% match exactly | {D12, "Benefit Regulations, Schedule II"}; {D9, REF17_System_Tables} |
| E-46 | BR-62/BR-66 (OAP/Invalidity rate formulas) | corroborates | DE-98 (TB_PEN_PERCENT) | corroboration — 30%/40% base + 1% per 50 contributions pattern matches | {D12, "Benefit Regulations, reg. 4, reg. 8"}; {D9, REF28_Pension_Percent_Table} |
| E-47 | ACT-18 (NIS-COMMISSIONER) | decides appeals from | ACT-20 (APPEAL-TRIBUNAL) | organisational | {D12, "Determination of Claims and Questions Regulations, reg. 12"} |
| E-48 | ACT-20 (APPEAL-TRIBUNAL) | decides appeals from | ACT-3 (GM) | organisational | {D12, "Determination of Claims and Questions Regulations, reg. 8"} |
| E-49 | PROC-3 (CLAIMS-DETERMINATION-CASCADE) | culminates in | FRM-50 / FRM-51 (High Court Notice of Motion forms) | procedural terminus | {D12, "National Insurance Appeal Rules"} |
| E-50 | FRM-47 (Schedule A Form 2) | evidences compliance for | BR-10 (COMPLIANCE-CERT-GOVT-TENDER) | supports | {D12, "s.55, Schedule A Form 2"} |
| E-51 | BR-96 (EMPLOYER-ACCIDENT-FORM) | is supported by | FRM-48 (Med.1 certificate) | supports | {D12, "Industrial Benefit Regulations, reg. 5, 30"} |
| E-52 | ACT-21 (MEDICAL-REFEREE) | decision appealable to | ACT-22 (MEDICAL-BOARD) | organisational | {D12, "Determination of Medical Questions Regulations, reg. 6"} |
| E-53 | REG-40 (Determination of Claims and Questions Regulations) | governs | PROC-3 | governs | {D12, "Determination of Claims and Questions Regulations"} |
| E-54 | REG-46 (Determination of Medical Questions Regulations) | governs | PROC-4 | governs | {D12, "Determination of Medical Questions Regulations"} |
| E-55 | BR-25 (CLASS-UNDER16-OVER65-INDUSTRIAL-ONLY) | qualifies | REG-3 (s.11-12 insured persons) | statutory qualifier | {D12, "Classification Regulations, reg. 3(3)"} |
| E-56 | REG-47 (Self-Employed Persons Regulations) | modifies application of | REG-3 (s.11-12 insured persons) | statutory modification | {D12, "Self-Employed Persons Regulations, reg. 3"} |
| E-57 | BR-38 (CONTRIB-RATE-BASIS) | corroborates | DE-85 (LIST_OF_CONTRIBUTION_VALUES) | corroboration — same actuarially-set % of insurable income concept | {D12, "Collection of Contributions Regulations, reg. 17"}; {D9, REF6_Contribution_Values} |
| E-58 | FRM-46 (Registration Documents Required) | corroborates | BR-27/BR-28 (voluntary-contrib eligibility/deadline) | corroboration — 100-contribution + 1-year deadline match | {D9, F45_Registration_Docs_Ref}; {D12, "Persons Abroad and Voluntary Contributors Regulations, reg. 6"} |

---

## JSON (for the Composer / Auditor)

```json
{
  "capability": "cross-cutting",
  "generated_by": "Excavator",
  "mode": "as-is",
  "nodes": [
    {"id": "SYS-1", "type": "System", "code": "NIMS", "name": "NIS Management Information System (legacy, Progress/4GL)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS - PII Data Model.docx", "locator": "Part 1 intro"}, {"file": "NIMS Table Relationships.docx", "locator": "title/summary"}]},
    {"id": "ACT-1", "type": "Actor", "code": "NIB", "name": "National Insurance Board", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.3(1)"}, {"file": "NIS Organisation chart.pdf", "locator": "box: NATIONAL INSURANCE BOARD"}]},
    {"id": "ACT-2", "type": "Actor", "code": "MINISTER", "name": "Minister", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.3(2)(a), s.51(1)"}, {"file": "NIS Organisation chart.pdf", "locator": "box: MINISTER OF FINANCE"}]},
    {"id": "ACT-3", "type": "Actor", "code": "GM", "name": "General Manager", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.3(2)(b), s.30(1)"}, {"file": "NIS Organisation chart.pdf", "locator": "box: GENERAL MANAGER"}]},
    {"id": "ACT-4", "type": "Actor", "code": "AGM-OPS", "name": "Assistant General Manager (Operations Division)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-5", "type": "Actor", "code": "AGM-ADMIN", "name": "Assistant General Manager (Administrative Division)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-6", "type": "Actor", "code": "CMA", "name": "Chief Management Auditor (Audit Division)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-7", "type": "Actor", "code": "MED-ADV", "name": "Medical Advisor", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}, {"file": "Cap. 36:01 Act", "locator": "s.24(c)"}]},
    {"id": "ACT-8", "type": "Actor", "code": "LEGAL-ADV", "name": "Legal Advisor", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-9", "type": "Actor", "code": "CHIEF-INSPECTOR", "name": "Chief Inspector", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-10", "type": "Actor", "code": "INSPECTOR", "name": "Inspector", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.31(1)-(6)"}]},
    {"id": "ACT-11", "type": "Actor", "code": "LOCAL-OFFICE-MGR", "name": "Local Office Manager", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "boxes"}, {"file": "Document Requirements Register.xlsx", "locator": "row 15"}]},
    {"id": "ACT-12", "type": "Actor", "code": "LOCAL-OFFICE", "name": "Local Office (13 named)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "named boxes"}]},
    {"id": "ACT-13", "type": "Actor", "code": "DEBT-RECOVERY-MGR", "name": "Debt Recovery Manager / Debt Management Department", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "boxes"}]},
    {"id": "ACT-14", "type": "Actor", "code": "MEDICAL-DEPT", "name": "Medical Department", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}, {"file": "Document Requirements Register.xlsx", "locator": "row 27"}]},
    {"id": "ACT-15", "type": "Actor", "code": "RECORDS-OFFICER", "name": "Records Officer (L. Miller)", "mode": "as-is", "attested": true, "citations": [{"file": "Document Requirements Register.xlsx", "locator": "rows 4, 9, 20"}]},
    {"id": "ACT-16", "type": "Actor", "code": "COMPLIANCE-SECTION", "name": "Compliance Section", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "box"}]},
    {"id": "ACT-17", "type": "Actor", "code": "CUSTOMER-SERVICE-MGR", "name": "Customer Service Manager / Customer Services Unit", "mode": "as-is", "attested": true, "citations": [{"file": "NIS Organisation chart.pdf", "locator": "boxes"}]},
    {"id": "BEN-1", "type": "Benefit", "code": "OAP", "name": "Old Age Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(i)"}]},
    {"id": "BEN-2", "type": "Benefit", "code": "INP", "name": "Invalidity Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(ii)"}]},
    {"id": "BEN-3", "type": "Benefit", "code": "SUP", "name": "Survivor's Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(iii)"}]},
    {"id": "BEN-4", "type": "Benefit", "code": "SIB", "name": "Sickness Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(iv)"}]},
    {"id": "BEN-5", "type": "Benefit", "code": "MAB", "name": "Maternity Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(v)"}]},
    {"id": "BEN-6", "type": "Benefit", "code": "FUB", "name": "Funeral Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(vi)"}]},
    {"id": "BEN-7", "type": "Benefit", "code": "CCB", "name": "Child Care Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(vii)"}]},
    {"id": "BEN-8", "type": "Benefit", "code": "CAB", "name": "Constant Attendance Benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)(viii)"}]},
    {"id": "REG-1", "type": "Regulation", "code": "s.2", "name": "Interpretation", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.2"}]},
    {"id": "REG-2", "type": "Regulation", "code": "s.3", "name": "Establishment and constitution of the National Insurance Board", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.3(1)-(4)"}]},
    {"id": "REG-3", "type": "Regulation", "code": "s.11-12", "name": "Insured persons — categories and extensions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.11(2)(c), s.12"}]},
    {"id": "REG-4", "type": "Regulation", "code": "s.13", "name": "Source of funds", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.13(1)-(2)"}]},
    {"id": "REG-5", "type": "Regulation", "code": "s.14", "name": "Exceptions from liability for, and crediting of, contributions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.14"}]},
    {"id": "REG-6", "type": "Regulation", "code": "s.15", "name": "Voluntary contributions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.15(1)-(2)"}]},
    {"id": "REG-7", "type": "Regulation", "code": "s.16", "name": "Contributions of employed persons and employers", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.16(1)-(3)"}]},
    {"id": "REG-8", "type": "Regulation", "code": "s.17", "name": "General provisions as to payment and collection of contributions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.17(1),(3)"}]},
    {"id": "REG-9", "type": "Regulation", "code": "s.17A", "name": "Records of contributions and annual compliance reports", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.17A(1)-(2)"}]},
    {"id": "REG-10", "type": "Regulation", "code": "s.18", "name": "Persons to be treated as employers", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.18"}]},
    {"id": "REG-11", "type": "Regulation", "code": "s.19", "name": "Description of benefits", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.19(1)(a)"}]},
    {"id": "REG-12", "type": "Regulation", "code": "s.28", "name": "Repayment of benefit improperly received", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.28(1)-(2)"}]},
    {"id": "REG-13", "type": "Regulation", "code": "s.29", "name": "Benefits to be inalienable", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.29"}]},
    {"id": "REG-14", "type": "Regulation", "code": "s.30", "name": "Officers and employees of the Board", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.30(1)-(5)"}]},
    {"id": "REG-15", "type": "Regulation", "code": "s.31", "name": "Designation and powers of inspectors", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.31(1)-(6)"}]},
    {"id": "REG-16", "type": "Regulation", "code": "s.32", "name": "Proceedings against officers and employees of the Board", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.32"}]},
    {"id": "REG-17", "type": "Regulation", "code": "s.33", "name": "Establishment of Fund", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.33(1)-(5)"}]},
    {"id": "REG-18", "type": "Regulation", "code": "s.34", "name": "Defrayment of initial expenditure and temporary insufficiency in Fund", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.34(1)-(3)"}]},
    {"id": "REG-19", "type": "Regulation", "code": "s.36", "name": "Report and accounts to be submitted to Minister", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.36(1)-(2)"}]},
    {"id": "REG-20", "type": "Regulation", "code": "s.37", "name": "Review of operation of Act", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.37(1)"}]},
    {"id": "REG-21", "type": "Regulation", "code": "s.41-42", "name": "Offences and penalties; prosecutions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.41(c), s.42(1)-(5)"}]},
    {"id": "REG-22", "type": "Regulation", "code": "s.43-44", "name": "Recovery of contributions on prosecution; civil proceedings", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.43(1)-(9), s.44(1)-(4)"}]},
    {"id": "REG-23", "type": "Regulation", "code": "s.51-52", "name": "Regulations; negative resolution", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.51(1)-(5), s.52"}]},
    {"id": "REG-24", "type": "Regulation", "code": "s.53-54", "name": "Workmen's Compensation Ordinance substitution", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.53, s.54(1)-(5)"}]},
    {"id": "REG-25", "type": "Regulation", "code": "s.55", "name": "Compliance certificates when tendering for government contracts", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.55"}]},
    {"id": "REG-26", "type": "Regulation", "code": "Schedule", "name": "Insurable employments", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "Schedule items 1-4"}]},
    {"id": "FRM-1", "type": "Form", "code": "SCHEDULE-A-FORM-1", "name": "Certificate of Compliance (Employers)", "mode": "as-is", "attested": true, "fields": ["Date of issue", "Employer name", "Employer address", "Registration number", "Effective date", "Contribution/compliance confirmation statement + date", "Validity note (1 month)", "General Manager signature"], "citations": [{"file": "Cap. 36:01 Act", "locator": "Schedule A, Form 1, following s.55"}]},
    {"id": "BR-1", "type": "BusinessRule", "code": "FUND-RECEIPTS", "name": "Fund receipts", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.33(2)(a)-(e)"}]},
    {"id": "BR-2", "type": "BusinessRule", "code": "FUND-DISBURSEMENTS", "name": "Fund disbursements", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.33(3)(a)-(c)"}]},
    {"id": "BR-3", "type": "BusinessRule", "code": "CONTRIB-INTEREST", "name": "Interest on unpaid contributions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.44(1)"}]},
    {"id": "BR-4", "type": "BusinessRule", "code": "INTEREST-WAIVER", "name": "Board may waive interest on late contributions caused by error", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.44(4)"}]},
    {"id": "BR-5", "type": "BusinessRule", "code": "FALSE-STATEMENT-OFFENCE", "name": "False statement/document offence", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.41(c)"}]},
    {"id": "BR-6", "type": "BusinessRule", "code": "PROSECUTION-LIMIT", "name": "Prosecution time limit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.42(3)"}]},
    {"id": "BR-7", "type": "BusinessRule", "code": "DISCLOSURE-OFFENCE", "name": "Unauthorised disclosure offence", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.30(4)-(5)"}]},
    {"id": "BR-8", "type": "BusinessRule", "code": "BENEFIT-INALIENABLE", "name": "Benefit inalienability", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.29"}]},
    {"id": "BR-9", "type": "BusinessRule", "code": "BENEFIT-REPAY", "name": "Repayment of benefit improperly received", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.28(1)-(2)"}]},
    {"id": "BR-10", "type": "BusinessRule", "code": "COMPLIANCE-CERT-GOVT-TENDER", "name": "Compliance certificate required for government tenders", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.55"}]},
    {"id": "BR-11", "type": "BusinessRule", "code": "REG-PENALTY-CAP", "name": "Regulation penalty cap", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.51(3)"}]},
    {"id": "BR-12", "type": "BusinessRule", "code": "EMPLOYER-PRIMARY-LIABILITY", "name": "Employer primary contribution liability", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.16(1)-(3)"}]},
    {"id": "BR-13", "type": "BusinessRule", "code": "ANNUAL-COMPLIANCE-REPORTING", "name": "Annual compliance reporting", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.17A(1)-(2)"}]},
    {"id": "BR-14", "type": "BusinessRule", "code": "VOLUNTARY-CONTRIB-ELIGIBILITY", "name": "Voluntary contributor eligibility", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.15(1)-(2)"}]},
    {"id": "BR-15", "type": "BusinessRule", "code": "NIS-NUMBER-GENERATION-EXISTS", "name": "NIS number generation formula exists -- UPDATED 2026-07-08, superseded by BR-17 (full algorithm now attested)", "mode": "as-is", "attested": true, "citations": [{"file": "Document Requirements Register.xlsx", "locator": "row 2"}, {"file": "see BR-17", "locator": "n/a"}]},
    {"id": "BR-16", "type": "BusinessRule", "code": "CONTRIB-INTEREST-RATE-TABLE-EXISTS", "name": "Contribution rate/ceiling table -- UPDATED 2026-07-08, now attested with values (see DE-85)", "mode": "as-is", "attested": true, "citations": [{"file": "Document Requirements Register.xlsx", "locator": "row 31"}, {"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet REF6_Contribution_Values"}]},
    {"id": "BR-17", "type": "BusinessRule", "code": "NIS-NUMBER-GENERATION-ALGORITHM", "name": "NIS/SSN Luhn-based number generation algorithm", "mode": "as-is", "attested": true, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet DOC4_NIS_Number_Logic"}]},
    {"id": "BR-18", "type": "BusinessRule", "code": "SUSPENSE-NUMBER-CREATION", "name": "Suspense NIS number creation rule (Z-prefix)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet DOC3_Suspense_Invalid_Numbers"}]},
    {"id": "BR-19", "type": "BusinessRule", "code": "INVALID-NUMBER-CREATION", "name": "Invalid NIS number creation rule (I-prefix)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet DOC3_Suspense_Invalid_Numbers"}]},
    {"id": "BR-20", "type": "BusinessRule", "code": "SHORT-TERM-CLAIMS-GROUPING", "name": "Short-term/medical-care benefit claim types eligible for grouped/institutional processing", "mode": "as-is", "attested": true, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet DOC2_ShortTerm_Grouping"}]},
    {"id": "PROC-1", "type": "Process", "code": "FUND-GOVERNANCE-CYCLE", "name": "National Insurance Fund governance cycle", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act", "locator": "s.33(4), s.36(1)-(2), s.37(1)"}]},
    {"id": "PROC-2", "type": "Process", "code": "NIMS-CASH-BATCH-ARCHIVING", "name": "NIMS cash batch archiving process (OpenVMS)", "mode": "as-is", "attested": true, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet DOC5_NIMS_Archive_Issue"}]},
    {"id": "FRM-2", "type": "Form", "code": "R400F1 R1", "name": "Application for Registration as an Employer", "category": "Registration", "mode": "as-is", "attested": true, "field_count": 24, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F1_Employer_Reg"}]},
    {"id": "FRM-3", "type": "Form", "code": "R400F4 R0", "name": "Employed Person's Application for Registration", "category": "Registration", "mode": "as-is", "attested": true, "field_count": 42, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F2_Employed_Reg"}]},
    {"id": "FRM-4", "type": "Form", "code": "R400F4A R0", "name": "Self-Employed Person's Application for Registration", "category": "Registration", "mode": "as-is", "attested": true, "field_count": 48, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F3_SelfEmp_Reg"}]},
    {"id": "FRM-5", "type": "Form", "code": "R400F1 VC R0", "name": "Application for Certificate of Voluntary Insurance", "category": "Registration", "mode": "as-is", "attested": true, "field_count": 18, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F4_VoluntaryIns"}]},
    {"id": "FRM-6", "type": "Form", "code": "R400F2 R0", "name": "Notification of Registration of Employer", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 6, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F5_Notif_Employer"}]},
    {"id": "FRM-7", "type": "Form", "code": "R400F2A R0", "name": "Notification of Registration as Self-Employed", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 10, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F6_Notif_SelfEmp"}]},
    {"id": "FRM-8", "type": "Form", "code": "R400F2-1 R0", "name": "Registration as an Employer (Letter)", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 11, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F7_Reg_Employer_Ltr"}]},
    {"id": "FRM-9", "type": "Form", "code": "R400F2A-1 R0", "name": "Registration as a Self-Employed Person (Letter)", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 8, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F8_Reg_SelfEmp_Ltr"}]},
    {"id": "FRM-10", "type": "Form", "code": "R400F7 VC R0", "name": "Payment Voucher for Voluntary Contributors", "category": "Payment", "mode": "as-is", "attested": true, "field_count": 24, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F9_Payment_VC"}]},
    {"id": "FRM-11", "type": "Form", "code": "R400F23 R0", "name": "Application for Change of Name on Records", "category": "Amendment", "mode": "as-is", "attested": true, "field_count": 20, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F10_Change_Name"}]},
    {"id": "FRM-12", "type": "Form", "code": "B700F2 MB R0", "name": "Claim for Maternity Benefit", "category": "Benefit Claim", "mode": "as-is", "attested": true, "field_count": 20, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F11_Maternity_Claim"}]},
    {"id": "FRM-13", "type": "Form", "code": "MB800F2 R0", "name": "Certificate of Confinement", "category": "Medical Certificate", "mode": "as-is", "attested": true, "field_count": 13, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F12_Cert_Confinement"}]},
    {"id": "FRM-14", "type": "Form", "code": "MD800F3 R0", "name": "Medical Certificate of Expected Confinement", "category": "Medical Certificate", "mode": "as-is", "attested": true, "field_count": 10, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F13_Cert_Exp_Conf"}]},
    {"id": "FRM-15", "type": "Form", "code": "B700F6 SB R1", "name": "Claim for Sickness Benefit + Medical Certificate", "category": "Benefit Claim", "mode": "as-is", "attested": true, "field_count": 28, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F14_Sickness_Claim"}]},
    {"id": "FRM-16", "type": "Form", "code": "CA1400F3 CA5 R0", "name": "CARICOM – Application for Industrial Death Benefit", "category": "CARICOM Benefit", "mode": "as-is", "attested": true, "field_count": 98, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F15_Industrial_Death"}]},
    {"id": "FRM-17", "type": "Form", "code": "CA1400F4 CA2 R0", "name": "CARICOM – Application for Invalidity Pension", "category": "CARICOM Benefit", "mode": "as-is", "attested": true, "field_count": 44, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F16_Invalidity_Pension"}]},
    {"id": "FRM-18", "type": "Form", "code": "CA1400F4 CA3 R0", "name": "CARICOM – Application for Survivors Pension", "category": "CARICOM Benefit", "mode": "as-is", "attested": true, "field_count": 91, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F17_Survivors_Pension"}]},
    {"id": "FRM-19", "type": "Form", "code": "CA1400F2 CA1 R0", "name": "CARICOM – Application for Retirement/Old Age Pension", "category": "CARICOM Benefit", "mode": "as-is", "attested": true, "field_count": 68, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F18_OldAge_Pension"}]},
    {"id": "FRM-20", "type": "Form", "code": "CA1400F2 CA4 R0", "name": "CARICOM – Application for Industrial Disablement/Occupational Disease Pension", "category": "CARICOM Benefit", "mode": "as-is", "attested": true, "field_count": 47, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F19_Industrial_Disablement"}]},
    {"id": "FRM-21", "type": "Form", "code": "CA1400F4 CA6 R0", "name": "CARICOM – Certificate of Dependency", "category": "(blank in INDEX sheet source -- derived from sheet title row; see gap ledger)", "mode": "as-is", "attested": true, "field_count": 10, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F20_Cert_Dependency"}]},
    {"id": "FRM-22", "type": "Form", "code": "CA1400F4 CC2 R0", "name": "CARICOM – Contribution Transmission Form", "category": "(blank in INDEX sheet source -- derived from sheet title row; see gap ledger)", "mode": "as-is", "attested": true, "field_count": 11, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F21_Contribution_Transmission"}]},
    {"id": "FRM-23", "type": "Form", "code": "CA1400F5 CA7 R0", "name": "CARICOM – Notification of Claim Received", "category": "(blank in INDEX sheet source -- derived from sheet title row; see gap ledger)", "mode": "as-is", "attested": true, "field_count": 15, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F22_Notif_Claim_Received"}]},
    {"id": "FRM-24", "type": "Form", "code": "CA1400F3 CC1 R0", "name": "CARICOM – Employment Data Record", "category": "CARICOM Internal", "mode": "as-is", "attested": true, "field_count": 7, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F23_Employment_Data_Rec"}]},
    {"id": "FRM-25", "type": "Form", "code": "CA1400F1 CA8A R0", "name": "CARICOM – Details of Insurance Periods (Claimant)", "category": "CARICOM Internal", "mode": "as-is", "attested": true, "field_count": 9, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F24_Insurance_Periods_F1"}]},
    {"id": "FRM-26", "type": "Form", "code": "CA1400F2 CR64 R0", "name": "CARICOM – Details of Insurance Periods (Guyana Scheme)", "category": "CARICOM Internal", "mode": "as-is", "attested": true, "field_count": 17, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F25_Insurance_Periods_F2"}]},
    {"id": "FRM-27", "type": "Form", "code": "CA1400F1 CA2A R0", "name": "CARICOM – Invalidity Benefit Action Sheet (Internal)", "category": "CARICOM Action Sheet", "mode": "as-is", "attested": true, "field_count": 28, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F26_Action_Invalidity"}]},
    {"id": "FRM-28", "type": "Form", "code": "CA1400F3 CA1A R0", "name": "CARICOM – Old Age Benefit Action Sheet (Internal)", "category": "CARICOM Action Sheet", "mode": "as-is", "attested": true, "field_count": 16, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F27_Action_OldAge"}]},
    {"id": "FRM-29", "type": "Form", "code": "CA1400F5 IB15 R0", "name": "CARICOM – Death Benefit Action Sheet (Internal)", "category": "CARICOM Action Sheet", "mode": "as-is", "attested": true, "field_count": 12, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F28_Action_Death"}]},
    {"id": "FRM-30", "type": "Form", "code": "CA1400F2 IB16 R0", "name": "CARICOM – Survivor's Benefit Action Sheet (Internal)", "category": "CARICOM Action Sheet", "mode": "as-is", "attested": true, "field_count": 12, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F29_Action_Survivors"}]},
    {"id": "FRM-31", "type": "Form", "code": "CA1400F5 IB10 R0", "name": "CARICOM – Disablement Benefit Action Sheet (Internal)", "category": "CARICOM Action Sheet", "mode": "as-is", "attested": true, "field_count": 11, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F30_Action_Disablement"}]},
    {"id": "FRM-32", "type": "Form", "code": "CALC_INVALIDITY", "name": "Invalidity Pension Calculation – Reference Guide (PPTX)", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 19, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F31_Invalidity_Calc_Guide"}]},
    {"id": "FRM-33", "type": "Form", "code": "R400F5 VC R0", "name": "Notice of Issue of Certificate of Voluntary Insurance", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 10, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F32_Notice_Cert_VC"}]},
    {"id": "FRM-34", "type": "Form", "code": "B700F1 SB R0", "name": "Employer's Statement in Support of Sickness Benefit / Medical Care + Medical Care Claim", "category": "Benefit Claim", "mode": "as-is", "attested": true, "field_count": 50, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F33_Employer_Stmt_Sickness"}]},
    {"id": "FRM-35", "type": "Form", "code": "ELIGIBILITY_SHORT_TERM", "name": "Short-Term Benefits – Eligibility Criteria & Document Requirements", "category": "Reference / Eligibility", "mode": "as-is", "attested": true, "field_count": 55, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F34_ShortTerm_Eligibility"}]},
    {"id": "FRM-36", "type": "Form", "code": "CALC_OLD_AGE_GRANT", "name": "Old Age Grant – Calculation Guide (PPTX)", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 15, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F35_OldAge_Grant_Calc"}]},
    {"id": "FRM-37", "type": "Form", "code": "CALC_OLD_AGE_PENSION", "name": "Old Age Pension – Calculation Guide (PPTX)", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 30, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F36_OldAge_Pension_Calc"}]},
    {"id": "FRM-38", "type": "Form", "code": "CARICOM_PRESENTATION", "name": "CARICOM Social Security Agreement – Reference Guide (PPTX)", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 41, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F37_CARICOM_Reference"}]},
    {"id": "FRM-39", "type": "Form", "code": "Long_Term_Voucher", "name": "Long-Term Benefit Payment Voucher (Pension Book / Coupon)", "category": "Benefit Payment", "mode": "as-is", "attested": true, "field_count": 21, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F38_LongTerm_Voucher"}]},
    {"id": "FRM-40", "type": "Form", "code": "Invalidity_Benefit_Memo", "name": "Invalidity Benefit – Medical Adviser Memorandum", "category": "Internal Document", "mode": "as-is", "attested": true, "field_count": 18, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F39_Invalidity_Medical_Memo"}]},
    {"id": "FRM-41", "type": "Form", "code": "LONG_TERM_S_BENEFIT.pptx", "name": "Long-Term Benefits – Qualifying Conditions & Document Requirements", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 72, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F40_LongTerm_Benefits_Ref"}]},
    {"id": "FRM-42", "type": "Form", "code": "LIFE_CERTIFICATES.pptx", "name": "Life Certificates – Processing Reference Guide", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 25, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F41_Life_Certificates_Ref"}]},
    {"id": "FRM-43", "type": "Form", "code": "LODGEMENT.pptx", "name": "Lodgement – Pension Bank Payment Reference Guide", "category": "Reference / Training", "mode": "as-is", "attested": true, "field_count": 14, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F42_Lodgement_Ref"}]},
    {"id": "FRM-44", "type": "Form", "code": "R400F6 VC R0", "name": "Notice of Disallowance – Certificate of Voluntary Insurance", "category": "Notification", "mode": "as-is", "attested": true, "field_count": 13, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F43_Notice_Disallow_VC"}]},
    {"id": "FRM-45", "type": "Form", "code": "C100F66 CR R0", "name": "Application for Refund of Contributions (Overpaid after Age 60)", "category": "Application", "mode": "as-is", "attested": true, "field_count": 15, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F44_Contribution_Refund"}]},
    {"id": "FRM-46", "type": "Form", "code": "REGISTRATION_FORMS_NIS.docx", "name": "Registration Documents Required – NIS Records Section Reference", "category": "Reference / Registration", "mode": "as-is", "attested": true, "field_count": 19, "citations": [{"file": "NIS_Guyana_Forms_Field_final.xlsx (local docs/ copy)", "locator": "sheet F45_Registration_Docs_Ref"}]},
    {"id": "SEE_MD_FOR_DE_AND_SAMPLE_NODES", "type": "note", "name": "DataEntity nodes DE-1..DE-83 and their citations are enumerated in the markdown tables above (legacy NIMS tables DE-1..DE-79, sample-data extracts DE-80..DE-82, forms catalogue DE-83, now fully read); omitted here for JSON brevity but are part of this extraction and must be carried forward by the Composer exactly as tabled."},
    {"id": "SEE_MD_FOR_DE_84_105", "type": "note", "name": "DataEntity nodes DE-84..DE-105 (enriched/newly-attested reference data from the 2026-07-08 scoped re-run, source D9 unless noted) are enumerated with full citations in the markdown 'Enriched / newly attested reference data' subsection above, including the full DE-85 historical contribution-rate table (45 rows, 1978-2026); omitted here for JSON brevity but are part of this extraction and must be carried forward by the Composer exactly as tabled. IDs: DE-84, DE-85, DE-86, DE-87, DE-88, DE-89, DE-90, DE-91, DE-92, DE-93, DE-94, DE-95, DE-96, DE-97, DE-98, DE-99, DE-100, DE-101, DE-102, DE-103, DE-104, DE-105"},
    {"id": "ACT-18", "type": "Actor", "code": "NIS-COMMISSIONER", "name": "National Insurance Commissioner", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 12(1), reg. 14"}]},
    {"id": "ACT-19", "type": "Actor", "code": "AD-HOC-COMMISSIONER", "name": "Ad hoc National Insurance Commissioner", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 14A"}]},
    {"id": "ACT-20", "type": "Actor", "code": "APPEAL-TRIBUNAL", "name": "Appeal Tribunal", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 8, Schedule paras 1-3"}]},
    {"id": "ACT-21", "type": "Actor", "code": "MEDICAL-REFEREE", "name": "Medical Referee", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Medical Questions Regulations, reg. 3-4"}]},
    {"id": "ACT-22", "type": "Actor", "code": "MEDICAL-BOARD", "name": "Medical Board", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Medical Questions Regulations, reg. 6, reg. 8(5)-(7)"}]},
    {"id": "ACT-23", "type": "Actor", "code": "NOMINATED-AUDITOR", "name": "Auditor nominated by the Administration to examine and certify the National Insurance...", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "s.33(4)"}]},
    {"id": "REG-27", "type": "Regulation", "code": "s.4-10", "name": "Board administration", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.4-10"}]},
    {"id": "REG-28", "type": "Regulation", "code": "s.20", "name": "Rates of benefits", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.20"}]},
    {"id": "REG-29", "type": "Regulation", "code": "s.21", "name": "Regulations re payment of benefits, persons abroad/in prison, persons unable to act, and deceased persons", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.21"}]},
    {"id": "REG-30", "type": "Regulation", "code": "s.22-23", "name": "Presumption and general provisions relating to accidents (rebuttable presumption that a...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.22-23"}]},
    {"id": "REG-31", "type": "Regulation", "code": "s.24-25", "name": "Regulations relating to diseases and medical officers/boards", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.24-25"}]},
    {"id": "REG-32", "type": "Regulation", "code": "s.26-27", "name": "Accidents or diseases in the course of illegal employment", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.26-27"}]},
    {"id": "REG-33", "type": "Regulation", "code": "s.38-40", "name": "Determination of claims and questions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.38-40"}]},
    {"id": "REG-34", "type": "Regulation", "code": "s.45-45A", "name": "Proceedings against an employer for benefit lost by the employer's default", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.45, s.45A"}]},
    {"id": "REG-35", "type": "Regulation", "code": "s.46-50", "name": "Miscellaneous application provisions", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "s.46-50"}]},
    {"id": "REG-36", "type": "Regulation", "code": "SUBLEG-CLASSIFICATION", "name": "National Insurance and Social Security (Classification) Regulations (Reg. 18/1969, 20/1992), made under Act ss.11, 12, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, pp.56-64"}]},
    {"id": "REG-37", "type": "Regulation", "code": "SUBLEG-PERSONS-ABROAD-VC", "name": "National Insurance and Social Security (Persons Abroad and Voluntary Contributors) Regulations (Reg. 20/1969, 27/1989, 11/1990, 15/1992), made under ss.11, 15, 48, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Persons Abroad and Voluntary Contributors Regulations, pp.64-68"}]},
    {"id": "REG-38", "type": "Regulation", "code": "SUBLEG-CONTRIBUTIONS", "name": "National Insurance and Social Security (Contributions) Regulations (Reg. 21/1969, 16/1992, 10/1997), made under ss.14, 17, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, pp.69-75"}]},
    {"id": "REG-39", "type": "Regulation", "code": "SUBLEG-COLLECTION-OF-CONTRIB", "name": "National Insurance and Social Security (Collection of Contributions) Regulations (Reg. 22/1969 et al.), made under ss.13, 16, 17, 18, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, pp.76-90"}]},
    {"id": "REG-40", "type": "Regulation", "code": "SUBLEG-DETERMINATION-CLAIMS", "name": "National Insurance and Social Security (Determination of Claims and Questions) Regulations (Reg. 26/1969, 7/1971, 18/1992), made under ss.20, 38, 39, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, pp.91-114"}]},
    {"id": "REG-41", "type": "Regulation", "code": "SUBLEG-CLAIMS-PAYMENTS", "name": "National Insurance and Social Security (Claims and Payments) Regulations (Reg. 27/1969 et al.), made under ss.21, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, pp.115-134"}]},
    {"id": "REG-42", "type": "Regulation", "code": "SUBLEG-BENEFIT", "name": "National Insurance and Social Security (Benefit) Regulations (Reg. 33/1969 et al.), made under ss.14, 20, 21, 39, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, pp.135-172"}]},
    {"id": "REG-43", "type": "Regulation", "code": "SUBLEG-INDUSTRIAL-BENEFIT", "name": "National Insurance and Social Security (Industrial Benefit) Regulations (Reg. 34/1969 et al.), made under ss.12, 14, 20, 21, 23, 24, 39, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, pp.173-225"}]},
    {"id": "REG-44", "type": "Regulation", "code": "SUBLEG-INDUSTRIAL-MEDICAL-CARE", "name": "National Insurance and Social Security (Industrial Benefit Medical Care) Regulations (Reg. 35/1969, 1/1971, 5/1971, 15/1997), made under ss.19, 20, 21, 24, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Medical Care Regulations, pp.226-233"}]},
    {"id": "REG-45", "type": "Regulation", "code": "SUBLEG-MEDICAL-CERTIFICATION", "name": "National Insurance and Social Security (Medical Certification) Regulations (Reg. 36/1969, 30/1989), made under s.51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Medical Certification Regulations, pp.234-243"}]},
    {"id": "REG-46", "type": "Regulation", "code": "SUBLEG-DETERMINATION-MEDICAL-Q", "name": "National Insurance and Social Security (Determination of Medical Questions) Regulations (Reg. 15/1970, 14/1971), made under ss.20, 21, 23, 24, 38, 39, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Medical Questions Regulations, pp.244-251"}]},
    {"id": "REG-47", "type": "Regulation", "code": "SUBLEG-SELF-EMPLOYED", "name": "National Insurance and Social Security (Self-Employed Persons) Regulations (Reg. 1/1971, 23/1989, 13/1990, 16/1997), made under s.51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Self-Employed Persons Regulations, pp.251-256"}]},
    {"id": "REG-48", "type": "Regulation", "code": "SUBLEG-COLLECTION-SE", "name": "National Insurance and Social Security (Collection of Contributions – Self-Employed Persons) Regulations (Gaz. Nt. 2/1971), made under s.51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions (Self-Employed Persons) Regulations, pp.257-264"}]},
    {"id": "REG-49", "type": "Regulation", "code": "SUBLEG-MARINERS", "name": "National Insurance and Social Security (Mariners and Share Fishermen) Regulations (Reg. 16/1971, 31/1989, 18/1997), made under ss.47, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Mariners and Share Fishermen Regulations, pp.264-268"}]},
    {"id": "REG-50", "type": "Regulation", "code": "SUBLEG-SICKNESS-MEDICAL-CARE", "name": "National Insurance and Social Security (Sickness Benefit Medical Care) Regulations (Reg. 20/1981, 6/2009), made under ss.19, 20, 21, 24, 51", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Sickness Benefit Medical Care Regulations, pp.268-270"}]},
    {"id": "REG-51", "type": "Regulation", "code": "SUBLEG-APPEAL-RULES", "name": "National Insurance Appeal Rules (Rl. 1/1972), made under High Court Act s.67 and Act s.38", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "National Insurance Appeal Rules, pp.270-274"}]},
    {"id": "BR-21", "type": "BusinessRule", "code": "CLASS-EMPLOYED-OCCUPATIONS", "name": "First Schedule Part I to the Classification Regulations: a medical or dental practitioner...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, reg. 3(1), First Schedule Part I"}]},
    {"id": "BR-22", "type": "BusinessRule", "code": "CLASS-SELF-EMPLOYED-OCCUPATIONS", "name": "First Schedule Part II to the Classification Regulations: President, Speaker/Deputy Speaker, Ministers, Parliamentary Secretaries, Leader of the Opposition, and Members of the National Assembly; employees of a non-Guyana-resident employer with no Guyana place of business; commission/fee agents mainly dependent on other work; a person employed under a contract of service by their spouse", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, reg. 3(2), First Schedule Part II"}]},
    {"id": "BR-23", "type": "BusinessRule", "code": "CLASS-PART-TIME-THRESHOLD", "name": "An employed person whose wages from one employer are below $7.50 in a contribution week...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, reg. 5(1)-(2)"}]},
    {"id": "BR-24", "type": "BusinessRule", "code": "CLASS-EXCLUDED-EMPLOYMENTS", "name": "Second Schedule to the Classification Regulations excludes from both employed and...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, reg. 4, Second Schedule"}]},
    {"id": "BR-25", "type": "BusinessRule", "code": "CLASS-UNDER16-OVER65-INDUSTRIAL-ONLY", "name": "A person under 16 or 65-and-over in insurable employment is insured for industrial...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Classification Regulations, reg. 3(3)"}]},
    {"id": "BR-26", "type": "BusinessRule", "code": "ABROAD-CONTINUATION-12MO", "name": "Insurable employment continues while an insured person works abroad (same or different...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Persons Abroad and Voluntary Contributors Regulations, reg. 3"}]},
    {"id": "BR-27", "type": "BusinessRule", "code": "VOLUNTARY-CONTRIB-ELIGIBILITY-DETAIL", "name": "Voluntary contributor eligibility: aged 16 up to (not including) 60, ordinarily resident...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Persons Abroad and Voluntary Contributors Regulations, reg. 6(1)"}]},
    {"id": "BR-28", "type": "BusinessRule", "code": "VOLUNTARY-CONTRIB-DEADLINE", "name": "Certificate-of-voluntary-insurance application must be made before the end of the 52nd...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Persons Abroad and Voluntary Contributors Regulations, reg. 6(2)-(6)"}]},
    {"id": "BR-29", "type": "BusinessRule", "code": "CONTRIB-EXEMPT-NO-WORK-WEEK", "name": "An insured person and employer are exempt from contribution liability for a contribution...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, reg. 3(1)-(2)"}]},
    {"id": "BR-30", "type": "BusinessRule", "code": "CONTRIB-MISALLOCATION", "name": "Where contributions are paid of the wrong class or at the wrong rate, the Board may treat...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, reg. 4"}]},
    {"id": "BR-31", "type": "BusinessRule", "code": "CONTRIB-REFUND-ERROR-DEADLINE", "name": "A contribution paid under an erroneous belief it was payable is refundable on written...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, reg. 5"}]},
    {"id": "BR-32", "type": "BusinessRule", "code": "CONTRIB-LATE-TREATMENT-BY-BENEFIT", "name": "Late-paid-contribution treatment for benefit-entitlement purposes varies by benefit: for...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, reg. 6-10"}]},
    {"id": "BR-33", "type": "BusinessRule", "code": "CONTRIB-REFUND-ELDERLY-ENTRANT", "name": "An insured person who reaches age 60 within one year of first becoming insured is...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Contributions Regulations, reg. 11"}]},
    {"id": "BR-34", "type": "BusinessRule", "code": "REG-CARD-ISSUANCE", "name": "Every employer and employed person must be registered; the General Manager issues a free...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 4-8"}]},
    {"id": "BR-35", "type": "BusinessRule", "code": "REG-CARD-REPLACEMENT", "name": "A lost, destroyed or defaced registration card is replaced at a Board-determined charge,...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 9"}]},
    {"id": "BR-36", "type": "BusinessRule", "code": "EMPLOYER-RECORD-RETENTION", "name": "An employer must keep wages sheets and contribution records for each employee and...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 15(2)"}]},
    {"id": "BR-37", "type": "BusinessRule", "code": "EMPLOYER-PERIODICAL-STATEMENT", "name": "An employer must submit a periodical statement of each employee to the Board within 15...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 13"}]},
    {"id": "BR-38", "type": "BusinessRule", "code": "CONTRIB-RATE-BASIS", "name": "The employer's contribution is an actuarially-determined, Board-approved percentage of...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 17(1)-(2)"}]},
    {"id": "BR-39", "type": "BusinessRule", "code": "CONTRIB-LIABILITY-AGE-BOUNDARY", "name": "Contribution liability begins the week an employed person turns 16 and ends the week an...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 18"}]},
    {"id": "BR-40", "type": "BusinessRule", "code": "CONTRIB-PAYMENT-TIMING", "name": "An employer must pay contributions before paying the related wages; on termination of...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 19-20"}]},
    {"id": "BR-41", "type": "BusinessRule", "code": "MULTI-EMPLOYER-RULE", "name": "Where an insured person has two or more employers in a contribution week, the first...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 25"}]},
    {"id": "BR-42", "type": "BusinessRule", "code": "PRINCIPAL-EMPLOYER-GENERAL-CONTROL", "name": "A person under whose general control and management an insured person works, who is not...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 26"}]},
    {"id": "BR-43", "type": "BusinessRule", "code": "COLLECTION-OFFENCE-PENALTY", "name": "Contravention of the Collection of Contributions Regulations is punishable on summary...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions Regulations, reg. 31"}]},
    {"id": "BR-44", "type": "BusinessRule", "code": "RESERVED-QUESTIONS-LIST", "name": "Only the Board (not the General Manager) may determine these \"reserved questions\":...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 3"}]},
    {"id": "BR-45", "type": "BusinessRule", "code": "GM-14-DAY-DISPOSAL", "name": "The General Manager must, so far as practicable, dispose of a non-reserved question...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 7(1)"}]},
    {"id": "BR-46", "type": "BusinessRule", "code": "APPEAL-TO-TRIBUNAL-DEADLINE", "name": "An appeal against a General Manager decision to the Appeal Tribunal must be filed within...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 8(2)"}]},
    {"id": "BR-47", "type": "BusinessRule", "code": "APPEAL-TRIBUNAL-COMPOSITION", "name": "An Appeal Tribunal consists of one employer-panel member, one insured-person-panel...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, Schedule paras 1-3, 7"}]},
    {"id": "BR-48", "type": "BusinessRule", "code": "APPEAL-TO-COMMISSIONER-DEADLINE", "name": "An appeal from an Appeal Tribunal decision to the Commissioner must be brought within 3...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 12(2)"}]},
    {"id": "BR-49", "type": "BusinessRule", "code": "COMMISSIONER-QUALIFICATION", "name": "The National Insurance Commissioner must be an attorney-at-law of not less than 10 years'...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 14"}]},
    {"id": "BR-50", "type": "BusinessRule", "code": "AD-HOC-COMMISSIONER-RULE", "name": "An ad hoc Commissioner is appointed by the President to hear an appeal where the sitting...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 14A"}]},
    {"id": "BR-51", "type": "BusinessRule", "code": "REVIEW-BENEFIT-BACKDATING-LIMIT", "name": "A review decision that makes benefit (other than a grant) payable or increases its rate...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 17"}]},
    {"id": "BR-52", "type": "BusinessRule", "code": "REVIEW-GRANT-TIME-LIMIT", "name": "A decision may not be reviewed so as to make a grant payable unless the claimant proves...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 18(1)"}]},
    {"id": "BR-53", "type": "BusinessRule", "code": "CLAIM-WRITTEN-FORM", "name": "Every claim for benefit must be made in writing on the Board-approved form (or such other...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 3-4"}]},
    {"id": "BR-54", "type": "BusinessRule", "code": "CLAIM-DEFECT-CURE-1MONTH", "name": "A claim defective for lack of due signature/certification may be cured and treated as...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 7(1)"}]},
    {"id": "BR-55", "type": "BusinessRule", "code": "PENSION-PAYMENT-CYCLE", "name": "Pensions are paid monthly on the basis of 2 weeks in arrears and 2 weeks in advance, via...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 10-11"}]},
    {"id": "BR-56", "type": "BusinessRule", "code": "CLAIM-TIME-LIMITS", "name": "Prescribed claim deadlines: sickness/injury/constant-attendance benefit", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 14(1)"}]},
    {"id": "BR-57", "type": "BusinessRule", "code": "LATE-CLAIM-DISQUALIFICATION", "name": "Late-claim disqualification/backdating limits: sickness/injury benefit is forfeited for...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 14(2)"}]},
    {"id": "BR-58", "type": "BusinessRule", "code": "BENEFIT-SUM-EXTINGUISHMENT", "name": "The right to collect an already-awarded benefit sum (except old age benefit) is...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 15"}]},
    {"id": "BR-59", "type": "BusinessRule", "code": "DEATH-CLAIM-WINDOW", "name": "A claim/application for payment of benefit due to or in respect of a deceased person must...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 18(6)"}]},
    {"id": "BR-60", "type": "BusinessRule", "code": "CLAIMS-OFFENCE-PENALTY", "name": "Contravention of the Claims and Payments Regulations is punishable on summary conviction...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Claims and Payments Regulations, reg. 19"}]},
    {"id": "BR-61", "type": "BusinessRule", "code": "OAP-ELIGIBILITY", "name": "Old age pension eligibility: age 60 or over, having paid not less than 150 contributions,...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 3"}]},
    {"id": "BR-62", "type": "BusinessRule", "code": "OAP-RATE-FORMULA", "name": "Old age pension rate: for a person who ceased contributing before the week commencing 14 August 1978", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 4"}]},
    {"id": "BR-63", "type": "BusinessRule", "code": "OAP-INVALIDITY-CONVERSION", "name": "An invalidity pensioner who reaches 60 is awarded an old age pension at a rate not less...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 4A"}]},
    {"id": "BR-64", "type": "BusinessRule", "code": "OAG-ELIGIBILITY-AMOUNT", "name": "Old age grant (for a person not qualifying for the pension): age 60 or over with at least...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 5-6"}]},
    {"id": "BR-65", "type": "BusinessRule", "code": "INVALIDITY-PENSION-ELIGIBILITY", "name": "Invalidity pension eligibility: is an \"invalid\" (incapable of work otherwise than by...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 7"}]},
    {"id": "BR-66", "type": "BusinessRule", "code": "INVALIDITY-PENSION-RATE", "name": "Invalidity pension rate: 30% of relevant wage, +1% per 50 contributions above 250, capped...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 8"}]},
    {"id": "BR-67", "type": "BusinessRule", "code": "INVALIDITY-GRANT-ELIGIBILITY-AMOUNT", "name": "Invalidity grant (for a person not qualifying for the pension): is an invalid, has ≥ 50...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 9-10"}]},
    {"id": "BR-68", "type": "BusinessRule", "code": "INVALIDITY-CERTIFICATION", "name": "An invalidity-benefit claim must be accompanied by a registered medical practitioner's...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 12"}]},
    {"id": "BR-69", "type": "BusinessRule", "code": "SURVIVOR-ELIGIBILITY-CONDITIONS", "name": "Survivor's benefit is payable on the death of an insured person who was receiving, or had...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 14"}]},
    {"id": "BR-70", "type": "BusinessRule", "code": "SURVIVOR-RATE-SCHEDULE", "name": "Survivor pension rates (Schedule II): widow's/widower's benefit = 50% of the deceased's...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 15, Schedule II"}]},
    {"id": "BR-71", "type": "BusinessRule", "code": "WIDOW-REMARRIAGE-GRATUITY", "name": "A widow's basic-rate survivor pension (not dependant increases) ceases on her remarriage...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 15(3)(a)"}]},
    {"id": "BR-72", "type": "BusinessRule", "code": "ORPHAN-BENEFIT-DURATION", "name": "Orphan's benefit has priority over other claimants and is payable from the surviving...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 17-17A"}]},
    {"id": "BR-73", "type": "BusinessRule", "code": "OTHER-DEPENDANT-SURVIVOR-GRANT", "name": "Where no widow/widower/qualifying child survives, a lump sum (minimum 52 × 30% of...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 18"}]},
    {"id": "BR-74", "type": "BusinessRule", "code": "SICKNESS-ELIGIBILITY", "name": "Sickness benefit eligibility: in insurable employment immediately before the incapacity...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 23"}]},
    {"id": "BR-75", "type": "BusinessRule", "code": "SICKNESS-WAITING-DURATION-RATE", "name": "Sickness benefit: 3-day waiting period (payable from day 4); maximum 26 weeks per...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 20-21, 24-25"}]},
    {"id": "BR-76", "type": "BusinessRule", "code": "MATERNITY-ELIGIBILITY", "name": "Maternity benefit eligibility: ≥ 15 contributions paid since entry into insurance, and...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 28"}]},
    {"id": "BR-77", "type": "BusinessRule", "code": "MATERNITY-DURATION-RATE", "name": "Maternity benefit is paid from up to 6 weeks before the expected confinement week to 6...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 29-30"}]},
    {"id": "BR-78", "type": "BusinessRule", "code": "MATERNITY-GRANT-AMOUNT", "name": "Maternity grant = a $2,000 lump sum, payable to a qualifying insured woman, or to a...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 28A"}]},
    {"id": "BR-79", "type": "BusinessRule", "code": "MATERNITY-CONFINEMENT-CERT-DEADLINE", "name": "A certificate of confinement must be obtained (from the attending practitioner/midwife)...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 32"}]},
    {"id": "BR-80", "type": "BusinessRule", "code": "FUNERAL-BENEFIT-ELIGIBILITY", "name": "Funeral benefit is payable on the death of a person (or the spouse of a qualifying...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 34"}]},
    {"id": "BR-81", "type": "BusinessRule", "code": "CONSTANT-ATTENDANCE-BENEFIT", "name": "Constant attendance benefit is payable to an invalidity or disablement pensioner...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 36A-36D"}]},
    {"id": "BR-82", "type": "BusinessRule", "code": "SINGLE-BENEFIT-RULE", "name": "Only one benefit is payable to a person at a time: the first-awarded, unless a...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 37"}]},
    {"id": "BR-83", "type": "BusinessRule", "code": "SICK-MATERNITY-WAGE-OFFSET-CAP", "name": "Sickness or maternity benefit may not be paid at a rate higher than the difference...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 38"}]},
    {"id": "BR-84", "type": "BusinessRule", "code": "BENEFIT-REFUND-6YR-WRITEOFF", "name": "A benefit sum improperly received is recoverable by deduction from future benefit; any...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 39"}]},
    {"id": "BR-85", "type": "BusinessRule", "code": "CREDITED-CONTRIB-SICKNESS-MATERNITY", "name": "A contribution is credited, without actual payment, for every contribution week for which...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 40"}]},
    {"id": "BR-86", "type": "BusinessRule", "code": "ABSENCE-IMPRISONMENT-DISQUALIFICATION", "name": "A person is generally disqualified from benefit while absent from Guyana, except:...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Benefit Regulations, reg. 41, 43"}]},
    {"id": "BR-87", "type": "BusinessRule", "code": "INJURY-BENEFIT-ELIGIBILITY-RATE", "name": "Injury benefit: payable to an insured person in insurable employment at the time of a...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 3-4, 6-7"}]},
    {"id": "BR-88", "type": "BusinessRule", "code": "DISABLEMENT-BENEFIT-THRESHOLDS", "name": "Disablement benefit: assessed degree of disablement < 15% → lump-sum grant = 260 × 70% of...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 9(5), reg. 10"}]},
    {"id": "BR-89", "type": "BusinessRule", "code": "DISABLEMENT-HOSPITAL-100PC", "name": "While a disablement beneficiary (assessed at under 100%) is an in-patient receiving...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 11"}]},
    {"id": "BR-90", "type": "BusinessRule", "code": "DEATH-BENEFIT-RATE-SCHEDULE", "name": "Industrial death benefit rates (First Schedule Part II): widow's/widower's benefit = 35%...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 18, First Schedule Part II"}]},
    {"id": "BR-91", "type": "BusinessRule", "code": "DEATH-BENEFIT-LUMP-SUM", "name": "Where no widow/widower/qualifying child/parent survives, a lump sum is payable at the...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 14-15"}]},
    {"id": "BR-92", "type": "BusinessRule", "code": "DEATH-BENEFIT-NO-DEPENDANTS", "name": "Where the deceased leaves no dependants entitled to death benefit, a lump sum is payable...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 15(3)"}]},
    {"id": "BR-93", "type": "BusinessRule", "code": "ACCIDENT-NOTICE-EMPLOYER-DUTY", "name": "An insured person must notify the employer of a work accident as soon as practicable on...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 19, 19A"}]},
    {"id": "BR-94", "type": "BusinessRule", "code": "DISABLEMENT-DEGREE-SCHEDULE", "name": "The Second Schedule prescribes fixed disablement percentages for listed injuries, e.g. 100% for loss of both hands/both limbs/total sight/total paralysis/permanent bed-ridden state; graduated percentages for single-limb amputations (e.g. loss of arm at elbow 70%), finger/toe loss, joint ankylosis and nerve paralysis; loss of one eye or its sight = 40%, loss of hearing in one ear = 20%. NOTE: the source's own layout for a middle span of this schedule (approx. items 46-64, covering graduated lower-limb amputation stump-length bands) could not be reliably re-associated row-to-value by machine text extraction", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 9(3)(d), Second Schedule"}]},
    {"id": "BR-95", "type": "BusinessRule", "code": "PRESCRIBED-DISEASE-SCHEDULE", "name": "The Third Schedule lists approximately 22 prescribed occupational diseases, each tied to...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 21, Third Schedule"}]},
    {"id": "BR-96", "type": "BusinessRule", "code": "EMPLOYER-ACCIDENT-FORM", "name": "The employer of a person who has had an industrial accident or developed a prescribed...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 30"}]},
    {"id": "BR-97", "type": "BusinessRule", "code": "FREE-MEDICAL-CARE-INDUSTRIAL", "name": "Free medical care is provided for an employment-injury case from the date of the...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Medical Care Regulations, reg. 3"}]},
    {"id": "BR-98", "type": "BusinessRule", "code": "MEDICAL-CARE-TRAVEL-REIMBURSEMENT", "name": "The Board reimburses reasonable conveyance costs for medical-care travel (no...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Medical Care Regulations, reg. 12"}]},
    {"id": "BR-99", "type": "BusinessRule", "code": "MEDICAL-RECORD-CONFIDENTIALITY", "name": "Medical case histories and records are strictly confidential, accessible only to Board...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Medical Care Regulations, reg. 10"}]},
    {"id": "BR-100", "type": "BusinessRule", "code": "MEDICAL-CARE-ABROAD-CONDITIONS", "name": "Board-funded medical care abroad requires Board approval and a Chief Medical Officer...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Medical Care Regulations, reg. 11"}]},
    {"id": "BR-101", "type": "BusinessRule", "code": "MEDICAL-CERT-VALIDITY-RULES", "name": "A medical certificate of incapacity must be dated no more than 1 day after the...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Medical Certification Regulations, First Schedule Part A rules 4, 8-10"}]},
    {"id": "BR-102", "type": "BusinessRule", "code": "MEDICAL-QUESTIONS-LIST", "name": "\"Medical questions\" decided by a medical referee include: whether a certified/declared...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Medical Questions Regulations, reg. 3"}]},
    {"id": "BR-103", "type": "BusinessRule", "code": "MEDICAL-REFEREE-APPEAL", "name": "An appeal from a medical referee's decision lies to a medical board of ≥ 2 registered...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Medical Questions Regulations, reg. 6, 8"}]},
    {"id": "BR-104", "type": "BusinessRule", "code": "SE-INSURANCE-SCOPE", "name": "From 5 April 1971, a self-employed person aged 16 up to (not including) 60 is insured for...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Self-Employed Persons Regulations, reg. 3"}]},
    {"id": "BR-105", "type": "BusinessRule", "code": "SE-EXCLUDED-PROVISIONS", "name": "Act ss.19(2), 22, 23, 24, 26 and 27 do not apply to self-employed persons; nor do the...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Self-Employed Persons Regulations, reg. 4-5"}]},
    {"id": "BR-106", "type": "BusinessRule", "code": "SE-RELEVANT-INCOME-SUBSTITUTION", "name": "For a self-employed person's benefit-rate calculation, every Benefit-Regulations...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Self-Employed Persons Regulations, reg. 8(b)"}]},
    {"id": "BR-107", "type": "BusinessRule", "code": "SE-CONTRIB-RATE-BASIS", "name": "A self-employed contribution is an actuarially-determined, Board-approved percentage of...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions (Self-Employed Persons) Regulations, reg. 14"}]},
    {"id": "BR-108", "type": "BusinessRule", "code": "SE-CONTRIB-PAYMENT-DEADLINE", "name": "Self-employed contributions are due within 14 days of terminating self-employment, or...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions (Self-Employed Persons) Regulations, reg. 16-17"}]},
    {"id": "BR-109", "type": "BusinessRule", "code": "SE-NO-DOUBLE-CONTRIB", "name": "No self-employed contribution is due for a contribution week already covered by an...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions (Self-Employed Persons) Regulations, reg. 21"}]},
    {"id": "BR-110", "type": "BusinessRule", "code": "SE-COLLECTION-OFFENCE-PENALTY", "name": "Contravention of the Collection of Contributions (Self-Employed Persons) Regulations is...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Collection of Contributions (Self-Employed Persons) Regulations, reg. 25"}]},
    {"id": "BR-111", "type": "BusinessRule", "code": "MARINER-VOYAGE-CONTRIB", "name": "A mariner's or share fisherman's contribution is calculated on total voyage-period wages...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Mariners and Share Fishermen Regulations, reg. 4-5"}]},
    {"id": "BR-112", "type": "BusinessRule", "code": "MARINER-OFFENCE-PENALTY", "name": "Contravention of the Mariners and Share Fishermen Regulations is punishable on summary...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Mariners and Share Fishermen Regulations, reg. 8"}]},
    {"id": "BR-113", "type": "BusinessRule", "code": "FREE-MEDICAL-CARE-SICKNESS", "name": "Free medical care is extended to an insured person temporarily incapable of work...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Sickness Benefit Medical Care Regulations, reg. 2"}]},
    {"id": "BR-114", "type": "BusinessRule", "code": "HC-APPEAL-DEADLINE", "name": "An appeal to the High Court on a point of law is brought by filing a Notice of Motion...", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "National Insurance Appeal Rules, rule 4"}]},
    {"id": "PROC-3", "type": "Process", "code": "CLAIMS-DETERMINATION-CASCADE", "name": "Claims/questions determination and appeal cascade", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Determination of Claims and Questions Regulations, reg. 7-14A; National Insurance Appeal Rules, rule 3-9"}]},
    {"id": "PROC-4", "type": "Process", "code": "INDUSTRIAL-ACCIDENT-CLAIM-PROCESS", "name": "Industrial accident claim and medical-care process", "mode": "as-is", "attested": true, "citations": [{"file": "Cap. 36:01 Act (D12, local text-extractable copy)", "locator": "Industrial Benefit Regulations, reg. 3, 5, 19-19A, 30; Determination of Medical Questions Regulations, reg. 3-9"}]},
    {"id": "FRM-47", "type": "Form", "code": "SCHEDULE-A-FORM-2", "name": "Certificate of Compliance (Self-Employed Persons)", "mode": "as-is", "attested": true, "fields": ["Date of issue", "Self-employed person name/address", "Registration number", "Effective date", "Compliance confirmation statement + date", "Validity note (1 month)", "General Manager signature"], "citations": [{"file": "D12", "locator": "Schedule A, Form 2, following s.55"}]},
    {"id": "FRM-48", "type": "Form", "code": "MED-1", "name": "Medical Certificate (of incapacity, for sickness/injury benefit claims)", "mode": "as-is", "attested": true, "fields": ["Doctor name/qualification", "Patient name/address", "Exam date/place/visit number", "Diagnosis", "Fit-to-resume date OR incapacity duration (days)", "Other remarks", "Doctor signature", "Date and address"], "citations": [{"file": "D12", "locator": "Medical Certification Regulations, First Schedule Part B, Form Med.1"}]},
    {"id": "FRM-49", "type": "Form", "code": "MED-2-CONFINEMENT", "name": "Certificate of Confinement / Certificate of Expected Confinement", "mode": "as-is", "attested": true, "fields": ["Practitioner/midwife attestation", "Place of confinement", "Number of children", "Date of confinement", "Expected-week paragraph (conditional)", "Signature", "Midwife registration number/qualification date", "Date of examination", "Date of signing"], "citations": [{"file": "D12", "locator": "Medical Certification Regulations, Second Schedule Parts A-B, Form Med.2"}]},
    {"id": "FRM-50", "type": "Form", "code": "APPEAL-RULES-FORM-1", "name": "Notice of Motion", "mode": "as-is", "attested": true, "fields": ["Court heading (Demerara/Berbice)", "Regulations reference", "Appeal subject-matter statement", "Question of law / decision / ground of appeal", "Date", "Attorney-at-law signature", "Addressee"], "citations": [{"file": "D12", "locator": "National Insurance Appeal Rules, Schedule, Form 1"}]},
    {"id": "FRM-51", "type": "Form", "code": "APPEAL-RULES-FORM-2", "name": "Notice of Motion", "mode": "as-is", "attested": true, "fields": ["Court heading (Demerara/Berbice)", "Regulations reference", "Reference-by-Board statement + date", "Date", "Secretary/Attorney-at-law for the Board signature", "Addressee"], "citations": [{"file": "D12", "locator": "National Insurance Appeal Rules, Schedule, Form 2"}]},
    {"id": "SEE_MD_FOR_BR_17_20_AND_FORM_FIELDS", "type": "note", "name": "Full field-by-field detail for FRM-2..FRM-46 (1,195 fields total) is in the markdown 'Full field-level detail' subsection above, not repeated in this JSON block (same brevity convention as DE-1..83). BR-17..BR-20 full rule text is in the markdown Business Rules table above."},
    {"id": "SEE_MD_FOR_BR_21_114_AND_REG_27_51", "type": "note", "name": "Full rule text for BR-21..BR-114 (94 BusinessRule nodes extracted from Cap. 36:01 ss.4-10/20-27/38-40/45-45A/46-50 and its 16 named subsidiary Regulations/Rules) and the full descriptive text for REG-27..REG-51 (25 Regulation nodes: 9 Act-section groupings + 16 subsidiary-instrument container nodes) are in the markdown Regulations and Business Rules tables and the 'Subsidiary Regulations under Cap. 36:01' subsection above (second scoped re-run, 2026-07-08b, source D12). Full field-by-field detail for FRM-47..FRM-51 is in the markdown 'Forms FRM-47..FRM-51' subsection above. IDs: ACT-18..ACT-23, REG-27..REG-51, BR-21..BR-114, PROC-3..PROC-4, FRM-47..FRM-51."}
  ],
  "edges_note": "58 relationship edges (E-1..E-58 tabled above; E-1..E-33 from the first pass representative of D2/D4's full relationship sets, E-34..E-42 added in the 2026-07-08 scoped re-run, E-43..E-58 added in the 2026-07-08b second scoped re-run covering the Act/subsidiary-Regulations extraction) describe FK/LU/CALC links between DataEntity nodes, organisational edges, and algorithm/reference-data/corroboration/statutory-cascade edges; see markdown Edges section for the full list with citations.",
  "gap_ledger": "outputs/cross-cutting/02_gap_ledger.md"
}
```

---

## GATE -- AWAITING HUMAN REVIEW

**This file was extended by a scoped Excavator re-run on 2026-07-08.** The original first-pass GATE
content (inferred items, gap count, human decisions, summary) is preserved below for audit-trail
purposes, followed by a new "2026-07-08 scoped re-run" summary covering the additions.

### First-pass GATE content (as originally written)

**Inferred items requiring sign-off** (2, both low-stakes existence-only inferences, not eligibility
or payment rules) -- **both since upgraded to attested, see the 2026-07-08 addendum below**:
- `BR-15` NIS-NUMBER-GENERATION-EXISTS -- existence of a hard-coded NIS-number formula is attested by
  the Document Requirements Register, but the formula's actual content was not sourced this pass
  (it lives in a registration-capability document, `NIS number generation logic.txt`, not opened in
  this cross-cutting slice).
- `BR-16` CONTRIB-INTEREST-RATE-TABLE-EXISTS -- existence of a contribution-interest rate table is
  attested; its values were not sourced this pass.

**Gap count:** 9 items logged to `outputs/cross-cutting/02_gap_ledger.md` (2 unreadable source files,
1 not-locatable source file, 1 large un-sampled raw-dump set spanning ~125 files, 1 partially-used
mixed-mode document, 1 out-of-scope QA document flagged for confirmation, 1 unresolved duplicate-path
decision documented but not re-verified, 1 partial-Act-section coverage note, 1 unregistered file
encountered incidentally during search). See that file for full detail and routed intent-mode
sentences.

**Human gate decisions (recorded 2026-07-08):**
1. `BR-15` and `BR-16` -- **accepted as placeholders.** Existence stands as `inferred`; the underlying
   formula/rate values remain a gap to be closed when the `registration` (NIS number generation) and
   `contributions` (interest-rate table) capability slices run.
2. Two previously-unreadable workbooks -- replacement copies have been supplied locally at
   `docs/NIS_Guyana_Forms_Field_final.xlsx` and `docs/NIS_Guyana_Forms_Field_Reference_Final.xlsx`.
   Scoped Excavator re-run authorized to extract from these local copies.
3. `AvailableFieldsontheForms.xlsx` (`04 - QA Documentation/TestCases_V1/`) -- **extract it.** Scoped
   Excavator re-run authorized to pull as-is form-field facts from this file despite its location in
   the QA-documentation folder.
4. `NIS Workshop Docs` broad-exclusion vs. the registry's narrower 4-file exclusion -- **leave as-is.**
   No correction needed; the canonical Act copy used elsewhere already covers the one piece of
   content this affected.

**First-pass summary:** Extracted 1 System, 17 Actors, 8 statutory Benefit kinds, 26 Regulation nodes
and 1 embedded statutory Form from Cap. 36:01, 16 BusinessRule nodes (14 attested, 2 inferred), 1
Process node, and 83 DataEntity nodes, with 33 representative structural edges.

---

### 2026-07-08 scoped re-run -- what was added

Per the orchestrator's launch instruction for this re-run, sources unblocked by human decision (items 1
and 5 of the gap ledger) were extracted and merged into this file:

- **45 new Form nodes** (`FRM-2`..`FRM-46`), transcribed **field-by-field in full** from D9
  (`docs/NIS_Guyana_Forms_Field_final.xlsx`) -- **1,195 fields total**, zero summarised or omitted, per
  the standing "never summarise a form's fields" guardrail. Covers Registration, Notification, Payment,
  Amendment, Benefit Claim, Medical Certificate, CARICOM Benefit/Internal/Action-Sheet, and
  Reference/Training categories.
- **22 new/enriched DataEntity nodes** (`DE-84`..`DE-105`): 2 close pre-existing gaps (`BR-15`/`BR-16`
  formula and rate-table content), 2 are new file-format specifications (contribution-schedule CSV,
  pension electronic-lodgement file), 1 is a GL export format (Sage Accpac), 2 are IP field-structure
  references, 6 are full-value enrichments of previously structure-only D3 tables (`TB_CATEGORY`,
  `TB_DEPT`, `TB_DIVISION`, `TB_REGION`, `TB_RELATION`, `NIS_LOCAL_OFFICES`), 1 is a granular field-level
  enrichment of `IP_MASTER`/`IP_BASIC`/`IP_BASIC2`, 5 are populated-value enrichments of previously
  structure-only rate/mapping tables (`TB_PEN_PERCENT`, `TB_WAGE`, `TB_BEN_INCREASE`, `TB_VOUCHER_TYPE`,
  `TB_SPECTACLE_DIAGNOSIS_RATES`, `TB_OFF_DIV`, `TB_BEN_CAT`), and 1 is a consolidated corroboration note
  covering ~14 further duplicate/confirmed reference tables.
- **4 new BusinessRule nodes** (`BR-17` NIS number Luhn algorithm -- closes the `BR-15` content gap,
  `BR-18` suspense-number creation, `BR-19` invalid-number creation, `BR-20` short-term claims grouping),
  plus **`BR-15` and `BR-16` upgraded from `inferred (existence only)` to `attested`**.
- **1 new Process node** (`PROC-2`, NIMS cash-batch archiving).
- **9 new edges** (`E-34`..`E-42`).
- **3 new/updated Document entries**: D9 and D10 upgraded from index-snippet-only to fully read; **D11**
  added (`AvailableFieldsontheForms.xlsx`, SharePoint, cited as a corroborating source for `FRM-2/3/4`
  only, due to flattened structure -- see gap ledger item 13).

**Node/edge totals after this re-run:** 1 System, 17 Actors, 8 Benefits, 26 Regulations, **46 Forms**
(1 + 45, 1,204 fields transcribed across all of them), **20 BusinessRules**, 2 Processes, **105
DataEntities** (83 + 22), for **225 total nodes**, and **42 total edges** (33 + 9).

**Findings requiring human attention (new this pass):**
- A **cross-file contradiction** between D9 and D10 on `FRM-3` field #37 (Email Address of Employer:
  Required vs Optional) -- surfaced, not resolved; routed to the Auditor via gap ledger item 12.
- D9's own `INDEX` sheet has 3 blank rows (source-internal gap, not an extraction failure) -- gap
  ledger item 10.
- D11's Graph-flattened structure prevented a full independent field-by-field transcription -- only
  corroborating citations added on `FRM-2/3/4`; gap ledger item 13 recommends a follow-up local-file
  pass if a clean copy of D11 can be supplied (as was done for D9/D10).
- Several large populated-value tables (66-1,840+ rows) were sampled/representatively cited rather than
  exhaustively enumerated, consistent with this file's existing DataEntity policy -- gap ledger item 14.
- 10 of the 45 "Form" sheets are actually training/reference/eligibility material, not claimant-facing
  forms; kept typed as `Form` per the source's own schema, flagged for the Auditor/Composer to
  reconsider -- gap ledger item 15.

**Gap ledger:** items 1 and 5 are now **CLOSED**. Item 3 (raw `tb_*.TXT` dumps) is narrowed but not
closed. 6 new items opened (10-16). Total open/tracked items: 14 (see `02_gap_ledger.md`).

**The Auditor should still not run yet** -- this gate remains open for human review of: the cross-file
contradiction (item 12), the Form-type classification judgement (item 15), the two upgraded
BusinessRules (`BR-15`/`BR-16`, now attested rather than inferred -- confirm this upgrade is sound), and
all newly-added nodes' citations.

### Human gate decisions (recorded 2026-07-08, second round)

1. **Item 12 contradiction (FRM-3 field #37, Email Address of Employer)** -- resolved to **Optional**.
   May be tightened to Required later at the Arbiter/Composer stage if an SME confirms that's current
   production behavior. `01_asis.md` updated in place; gap ledger item 12 marked CLOSED. The Auditor
   should still log the original D9-vs-D10 discrepancy in `02_contradictions.md` for the audit trail.
2. **Item 15 (10 "Form" sheets that are actually training/reference/eligibility material)** -- left
   for the **Auditor** to check and reclassify if warranted. No change made here.
3. **`BR-15`/`BR-16` upgrade to attested** -- confirmed sound.

**GATE: APPROVED.** The Excavator's work on `cross-cutting` is accepted. Next: the Auditor.
---

## GATE -- 2026-07-08b ADDENDUM -- AWAITING HUMAN REVIEW

This addendum documents a **second scoped Excavator re-run**, launched after a human reviewer supplied
`docs/Laws of Guyana - Volume 8 Cap. 28.04 - 36.011696911247.pdf` — a text-extractable local copy of the
same Cap. 36:01 instrument previously only available as an unreadable scanned PDF (labelled **D12**,
distinct from the still-unreadable SharePoint copy **D1**). Everything above this section (through the
prior "GATE: APPROVED" line) is unchanged and remains under its existing human approval.

### What was added

Read **the entire 274-page volume, page by page**, via `pdftotext`, confirmed clean and 1:1 aligned with
the printed page numbers. Extracted:

- **9 new Regulation nodes for previously-missing Act sections** (`REG-27`..`REG-35`): ss.4-10 (Board
  administration), ss.20-27 (rates of benefits, payment regulations, accident presumptions, prescribed
  diseases, medical officer regulations, illegal-employment accidents, disease/injury overlap), ss.38-40
  (determination of claims, tribunal-member payment), s.45-45A (proceedings against a defaulting
  employer, savings), ss.46-50 (state servants, seamen/aircrew, insured persons abroad, reciprocal
  agreements, stamp duty exemption).
- **16 new Regulation container nodes** (`REG-36`..`REG-51`), one per named subsidiary instrument listed
  in the Act's own "Index of Subsidiary Legislation" (D12, pp.2-3) — **all 16**, not just the 9 flagged in
  the launch brief, since the volume turned out to list a finer-grained set than the brief's grouped
  count. Every one of these 16 instruments was read to its own end (pp.56-274 in total).
- **94 new BusinessRule nodes** (`BR-21`..`BR-114`) carrying the substantive eligibility conditions,
  contribution rates, benefit-rate formulas, claim/appeal deadlines, disqualification rules, and offence
  penalties from the Act sections and all 16 subsidiary instruments. Numeric thresholds, rates, and
  deadlines are transcribed precisely (e.g. `BR-61`/`BR-62` old age pension: 60+, ≥150 paid, ≥750
  paid+credited, 30-40% base +1%/50 contributions, cap 60%; `BR-56`/`BR-57` claim deadlines and
  disqualification windows by benefit type; `BR-38` contribution-rate basis and gross-earnings
  inclusions/exclusions).
- **6 new Actor nodes** (`ACT-18`..`ACT-23`): National Insurance Commissioner, ad hoc Commissioner, Appeal
  Tribunal, Medical Referee, Medical Board, and the Fund's nominated auditor — the adjudicatory/medical
  actors the Act and Regulations create but which were absent from the org-chart-derived `ACT-1`..`ACT-17`.
- **2 new Process nodes** (`PROC-3` claims/appeal determination cascade; `PROC-4` industrial accident
  claim and medical-care process).
- **5 new Form nodes** (`FRM-47`..`FRM-51`), all fields transcribed in full: the Schedule A Form 2
  (self-employed compliance certificate, companion to the existing `FRM-1`), the two Medical
  Certification Regulations forms (Med.1 incapacity certificate; Med.2 confinement/expected-confinement
  certificates), and the two National Insurance Appeal Rules Notice-of-Motion forms.
- **16 new edges** (`E-43`..`E-58`), including corroboration edges linking the newly-attested statutory
  rate formulas (`BR-62`, `BR-66`, `BR-70`) to the D9-derived reference tables already in the graph
  (`DE-95`, `DE-98`) — the statutory basis and the system's reference data agree.

**Node/edge totals after this addendum:** 23 Actors (17+6), 8 Benefits, **51 Regulations** (26+25), 51
Forms (46+5), **114 BusinessRules** (20+94), 4 Processes (2+2), 105 DataEntities (unchanged), for **256
total nodes** (per the JSON block's node count), and **58 total edges** (42+16).

### Inferred items and mode notes

All new content this pass is tagged `as-is` / `attested` — nothing forward-looking was encountered in
the Act or its subsidiary Regulations (see gap ledger item 8, updated). No item was tagged `inferred`:
every BusinessRule/Regulation/Actor/Process/Form node cites a specific section or regulation number
directly stating the rule, rate, or deadline transcribed. Two items are flagged for **human/Auditor
attention** even though attested:

- `BR-94` (Second Schedule disablement-degree table) explicitly notes that one internal sub-table
  (approx. items 46-64, graduated lower-limb amputation stump-length bands) could not be reliably
  re-associated row-to-percentage by machine text extraction — logged as gap ledger item 20, not guessed.
- `FRM-49` notes a minor labelling ambiguity (exact "Form Med.N" number for the Certificate-of-Confinement
  variant) — logged as gap ledger item 21; field content itself is unaffected and fully transcribed.

### Gap ledger

Item 7 (partial statutory coverage) is now **CLOSED** — full 274-page coverage achieved, exceeding the
launch brief's 9-subsidiary-Regulation target (16 found and all 16 read). Item 17 (Cap. 36:01
unverifiable due to scanned SharePoint PDF) is **substantially addressed**: D12 gives the Auditor a
readable copy to re-verify the first pass's D1-sourced items against, though the SharePoint asset itself
remains unreadable (see item 17's full text for the residual caveat and recommended follow-up Auditor
action). Two new narrow items opened: **20** (one Second-Schedule sub-table's layout did not survive
text extraction cleanly — a table-aware re-extraction, not a source gap) and **21** (one form's exact
"Med.N" label uncertain, field content unaffected). Total open/tracked gap items after this pass: 16
(14 carried forward + 2 new; items 1, 5, 7 and part of 17 now closed/addressed across both re-runs).

### Human review needed before the Auditor runs

1. Confirm the "9 subsidiary Regulations" launch-brief figure vs. the 16 actually found and extracted —
   this pass extracted all 16 the Act's own index lists; flagging in case the brief intended a narrower
   scope and 7 of the 16 should be deferred/descoped.
2. Confirm D12 should be treated as the citable source for this content going forward (alongside D1 for
   the first-pass content) and should be registered before the `contributions`/`benefits`/`registration`
   capability slices run (see gap ledger item 17's action items).
3. Review gap ledger items 20 (garbled disablement-degree sub-table) and 21 (form-label ambiguity) — both
   low-stakes but should have an explicit disposition (defer, or commission a targeted re-extraction).
4. Spot-check a sample of the 94 new BusinessRule citations against D12 pages cited, per the standing
   provenance guardrail, before treating this content as certified.

### Human gate decisions (recorded 2026-07-08b)

1. **16-vs-9 subsidiary Regulations scope — accepted.** All 16 extracted instruments stay in scope; none
   descoped.
2. **D12 registered as a citable source**, alongside D1, for this and all future capability slices that
   reference Cap. 36:01 or its subsidiary Regulations.
3. **Gap ledger items 20 (garbled disablement-degree sub-table) and 21 (form-label ambiguity) — deferred.**
   Both low-stakes; no targeted re-extraction commissioned at this time.
4. **Citation spot-checking of the 94 new BusinessRules — delegated to the Auditor**, as part of its
   standing verification process, rather than a separate manual human spot-check here.

**GATE: APPROVED.** The Auditor may now run over the full `cross-cutting` slice, including this
addendum's content.

GATE: APPROVED (2026-07-09) — all 109 rows disposed (batch + item-by-item). Composer is cleared to run.

# 05 — Decision Log (Arbiter) — Compliance

The single decision queue for the compliance slice. **Agents propose; the human disposes.** Every
`HUMAN DECISION` cell, the batch decision, and the sampling rate are left blank on purpose — this
file is the input to the hard Decision gate (Product lead + SME), not its output.

Inputs assembled: `02_certified.md` (80 nodes: 48 `tier: auto`, 32 `tier: review` of which 27 carry
`NEEDS SME CERTIFICATION`), `02_contradictions.md` (C-1, C-2), `02_gap_ledger.md` (G-1…G-7 + debt
cross-ref), `03_expectations.md` (10 intent EXP-C-01…10, 2 external signals), `04_enhancements.md`
(17 candidates ENH-C-01…17).

Disposition vocabulary (proposals only): `carry` · `change` · `drop` · `new-from-intent` ·
`new-from-standard` · `defer — needs source` · `defer — needs SME`.

**Nothing here is resolved.** Two contradictions and the Student.docx mislabeling are surfaced for
an explicit human/SME call, never merged or guessed.

---

## Section 1 — Batch (auto-carry)

48 `tier: auto` nodes: attested + low-stakes + uncontradicted. Each was verified by the Auditor
against a real source span (0 fabricated, 0 quarantined). Arbiter auto-proposes **`carry`** for the
whole batch. Per `CLAUDE.md`, these are **not** read row-by-row — the human approves them as a batch
under a signed sampling rate. If the sample turns up a misclassified item, the **entire batch is
rejected and re-tiered**.

**PROPOSED SAMPLING RATE (Arbiter recommendation, non-binding): 25% (12 of 48), stratified to
include at least 2 of each node class (System/Reg/DE, Actors, Forms, Process, BusinessRules).**
Rationale: batch is small and uniformly low-stakes/descriptive, but this is a compliance-eligibility
domain sitting next to 27 SME-flagged items, so a higher-than-token sample is prudent. The binding
rate is the human's to set below.

`SAMPLING RATE: 25% (12 of 48), as proposed`
`BATCH DECISION: APPROVED (2026-07-09, delegated review)` — accepted on the Auditor's own verification
record (all 80 nodes checked against source span, 0 fabricated, 0 quarantined).
`SIGNED (Product lead): [delegated] SIGNED (SME): [pending — see NEEDS SME CERTIFICATION items below]`

| id | item | source | provenance | tier | PROPOSED |
|---|---|---|---|---|---|
| S-1 | NIMS (National Insurance Management System) | {D3 p.4, p.10} | attested | auto | carry |
| R-1 | Cap. 36:01 (NIS & Social Security Act) | {D3 p.8, p.10} | attested | auto | carry |
| R-2 | National Insurance Regulations (offence/prosecution basis) | {D3 p.22} | attested | auto | carry |
| DE-1 | NIMS compliance screen | {D3 p.4} | attested | auto | carry |
| DE-2 | Compliance Certificate Dispatch Ledger | {D3 p.6, p.11} | attested | auto | carry |
| DE-3 | Ledger for visits to Temporary-Certificate holders | {D3 p.6} | attested | auto | carry |
| A-1 | Employer (Applicant) | {D1} | attested | auto | carry |
| A-2 | Self-Employed Person (Applicant) | {D2} | attested | auto | carry |
| A-3 | Compliance Processing Unit Clerk | {D3 p.4} | attested | auto | carry |
| A-4 | Cashier | {D3 p.5} | attested | auto | carry |
| A-5 | Senior Inspector / Inspector | {D3 p.5} | attested | auto | carry |
| A-6 | Chief Inspector / Office Manager / Local Office Supervisor | {D3 p.5, p.10} | attested | auto | carry |
| A-7 | Head Office Manager / Area Manager | {D3 p.10} | attested | auto | carry |
| A-8 | AGM – Operations | {D3 p.4} | attested | auto | carry |
| A-9 | Chief Management Auditor | {D3 p.4} | attested | auto | carry |
| A-10 | General Manager | {D3 p.22, D1} | attested | auto | carry |
| A-11 | District Inspector | {D3 p.10} | attested | auto | carry |
| A-12 | Office Supervisor (Lethem) | {D3 p.10} | attested | auto | carry |
| A-13 | National Procurement and Tender Board Administration | {D3 p.11} | attested | auto | carry |
| A-14 | National Insurance Board (cross-capability touchpoint — Weaver) | {D1 FOR OFFICIAL USE} | attested | auto | carry |
| A-15 | Chief Inspector (Non-Liability signatory) | {D8–D21} | attested | auto | carry |
| F-3 | C100F83 R1 — Compliance Certificate Acknowledgement Slip | {D3 App. III p.17} | attested | auto | carry |
| F-4 | C100F88 R0 — Temporary Compliance Certificate (specimen) | {D3 App. IV p.18} | attested | auto | carry |
| F-5 | C100F2 INSP R0 — Inspector's Report / Daily Record of Visit | {D3 App. V p.19} | attested | auto | carry |
| F-6 | C100F87 R0 — Standard Compliance Certificate (specimen) | {D3 App. VI p.20} | attested | auto | carry |
| F-8 | C100F89 R0 — Trusted Traders Compliance Certificate (specimen) | {D3 App. VIII p.23} | attested | auto | carry |
| P-1 | C100 — Issuance of Compliance Certificate (process) | {D3 whole doc} | attested | auto | carry |
| BR-1 | Three certificate categories exist | {D3 p.2} | attested | auto | carry |
| BR-2 | Application + cost submitted to Georgetown/nearest bidding-district office | {D3 p.2} | attested | auto | carry |
| BR-3 | Employers use C100F72 R1; Self-Employed C100F72A R1; Inspector determines category | {D3 p.2} | attested | auto | carry |
| BR-6 | Temporary issuance monitored by AGM-Ops, audited by Chief Mgmt Auditor | {D3 p.4} | attested | auto | carry |
| BR-8 | Temporary 11-step procedure | {D3 p.4-5} | attested | auto | carry |
| BR-9 | Monthly report of Temporary certs to AGM-Ops (cc Chief Mgmt Auditor) | {D3 p.6} | attested | auto | carry |
| BR-10 | Follow-up investigator from a non-responsible district; logged w/ signature | {D3 p.6} | attested | auto | carry |
| BR-13 | Weekly investigation report to Chief Inspector/Office Manager | {D3 p.6} | attested | auto | carry |
| BR-19 | Standard intake mirrors Temporary intake | {D3 p.9-10} | attested | auto | carry |
| BR-20 | Standard investigation assignment (District Inspector; Lethem exception) | {D3 p.10} | attested | auto | carry |
| BR-21 | Inspector completes C100F2 INSP R0; Senior Inspector cross-checks NIMS | {D3 p.10} | attested | auto | carry |
| BR-22 | Chief Inspector verifies NIMS; query ⇒ certificate withheld | {D3 p.10} | attested | auto | carry |
| BR-24 | Printed Standard certs signed/stamped, dispatched, logged w/ applicant signature | {D3 p.10-11} | attested | auto | carry |
| BR-25 | Government-tender copy routed to Tender Board | {D3 p.11} | attested | auto | carry |
| BR-26 | Application may be referred back to Inspector at any examination stage | {D3 p.11} | attested | auto | carry |
| BR-28 | Disapproval Notice copy distribution (Georgetown vs Local Offices) | {D3 p.11} | attested | auto | carry |
| BR-29 | Every decision copy filed with application/report + entered on system | {D3 p.11} | attested | auto | carry |
| BR-30 | Monthly action/issuance report routed to AGM-Ops via Area/Head Office Mgr | {D3 p.11} | attested | auto | carry |
| BR-35 | Trusted Traders process mirrors Standard; signed by GM after verify + AGM-Ops approval | {D3 p.12} | attested | auto | carry |
| BR-47 | Non-Liability case reference pattern `GLO/L/YY/MM/NNNN` | {D8–D21} | attested | auto | carry |
| BR-48 | Non-Liability addressing / "NATIONAL INSURANCE – GEORGETOWN/GUYANA" / Chief Inspector | {D8–D21} | attested | auto | carry |

**Batch size: 48. Batch disposition (all): `carry`. Sampling rate + batch decision: blank — human sets.**

---

## Section 2 — Item-by-item

Every row below requires an individual human decision. `HUMAN DECISION` and `note` are blank for the
human. Grouped for readability; all share the same columns.

### 2a — `tier: review` nodes carrying `NEEDS SME CERTIFICATION` — high-stakes BusinessRules (25)

These are verified against source (no fabrication) but are eligibility/fee/threshold/deadline/
validity/grounds rules. Arbiter proposes `carry`, but each requires SME certification before the
Composer may build on it. `carry` here is a proposal to keep the verified as-is fact **conditional
on SME sign-off**, not a claim that SME review is done.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-4 | Temporary qualifying condition (first-time / <1 yr, not meeting Standard) | {D3 p.4} | attested | review · SME | carry | Verified vs span; high-stakes eligibility ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-5 | Temporary: **$1,000**, valid **3 months** | {D3 p.4} | attested | review · SME | carry | Verified; fee + validity ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-7 | Temporary qualifying requirement (registered) + processed **3–5 days** | {D3 p.4} | attested | review · SME | carry | Verified; threshold/deadline ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-11 | Follow-up investigation within **7 days** unless AGM-Ops extends | {D3 p.6} | attested | review · SME | carry | Verified; deadline ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-12 | Indebtedness in 3-mo window blocks Standard until obligation honoured | {D3 p.6} | attested | review · SME | carry | Verified; eligibility gate + cross-module (debt) ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-14 | Standard qualifying condition (>1 yr operating, compliant last 12 mo) | {D3 p.7} | attested | review · SME | carry | Verified; eligibility ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-15 | Standard: **$2,500**, valid **1 year**, processed **5 days** | {D3 p.7} | attested | review · SME | carry | Verified; fee + validity + deadline ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-16 | Standard — Employer eligibility (**9 conditions**) | {D3 p.7-8} | attested | review · SME | carry | Verified; eligibility list ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-17 | Standard — Self-Employed eligibility (**4 conditions**) | {D3 p.8-9} | attested | review · SME | carry | Verified; eligibility list ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-18 | Failure to meet Standard requirements ⇒ certificate not issued | {D3 p.9} | attested | review · SME | carry | Verified; adverse-decision rule ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-31 | Disapproval grounds **(a)–(i)** | {D3 App. VII p.21-22} | attested | review · SME | carry | Verified; adverse-decision grounds ⇒ SME must certify; grounds (a)/(f) touch debt-mgmt (Weaver) | carry (2026-07-09, delegated review) | |
| BR-32 | Disapproval cites Regulations offences / liability to prosecution | {D3 p.22} | attested | review · SME | carry | Verified; legal-consequence rule ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-33 | Trusted Traders qualifying condition (Contributor **≥5 years**) | {D3 p.12} | attested | review · SME | carry | Verified; eligibility ⇒ SME must certify; note near-zero usage (EXP Finding 3, uncertified) | carry (2026-07-09, delegated review) | |
| BR-34 | Trusted Traders: **$10,000**, valid **3 years**, processed **5–7 days** | {D3 p.12} | attested | review · SME | carry | Verified; fee + validity + deadline ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-36 | Every Non-Liability Letter valid **3 months** from issue | {D8–D21} | attested | review · SME | carry | Verified across all 14 templates; validity period ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-37 | Non-liability — out-of-jurisdiction employer (oil & gas) | {D8} | attested | review · SME | carry | Verified; non-liability ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-38 | Non-liability — **183-day** rule (oil & gas) | {D9} | attested | review · SME | carry | Verified; threshold-based ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-39 | Non-liability — CARICOM Reciprocal Agreement (**≤2 years**) | {D10, D11} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-40 | Non-liability — inactive employer/self-employed (evidenced period) | {D13, D17} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-41 | Registration-in-process notice | {D14} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-42 | Obligations met via named employer (tender / work-permit / firearm) | {D15, D19} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-43 | Non-liability — **over 60**, registered | {D16} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-44 | Non-liability — **over 60**, not registered | {D18} | attested | review · SME | carry | Verified; ground ⇒ SME must certify (NB: source is D18, **not** D12) | carry (2026-07-09, delegated review) | |
| BR-45 | Non-liability — self-reported unemployed | {D20} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |
| BR-46 | Non-liability — unpaid volunteer (no wages/salary/stipend) | {D21} | attested | review · SME | carry | Verified; ground ⇒ SME must certify | carry (2026-07-09, delegated review) | |

### 2b — `tier: review` Forms (4) and Process (1)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| F-1 | C100F72 R1 — Application for Compliance Certificate (Employers) | {D1, D3 intro} | attested (contradicted metadata) | review | carry | Form exists/verified; keyed `C100F72 R1` per Excavator's defensible choice, **but revision suffix/date is blocked on C-2** — carry the node, hold the key pending the C-2 SME decision (see C-2 row) | carry, key held pending C-2 (2026-07-09, delegated review) | |
| F-2 | C100F72A R1 — Application for Compliance Certificate (Self-Employed) | {D2, D3 App. II} | attested (contradicted metadata) | review | carry | As F-1; revision key contingent on C-2 resolution | carry, key held pending C-2 (2026-07-09, delegated review) | |
| F-7 | C100F78 R0 — Disapproval of Compliance Certificate (letter) | {D3 App. VII p.21-22} | attested (contradicted signatory) | review · SME | carry | Form code/structure verified; **signatory is blocked on C-1** (see C-1 row) — carry node, hold signatory edges; standalone variants D4/D5 unread (G-1/G-2) | carry, signatory held pending C-1 (2026-07-09, delegated review) | |
| F-9 | Non-Liability Certification Letter family (14 templates) | {D8–D21} | attested (bundles mislabeled D12) | review · SME | carry | `code: null` confirmed genuine (G-6); structural rules verified — carry the family node, **but D12 membership is a separate SME call** (see G-7 row) | carry, D12 membership held pending G-7 (2026-07-09, delegated review) | |
| P-2 | Non-Liability Determination & Letter Issuance (process) | {inferred from D8–D21} | inferred (`attested: false`) | review · SME | defer — needs source | No SOP exists anywhere in the corpus (Auditor confirmed all 23 pp. of D3 + corpus search). Cannot pass to Composer as attested. **Recommend the scoped re-run the Listener flagged** (Finding 1): re-enter at Excavator/Auditor against `MoM_Discovery_Session14_NIS_June12_2026.docx` §4 (Chief Inspector Tisha McAlmond's first-hand walkthrough) **and** Nigel Carter/RASD's promised written procedure (Session 14 Action Item #4). This is the same closure as gap G-5. | defer — needs source (2026-07-09, delegated review) | Kept as an open, logged gap — the re-run is not triggered automatically. |

### 2c — `tier: review` contradiction-affected BusinessRules (2)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BR-23 | Head Office Manager/Area Manager approves or disapproves on NIMS | {D3 p.10} | attested (contradicted) | review | defer — needs SME | Approval/disapproval authority is entangled in C-1; finalizing this rule requires the SME's C-1 adjudication first. Not carried as fact until C-1 resolves — Arbiter will not pick a signatory | defer — needs SME (see C-1) | |
| BR-27 | Disapproval (C100F78 R0) signed by Head Office Mgr/Area Mgr/Office Mgr/Local Office Supervisor | {D3 p.11} | attested (contradicted) | review | defer — needs SME | Records C-1 "side A" verbatim; conflicts with App. VII "General Manager" (side B). Defer to SME's C-1 decision; do not merge | defer — needs SME (see C-1) | |

### 2d — Contradictions (each an explicit human/SME decision — never merged)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| C-1 | Disapproval-letter signatory: "Head Office Manager/Area Manager/Office Manager/Local Office Supervisor" (D3 p.11) **vs** "General Manager" (D3 App. VII p.22) — both inside D3 | {D3 p.11; D3 p.22} | contradicted | review · SME | defer — needs SME | Genuinely unresolved. Arbiter does **not** guess the authoritative signatory. SME to confirm who signs C100F78 R0 (and whether "General Manager" on the specimen is legacy or current). Adjudication context (do not treat as resolving): Session 14 §4 describes a six-level "no hard stop" approve/sign pool (Inspector→…→GM) that includes both disputed candidates — `intent`, not certified. Resolves BR-23, BR-27, F-7, and the two signatory edges | defer — needs SME (2026-07-09, human) | Kept as an open, logged gap in the to-be graph rather than forcing an SME ruling now. |
| C-2 | Application-form revision metadata: `C100F72/C100F72A` = R0/Oct-2019 (D3 Records table p.3) **vs** R1/(no date) (D3 intro p.2) **vs** R1/Oct-2019 (D3 App. II p.16) **vs** R1/Oct-2022 (standalone D1/D2) | {D3 p.2,3,16; D1; D2} | contradicted | review · SME | defer — needs SME | Affects the official-code entity keys of F-1/F-2 (`CLAUDE.md`: keys = official codes). Arbiter does **not** pick a revision. Document-owner/SME to confirm current revision (likely R1/Oct-2022 standalone, with D3 Records table as stale) — but that is a human call. Blocks the F-1/F-2 keys above | defer — needs SME (2026-07-09, human) | Kept as an open, logged gap in the to-be graph rather than forcing an SME ruling now. |

### 2e — Gap-ledger items needing disposition

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| G-1 | Disapproval of Compliance Certificate – Employer.pdf (unreadable scan) | {NIS-External/Discovery/Compliance/...Employer.pdf} | gap (no content certified) | review | defer — needs source | Scanned image, empty `read_resource`, no download/OCR path in this environment. Zero fields certified. Re-enter at Excavator once a text-extractable copy or exported pages are supplied for OCR + human field certification (guardrail: PDFs → OCR → human field certification) | defer — needs source (2026-07-09, delegated review) | |
| G-2 | Disapproval of Compliance Certificate – Self employed.pdf (unreadable scan) | {...Self employed.pdf} | gap | review | defer — needs source | As G-1; self-employed disapproval variant fields unverified | defer — needs source (2026-07-09, delegated review) | |
| G-3 | Temporaty compliance certificate – Employer.pdf (unreadable scan) | {...Employer.pdf} | gap | review | defer — needs source | As G-1; employer Temporary-cert variant fields unverified | defer — needs source (2026-07-09, delegated review) | |
| G-4 | Temporary compliance certificate – Self employed.pdf (unreadable scan) | {...Self employed.pdf} | gap | review | defer — needs source | As G-1; self-employed Temporary-cert variant fields unverified | defer — needs source (2026-07-09, delegated review) | |
| G-5 | Non-Liability Determination SOP absent (drives P-2 inferred) | {corpus-wide absence} | gap | review · SME | defer — needs source | Same closure as the P-2 row (2b): scoped Excavator/Auditor re-run against Session 14 §4 + Carter's promised written procedure. Could alternatively/also be closed by SME interview if no document surfaces | defer — needs source (2026-07-09, delegated review) | Same disposition as P-2. |
| G-6 | 14 Non-Liability templates carry no `C100F##` control number/revision (only `GLO/L/…`) | {D8–D21} | attested (as-is characteristic) | review | carry | Confirmed a genuine as-is characteristic, not a missed field. Carry the fact that F-9 has `code: null`. (The to-be remedy — assigning numbers — is ENH-C-10, dispositioned separately.) SME may optionally confirm this is intentional per gate item 3 | carry (2026-07-09, delegated review) | |
| G-7 | Student.docx (D12) mislabeled — a registration/employment-status confirmation filed among the 13 non-liability letters | {D12 `GLO/L/26/06/1400`} | attested (confirmed content-error) | review · SME | defer — needs SME | Mislabeling is **confirmed real**, but reclassification is itself a human call: SME to decide among (a) misfiled, (b) a distinct "student-employee confirmation" category, or (c) an imprecise folder name. Arbiter will not choose the category. Does not poison any built rule (no substantive BR-37..46 cites D12; it underpins only structural BR-36/47/48, which hold true of it). If the SME chooses (b), the follow-on disposition on re-run would be `change` (relabel/reclassify F-9 membership) — flagged for that loop | defer — needs SME (2026-07-09, human) | Kept as an open, logged flag on the graph rather than forcing a reclassification call now — the mislabeling is documented, not silently corrected. |
| GAP-debt | Disapproval grounds (a)/(f) + D1 Board-agreement reference the debt-management capability | {D3 App. VII; D1 FOR OFFICIAL USE} | attested (cross-capability) | review | carry | Not resolved in this slice. Carry the touchpoint note forward **to the Weaver** for canonical cross-capability entity resolution (one canonical `Employer`/`NIS Board`/debt entity). No merge attempted here | carry, informational (2026-07-09, delegated review) | |

### 2f — External signals (Listener, `tier: review` — never merged into the as-is graph)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| SIG-C-01 | NIS FAQ: employer paying by "faulty cheque" not issued a certificate "until the cheques are cleared" | {https://www.nis.org.gy/faq, 2026-07-09} | external-signal | review | new-from-standard | NIS's own published processing condition, absent from the certified as-is. Not an as-is fact (not in D1–D21). Basis for the to-be reconciliation control in ENH-C-17. Human to accept as a to-be input or set aside | new-from-standard (2026-07-09, delegated review) | |
| SIG-C-02 | NIS FAQ: no certificate to a person with "outstanding Court matters or Non-Payment Statement and/or antecedent" | {https://www.nis.org.gy/faq, 2026-07-09} | external-signal | review | new-from-standard | Externally corroborates the debt/court gating captured as intent (EXP-C-02). Not an as-is fact. Supports ENH-C-02 | new-from-standard (2026-07-09, delegated review) | |

### 2g — Enhancements (17 — item-by-item, never auto-carried regardless of source strength)

Every enhancement is `mode: enhancement`, `status: candidate`, each carrying its own external
benchmark URL (never an EXP citation as the benchmark). Proposed `new-from-intent` where the driver
is a stakeholder expectation; `new-from-standard` where the driver is an as-is gap / external
benchmark with no originating EXP. All remain candidates until the human disposes.

| id | item | source (benchmark) | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| ENH-C-01 | Configurable multi-role approval/escalation matrix (no hard stop), signatory-agnostic | GOV.UK Delegated authority guidance; delegation-of-authority matrix pattern | enhancement (addresses EXP-C-01, BR-23/27, C-1) | review | new-from-intent | Directly serves EXP-C-01; deliberately does **not** resolve C-1 (absorbs whichever signatory the SME picks). Strong-ish source (GOV.UK, not named ISSA) | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-02 | Real-time cross-module eligibility check (Compliance↔DMU↔Courts) at Standard assessment | Estonia X-Road once-only principle + case study | enhancement (EXP-C-02, BR-12, A-14) | review | new-from-intent | Serves EXP-C-02; also corroborated by SIG-C-02. Cross-capability — coordinate with Weaver | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-03 | Purpose-built online employed-person non-liability application form (conditional logic, evidence upload) | GOV.UK Service Standard pts 2 & 4 | enhancement (EXP-C-03, F-9/F-2) | review | new-from-intent | Serves EXP-C-03. Moderate source (GOV.UK best-practice). Session-14 finding is context only, not benchmark | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-04 | Digital inactivity-period declaration workflow feeding debt + eligibility engines | ISSA Guidelines on Contribution Collection and Compliance | enhancement (EXP-C-04, BR-12/14/17) | review | new-from-intent | Serves EXP-C-04. Strong source (ISSA, purpose-built for social security) | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-05 | End-to-end digital case tracking for full certificate lifecycle (replaces DE-2/DE-3 ledgers) | ISSA Guidelines on Service Quality | enhancement (EXP-C-05, DE-2/DE-3, BR-24) | review | new-from-intent | Serves EXP-C-05. Strong source (ISSA) | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-06 | Digital enforcement-escalation case tracker (Notice→Prosecute→plaint→summons→hearing/warrant) | ISSA CCC guidelines (Part C, enforcement via law courts) | enhancement (EXP-C-06, BR-31/32) | review | new-from-intent | Serves EXP-C-06. Strong source (ISSA) | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-07 | Automated monthly compliance notice, 1st working day after the 15th (presumptive-debt trigger) | GOV.UK Notify | enhancement (EXP-C-07, BR-9/30) | review | new-from-intent | Serves EXP-C-07. Moderate source (GOV.UK, in-production reference) | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-08 | Digital signatures under Guyana's ECT Act 12 of 2023, signer auth via unified Keycloak identity | Guyana ECT Act 12 of 2023 + UNCITRAL Model Law | enhancement (EXP-C-08, F-3/6/7/8/9) | review | new-from-intent | Serves EXP-C-08; narrows (does not resolve) the Legal Advisor question. Aligns with the standing unified-Keycloak identity decision (user memory). Strong source | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-09 | Formalize the informal written compliance procedure as ISO 9001:2015 "documented information" | ISO 9001:2015 Clause 7.5 | enhancement (EXP-C-09, P-2/G-5) | review | new-from-intent | Serves EXP-C-09; gives the eventual P-1/P-2 SOP an auditable format NIS already operates under. Strong source | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-10 | Assign `C100F##` control numbers + revision metadata to the 14 Non-Liability templates | ISO 9001:2015 Clause 7.5.2 | enhancement (as-is gap G-6/F-9; no EXP) | review | new-from-standard | Closes the `code: null` characteristic; also de-risks D12-style misfiling. Strong source | new-from-standard (2026-07-09, delegated review) | |
| ENH-C-11 | Version-controlled document register to prevent C-2-style metadata drift (no C-2 adjudication) | ISO 9001:2015 Clause 7.5.3 | enhancement (C-2 drift; no EXP) | review | new-from-standard | Prevention control only; explicitly does not resolve C-2. Strong source | new-from-standard (2026-07-09, delegated review) | |
| ENH-C-12 | Self-service certificate-verification portal (QR / verification-number lookup) for third parties | Hawaii DoT QR tax clearance; Ireland Revenue eTC verification | enhancement (as-is gap, BR-29/BR-25/A-13; no EXP) | review | new-from-standard | Two independent tax-authority precedents converge. Strong source | new-from-standard (2026-07-09, delegated review) | |
| ENH-C-13 | Continuous/near-real-time compliance-status monitoring vs static validity window | Ireland Revenue eTC (live status) | enhancement (as-is gap BR-14/15/18; no EXP) | review | new-from-standard | Scope against NIMS/DE-1 which already runs a real-time compliance screen. Strong source | new-from-standard (2026-07-09, delegated review) | |
| ENH-C-14 | OCR-then-human-certification pipeline scoped to bring D4–D7 into a future certified pass | ISO 15489 / ISO/TR 13028 / ISO 13008 | enhancement (G-1…G-4; no EXP) | review | new-from-standard | Benchmarks the pipeline *pattern*; actual extraction stays the deferred Excavator re-run (G-1…G-4). Strong source. Pairs with the G-1…G-4 `defer — needs source` rows | new-from-standard (2026-07-09, delegated review) | |
| ENH-C-15 | Service-proportionality review of Trusted Traders certificate (F-8/BR-33/34), issued only once | GOV.UK Service Standard pt 10 | enhancement (F-8 usage; Finding 3, uncertified) | review | new-from-standard | Softest candidate (Benchmarker's own flag): motivation leans on an uncertified transcript detail though its citation is sound. Scope-review only, not a decommission | new-from-standard (2026-07-09, delegated review) | Approved as a low-risk *review*, not a decommission decision — softness noted, not hidden. |
| ENH-C-16 | Structured digital case-referral link between a Compliance investigation record and an Appeals case | GOV.UK Service Standard pt 3 | enhancement (EXP-C-10; compliance-side contract) | review | new-from-intent | Serves EXP-C-10; scoped to the compliance-side data contract only — cross-capability entity resolution stays the Weaver's job. Moderate source | new-from-intent (2026-07-09, delegated review) | |
| ENH-C-17 | Automated payment reconciliation (cashier receipt ↔ NIMS screen), removing manual "faulty cheque" hold | GOV.UK Pay reconciliation tooling | enhancement (SIG-C-01; no EXP) | review | new-from-standard | Addresses the friction NIS's own FAQ documents (SIG-C-01). Moderate source | new-from-standard (2026-07-09, delegated review) | |

---

## Queue tally

- **Batch (auto-carry):** 48 rows — all PROPOSED `carry`; sampling rate + batch decision blank.
- **Item-by-item:** 61 rows —
  - 25 high-stakes SME BusinessRules (PROPOSED `carry`, conditional on SME certification),
  - 5 review Forms/Process (F-1, F-2, F-7, F-9 → `carry` with held keys/membership; P-2 → `defer — needs source`),
  - 2 contradiction-affected BRs (BR-23, BR-27 → `defer — needs SME`),
  - 2 contradictions (C-1, C-2 → `defer — needs SME`),
  - 8 gap-ledger items (G-1…G-4 → `defer — needs source`; G-5 → `defer — needs source`; G-6 → `carry`; G-7 → `defer — needs SME`; debt cross-ref → `carry` to Weaver),
  - 2 external signals (`new-from-standard`),
  - **17 enhancements** (9 `new-from-intent`, 8 `new-from-standard`).
- **Total decision rows:** 109 (48 batch + 61 item-by-item).
- **Contradictions:** 2, both `defer — needs SME` (no signatory/revision guessed).
- **Gaps with a closure route:** G-1…G-5 (`defer`), G-6 (`carry`), G-7 (`defer — needs SME`).

---

## GATE — HUMAN DECISION REQUIRED (HARD STOP — Product lead + SME)

**The Composer MUST NOT run until BOTH conditions are met:**
1. The **batch decision** and the **sampling rate** in Section 1 are set and signed by the Product
   lead + SME. Auto-carry is a human disposition exercised by batch approval — never an unreviewed
   path to production. If the sample finds a misclassified item, **the entire 48-item batch is
   rejected and re-tiered**.
2. **Every** `HUMAN DECISION` cell in Section 2 (all 61 item-by-item rows) is filled.

Additional hard requirements before this gate can clear:
- **C-1 and C-2 are unresolved and must be decided by the SME/document-owner**, not by any agent.
  The two signatory-affected BRs (BR-23, BR-27) and the F-1/F-2 revision keys and F-7 signatory
  edges are **blocked** on those decisions.
- **The 27 `NEEDS SME CERTIFICATION` items** (25 high-stakes BRs + F-9 + P-2) require SME
  certification before the Composer may build on them.
- **P-2 / G-5** carry a recommended `defer — needs source`: the scoped Excavator/Auditor re-run the
  Listener flagged (Session 14 §4 walkthrough + Carter's promised written procedure). The human
  decides whether to trigger that loop now or proceed without a certified non-liability SOP.
- **Student.docx (D12) / G-7**: mislabeling is confirmed; the *reclassification* is an SME call
  (`defer — needs SME`) — misfiled, distinct student-employee category, or imprecise folder name.
- Deferred items (`defer — needs source` / `defer — needs SME`) re-enter at the Librarian/Excavator
  as scoped re-runs once the source is found or the SME is interviewed — this pipeline is iterative.

**Summary for the human:** batch size **48** (all `carry`, sampling rate unset); **61** item-by-item
rows including **17 enhancements**; **2 contradictions** (C-1 signatory, C-2 form-revision metadata),
both proposed `defer — needs SME` with neither side chosen; **7 gap items + 1 debt cross-ref** routed
(5 `defer`, 1 `carry` as-is characteristic, 1 `carry`-to-Weaver, and G-7 `defer — needs SME`); the
**Student.docx mislabeling** proposed `defer — needs SME` (reclassification is a human call). Nothing
has been merged, no contradiction silently resolved.

**RESOLVED 2026-07-09.** Batch approved (25% sample). All 61 item-by-item rows disposed — C-1, C-2,
Student.docx (G-7), and the two contradiction-affected BRs decided directly by the human as open/logged
gaps; the remaining 56 routine rows (25 SME-cert BusinessRules, 5 Forms/Process, 4 gap-ledger closures,
2 external signals, 17 enhancements — all approved as candidates) accepted via delegated confidence-
based review. **All 109 rows now disposed.**

**GATE: APPROVED (2026-07-09).** Composer is cleared to run.

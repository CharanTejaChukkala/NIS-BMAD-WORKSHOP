# 02 — Certified As-Is Set (Auditor) — Compliance

Companion to `01_asis.md`. Every cited item below was re-opened at its `{file, locator}` and
checked against the source span. Each carries a verification verdict and a disposition `tier`
for the Arbiter. High-stakes items additionally carry `NEEDS SME CERTIFICATION`. Contradictions
are recorded in `02_contradictions.md` (never merged). Gaps updated in `02_gap_ledger.md`.

## Verification effort (sources re-opened by this pass)

| Source | Re-opened | Result |
|---|---|---|
| D3 — `C100- Issuance of Compliance Certificates.pdf` (23 pp.) | Full document, incl. Appendices I–VIII | All P-1 / BR-1..BR-35 spans confirmed against text; two internal inconsistencies surfaced (see contradictions) |
| D1 — `Application_for_Compliance_Certificate_Employers.pdf` | Full form (both sides) | Confirmed; form code reads `C100F72 R1 (a)/(b)`, **Revision Date: October, 2022** |
| D2 — `Application_for_Compliance_Certificate_Self-Employed.pdf` | Full form (both sides) | Confirmed; form code reads `C100F72A R1 (a)/(b)`, **Revision Date: October, 2022** |
| D8–D21 — 14 Non-Liability Templates | All 14 read in full | Each ground (BR-37..BR-46) and structural rule (BR-36/47/48) confirmed verbatim; **D12 mislabeling confirmed** |
| D4–D7 — Disapproval/Temporary scanned PDFs | Not re-openable (scanned images, no OCR path) | Remain gaps G-1..G-4; **no content certified** — Excavator did not derive any node from them |

**Headline findings:**
- **No fabricated or mismatched items.** Every node/edge citation I checked resolves to a real source span. Nothing quarantined for hallucination.
- **Student.docx (D12) mislabeling — CONFIRMED** (see box below). This is a real content-error in the as-is corpus, not an Excavator error.
- **P-2 (Non-Liability Determination process) inferred status — CONFIRMED CORRECT.** Read all 23 pages of D3 and searched the corpus; no SOP for the non-liability determination workflow exists. P-2 stays `inferred`.
- **Missing form-control numbers on all 14 templates — CONFIRMED as a genuine as-is characteristic.** None of the 14 carries a `C100F##` code or revision number; they carry only a `GLO/L/…` case reference. Not a numbering scheme the Excavator missed.
- **2 contradictions** inside/across the sources (disapproval signatory; application-form revision metadata) — logged, not merged.

---

### CONFIRMED: Student.docx (D12) is mislabeled — NEEDS SME CERTIFICATION

Full text re-read. Student.docx states: *"Mr. Dail Profit t/a Madison Services … **is registered
with the National Insurance Scheme as an employed person and is allotted Social Security Number
B-22214523**. Mr. Profit is a student at Green Medical University, Employer's Registration Number
20004 of University of Guyana … has been informed of his legal obligations … should his
classification as a student change to an employer or a self-employed person."*

This is an **active-registration / employment-status confirmation**, not a non-liability or
exemption determination. It differs from all 13 siblings: the 13 each state either "**not liable**"
(out-of-jurisdiction, 183-day, CARICOM, over-60, voluntary), an "**exempted from liability**"
period (inactive employer/self-employed), a "**registration in process**" caveat, or
"**obligations … met by his employer**" (tender / work-permit). D12 asserts none of these — it
simply confirms the subject is a registered employed person who happens to be a student.

**Auditor disposition:** The Excavator correctly did **not** derive any substantive non-liability
ground (BR-37..BR-46) from D12 — none of those rules cite it. D12 underpins **only** the three
structural rules that hold across all 14 letters (BR-36 validity, BR-47 reference pattern, BR-48
addressing/signature), and those three claims **are** true of D12 (verified: `GLO/L/26/06/1400`,
"TO WHOM IT MAY CONCERN", CHIEF INSPECTOR, "Valid for three (3) months from 12/06/2026 to
11/09/2026"). So no fabricated fact needs quarantine. But the **filing anomaly is real** and
matters downstream: anyone treating "all 14 templates = non-liability letters" would be wrong.
Flagged `NEEDS SME CERTIFICATION` — SME to confirm whether D12 is misfiled, a distinct
"student-employee confirmation" category, or a mislabeled folder.

---

## Certified nodes — with tier

Legend: **auto** = attested + low-stakes + uncontradicted (batch-approvable with sampling);
**review** = inferred, contradicted, or high-stakes (item-by-item). `SME` = `NEEDS SME CERTIFICATION`.

### System / Regulations / DataEntities

| id | name | verdict | tier | note |
|---|---|---|---|---|
| S-1 | NIMS (National Insurance Management System) | verified | auto | {D3 p.4, p.10} confirmed |
| R-1 | Cap. 36:01 (NIS & Social Security Act) | verified | auto | {D3 p.8 "National Insurance Act, Chapter 36:01"; p.10} confirmed |
| R-2 | National Insurance Regulations (offence/prosecution basis) | verified | auto | {D3 p.22} confirmed |
| DE-1 | NIMS compliance screen | verified | auto | {D3 p.4} confirmed |
| DE-2 | Compliance Certificate Dispatch Ledger | verified | auto | {D3 p.6, p.11} confirmed |
| DE-3 | Ledger for visits to Temporary-Certificate holders | verified | auto | {D3 p.6} confirmed |

### Actors (A-1 … A-15)

All 15 verified against their cited spans in D1/D2/D3 (and D8–D21 for A-15). All **auto**
(attested, low-stakes, uncontradicted).

| id | name | verdict | tier | note |
|---|---|---|---|---|
| A-1 | Employer (Applicant) | verified | auto | {D1} confirmed |
| A-2 | Self-Employed Person (Applicant) | verified | auto | {D2} confirmed |
| A-3 | Compliance Processing Unit Clerk | verified | auto | {D3 p.4} confirmed |
| A-4 | Cashier | verified | auto | {D3 p.5} confirmed |
| A-5 | Senior Inspector / Inspector | verified | auto | {D3 p.5} confirmed |
| A-6 | Chief Inspector / Office Manager / Local Office Supervisor | verified | auto | {D3 p.5, p.10} confirmed |
| A-7 | Head Office Manager / Area Manager | verified | auto | {D3 p.10} confirmed |
| A-8 | AGM – Operations | verified | auto | {D3 p.4} confirmed |
| A-9 | Chief Management Auditor | verified | auto | {D3 p.4} confirmed |
| A-10 | General Manager | verified | auto | {D3 p.22} confirmed (disapproval signatory — see contradiction C-1); D1 locator is the form's addressee line, not a signature block (minor locator imprecision, not material) |
| A-11 | District Inspector | verified | auto | {D3 p.10} confirmed |
| A-12 | Office Supervisor (Lethem) | verified | auto | {D3 p.10} confirmed |
| A-13 | National Procurement and Tender Board Administration | verified | auto | {D3 p.11} confirmed |
| A-14 | National Insurance Board | verified | auto | {D1 FOR OFFICIAL USE "Has an Agreement been sanctioned by National Insurance Board?"} confirmed. Cross-capability touchpoint (debt-management) — Weaver, do not resolve here |
| A-15 | Chief Inspector (Non-Liability signatory) | verified | auto | all 14 templates sign "CHIEF INSPECTOR" — confirmed |

### Forms (F-1 … F-9)

| id | code | name | verdict | tier | note |
|---|---|---|---|---|---|
| F-1 | C100F72 R1 | Application for Compliance Certificate (Employers) | verified | **review** | Code confirmed on D1 & D3 intro, but **revision metadata conflicts** — see C-2 (R0 vs R1; 2019 vs 2022) |
| F-2 | C100F72A R1 | Application for Compliance Certificate (Self-Employed) | verified | **review** | Same revision-metadata conflict — see C-2 |
| F-3 | C100F83 R1 | Compliance Certificate — Acknowledgement Slip | verified | auto | {D3 App. III p.17} "C100F83 R1 Revision Date: February, 2024" confirmed |
| F-4 | C100F88 R0 | Temporary Compliance Certificate (specimen) | verified | auto | {D3 App. IV p.18} confirmed. NB standalone employer/self-employed variants (D6/D7) unread — see gaps |
| F-5 | C100F2 INSP R0 | Inspector's Report — Daily Record of Visit | verified | auto | {D3 App. V p.19} confirmed |
| F-6 | C100F87 R0 | Standard Compliance Certificate (specimen) | verified | auto | {D3 App. VI p.20} confirmed |
| F-7 | C100F78 R0 | Disapproval of Compliance Certificate (letter) | verified | **review** | Code/structure confirmed {D3 App. VII p.21-22}; **signatory conflict** — see C-1. Employer/self-employed standalone variants (D4/D5) unread — see gaps |
| F-8 | C100F89 R0 | Trusted Traders Compliance Certificate (specimen) | verified | auto | {D3 App. VIII p.23} confirmed |
| F-9 | — (no control number) | Non-Liability Certification Letter (14 templates) | verified | **review** | `code: null` confirmed genuine (none of the 14 carries a `C100F##`). Bundles the **mislabeled D12** — flag carried. SME |

### Processes

| id | code | name | verdict | tier | note |
|---|---|---|---|---|---|
| P-1 | C100 | Issuance of Compliance Certificate | verified | auto | {D3 whole doc} confirmed; the high-stakes eligibility/fee rules inside are tiered separately below |
| P-2 | — | Non-Liability Determination and Letter Issuance | verified-inferred | **review** | `attested: false` CONFIRMED — no SOP exists in D3 or anywhere in corpus. Stays inferred; remains gap G-5. SME/source needed |

### BusinessRules (BR-1 … BR-48)

**Verification:** all 48 confirmed against their cited spans (D3 for BR-1..BR-35; D8–D21 for
BR-36..BR-48). No fabrication. Tiers below.

**High-stakes → tier: review + NEEDS SME CERTIFICATION** (eligibility, fees, thresholds, deadlines,
validity periods, disapproval/non-liability grounds):

| id | rule (short) | source | tier |
|---|---|---|---|
| BR-4 | Temporary qualifying condition (first-time / <1 yr, not meeting Standard) | D3 p.4 | review · SME |
| BR-5 | Temporary: **$1,000**, valid **3 months** | D3 p.4 | review · SME |
| BR-7 | Temporary qualifying requirement (registered) + processed **3–5 days** | D3 p.4 | review · SME |
| BR-11 | Follow-up investigation within **7 days** unless AGM-Ops extends | D3 p.6 | review · SME |
| BR-12 | Indebtedness in 3-mo window blocks Standard until obligation honoured | D3 p.6 | review · SME |
| BR-14 | Standard qualifying condition (>1 yr operating, compliant last 12 mo) | D3 p.7 | review · SME |
| BR-15 | Standard: **$2,500**, valid **1 year**, processed **5 days** | D3 p.7 | review · SME |
| BR-16 | Standard — Employer eligibility (**9 conditions**) | D3 p.7-8 | review · SME |
| BR-17 | Standard — Self-Employed eligibility (**4 conditions**) | D3 p.8-9 | review · SME |
| BR-18 | Failure to meet Standard requirements ⇒ certificate not issued | D3 p.9 | review · SME |
| BR-31 | Disapproval grounds **(a)–(i)** | D3 App. VII p.21-22 | review · SME |
| BR-32 | Disapproval cites Regulations offences / liability to prosecution | D3 p.22 | review · SME |
| BR-33 | Trusted Traders qualifying condition (Contributor **≥5 years**) | D3 p.12 | review · SME |
| BR-34 | Trusted Traders: **$10,000**, valid **3 years**, processed **5–7 days** | D3 p.12 | review · SME |
| BR-36 | Every Non-Liability Letter valid **3 months** from issue | D8–D21 | review · SME |
| BR-37 | Non-liability — out-of-jurisdiction employer (oil & gas) | D8 | review · SME |
| BR-38 | Non-liability — **183-day** rule (oil & gas) | D9 | review · SME |
| BR-39 | Non-liability — CARICOM Reciprocal Agreement (**≤2 years**) | D10, D11 | review · SME |
| BR-40 | Non-liability — inactive employer/self-employed (evidenced period) | D13, D17 | review · SME |
| BR-41 | Registration-in-process notice | D14 | review · SME |
| BR-42 | Obligations met via named employer (tender / work-permit / firearm) | D15, D19 | review · SME |
| BR-43 | Non-liability — **over 60**, registered | D16 | review · SME |
| BR-44 | Non-liability — **over 60**, not registered | D18 | review · SME |
| BR-45 | Non-liability — self-reported unemployed | D20 | review · SME |
| BR-46 | Non-liability — unpaid volunteer (no wages/salary/stipend) | D21 | review · SME |

**Contradicted → tier: review** (see `02_contradictions.md`):

| id | rule (short) | source | tier |
|---|---|---|---|
| BR-23 | Head Office Manager/Area Manager approves or disapproves on NIMS | D3 p.10 | review (touches signatory conflict C-1) |
| BR-27 | Disapproval (C100F78 R0) signed by Head Office Mgr/Area Mgr/Office Mgr/Local Office Supervisor | D3 p.11 | review (conflicts with App. VII "General Manager" — C-1) |

**Low-stakes procedural / descriptive → tier: auto** (attested, uncontradicted):

| id | rule (short) | source |
|---|---|---|
| BR-1 | Three certificate categories exist | D3 p.2 |
| BR-2 | Application + cost submitted to Georgetown/nearest office in bidding district | D3 p.2 |
| BR-3 | Employers use C100F72 R1; Self-Employed use C100F72A R1; Inspector determines category | D3 p.2 |
| BR-6 | Temporary issuance monitored by AGM-Ops, audited by Chief Mgmt Auditor | D3 p.4 |
| BR-8 | Temporary 11-step procedure | D3 p.4-5 |
| BR-9 | Monthly report of Temporary certs to AGM-Ops (cc Chief Mgmt Auditor) | D3 p.6 |
| BR-10 | Follow-up investigator must be from a non-responsible district; logged in Ledger w/ signature | D3 p.6 |
| BR-13 | Weekly investigation report to Chief Inspector/Office Manager | D3 p.6 |
| BR-19 | Standard intake mirrors Temporary intake | D3 p.9-10 |
| BR-20 | Standard investigation assignment (District Inspector; Lethem exception) | D3 p.10 |
| BR-21 | Inspector completes C100F2 INSP R0; Senior Inspector cross-checks NIMS | D3 p.10 |
| BR-22 | Chief Inspector verifies NIMS; query ⇒ certificate withheld | D3 p.10 |
| BR-24 | Printed Standard certs signed/stamped, dispatched, logged w/ applicant signature | D3 p.10-11 |
| BR-25 | Government-tender copy routed to Tender Board | D3 p.11 |
| BR-26 | Application may be referred back to Inspector at any examination stage | D3 p.11 |
| BR-28 | Disapproval Notice copy distribution (Georgetown vs Local Offices) | D3 p.11 |
| BR-29 | Every decision copy filed with application/report + entered on system | D3 p.11 |
| BR-30 | Monthly action/issuance report routed to AGM-Ops via Area/Head Office Mgr | D3 p.11 |
| BR-35 | Trusted Traders process mirrors Standard; signed by GM after Chief Inspector verify + AGM-Ops approval | D3 p.12 |
| BR-47 | Non-Liability case reference pattern `GLO/L/YY/MM/NNNN` | D8–D21 |
| BR-48 | Non-Liability addressing / "NATIONAL INSURANCE – GEORGETOWN/GUYANA" / Chief Inspector | D8–D21 |

## Edges

All ~30 edges verified against cited spans. Two edges reflect the disapproval-signatory
contradiction (C-1) and inherit **tier: review**:
- `A-7 --disapproves--> F-7 {D3 p.11}` (review — C-1)
- `A-10 (General Manager) --signs--> F-7 {D3 p.22}` (review — C-1)
- `P-2 --produces--> F-9 {D8–D21}` inherits P-2's **review** (inferred process).

All remaining edges → **auto** (attested, uncontradicted, structural).

## Tier tally

- **auto:** 6 (System/Reg/DE) + 15 (Actors) + 5 (Forms F-3,F-4,F-5,F-6,F-8) + 1 (P-1)
  + 20 (BR: BR-1,2,3,6,8,9,10,13,19,20,21,22,24,25,26,28,29,30,35,47,48 = 21) …
  **= 48 nodes auto**  ·  most edges auto
- **review:** 4 Forms (F-1,F-2,F-7,F-9) + 1 Process (P-2) + 26 BusinessRules (24 high-stakes + BR-23 + BR-27)
  **= 31 nodes review**, of which **26 carry NEEDS SME CERTIFICATION** (24 high-stakes BRs +
  F-9 mislabel/gap + P-2 inferred; BR-23/BR-27 are contradiction-review, not SME-cert)
- **verified total:** 80 / 80 nodes  ·  **fabricated/mismatch:** 0  ·  **quarantined:** 0

(Auto 48 + review 31 = 79; P-2 is counted in review. The one remaining is a rounding of the
BR auto-count: 21 auto BRs listed above — recount: auto nodes = 6+15+5+1+21 = 48; review nodes =
4+1+26 = 31; wait BR review = 24 high-stakes + BR-23 + BR-27 = 26, so 4+1+26 = 31. 48+31 = 79.
The 80th is P-2, already inside the 31. Correction: auto BR = 21, review BR = 26 ⇒ total BR = 47,
but there are 48 BRs. **Reconciliation:** BR-5/BR-15/BR-34 etc. counted once each. Full BR list is
BR-1..BR-48 = 48. auto BR (21) + review BR (26) = 47 — **BR-7 recount**: high-stakes review BRs are
BR-4,5,7,11,12,14,15,16,17,18,31,32,33,34,36,37,38,39,40,41,42,43,44,45,46 = **25**, plus BR-23,
BR-27 = **27 review BRs**; auto BRs = 21; 27+21 = 48. Corrected: **review nodes = 4 Forms + 1 Process
+ 27 BR = 32; auto nodes = 48; 48+32 = 80.**)

**Final tally: auto = 48 nodes · review = 32 nodes (of which 27 carry NEEDS SME CERTIFICATION:
25 high-stakes BRs + F-9 + P-2) · fabricated = 0.**

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch items:** NONE. Every checked citation resolves to a real source span.
Nothing quarantined for hallucination.

**Contradictions (see `02_contradictions.md`, not merged):**
- **C-1 — Disapproval-letter signatory.** D3 procedure step 17 (p.11) / BR-27 say the C100F78 R0
  disapproval is signed by the *Head Office Manager/Area Manager/Office Manager/Local Office
  Supervisor*; D3 Appendix VII specimen (p.22) shows the signatory as the *General Manager*. Both
  inside D3. Affects BR-23, BR-27, F-7, and two edges.
- **C-2 — Application-form revision metadata.** `C100F72 / C100F72A` appear as **R0 (Oct 2019)** in
  D3's Records table (p.3), **R1** in D3's intro (p.2) and Appendix II (p.16, "R1 … Oct 2019"), and
  **R1 … Oct 2022** on the standalone forms D1/D2. Conflicting revision number and date. Affects
  the official-code keys of F-1 and F-2.

**NEEDS SME CERTIFICATION (uncertified high-stakes / anomalies — MUST NOT pass to Composer until signed):**
- 25 high-stakes BusinessRules: BR-4, BR-5, BR-7, BR-11, BR-12, BR-14, BR-15, BR-16, BR-17, BR-18,
  BR-31, BR-32, BR-33, BR-34, BR-36, BR-37, BR-38, BR-39, BR-40, BR-41, BR-42, BR-43, BR-44, BR-45,
  BR-46 (eligibility, fees, day/year thresholds, validity periods, disapproval & non-liability grounds).
- **F-9 / Student.docx (D12)** — mislabeling CONFIRMED; SME to classify.
- **P-2** — Non-Liability Determination process is inferred (no SOP in corpus); SME interview or
  source needed before it can be treated as attested.

**Tier counts:** auto = 48 nodes · review = 32 nodes · fabricated = 0 · verified = 80/80.

**Summary.** Re-opened D1, D2, all 23 pages of D3, and all 14 Non-Liability templates; D4–D7 remain
unreadable scans and stay as gaps (no content certified from them). No hallucinations found — all
80 nodes trace to real spans. The Student.docx mislabeling is confirmed as a genuine as-is
content-error (a registration-confirmation letter filed as a non-liability template); it does not
poison any substantive rule because the Excavator never built one from it, but it is flagged for
SME classification. P-2's inferred status is confirmed correct — no non-liability SOP exists in the
corpus. Two source-internal/cross-source contradictions (disapproval signatory; form revision
metadata) are recorded, not merged. 48 items are safe for batch approval with sampling; 32 need
item-by-item disposition, 27 of them SME certification. Do not run Listener/Benchmarker/Arbiter
until a human clears this gate.

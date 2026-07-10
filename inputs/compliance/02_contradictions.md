# 02 — Contradictions (Auditor) — Compliance

Conflicts found while verifying `01_asis.md` against sources. Per the golden guardrail,
contradictions are **surfaced, never merged**. Both sides are recorded verbatim with their
`{file, locator}`. The human/SME decides; the Auditor does not pick a winner.

---

## C-1 — Who signs the Disapproval of Compliance Certificate (C100F78 R0)?

Two different signatory authorities for the *same* disapproval letter, **both inside D3**.

| Side | Source span | Signatory stated |
|---|---|---|
| A | D3, p.11, procedure step 17: *"Applicants whose applications were not approved are issued with Form C100F78 R0 – Disapproval of Compliance Certificate, **which is signed by the Head Office Manager/Area Manager/Office Manager/Local Office Supervisor**"* | Head Office Manager / Area Manager / Office Manager / Local Office Supervisor |
| B | D3, p.22, Appendix VII specimen — signature block: *"NATIONAL INSURANCE – GUYANA … **General Manager** … C100F78 R0"* | General Manager |

**Impact:** BR-27 (records side A), BR-23 (approval/disapproval authority on NIMS), node F-7, and
edges `A-7 --disapproves--> F-7 {p.11}` and `A-10 (General Manager) --signs--> F-7 {p.22}`. The
Excavator captured **both** facts without flagging the conflict; the Auditor now surfaces it.
Not merged. SME to confirm the authoritative signatory (and whether "General Manager" on the
specimen is a legacy artifact or the current authority).

---

## C-2 — Revision number / revision date of the two application forms (C100F72, C100F72A)

The official-code revision suffix and revision date disagree across four spans (three of them
inside D3).

| Source span | C100F72 (Employers) | C100F72A (Self-Employed) | Revision date |
|---|---|---|---|
| D3, p.3, §0.7 Records table | `C100F72 R0` | `C100F72A R0` | October, 2019 |
| D3, p.2, §0.1 Introduction | `C100F72 R1` | `C100F72A R1` | (none stated) |
| D3, p.16, Appendix II (specimen footer) | — | `C100F72A R1` | October, 2019 |
| D1 standalone form footer | `C100F72 R1 (a)/(b)` | — | **October, 2022** |
| D2 standalone form footer | — | `C100F72A R1 (a)/(b)` | **October, 2022** |

**Impact:** Entity keying. `CLAUDE.md` states entity keys = official codes, so a stable revision
suffix matters. The Excavator keyed F-1 as `C100F72 R1` and F-2 as `C100F72A R1` (matching the
intro, Appendix II, and the standalone forms). That choice is defensible, but the Records table's
`R0` and the 2019-vs-2022 date split are unresolved. Not merged. SME/document-owner to confirm the
current revision (likely `R1`, Oct 2022 standalone) and treat D3's Records table (`R0`, 2019) as a
stale internal reference — but this must be a human decision, not an Auditor merge.

---

## Non-contradictions checked and cleared (recorded for transparency)

- **Disapproval closing salutation.** Appendix VII (F-7) closes *"Yours sincerely"*; the 14
  Non-Liability letters (F-9) close *"Yours faithfully."* These are **different documents** — not a
  contradiction.
- **"NATIONAL INSURANCE – GEORGETOWN" vs "– GUYANA"** in the Non-Liability letters. Both forms
  appear across the 14 templates (e.g. GEORGETOWN on D8/D13; GUYANA on D16/D18/D21). Recorded by
  BR-48 as a known variance, not a conflict.
- **`OPS: 2/1/43` prefix.** Surfaced in the search snippet for Unemployed.docx (D20) but not in the
  full-body read of D18/D20; likely a header/text-box element. Minor extraction variance, not a
  content contradiction. No high-stakes rule depends on it.

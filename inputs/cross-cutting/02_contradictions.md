# 02 — Contradictions: cross-cutting (Auditor)

Every conflict found across (or within) sources. Per the standing guardrail, contradictions are
**surfaced, never merged or silently picked**. Both source values and both citations are recorded.
Where a human has already dispositioned a conflict, the disposition is noted but not re-opened.

**2026-07-08c note:** conflict #4 is now **adjudicable** — this pass the Auditor re-opened the statute
in `docs/cap36-01-fulltext.txt` and confirmed the D12 side (BR-56) verbatim. Conflicts #1–#3 unchanged.

---

## 1. FRM-3 field #37 "Email Address of Employer" — Required vs Optional (RESOLVED, audit-trail only)

| Source | Value | Citation |
|---|---|---|
| D9 — `NIS_Guyana_Forms_Field_final.xlsx` | **Required** | `{D9, sheet 'F2_Employed_Reg', field #37}` |
| D10 — `NIS_Guyana_Forms_Field_Reference_Final.xlsx` | **Optional** | `{D10, sheet 'F2_Employed_Reg', field #37}` |

**Human disposition (2026-07-08):** resolved to **Optional**; `01_asis.md` reflects Optional; gap ledger
item 12 CLOSED. Not re-opened. D11 flattening means it cannot arbitrate.

---

## 2. DE-85 penalty-% column vs raw `LIST_OF_CONTRIBUTION_VALUES.TXT` — RESOLVED for the 1997 mismatch (human decision 2026-07-08)

Ceilings and standard rates match exactly across every period; the penalty-% column differed for
11-JUN-1997→30-NOV-1997 (DE-85 single row 1.88% vs raw `.TXT` 1.79% then 1.88%) and several later
"Various" spans. **Human decision:** raw production dump authoritative; `01_asis.md` DE-85 now splits the
1997 row (11-JUN→17-SEP 1.79% / 18-SEP→30-NOV 1.88%) — confirmed reflected. DE-85 stays `review` + SME.
**Still open:** "Various" spans (2007/2012/2017-2019) — residual gap (ledger item 19).

---

## 3. DE-96 vs DE-103 — local-office count (15 vs 14), FD "Camp & Bent Streets" — RESOLVED (human decision 2026-07-08)

| Source | Value | Citation |
|---|---|---|
| DE-96 (`NIS_LOCAL_OFFICES`) | **15** offices, incl. `FD` Camp & Bent Streets | `{D9, REF17_System_Tables, rows 95-110}` |
| DE-103 (`TB_OFF_DIV`) | **14** offices mapped to a Division; `FD` **absent** | `{D9, REF31_TB_Tables_Batch4, rows 6-20}` |

**Human disposition:** not a data-quality gap — by design. NIS's structure is **14 regional/local
offices + 1 Head Office** (Camp & Bent Streets, Georgetown) = 15 total, consistent with the Scout's
orientation briefing (`00_context.md`: "Georgetown head office plus 14 regional local offices").
`FD` is the **Head Office**, correctly absent from `TB_OFF_DIV` because that table maps *regional*
offices to their administrative Division — Head Office sits above the regional-division structure,
it doesn't belong to one. `DE-96` (15, includes HQ) and `DE-103` (14, regional-only) are both correct;
they simply enumerate different populations. No correction needed to either table. Gap ledger item 16
CLOSED with this explanation.

---

## 4. Sickness-benefit claim deadline — statutory "14 days" (D12, VERIFIED) vs operational "1 month" (D9/FRM-35) — RESOLVED (human decision 2026-07-08)

| Source | Value | Citation | Verification (2026-07-08c) |
|---|---|---|---|
| D12 — Cap. 36:01 Act (statute) | Sickness / injury / constant-attendance benefit must be claimed **"not later than fourteen days"** from the earliest day claimed; the General Manager may extend, for proven distant-geographic-location difficulty only, up to a maximum of **6 months** | `{D12, Claims and Payments Regulations, reg. 14(1)(a)}` → **BR-56** | **VERIFIED verbatim** — `docs/cap36-01-fulltext.txt`, reg 14(1)(a): "in the case of sickness benefit or injury benefit, or constant attendance benefit not later than fourteen days from the earliest day in respect of which the claim is made … but any such extension shall not be for more than six months." Also BR-57 (reg 14(2)(a): 10-day sickness backdating) verified. |
| D9 — `NIS_Guyana_Forms_Field_final.xlsx` (FRM-35 short-term eligibility deck) | **"Submit Within 1 Month"** (disqualified after 6 months) | `{D9, sheet 'F34_ShortTerm_Eligibility', field 53}` | **Unverified** (D9 interior not re-openable by the Auditor). |

**Assessment (upgraded this pass):** this is no longer an extraction-vs-extraction conflict. The statutory
figure is now **verified**: the operative legal deadline for a sickness-benefit claim is **14 days** (with a
6-month cap only for geographic-distance hardship). The D9 operational-guide figure of **1 month** diverges
from the verified statute and is likely an operational/administrative practice (or a training-deck
simplification), not the legal deadline. The 6-month outer bound agrees.

**Human disposition:** go with the **operational document** — FRM-35's "1 month" is treated as the
practically-followed figure going forward; the human reviewer's assessment is that the 14-day statutory
text (BR-56) may simply be outdated relative to current NIS practice (the Act carries amendments back to
1969, and administrative practice can drift from an old provision without a formal amendment). Both
values are kept on record for the audit trail: BR-56 remains the certified **letter of the law** (verified
verbatim against the Act); FRM-35's "1 month" is the value the Composer/downstream stages should treat as
the **operative as-is practice** unless a future SME re-confirms the statute is actively enforced as
written. Not merged into a single value — both stay in the graph, distinctly tagged, per the standing
"contradictions are surfaced, never merged" guardrail.

---

## Observation (not a hard contradiction) — statutory rules corroborate D9 value tables (D12 side now VERIFIED)

- **BR-70** (widow/widower 50%, orphan 33.33%) ↔ **DE-95** (WID/WDR 50.00%, ORP 33.33%, CHI 16.67%) — match
  (edge E-45). BR-70's Schedule II structure verified this pass.
- **BR-62/BR-66** (pension base 30%/40% + 1% per 50 contributions, cap 60%) ↔ **DE-98** (TB_PEN_PERCENT) —
  match (edge E-46). BR-62/66 verified verbatim this pass (Benefit Regs reg 4, reg 8).
- **BR-27/BR-28** (VC 100 contributions; ~52-week deadline) ↔ **FRM-44/FRM-46** (100 contribs, 1-year) —
  match (edge E-58). BR-27/28 verified-indirect (Persons Abroad & VC Regs container confirmed via Index).
- **BR-38** (contribution = actuarial % of insurable income) ↔ **DE-85** — same concept (edge E-57).

No value conflict. The D12 side of each is now verified/verified-indirect — genuine cross-source
corroboration for the Weaver/Composer to treat as one canonical concept.

## Observation (carried forward) — two contribution-rate representations

DE-77 (`TB_CONTRIB`, structure-only from D3) and DE-85 (`LIST_OF_CONTRIBUTION_VALUES`, values from D9
REF6 / raw `.TXT`) describe the same concept from different files; no conflicting values. Flagged for the
Weaver/Composer to reconcile as one canonical contribution-rate entity; not a contradiction.

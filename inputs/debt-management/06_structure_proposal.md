GATE: APPROVED (2026-07-09) — architect approved all structural choices in sections A through E as
proposed, including the synthesized cross-journey sequence (J-EST→J-ENTRY→J-RECOVER→{J-AGREE|
J-WAIVER|J-COURT}, J-PAY anytime) and the C_GOV governance grouping. Composer's to-be graph is
validated for projection; Projector cleared.

# 06 — Structure Proposal (Composer) — Debt Management

**For the architect gate.** Rule *content* in `06_tobe.json` traces to the approved decision log
(`05_decision_log.md`) — that part is *application*, not design. **This document is the part the
Composer proposes and does not decide:** how touchpoints sequence into journeys, how processes group
under capabilities, and where capability boundaries fall. Each choice below is stated explicitly with
a one-line rationale so a human architect can **approve, change, or reject** it. Nothing here is
presented as decided. The graph is **not** validated for projection until this file is signed off.

Derived from debt-management's own certified content (D1 Overview deck, D2 agreement-entry, D3
employer-entry, D4 self-employed-entry, D5 court-action) — the `benefits` slice was consulted only as
a shape reference, not copied.

---

## A. Persona choices (7)

| # | Persona | Grouping choice | Rationale |
|---|---|---|---|
| A1 | `employer` (ext) | ACT-16 as its own persona | The employer is the debtor subject of a distinct case-entry path (NPGLE) and rule set; separating it from self-employed lets the employer-only BR-24 Active-status clause attach cleanly. |
| A2 | `selfemployed` (ext) | ACT-17 as its own persona | Mirror of A1: distinct case-entry path (NPGLS), distinct screens (DE-15, DE-22), and the BR-24 Active clause explicitly does *not* apply. |
| A3 | `dmu` (int) | Recovery Manager + Debt Analyst + Senior Debt Analyst + DMU (ACT-1/2/3/5) | These four are one operational unit acting jointly across establishment, entry, recovery and court; collapsing them avoids four near-identical single-actor personas. **Reviewable:** an architect may prefer Debt Analyst vs Senior Debt Analyst split for court-role granularity. |
| A4 | `compliance` (int) | Compliance Dept + Inspector (ACT-4/6) | They own the upstream establishment/investigation handoff and the compliance-certificate dependency (EN-10); grouped as the debt-establishment origin. |
| A5 | `authority` (int) | Finance Controller + Chairman + Subcommittee + Agreement Committee + GM (ACT-7/8/9/10/11) | All are approval/governance authorities (rate supply, waiver decision, agreement determination). **Reviewable:** the Agreement Committee could instead sit with `dmu` if the architect sees agreements as operational, not governance. |
| A6 | `court` (ext+int) | Legal Advisor + Clerk + Magistrate + Bailiff + Police + Defaulter/Defendant (ACT-12/13/14/15/20/19) | The court-process participants form one journey population; bundling the external court actors with the defendant keeps the litigation journey coherent. **Reviewable:** the Defaulter/Defendant (ACT-19) is arguably a debtor, not court staff — could move to `employer`/`selfemployed`. |
| A7 | `cashier` (int) | ACT-18 as its own persona | Receipting is a distinct function with its own rules (BR-22/23) and enhancements (EN-1/2). **Caveat:** ACT-18 is a `review`/weakly-attested actor (named only in intent-adjacent narration) — if the architect rejects its as-is standing, this persona reduces to an EN-1/EN-2 enhancement role. |

**Structural claim (not a fact):** modelling employer and self-employed as separate *personas* rather
than as two values of one "debtor" persona is a proposal. The alternative (one `debtor` persona, path
chosen inside the journey) is equally defensible.

## B. Journey structure (8) — grouping & sequence

The debt lifecycle is proposed as a chain of eight journeys. The sequence below is the Composer's
proposed end-to-end flow; branch points are noted.

| # | Journey | Persona | Touchpoint sequence (proposed order) | Rationale for the grouping/order |
|---|---|---|---|---|
| B1 | **J-EST** Establish & calculate the debt | compliance | T-EST1 handoff → T-EST2 presumptive report/investigation → T-EST3 real-debt calc | Follows D1's own narrated order (Responsibility → Establishing Debt → Calculate Real Debt). Placed first because everything downstream keys off the calculated real debt. |
| B2 | **J-ENTRY-EMP** Enter & approve employer case | employer | T-ENTE1 verify → T-ENTE2 enter → T-ENTE3 approve/print | Matches D3's "BEFORE ENTERING" → "ENTERING" → "APPROVING" structure exactly. |
| B3 | **J-ENTRY-SE** Enter & approve self-employed case | selfemployed | T-ENTS1 verify → T-ENTS2 enter → T-ENTS3 approve/print | Matches D4; kept parallel to B2 so the BR-24 scope difference and DE-15 open item are visible per-persona. |
| B4 | **J-RECOVER** Monitor, categorize & escalate | dmu | T-REC1 monitor/categorize → T-REC2 notice sequence → T-REC3 (system) reminders | Follows D1 "3. To monitor…" then "4 Debt recovery mechanisms". T-REC3 is a system-initiated notification touchpoint (mirrors the benefits notification pattern). |
| B5 | **J-AGREE** Negotiate & record installment agreement | authority | T-AGR1 negotiate → T-AGR2 record in NIMS → T-AGR3 approve | Follows D1 "F. Enter into an Agreement" + D2 entry/approval. Positioned as an escalation branch off J-RECOVER (non-settlement path). |
| B6 | **J-WAIVER** Decide an interest waiver | authority | T-WAI1 request & decide | A single-touchpoint governance journey. **Reviewable:** could fold into J-EST (interest is established there) or J-AGREE; kept separate because it is a distinct statutory-discretion decision (s.44(4)) with its own enhancement (EN-8). |
| B7 | **J-COURT** Pursue court action & enforce | court | T-CRT1 pre-filing/service → T-CRT2 file Plaint → T-CRT3 serve/interface → T-CRT4 hearing/judgment → T-CRT5 Writ/enforce | Follows D5 sections 1–7 verbatim in order. The terminal escalation path. |
| B8 | **J-PAY** Receipt payment & clear case | cashier | T-PAY1 receipt → T-PAY2 assign & auto-clear | Cross-cutting: payments can post at any lifecycle stage. Placed last but flagged as **non-linear** — it is not "after" court, it runs alongside B4–B7. |

**Proposed cross-journey flow (a proposal, not an extracted fact):**
`J-EST → J-ENTRY-(EMP|SE) → J-RECOVER → {J-AGREE | J-WAIVER | J-COURT}`, with **J-PAY** attachable at
any point. The as-is corpus narrates these as separate documents and does not assert one master
end-to-end sequence — this ordering is the Composer's synthesis and is the single most reviewable
claim in this file.

**Branch decisions to confirm:**
1. Are employer and self-employed entry genuinely two journeys, or one journey with a persona branch? (B2/B3)
2. Should J-WAIVER be its own journey or a branch of J-EST/J-AGREE? (B6)
3. Is J-PAY correctly modelled as a parallel/any-time journey rather than a sequential terminal step? (B8)

## C. Touchpoint-ordering choices

| Choice | Rationale | Reviewable? |
|---|---|---|
| Verify → Enter → Approve within both entry journeys | Directly mirrors the D3/D4 document section order | Low risk — source-ordered |
| Notice sequence collapsed into one touchpoint (T-REC2) with the A→B→C→D→E order inside it, rather than five touchpoints | Keeps the escalation as one recognizable sequence; the C-4 cosmetic lettering normalization applies inside it | Could be exploded into 5 touchpoints if the architect wants each notice as its own step |
| T-REC3 reminders as a `system`-initiated touchpoint | Reflects EN-3/EN-4 automated, served-date-driven reminders (an enhancement, not as-is) | If EN-3/EN-4 are de-scoped, this touchpoint disappears |
| Court action as 5 sequential touchpoints (T-CRT1..5) | D5 is genuinely a 7-step linear legal procedure; 5 touchpoints compress it faithfully | Low risk — source-ordered |
| T-PAY2 auto-clear as a `system` touchpoint | EN-1 auto-clear is system-initiated; as-is BR-23 leaves the case open | If EN-1 de-scoped, this reverts to a manual close |

## D. Capability boundaries (8) — grouping choices

| # | Capability | Processes under it | Boundary rationale | Reviewable tension |
|---|---|---|---|---|
| D1 | **C_EST** Debt establishment & real-debt calculation | P_ESTABLISH | Groups PROC-1/2/3 and the interest-computation rules (BR-1..9) as one "how the debt amount comes to exist" boundary | The interest *rate* governance (EN-11) sits in C_GOV, not here — a deliberate split of *calculation* from *parameter governance* |
| D2 | **C_ENTRY** Case entry & approval in NIMS | P_ENTRY_EMP, P_ENTRY_SE | Groups both persona entry paths + approval; screen codes handled here | Screen *register* governance is in C_GOV; entry *use* of screens is here — a use-vs-govern split |
| D3 | **C_RECOVER** Monitoring, categorization & recovery escalation | P_RECOVER | Groups PROC-4/5 (the outbound recovery activity) | Reporting/dashboard enhancements (EN-6/9/15) placed here rather than in C_GOV because they are operational recovery tools |
| D4 | **C_AGREE** Installment agreement management | P_AGREE | Distinct settlement mechanism with its own data (AGLE, Promissory Note) | — |
| D5 | **C_WAIVER** Interest waiver & statutory discretion | P_WAIVER | Isolates the s.44(4) discretionary money-decision + EN-8 workflow | Could merge with C_EST (interest origin) — kept separate for the distinct authority chain |
| D6 | **C_COURT** Court action & enforcement | P_COURT | The litigation/enforcement boundary (D5) | — |
| D7 | **C_PAY** Payment receipting & case clearing | P_PAY | Receipting is a distinct function crossing all case types | — |
| D8 | **C_GOV** Debt data, screens, parameters & interest-rate governance | P_GOV | A **governance** boundary holding the data model, screen register, rate/ceiling parameters, and the two open items (BR-9 rate, DE-15 code) | The most synthetic capability — it exists to give the open/unresolved items and cross-capability parameters a home. An architect may prefer to distribute these into C_EST/C_ENTRY instead. |

**Boundary claim (not a fact):** the *line-of-business* vs *governance* split (C_EST/ENTRY/RECOVER/
AGREE/COURT/PAY as lifecycle capabilities; C_WAIVER/C_GOV as governance) is proposed, echoing the
benefits slice's spine/branch pattern. Debt-management's corpus does not itself declare capability
boundaries — this taxonomy is the Composer's.

## E. System-topology choices (proposal)

The as-is names only **NIMS** (SYS-1). The to-be system set is a proposal derived from what the
approved enhancements imply:

| System | Introduced by | Reviewable |
|---|---|---|
| `nims` (legacy), `core` (target), `officeapp` (channel) | as-is / baseline target | Low risk |
| `casemgmt` | EN-1 auto-clear, EN-9 dashboard, case lifecycle | de-scope with EN-1/EN-9 |
| `notify` | EN-3/EN-4/EN-12 reminders | de-scope with EN-3/EN-4 |
| `rulesengine` | EN-7 config, EN-11 rate register (holds BR-9 open) | **candidate cross-cutting reuse — flagged for the Weaver** |
| `interop` | EN-5 Judiciary CCMS/e-Litigation, EN-10 compliance check | phase per EN-5 |
| `payments` | receipting (BR-22/23) | Low risk |
| `mdm` | debtor reference cross-capability boundary | **candidate cross-cutting reuse — flagged for the Weaver** |

`rulesengine`, `mdm` (and the identity/RBAC platform, deliberately **not** added here since EN-16 was
dropped and no debt-management decision introduces staff SSO) are candidate shared platforms the
**Weaver** should reconcile against the other slices — noted, not resolved within this slice.

## F. What is explicitly NOT structural design (carried, not proposed)

- All rule *content* (BR-*/REG-*/DE-*) and its NEEDS SME CERTIFICATION / open flags — applied from
  the decision log verbatim.
- BR-9 rate as an open item; DE-15/C-2 as an open item; C-3 BR-6 tension; C-4 cosmetic normalization;
  EN-16 drop; SCOPE-1/GAP-15 exclusion — all human dispositions, not Composer structure.

---

## GATE — ARCHITECT APPROVAL REQUIRED

The architect should **approve / change / reject** each choice in sections A–E, paying particular
attention to the three branch decisions in section B and the C_GOV boundary in section D8. On
sign-off (e.g. `GATE: APPROVED` at the top of this file), the to-be graph in `06_tobe.json` is
treated as validated for projection and the Projector may run. Until then, the Composer's structure
stands as a proposal only. STOP.

**Architect Decision (2026-07-09): APPROVED — all of sections A through E as proposed**, including
the three flagged branch decisions (employer/self-employed as separate journeys; J-WAIVER as its own
journey rather than folded into J-EST/J-AGREE; J-PAY modelled as a parallel/any-time journey) and the
C_GOV synthetic-governance capability holding the open BR-9 rate and DE-15 code. Composer's to-be
graph is validated for projection. The Projector may run for `debt-management`.

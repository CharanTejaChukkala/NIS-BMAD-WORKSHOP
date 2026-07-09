# Traceability & Source-Fidelity Review — Registration BRD → PRD

| | |
|---|---|
| **BRD (source of truth)** | `outputs/registration/Registration_BRD.md` (v1.0) |
| **PRD (under review)** | `outputs/registration/prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md` |
| **Reviewer** | Traceability audit |
| **Date** | 2026-07-09 |

## Verdict

The PRD is a **high-fidelity, faithful derivation** of the BRD: all 39 functional requirements, all 10 NFRs, and all 10 open decisions are carried with IDs intact, and both go-live blockers are clearly flagged. The only defects are a small cluster of **phase-tag mismatches** (FR-06a, FR-19 dropped from BRD Phase 1 to a mixed MVP framing, and several drifts) plus a few **low-severity inventions** (e.g. the "6-digit" Employer Number, "sequential base", ISO 9001) that add specificity the BRD does not state.

## Coverage Summary

- **Functional requirements: 39 / 39 covered** (FR-01..FR-38 + FR-06a). **0 dropped, 0 silently merged.**
- **Non-functional requirements: 10 / 10 covered** (NFR-01..NFR-10). Both blockers (NFR-03, NFR-04) flagged as GO-LIVE BLOCKER.
- **Open decisions: 10 / 10 carried** (OD-1..OD-10). None silently resolved. OD-7 correctly shown resolved.
- **Acceptance criteria: 11 / 11 have a home** in PRD testable consequences / metrics.

### FR coverage & phase-fidelity table

| FR | BRD Pri/Phase | PRD Pri/Phase | Match? | Note |
|---|---|---|---|---|
| FR-01 | M / P1 | Must / P1 | ✅ | |
| FR-02 | M / P1 | Must / P1 | ✅ | |
| FR-03 | M / P3 | Must / P3 | ✅ | |
| FR-04 | M / P1 | Must / P1 | ✅ | |
| FR-05 | M / P1 | Must / P1 | ✅ | |
| FR-06 | S / P1 | Should / P1 | ✅ | PRD adds "distinct from legal business name" (minor gloss, faithful) |
| FR-06a | S / **P1** | Should / **P1** | ✅ | PRD tag P1 matches BRD; but see MVP-scope note below |
| FR-07 | S / P1 | Should / P1 | ✅ | |
| FR-08 | M / P1 | Must / P1 | ✅ | |
| FR-09 | S / P3 | Should / P3 | ✅ | |
| FR-10 | M / P1 | Must / P1 | ✅ | |
| FR-11 | M / P1 | Must / P1 | ⚠️ | PRD adds "sequential base" — see invention |
| FR-12 | M / P1 | Must / P1 | ✅ | |
| FR-13 | M / P1 | Must / P1 | ✅ | |
| FR-14 | S / P1 | Should / P1 | ✅ | |
| FR-15 | S / P2 | Should / P2 | ✅ | |
| FR-16 | S / P3 | Should / P3 | ✅ | |
| FR-17 | M / P3 | Must / P3 | ✅ | |
| FR-18 | S / P3 | Should / P3 | ✅ | |
| FR-19 | S / **P1** | Should / **P1** | ✅ | Tag P1 matches; listed in MVP In-Scope. Consistent. |
| FR-20 | C / P3 | Could / P3 | ✅ | |
| FR-21 | M / P3 | Must / P3 | ✅ | |
| FR-22 | M / P3 | Must / P3 | ✅ | |
| FR-23 | S / P3 | Should / P3 | ✅ | |
| FR-24 | M / P2 | Must / P2 | ✅ | |
| FR-25 | M / P2 | Must / P2 | ✅ | |
| FR-26 | S / P2 | Should / P2 | ✅ | |
| FR-27 | S / P2 | Should / P2 | ✅ | |
| FR-28 | M / P2 | Must / P2 | ✅ | |
| FR-29 | S / P2 | Should / P2 | ✅ | |
| FR-30 | S / P2 | Should / P2 | ✅ | |
| FR-31 | S / P2 | Should / P2 | ✅ | |
| FR-32 | S / P1 | Should / P1 | ✅ | |
| FR-33 | M / P1 | Must / P1 | ✅ | |
| FR-34 | S / P1 | Should / P1 | ✅ | |
| FR-35 | S / P3 | Should / P3 | ✅ | |
| FR-36 | S / P2 | Should / P2 | ✅ | |
| FR-37 | C / P2 | Could / P2 | ✅ | |
| FR-38 | M / P2 | Must / P2 | ✅ | |

**Phase tags: 39/39 match the BRD phase column exactly.** No P0–P3 mismatches at the per-FR level.

### NFR coverage table

| NFR | BRD | PRD | Match? |
|---|---|---|---|
| NFR-01 Inclusion | M | Must, "every phase" | ✅ |
| NFR-02 Security | M | Must | ✅ |
| NFR-03 Privacy | **M (blocker)** | **Must · GO-LIVE BLOCKER** | ✅ flagged |
| NFR-04 Digital signature | **M (blocker)** | **Must · GO-LIVE BLOCKER** | ✅ flagged |
| NFR-05 Data quality | M | Must | ✅ |
| NFR-06 Auditability | M | Must | ✅ |
| NFR-07 Interoperability | S | Should | ✅ |
| NFR-08 Multi-office | M | Must | ✅ |
| NFR-09 Document control | S | Should | ⚠️ BRD says "ISO numbers"; PRD says "ISO 9001 control numbers" — see invention |
| NFR-10 Migration integrity | M | Must | ✅ |

### Open-decision fidelity table

| OD | BRD status | PRD status | Match? |
|---|---|---|---|
| OD-1 Foreign-national | PENDING FROM CLIENT | "PENDING FROM CLIENT — blocks design… (Highest sensitivity)" | ✅ correct |
| OD-2 Late-reg penalty | Open | Open (Q13.2) | ✅ |
| OD-3 Ownership/branch | "rules in client docs; to be incorporated, not decided" | "available in NIS client docs; to be incorporated, not decided" (Q13.10) | ✅ correct |
| OD-4 Multi-employer refund | Open | Open (Q13.3) | ✅ |
| OD-5 Reject SE payment | Open | Open (Q13.4) | ✅ |
| OD-6 Centralised vs partitioned | Open | Open (Q13.5, §11) | ✅ |
| OD-7 VC window | **RESOLVED: 1 year** | "Resolved and recorded: OD-7 = 1 year" | ✅ correct |
| OD-8 Legacy-number resolution | Open | Open (Q13.6) | ✅ |
| OD-9 Digital credential | Open | Open (Q13.7) | ✅ |
| OD-10 Beneficiary capture | Open | Open (Q13.8) | ✅ |

### Acceptance-criteria homes table

| AC | BRD FR ref | PRD home | Covered? |
|---|---|---|---|
| AC-1 online reg + valid check-digit number | FR-04/10/11 | FR-04, FR-10, FR-11 consequences; SM-1 | ✅ |
| AC-2 status change reuses number | FR-12 | FR-12 consequences | ✅ |
| AC-3 duplicate detection pre-review | FR-08/13 | FR-08, FR-13 consequences | ✅ |
| AC-4 digital verify + audit, no Y-flag | FR-28/NFR-06 | FR-28 consequences, SM-4 | ✅ |
| AC-5 live status | FR-25 | FR-25 consequences, SM-5 | ✅ |
| AC-6 SE compliance before number | FR-17 | FR-17 consequences | ✅ |
| AC-7 VC gated + routes to GM | FR-03/22 | FR-03, FR-22 consequences | ✅ |
| AC-8 accents/>20-char/alias | FR-33/34 | FR-33, FR-34 consequences | ✅ |
| AC-9 RBAC populated + enforced | FR-38 | FR-38 consequences | ✅ |
| AC-10 assisted/offline path | NFR-01 | NFR-01, SM-C2 | ✅ |
| AC-11 blockers in force pre-go-live | NFR-03/04 | NFR-03, NFR-04 (blocker-flagged) | ⚠️ no explicit "in force before go-live" gate/consequence — see finding |

---

## Findings

### [low] FR-04 / Glossary — invented "6-digit" Employer Registration Number
**Location:** PRD §3 Glossary ("the **6-digit** identifier issued to a registered Employer"), §2.3 UJ-1 ("6-digit Employer Registration Number"), FR-04 consequence ("a unique **6-digit** Employer Registration Number").
**Issue:** The BRD (FR-04, REG-02) says only "auto-generated Employer Registration Number." The digit-length "6-digit" is not stated in the BRD and is not traceable to a cited source node. This is invented specificity that could constrain design or contradict legacy reality.
**Fix:** Either cite the source for "6-digit" (legacy `ER_*` format) or soften to "auto-generated Employer Registration Number (format TBC / per legacy)."

### [low] FR-11 — invented "sequential base"
**Location:** PRD FR-11 ("Luhn-style check digit, A=odd/B=even prefix, **sequential base**") and UJ-2 ("7-digit base").
**Issue:** BRD FR-11 states "Luhn-style check digit, A=odd/B=even prefix" only. "Sequential base" and the "7-digit base" length (also in Glossary) are additional assertions about the `CHK_FOR_UPDATE` algorithm not present in the BRD text. Since FR-11 demands *exact* replication, asserting an unverified internal structure is a fidelity risk.
**Fix:** Remove "sequential base"/"7-digit" or mark as **[ASSUMPTION: base structure to be confirmed against legacy `CHK_FOR_UPDATE`]**.

### [low] NFR-09 — "ISO numbers" drifted to "ISO 9001 control numbers"
**Location:** PRD §5 NFR-09 ("Printed forms carry **ISO 9001** control numbers and revision dates").
**Issue:** BRD NFR-09 (trace `REG-BR-3`) says "Printed forms shall carry **ISO numbers** and revision dates." "ISO 9001" narrows a generic document-control-number requirement to a specific quality-management standard not named in the BRD. Meaning drift / invention.
**Fix:** Revert to "ISO document-control numbers" unless `REG-BR-3` specifically cites ISO 9001.

### [low] AC-11 — go-live-blocker acceptance criterion has no explicit testable gate
**Location:** PRD §5 NFR-03/NFR-04 (flagged as blockers) but §4/§8 have no consequence or metric asserting "in force before go-live," and §13/§12 track them as risks/Phase-0 items.
**Issue:** BRD AC-11 is a release-level acceptance criterion ("Privacy Policy and GM digital-signature legal standing are in force before go-live"). The PRD flags both NFRs as blockers and risks but never states AC-11 as a checkable go-live gate/exit criterion. The intent survives (blocker labels + Phase-0 gate) but there is no explicit acceptance consequence.
**Fix:** Add a go-live exit-criterion line (e.g. in §7 MVP or §8) that Phase-1 release is blocked until NFR-03 and NFR-04 are legally in force, restating AC-11.

### [low] MVP-scope framing pulls Phase-2/3 detail into an MVP narrative (no ID drift)
**Location:** PRD §7.1 MVP In-Scope includes FR-06a and FR-19.
**Issue:** Not a mismatch — FR-06a and FR-19 are BRD Phase 1, so their inclusion in "MVP / Phase 1" is correct. Noted only to confirm this was checked and is faithful. The §7.2 Out-of-Scope lists correctly map FR-15→P2 and the P3 set, matching the BRD.
**Fix:** None required.

### [low] Minor faithful glosses (informational, no action)
- FR-06: PRD adds "distinct from legal business name" — reasonable elaboration of "Trade Name," consistent with BRD intent.
- FR-24/§6: PRD emphasises "instrument, not replace, statutory roles" — supported by BRD §12/FR-24 framing.
- Glossary "Inspector (s.31 Cap. 36:01)" statutory citation — not in BRD FR text but consistent with BRD stakeholder table; treat as sourced from analysis companion. No fix.

---

## Invention / Scope-Creep Summary

No **material** scope creep: the PRD introduces no new functional requirement, no new obligation, and no silently-resolved decision. The only inventions are three small specificity additions — **"6-digit" Employer Number, "sequential/7-digit base" for the NIS number, and "ISO 9001"** — each low-severity but each asserting a fact the BRD does not, and each worth either sourcing or softening to preserve strict traceability.

## Findings by severity

- critical: 0
- high: 0
- medium: 0
- low: 6 (4 actionable: 6-digit ER number, sequential/7-digit base, ISO 9001, AC-11 gate; 2 informational)

# PRD Quality Review — NIS Registration Modernization

## Overall verdict

This is a strong, unusually disciplined enterprise PRD that knows exactly what it is: a chain-top, regulated-government capability spec whose whole thesis — "close the transaction" — is defensible and drives the phasing, MVP, and metrics. What holds up best is scope honesty and shape fit: assumptions are tagged and indexed, non-goals do real work, and open policy questions are held open rather than papered over with inferred answers, which is the correct posture for a regulated client-owned domain. What is most at risk is done-ness precision — a meaningful minority of FR consequences lean on undefined thresholds ("a defined rate," "a defined evidence standard," "appropriate access") that downstream stories will have to invent — and the fact that nearly every headline Success Metric target is "TBC with NIS," which weakens the PRD's ability to close a decision loop even though the metric *structure* is sound.

## Decision-readiness — strong

A decision-maker can act on this. The central bet is stated as a decision, not a consideration: §7 names the MVP as "Phase 1 — 'close the transaction'" and justifies it ("everything downstream ... depends on a front door that actually issues numbers"). Trade-offs are named with what was given up: §7.2 explicitly defers verification, case tracking, and RBAC enforcement to Phase 2 and the full persona set to Phase 3, so the reader sees the cost of the MVP cut. Genuinely hard tensions are surfaced rather than smoothed — go-live blockers are called out as such (NFR-03, NFR-04 marked "GO-LIVE BLOCKER"), and OD-1 (foreign-national/illegal-entrant handling) is flagged "Highest sensitivity" and "blocks design," not dodged.

The Open Questions in §13 are actually open — OD-5 ("Reject self-employed payment below re-assessed rate? — 'NIS doesn't refuse money.'") is a real unresolved policy tension, not a rhetorical question. The single `[NOTE FOR PM]` (§7.2, "Phase 0 is a gate, not a build phase") lands at a real tension. The one soft spot is that the trade-off *rationale* for a few sequencing choices (e.g. why RBAC enforcement is Phase 2 not MVP, given PII is captured from day one) is asserted rather than argued.

### Findings
- **medium** RBAC enforcement deferred while PII captured in MVP (§7.1 / §7.2 / FR-38) — MVP captures person and employer PII (FR-33, FR-19) but "enforced RBAC (FR-38)" is Phase 2, and NFR-02 leans on FR-38 for PII access control. The decision to run an MVP that stores PII before access enforcement exists is not argued. *Fix:* add one line stating what interim access control governs MVP PII, or note the risk is accepted for a pilot cohort.

## Substance over theater — strong

Very little furniture. The five UJs (§2.3) each drive requirements and are referenced by FR ID (UJ-3 drives the compliance-first gate FR-17; UJ-4 drives direct-to-GM routing FR-22), so they are load-bearing, not decoration — and there are exactly five, mapped 1:1 to the To-Be journey graph (J-ER, J-EE, J-SE, J-VC, J-OFF). The Vision (§1) is specific to this product and could not be dropped into another PRD: "The online 'portal' that exists only creates login accounts for people who *already* hold a number — it registers no one" is an earned, concrete observation.

NFRs mostly avoid boilerplate by anchoring to specifics — NFR-01 names "hinterland, offshore/oil-rig, rural workers"; NFR-09 cites "ISO 9001 control numbers." The one exception is NFR-02 (Security), which is thinner: "follow OWASP authentication/automated-threat guidance" is closer to a pointer than a product-specific threshold, though it is at least tied to FR-38. No innovation theater — the PRD claims no novelty it hasn't earned; digital credential (FR-35) is honestly flagged as OD-9-pending rather than sold as a differentiator.

## Strategic coherence — strong

The PRD has a clear thesis and the features serve it. The arc — "registration is the front door; today it issues no numbers; close the transaction first, then verify, then complete personas" — governs the phasing directly: Phase 1 issues numbers (FR-04, FR-10, FR-11), Phase 2 instruments/verifies, Phase 3 completes the persona set. Prioritization follows the thesis rather than ease: the hard integrity work (FR-11 legacy-algorithm fidelity, FR-12 one-number-per-person) is pulled into MVP because the thesis demands a *correct* front door, not the easiest one.

Success Metrics validate the thesis rather than measuring activity: SM-1 (online completion without office visit) and SM-2 (turnaround) are the thesis made measurable, not vanity counts. Counter-metrics are present and well-chosen — SM-C1 guards speed-vs-fraud, SM-C2 guards digital-push-vs-assisted-abandonment — which is exactly the honesty the rubric rewards. The MVP scope kind is coherently "problem-solving/transaction-completion" and the scope logic matches.

## Done-ness clarity — adequate

This is the weakest dimension and the one downstream story creation will feel. The FR structure is excellent — every FR carries a "Consequences (testable)" block, and many are genuinely verifiable: FR-11 ("Generated numbers match the legacy algorithm's output ... validated against a reference set"), FR-33 ("A 30-character accented surname is stored and printed without truncation"), FR-14 ("A valid CSV of N employees creates N registration records/cases"). That is above-average rigor.

But several consequences smuggle in undefined bounds that read as testable and are not:
- FR-01: "Automated submission beyond **a defined rate** is challenged or blocked" — the rate is undefined, so the test can't be written.
- FR-28: "**a defined evidence standard** scores/flags verification" — the evidence standard is the crux of the feature and is left abstract.
- NFR-08: "All 13 offices have **appropriate access**" — "appropriate" is an adjective, not a bound (and it's gated behind OD-6).
Some of these are legitimately deferred (SLA durations FR-26, doc limits FR-31 are honestly tagged `[ASSUMPTION]` as configurable/TBC), which is the right move for client-owned values. The problem is the ones *not* tagged — FR-01's rate and FR-28's evidence standard are presented as if settled. Be unforgiving here: an engineer reading FR-28 does not know what "done" is.

### Findings
- **high** FR-28 evidence standard undefined yet central (§4.6 FR-28) — "a defined evidence standard scores/flags verification" is the heart of the verify phase, but the standard is neither specified nor tagged as pending. Downstream will invent it. *Fix:* either specify the evidence tiers or add `[ASSUMPTION/OD]` marking it as pending, as FR-26/FR-31 do.
- **medium** FR-01 rate threshold undefined and untagged (§4.6 FR-01) — "beyond a defined rate" gives no value and no pending tag; the consequence isn't testable as written. *Fix:* state a target rate or tag it configurable.
- **low** NFR-08 "appropriate access" is an adjective (§5 NFR-08) — bound is absent and depends on OD-6. *Fix:* cross-reference OD-6 explicitly and defer the bound to architecture, or state the access classes.
- **low** NFR-02 security is pointer-not-threshold (§5 NFR-02) — "follow OWASP ... guidance" lacks product-specific acceptance. *Fix:* name the specific controls (e.g. which OWASP ASVS level) the endpoints must meet.

## Scope honesty — strong

Exemplary. §6 Non-Goals does real work — it forecloses silent assumptions precisely where a reader might infer scope creep ("does not perform contributions, benefits, or claims"; "does not build a bespoke NIS identity provider"; "does not implement national biometric ... de-duplication"). §2.2 Non-Users reinforces this at the persona layer, even naming the excluded forms (C100F1A/F200F1). Inferences are tagged `[ASSUMPTION: …]` inline (FR-06a, FR-15, FR-26, FR-31, FR-35, FR-37, FR-38, §10) and every one round-trips into the §14 Assumptions Index — I checked, and the index and inline tags reconcile.

De-scoping is done in the open, not silently: §7.2 lays out Phase 2 and Phase 3 contents by FR ID. Open-items density is high in absolute terms (10 open questions, 8 assumptions) but this is a large, regulated, chain-top capability PRD explicitly deferring client-owned policy — the density is proportionate to stakes, and critically the PRD does *not* treat itself as green-light-to-build (§7.2 makes Phase 0 a gate). One nuance worth flagging: the PRD is explicit that it "does not resolve pending NIS policy questions ... it accommodates them behind configuration" (§6), which is the honest posture, though it does push real risk into Phase 0.

## Downstream usability — strong

This PRD is built to be source-extracted. The Glossary (§3) is present and thorough, and domain nouns are used consistently — "NIS Number," "Employer Registration Number," "Compliance Assessment," "Document Verification Flag" appear identically across FRs, UJs, and SM definitions. FR IDs run FR-01…FR-38 with the deliberate insertion FR-06a (flagged in §0 and consistent with the BRD); NFR-01…NFR-10 and SM-1…SM-5 plus SM-C1/C2 are contiguous and unique. Cross-references resolve: "Realizes UJ-1" tags on FRs point to real UJs; SM "Validates FR-xx" back-references check out.

Each FR block stands alone — description, requirement, testable consequences — so story creation can pull one FR without re-reading the section. UJs each have a named protagonist (Anita, Marcus, Rajesh, Yvonne, Grant) carrying context inline, with no floating UJs. Integration §10 hands architecture clean seams with named services (`authgw`, `interop`, `mdm`, `notify`). This is precisely what a chain-top PRD needs.

## Shape fit — strong

Correctly shaped for what it is. The rubric's "regulatory/compliance update → constraint traceability is non-negotiable" and "chain-top → downstream usability matters more" both apply, and the PRD delivers both: statutory grounding is cited (Inspector "s.31 Cap. 36:01" in §3; §6 explicitly refuses to "replace the statutory approval roles"), and traceability to the BRD is engineered (§0 keeps FR/NFR IDs aligned to the source). It is simultaneously a multi-stakeholder domain (employer, insured person, self-employed, VC, officers, NIS) where UJs *are* load-bearing — so the five named-protagonist UJs are appropriate, not over-formalization. The document is neither over- nor under-formalized: the UJ density is justified by genuine multi-persona divergence in the approval chains (Employer multi-tier vs. VC-direct-to-GM vs. Compliance-first SE), which the UJs exist to capture.

## Mechanical notes

- **Glossary drift:** none material. Terms are used consistently in case and form. Minor: "Registration Officer" (§3) vs. the "Records Supervisor / Records Clerk" sub-roles named in FR-10/FR-13 — the Glossary subsumes them ("incl. Records Officer, Records Supervisor, Records Clerk") so this resolves, but a reader jumping to FR-10 sees "Records Supervisor" without a direct Glossary lemma.
- **ID continuity:** FR-01…FR-38 with intentional FR-06a; no gaps or duplicates detected. NFR-01…NFR-10 contiguous. SM-1…SM-5, SM-C1/C2 clean.
- **Assumptions Index roundtrip:** verified — all inline `[ASSUMPTION]` tags (FR-06a, FR-15, FR-26, FR-31, FR-35, FR-37, FR-38, §10) appear in §14, and §14 adds no orphan entries not found inline (the closing "Phasing" line is a summary note, acceptable).
- **Cross-refs:** "Realizes UJ-n" and "Validates FR-n" references resolve. Open-decision codes are mixed-namespace (OD-n, REG-EXP-nnn, G-n, BM-nn) — traceable to upstream artifacts but a reader without the BRD sees several undefined code families; a one-line legend would help.
- **Success Metric targets:** SM-1, SM-2, SM-3 all read "Target TBC with NIS." Structure is sound but no primary metric has a target, which limits the PRD's ability to define success numerically at this stage. Not a blocker for a Phase-0-gated PRD, but worth resolving before Phase 1 exit.
- **Required sections:** all expected sections present for the stakes and type (Vision, Users/UJs, Glossary, Features/FRs, NFRs, Non-Goals, MVP, Metrics, Stakeholders, Integration, Data/Migration, Risks, Open Questions, Assumptions Index).

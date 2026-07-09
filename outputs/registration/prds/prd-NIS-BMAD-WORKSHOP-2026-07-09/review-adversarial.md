---
title: Adversarial Review — NIS Registration Modernization PRD
reviewer: Skeptical Senior PM (adversarial pass)
date: 2026-07-09
target: outputs/registration/prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md
---

# Adversarial Review: NIS Registration Modernization PRD

## Verdict

The PRD is well-structured, traceable, and honest about its unknowns — but its headline MVP is **incoherent as scoped**: Phase 1 issues permanent, lifetime NIS numbers and Employer Registration Numbers with *no* document verification, *no* approval workflow, and *no* enforced RBAC (all Phase 2), which for a regulated social-security registrar means the MVP mints irreversible legal identifiers on unverified, unadjudicated, unauthorized input. Secondarily, the success metrics are largely un-actionable (three of five primary/secondary targets are "TBC"), and the "replace NIMS" framing underplays migration and number-generation-fidelity risk that is, in reality, the true critical path.

---

## Findings

### [critical] The Phase 1 MVP mints irreversible legal identifiers without verification, adjudication, or access control — those are all Phase 2. (§7.1 vs §7.2, §4.3, §4.6)

This is the central contradiction. §7.1 puts number issuance (FR-04, FR-10, FR-11), one-number integrity (FR-12), and duplicate detection (FR-13) in the MVP. §7.2 pushes to **Phase 2**: digital document verification (FR-28/29), the approval workflow and case tracking (FR-24–27), and *enforced* RBAC (FR-38).

The vision (§1) and JTBD (§2.1) both define the product as "verified digitally, routed through a tracked approval workflow, then receive a number." The MVP as scoped delivers the number *without* the verification and *without* the workflow that the document itself says are what make the number defensible.

Concrete consequences the PRD does not reconcile:
- FR-10 says a number is issued "on Records Supervisor sign-off." But the sign-off *mechanism* is FR-24 (approval workflow, Phase 2) and FR-25 (case status, Phase 2). What executes the sign-off in Phase 1? Either the workflow leaks into Phase 1, or numbers issue with no real gate.
- FR-28 (Phase 2) states "No online-path registration requires manual paper sighting." In Phase 1 there is neither digital verification nor (by omission) any stated paper-sighting fallback, so Phase 1 issues numbers against *unverified* documents.
- FR-38 enforced RBAC is Phase 2. In Phase 1, who is authorized to trigger issuance of a lifetime identifier? Access control over the single most sensitive action arrives *after* the action ships.
- FR-08 duplicate check "before Records intake" is in the MVP, but "Records intake" and the human-review chain it feeds are Phase 2. A duplicate flag with no workflow to route it to is a flag into a void.

**Fix:** Either (a) redraw the MVP boundary so a minimal approval gate (a cut-down FR-24/25), a minimal verification/attestation step, and enforced RBAC over the issuance action move *into* Phase 1; or (b) explicitly redefine Phase 1's output as a **provisional/suspense number** (not the permanent lifetime identifier) that is confirmed only after Phase 2 verification+approval, and say so in FR-10/FR-12 and §7. As written, "close the transaction" closes it on the wrong side of the controls.

### [critical] "Replace NIMS" hides the true critical path — migration + number-generation fidelity + dual-run — behind a single Should-ish NFR and one risk row. (§1, §11, NFR-10, FR-11, §12)

The vision says the product "replaces NIMS." That is a 40-year-old system of record for an entire national scheme. The PRD treats this as:
- NFR-10 (migration integrity) — one paragraph;
- §11 — consolidation of 18 tables into 8, "approach decided in Phase 0";
- FR-11 — replicate `CHK_FOR_UPDATE` "exactly," validated against "a reference set";
- two rows in §12.

What is missing and materially underplayed:
- **No dual-run / cutover strategy.** You cannot flip a national registrar from NIMS to Salesforce atomically. There is no mention of parallel run, reconciliation, rollback, or a period where both systems issue/serve numbers. During any dual-run, FR-12 ("one number per person for life") is at direct risk because two systems could allocate.
- **Sequence collision on numbers.** FR-11 requires replicating a *sequential* base. If NIMS keeps issuing during migration/dual-run while the new platform also issues, the sequences collide or duplicate. Who owns the sequence-of-record during transition is undefined.
- **"Validated against a reference set" is not a fidelity guarantee.** A reference set proves agreement on known inputs; it does not prove the new implementation reproduces every legacy edge case (suspense numbers, historical prefix quirks, manual overrides). Legacy 4GL procedures usually encode undocumented behavior.
- **Migration is a Phase 0 "foundation" in the MVP (NFR-10 listed in §7.1)** but the *approach* is explicitly undecided until Phase 0 (§11). You cannot list migration as MVP scope while its approach is a pending Phase 0 decision. That is scope you cannot estimate.

**Fix:** Add an explicit Cutover & Coexistence section: dual-run duration, single source-of-truth for number allocation during transition, reconciliation cadence, rollback criteria, and a go/no-go gate. Elevate FR-11 fidelity acceptance beyond a reference set to include a full-history replay against migrated data. Promote "who owns number issuance during dual-run" to an open decision — it is currently invisible.

### [high] Success metrics are largely un-actionable: 3 of 5 targets are "TBC," and the two most concrete are deferred to Phase 2 capabilities. (§8)

- SM-1 (online completion rate): "Target TBC with NIS."
- SM-2 (turnaround): "Target TBC." And it validates FR-24/25/26 — all **Phase 2**. So the MVP has no turnaround metric with a target that measures the MVP.
- SM-3 (data-quality pass rate): "reduction ... vs. legacy baseline" — but no baseline is captured yet (that is Phase 0 profiling), so the target is unquantified.
- SM-4 (digital verification coverage): validates FR-28 (Phase 2).
- SM-5 (case-status visibility): validates FR-25 (Phase 2).

So **every** listed success metric either has a TBC target or measures a Phase 2/3 feature. There is no metric with a real target that a Phase 1 shipment could be judged against. The counter-metrics (SM-C1 fraud, SM-C2 assisted abandonment) are directionally good but have no numeric guardrail either.

**Fix:** Define at least one Phase-1-measurable metric with a committed target (e.g., "% of employer/employee registrations that reach number issuance with zero manual re-keying," "duplicate-number rate at issuance ≤ X"), and set the baseline-capture for SM-3 as a Phase 0 deliverable with a date. Replace "TBC with NIS" with either a proposed target-to-be-ratified or a named owner + deadline for setting it; an open target with no owner/date is a vanity metric.

### [high] OD-1 (foreign-national / illegal-entrant handling) is labeled the highest-sensitivity blocker but its phase impact is never stated — it may silently block Phase 1. (§13.1, §12, §2)

OD-1 is flagged "PENDING FROM CLIENT — blocks design of this scenario. (Highest sensitivity.)" and appears in the §12 risk table and §9 stakeholder gate. But **nowhere does the PRD say which phase OD-1 blocks.** Foreign nationals are a large slice of employed-person and employer-employee registration (the Anita/Marcus flows, Phase 1). If foreign nationals cannot be registered until OD-1 resolves, then a core Phase 1 journey (FR-10) is partially blocked and this is *not* safely deferrable — it is a Phase 1 blocker mislabeled as a general open question.

**Fix:** Assign OD-1 a phase impact. If foreign nationals are in-scope for Phase 1 employed-person registration, OD-1 is a Phase 0 gate for Phase 1 and must be listed alongside NFR-03/04 as a go-live-affecting blocker, not buried in §13.

### [high] "Configurable engine" is used to launder undecided requirements into shippable scope. (FR-06a, FR-15, FR-26, FR-31, FR-37, FR-38, §6)

The PRD repeatedly resolves an undecided rule by declaring the system "must support both until confirmed" / "the engine must be configurable" / "build behind a flag" (FR-06a branch-vs-subcode, FR-26 SLA durations, FR-31 doc limits, FR-37 employer-notify, FR-38 RBAC grants). §6 even makes this a stated principle. This is often reasonable — but it is being over-applied and hides two problems:

- **RBAC grant cells (FR-38, gap G-2 open) are not "configuration" — they are the requirement.** A "fully populated and enforced" access matrix with unpopulated cells is not buildable to acceptance; you can build the *engine*, but the FR's testable consequence ("an unauthorised role is blocked") cannot be verified without the grants. This is a design blocker mislabeled as deferrable config.
- **Configurability has a cost the PRD never books.** "Support both branch models until confirmed" (FR-06a) means building two data paths and later deleting one — that is rework budgeted as if free.

**Fix:** Separate "genuinely a runtime config value" (SLA durations, doc size limits, notify on/off — fine to defer) from "a requirement masquerading as config" (RBAC grant cells, branch-number rule). For the latter, make them Phase 0 gate items with owners, and stop treating "build it configurable" as a substitute for the decision.

### [medium] Several FRs are secretly two (or three) requirements, making them untestable as single units. (FR-11, FR-31, FR-33, FR-36)

- **FR-11** bundles three independent fidelity claims: Luhn-style check digit, A=odd/B=even prefix rule, *and* sequential base — plus "replicate exactly." Each needs its own test; "matches the reference set" cannot isolate which rule is wrong.
- **FR-31** bundles accepted formats, max size, retention, *and* versioning — four distinct policies (with three of them TBC). Retention and versioning are governance/lifecycle requirements masquerading alongside an upload-validation requirement.
- **FR-33** bundles Unicode storage *and* card/voucher print rendering of special characters — storage and print are different subsystems with different failure modes (fonts, print pipeline).
- **FR-36** bundles per-stage notification *and* "fallback for invalid email" — the fallback is an unspecified requirement (fallback to what? SMS? postal? none?).

**Fix:** Split each into atomic FRs (or explicit sub-consequences per claim) so downstream stories and tests map 1:1. Specify FR-36's fallback channel rather than asserting "fallback" exists.

### [medium] FR-30's "where the integration is available" quietly makes the requirement optional — and it is a Should in Phase 2. (FR-30, NFR-07)

FR-30 promises electronic cross-registry TIN/incorporation verification but the testable consequence is hedged: "validated ... where the integration is available." If the source-registry integration is not available, the FR does nothing and the applicant is back to... what? There is no stated fallback (paper attachment was the thing being removed). This also depends on the shared `interop` layer (§10), whose availability is an untested assumption (see below). A verification requirement that no-ops when its dependency is absent is untestable in the absence and hand-wavy in presence.

**Fix:** State the fallback path when cross-registry integration is unavailable (manual verification queue?), and gate FR-30's acceptance on the `interop` integration being confirmed live, not assumed.

### [medium] The load-bearing assumption that all shared services are delivered on Registration's timeline is asserted, not managed. (§10, §12)

§10 lists seven external shared services Registration "consumes and must not rebuild" (authgw, interop, rulesengine, mdm, RBAC platform, notify, assisted-digital) and closes with `[ASSUMPTION: all shared services are ... available to consume on Registration's phase timeline.]` The §12 risk row mitigates this with "confirm dates in Phase 0."

This is the single biggest external dependency in the document and it is a bare assumption. FR-02 (shared auth) is **Phase 1 Must** — if authgw slips, Phase 1 cannot ship at all, and there is no fallback (§6 explicitly forbids building a bespoke IdP). MDM underpins the entire 8-entity data model. The PRD has no contingency for any shared service being late; "sequence phases accordingly" is not a plan when the dependency is in the MVP.

**Fix:** For each shared service, record: owner, committed availability date vs. the phase that needs it, and a fallback/decoupling stance if it slips. At minimum, authgw and mdm (Phase 1 critical) need a hard confirmation gate in Phase 0 with a defined Plan B.

### [medium] Phase 0 is "a gate, not a build phase," yet the MVP scope depends on Phase 0 outputs that are undated and unowned. (§7.2, §11, §9)

Phase 0 must: resolve NFR-03/04, run two SME sessions, profile legacy data, incorporate client docs (13-office list, occupation/sector codes, card layout, reference content), and obtain RBAC grants. Multiple Phase 1 items depend on these: FR-32 governed reference data (Phase 1) needs the reference content; migration foundation (NFR-10, listed in MVP) needs the data-profiling result and the migration-approach decision. Phase 0 is described as a "dependency milestone" but has no dates, no critical-path sequencing, and no named owner for each input beyond a stakeholder table.

**Fix:** Turn Phase 0 into an explicit checklist with per-item owner + due date + which Phase 1 FR it unblocks. Otherwise Phase 0 is furniture — a label for "things we haven't figured out" — and Phase 1 will start blocked.

### [low] Working title unconfirmed and status "draft" on a document positioned as the hand-off contract. (§ front-matter, §title)

The title carries "*Working title — confirm.*" and status is `draft`. This document is explicitly the input to architecture, UX, and epics (§0). Downstream teams will build from a document that has not been ratified. Minor, but for a regulated programme the approval state should be tracked.

**Fix:** Add an approval/sign-off block (who ratified, when) before it is treated as the hand-off contract, and resolve the title.

### [low] NFR-04 (GM digital-signature legal standing) is a go-live blocker with the standard itself "TBC" — the blocker's resolution path is undefined. (NFR-04, §12)

NFR-04 is marked a GO-LIVE BLOCKER but parenthetically notes "standard/CA/platform TBC." A go-live blocker whose acceptance criterion (which legal standard, which CA) is itself undefined cannot be closed; it is a blocker pointing at an unknown. Correctly flagged as external-lead-time in §12, but the resolution owner and target standard should be named now given the lead time.

**Fix:** Name the target Guyanese e-signature standard / legal basis and the owner driving it, so the blocker has a closure path rather than a TBC pointing at a TBC.

### [low] FR-14 bulk CSV is Phase 1 Should, but its natural consumers (per-employee case routing, duplicate handling at scale, verification) are Phase 2. (FR-14, §7.1)

A CSV of N employees "creates N registration records/cases" in Phase 1, but case tracking (FR-25), workflow (FR-24), duplicate routing, and verification (FR-28) are Phase 2. So Phase 1 bulk-loads N cases into a system that cannot yet route, verify, or track them — the same Phase-1/2 gap as the critical finding, at scale. If Phase 1 issues numbers, a malformed or duplicate-laden bulk load mints bad lifetime numbers in volume.

**Fix:** Either gate FR-14 to Phase 2 (aligning with the workflow it feeds), or constrain Phase-1 bulk to staging-only (create records, do not issue numbers) until Phase 2 controls exist. Tie this to the resolution of the critical finding.

---

## Summary of counts

- critical: 2
- high: 3
- medium: 4
- low: 3
- **total: 12**

The single most important fix is the Phase 1 boundary (critical #1): as scoped, the MVP ships the irreversible act (number issuance) without the controls (verification, workflow, RBAC) the document itself defines as what makes that act defensible. Resolve that and the metric, bulk-load, and OD-1 findings largely follow.

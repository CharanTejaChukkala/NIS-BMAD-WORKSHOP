# Spine Review — NIS Registration Modernization

**Reviewed:** `ARCHITECTURE-SPINE.md` against source `prd.md`
**Date:** 2026-07-09
**Reviewer dimensions:** good-spine quality · operational-envelope coverage · PRD fidelity

## Overall Verdict

This is a strong, high-fidelity spine: nearly every AD is a genuine invariant with a real Binds/Prevents/Rule, the load-bearing PRD decisions (officer-gated issuance, ODS sole minter, consume-don't-rebuild, centralised org resolving OD-6, batch-only NIMS) are all honored and correctly cited, and the three mermaid diagrams plus the ER diagram are valid and non-empty. The main gaps are omissions rather than contradictions: the assisted/offline-parity dimension (NFR-01) is left structurally silent, the P0–P3 phasing that the PRD treats as load-bearing is not itself asserted as an invariant, and a couple of ADs carry seed-flavored detail (source layout, exact SQL semantics) that the code should own. No critical contradictions found; the fixes below are additive hardening.

---

## Findings

### [high] NFR-01 assisted/offline-parity is a silent structural dimension
**Location:** Invariants section (no AD); Capability→Architecture Map.
NFR-01 is a **Must** that "applies across every phase that adds a digital-only path," and it has two dedicated counter-metrics (SM-C2 assisted-channel abandonment). It is a structural concern: an assisted/offline path implies a second ingest channel into the same case/mint pipeline (officer-keyed capture, offline form reconciliation) that must land on the *same* SoR, duplicate-check, and officer-gate invariants — otherwise the offline path becomes a second, ungoverned front door that can bypass AD-5. The spine never states where assisted capture enters or that it must converge on the same Process API path. A whole channel dimension is silent.
**Fix:** Add an AD (e.g. AD-14 "Single issuance pipeline regardless of channel"): every capture channel — online self-service, employer bulk CSV, and assisted/offline officer-keyed — funnels into the same MuleSoft Process API and is subject to the identical officer-gate (AD-5), duplicate check, and SoR rules; no channel mints or bypasses. Binds NFR-01, FR-14, C_ACCOUNT.

### [high] P0–P3 phasing is not asserted as an invariant
**Location:** No AD; phasing appears only implicitly (AD-9 "target; fallback in Deferred", AD-13 "Phase 1 ships core role-gating").
The PRD makes phasing load-bearing: Phase 0 is a hard dependency gate ("not a build phase"), and multiple FRs/NFRs are explicitly ordered (FR-24a→FR-24, FR-28a→FR-28, FR-38a→FR-38). A future builder cannot read the "baseline-first, then instrument" ordering off compliant code — nothing in code stops someone building FR-28 digital verification before FR-28a manual verification, or shipping before the Phase 0 gate (NFR-03/04 legal blockers) clears. That ordering is a real invariant the spine should own.
**Fix:** Add an AD asserting the phase gate as an invariant: Phase 0 blockers (NFR-03 Privacy Policy, NFR-04 GM signature standard) gate go-live; the baseline manual controls (FR-24a/28a/38a) ship *before and independent of* their Phase 2 automated successors, and the automated versions must preserve the baseline invariant (no number without human sign-off) rather than replace it. This also makes AD-5's "Phase 1 vs Phase 2" relationship explicit.

### [medium] AD-5 does not bind the two other officer gates the PRD mandates
**Location:** AD-5 (Officer-gated issuance).
AD-5 correctly captures Records-Supervisor sign-off → mint for the employed/employer path (FR-24a/28a). But the PRD defines two *additional* pre-mint gates that are equally load-bearing and equally "cannot be read off code": FR-17 self-employed **Compliance bona-fide determination before any number** (UJ-3), and FR-22 VC **direct-to-GM-only, bypassing the Inspector chain** (UJ-4). These are different gate topologies for the same "no number without the right human authority" invariant. AD-5 mentions only the Records-Supervisor variant, so the SE and VC gates risk being treated as ordinary workflow rather than mint-blocking invariants.
**Fix:** Broaden AD-5's Rule to state the general invariant — *a number is minted only as the effect of the persona-specific terminal authority's sign-off* — and enumerate the three gate shapes: Records-Supervisor (EE/ER), Compliance bona-fide (SE, FR-17), GM-sole (VC, FR-22). Add FR-17, FR-22 to Binds.

### [medium] Migration/cutover reconciliation dimension is covered but the rollback path is silent
**Location:** AD-11, AD-9, AD-10; §11 of PRD.
AD-9/10/11 handle coexistence, origin-ownership, and no-sunset-before-parity well. But the PRD §11 cutover strategy names three elements — dual-run, reconciliation, **and rollback** — and Risks explicitly flags "NIMS cutover without dual-run/rollback corrupts the SoR." AD-9's "narrow big-bang on the new-registration flow only" introduces a cutover with no stated reversibility invariant. Rollback is a structural property (the new-registration flow must be revertible to NIMS minting without orphaning ODS-minted numbers), and it is currently silent.
**Fix:** Add a rollback invariant to AD-9 or AD-11: the cutover of new-registration creation must be reversible until parity is proven; ODS-minted numbers produced during dual-run must remain valid and reconcilable if new-registration reverts to NIMS. The Deferred fallback (disjoint bands) is the *forward* hedge; rollback is the *backward* one and should be named.

### [medium] AD-4 embeds implementation detail the code should own (seed masquerading as invariant)
**Location:** AD-4 Rule.
The invariant in AD-4 is sound and critical (ODS is sole minter; idempotent per client token; no other system computes a number). But the Rule over-specifies mechanism: "a single counter row allocated under `SELECT … FOR UPDATE` within one transaction," "Luhn-style check digit," "A=odd/B=even prefix." These are *how the code implements* FR-11 fidelity — a future builder can and must read them off the legacy `CHK_FOR_UPDATE` reference set, not off the spine. Pinning exact SQL lock syntax as an invariant risks freezing an implementation choice (e.g. advisory lock vs. row lock) that is legitimately the code's to make, as long as the observable invariant (no duplicate/gapped/colliding numbers, exact legacy output) holds.
**Fix:** Keep the invariants (sole minter, idempotent-per-token, exactly-once, legacy-output-fidelity, derived-not-entered) in AD-4; move the concrete `FOR UPDATE`/Luhn/prefix mechanics to the Structural Seed or a note, framed as "the code ports `CHK_FOR_UPDATE`; validated against FR-11 reference set." The invariant is *fidelity to legacy output + no collision*, not the specific locking primitive.

### [low] Structural Seed source layout and Stack are correctly placed but AD-1 restates part of the paradigm
**Location:** AD-1 vs Design Paradigm section.
AD-1's Rule ("every inter-system call routes through MuleSoft… each backend fronted by exactly one System API") is largely a restatement of the Design Paradigm prose. It is still a valid invariant (the "exactly one System API per backend" and "no direct DB/API" clauses are genuinely enforceable calls), so this is not a delete — but the overlap is worth tightening so AD-1 reads as the *testable* form of the paradigm rather than a paraphrase.
**Fix:** Trim AD-1's Rule to the mechanically-checkable clauses only (one System API per backend; no cross-backend direct calls; Exp→Proc→Sys tiering); let the Paradigm section carry the rationale.

### [low] RBAC full-matrix dependency (G-2) is honored but not flagged in Deferred
**Location:** AD-13; Deferred section.
AD-13 correctly splits Phase 1 core role-gating (FR-38a) from the full matrix (FR-38) and notes FR-38 "depends on the NIS-supplied grant cells." Good fidelity. However the Deferred section lists OD-1, OD-9, SLA/doc limits, patch versions, etc. but does **not** list the FR-38 grant-cell dependency (REG-EXP-043 / gap G-2), which the PRD calls "a real Phase 0/2 input, without which full enforcement cannot ship." For consistency with how other blocked inputs are tracked, it belongs in Deferred.
**Fix:** Add a Deferred bullet: "Full RBAC grant matrix (FR-38) — blocked on NIS-supplied grant cells (REG-EXP-043 / G-2); Phase 1 ships core role-gating (FR-38a) only."

### [low] OD-1 foreign-national scope-cut is noted in Deferred but not reflected as a Phase-1 boundary in the capability map
**Location:** Deferred (OD-1 line); Capability→Architecture Map (C_EMPLOYEE_REG row).
The spine correctly lists OD-1 as "PENDING FROM CLIENT; partial Phase 1 blocker." Fidelity is intact. Minor: the PRD is explicit that Guyanese-national EE registration proceeds in Phase 1 while the foreign-national sub-scenario is held *out* of Phase 1 — a scope boundary on the C_EMPLOYEE_REG capability. The map doesn't flag that the C_EMPLOYEE_REG cell has a carved-out sub-path.
**Fix:** Annotate the C_EMPLOYEE_REG entry (or the OD-1 Deferred line) that the foreign-national/illegal-entrant sub-scenario is out of Phase 1 pending the client ruling, so the phase boundary is visible where builders read capability scope.

---

## Dimension Summary

**1. Good-spine quality.** Strong. ADs 2, 3, 4 (core), 5, 6, 7, 8, 9, 10, 11, 12, 13 are genuine invariants. AD-1 lightly restates the paradigm (low). AD-4 mixes in seed-level mechanics (medium). Mermaid: flowchart (dependency direction), flowchart TB (container/trust-zone), erDiagram (entities), and sequenceDiagram (issuance+coexistence) are all syntactically valid and non-empty. Altitude is consistent initiative→features throughout.

**2. Operational envelope.** Deployment/trust-zones (AD-6) ✓, data ownership (AD-2/3) ✓, state mutation (Consistency Conventions + AD-4) ✓, integration (AD-1/8/12) ✓, security/RBAC (AD-13) ✓, migration/cutover (AD-9/10/11) ✓ but rollback silent (medium). **Silent dimension: assisted/offline channel parity (NFR-01)** (high). **Phasing not asserted as invariant** (high).

**3. PRD fidelity.** Officer-gated issuance (FR-24a/28a/38a) ✓ honored in AD-5, though SE/VC gate variants under-bound (medium). ODS sole minter ✓ AD-4. Phased P0–P3 — honored in spirit but not asserted (high). Consume-don't-rebuild ✓ AD-12. OD-6 resolved centralised ✓ AD-7. OD-1 pending ✓ Deferred. No contradictions or silent drops of load-bearing decisions found.

# NIS Registration Modernization — Solution Design

**Author:** Winston — System Architect
**Date:** 2026-07-09
**Status:** Draft for review
**Companion (build substrate):** `ARCHITECTURE-SPINE.md` (20 architecture decisions, AD-1…AD-20)
**Upstream:** PRD (final), BRD, As-Is/To-Be Analysis — all in `outputs/registration/`

> This document is the readable companion to the architecture spine. The **spine** is the terse contract
> the build must obey (the ADs); **this** explains the shape, the reasoning, and the risks for a mixed
> technical and non-technical audience. Where the two differ, the spine is authoritative.

---

## 1. Executive summary

We are replacing NIS's 40-year-old NIMS registration system and its account-only web portal with a new,
**distributed platform** built from six parts, each doing one job:

- **React** — the public web portal (applicants and employers).
- **Salesforce** (public cloud) — the officer console and the case/approval engine (**holds no PII** — see §5).
- **Keycloak** (on-premise) — the shared single sign-on / identity provider.
- **MuleSoft** (on-premise) — the integration layer everything talks through (kept thin: one portal API + one adapter per backend, **no orchestration tier**).
- **PostgreSQL ODS** (on-premise) — the enterprise master-data store *and* the sole issuer of NIS numbers.
- **Mayan EDMS** (on-premise) — the document store.

The single most important design choice: **each system owns exactly one kind of truth, and nothing else
owns it.** The ODS owns identity and numbers; Salesforce owns process; Mayan owns documents; Keycloak owns
sign-on; React owns nothing but the screen. Everything talks through MuleSoft, never directly. This keeps
the build consistent and lets NIS reuse shared services (rules, notifications, once-only checks) and a
single shared sign-on (Keycloak) instead of scattering them.

The hardest part of this programme is **not** the new build — it is **retiring NIMS safely**. NIMS can
only exchange data by manual CSV, and it holds decades of imperfect data (duplicate and suspense
numbers). So we run both systems in parallel, sync by nightly CSV, and do not switch off NIMS until we
can prove every record and number matches. The number-issuing logic (`CHK_FOR_UPDATE`) is ported exactly
into the ODS, which becomes the *only* place a number is ever created.

---

## 2. The systems and who owns what

| System | Where | Owns (nobody else may) | Does not |
|---|---|---|---|
| **React portal** | Public | The applicant/employer screens | Hold data; run business rules |
| **Salesforce** | Public cloud | Registration **process** — cases, approval chain, officer queues, console (non-PII state only) | Mint numbers; store master data or **any PII** |
| **Keycloak** | On-prem | Identity — single sign-on, tokens, role claims | Hold registration data |
| **MuleSoft** | On-prem | The integration contracts (the only path between systems) | Hold data of record; **orchestrate the process** |
| **PostgreSQL ODS** | On-prem | Canonical person/employer records + **all PII**, identifiers, reference data — **and number minting** | Run the approval UI |
| **Mayan EDMS** | On-prem | Documents and verification artifacts | Anything else |
| **NIMS (legacy)** | On-prem | *Existing* records until migrated; legacy downstream | Mint new numbers after cutover |

**Trust zones.** MuleSoft, ODS, Mayan and NIMS sit **on-premise**; Salesforce is **public cloud**; React
is **public**. Every crossing between these zones goes through MuleSoft — there are no other doors
(AD-1, AD-6).

**The ODS is the enterprise MDM (AD-3).** It is not a registration-only database — it is the single
canonical identity store the *whole scheme* (contributions, benefits, claims) reads from. Registration is
the authoritative *source* of registration data, but it writes into the one shared store. This is what
finally makes "one NIS number per person, for life" true across all of NIS, not just within registration.

**Identity (Keycloak, AD-18).** Login is not scattered across apps: a single on-premise **Keycloak**
service is the identity provider for everyone. Applicants sign in from the React portal (OIDC + PKCE),
officers get single sign-on into Salesforce, and every service validates a Keycloak-issued token before it
acts. Roles come from Keycloak and are enforced at each layer. This *is* the whole-of-government shared
sign-on the programme intended.

**Data sovereignty — PII stays in Guyana (AD-20).** Guyanese law requires personal data to remain in the
country. Salesforce is a public cloud **outside** Guyana, so **PII is never stored in, sent through, or
displayed by Salesforce.** All personal data and documents live on-premise in the ODS and Mayan. The
Salesforce Case holds only a reference and **non-PII** process fields (status, office, type, timestamps,
who approved) — which the law permits. When an officer needs to see an applicant's details, the officer stays in the
**one Salesforce console**, but the details are shown by an **on-premise web component embedded in the
page** that fetches them **directly from the officer's in-country browser** to the on-prem ODS (via
MuleSoft, using the officer's single sign-on) — the data goes ODS → on-prem → browser and **never touches
Salesforce's servers**. (The fetch must be browser-side, not a Salesforce server-side callout, or the data
would route through the foreign cloud.) The NIS number itself is a personal identifier, so it too lives in
the ODS, not Salesforce. Checks that need personal data — duplicate-matching, eligibility — run in the
ODS and return only a yes/no verdict to Salesforce, never the matched person's data.

---

## 3. How a registration is issued (the load-bearing flow)

This is the flow everything else protects, so it is worth understanding plainly.

1. An applicant or employer submits online (React), **or** an officer captures it in the Salesforce
   console. Either way it becomes **one Salesforce Case** — and the applicant's personal data goes straight
   to the on-prem ODS at this point; the Case holds only a reference and non-PII fields (see §5).
2. An officer verifies the documents and identity (Phase 1: manually, carrying over today's sighting;
   later automated), and the system checks for duplicates.
3. The **right authority signs off** — a Records Supervisor for employed/employer, a Compliance
   bona-fide determination *first* for self-employed, the General Manager for voluntary contributors
   (AD-5).
4. That sign-off — and only that sign-off — triggers a call through MuleSoft to the **ODS**, which mints
   the number: it locks a counter, computes the check digit and A/B prefix exactly as the legacy system
   did, and commits (AD-4).
5. The number returns to the Case; the applicant is notified; a credential is issued.

**Why this is safe even when things fail.** Issuing a number crosses three systems in three trust zones,
so it cannot be one all-or-nothing transaction. We treat it as a **durable saga** (AD-14): the ODS
records the number as "pending acknowledgement," Salesforce confirms it received the number, and only then
is it marked "issued." If any leg times out, the record is re-driven from a durable log — a number is
**never minted twice for one case** (the case ID is the unique key, AD-4) and **never silently lost**.
And the ODS's own integration adapter (the `sys-ods` System API) independently checks the sign-off is
genuine before minting (AD-5 + AD-13) — so no one can obtain a number by calling the API directly.

---

## 4. Retiring NIMS: coexistence, cutover, and reconciliation

This is the real risk, and the design treats it as first-class.

**Coexistence.** NIMS and the new platform run in parallel. NIMS keeps updating the records it already
owns and keeps serving the legacy processes still attached to it. The two systems sync by **nightly CSV**
through MuleSoft — the only integration NIMS supports (AD-8).

**One minter, always (AD-9, the target we chose).** At cutover, **NIMS stops creating new numbers.** All
*new* registrations are created in the new system, and the ODS is the sole minter — unconditionally. This
removes the collision risk entirely rather than engineering around it. The cost is operational, not
technical: from cutover, offices create new registrations in the Salesforce console (a narrow change to
one workflow, while NIMS keeps doing everything else). *If Phase 0 profiling shows the offices genuinely
cannot make that switch at once, the spine documents a fallback — giving NIMS and the ODS non-overlapping
number ranges — gated on confirming there is room in the 7-digit number space.*

**No conflicting edits (AD-10).** During coexistence every record has exactly one system allowed to change
it — the one that created it — until it is formally migrated. The other side holds a read-only copy. This
prevents the "both edited the same person" problem by design, rather than trying to merge conflicts after
the fact.

**Reconciliation with a settlement clock (AD-11).** Because the sync is nightly, a record can legitimately
be "not yet copied across" without being lost. So reconciliation distinguishes **lagged** (within the
expected sync window — fine) from **orphaned** (missed its window — a real defect). The ODS keeps a ledger
that tracks every number through states (`pending → issued → replicated → reconciled`). **NIMS is not
switched off until every record and number provably matches** — and the cutover stays **reversible** until
that point.

**Phase 0 must happen first.** Before any of this, we profile NIMS: read its current number counter, map
where numbers are actually used (including the messy suspense/invalid ones), and quantify duplicates. That
profiling decides the fallback question and sizes the migration.

---

## 5. Reuse, don't rebuild (and the one thing we do build)

Registration **consumes** shared services through MuleSoft rather than reinventing them (AD-12):
- **Statutory rules** (e.g. VC eligibility) via the shared rules engine.
- **Notifications** via the shared notification service.
- **Once-only verification** (TIN, business registration) via the shared interoperability layer.
- **RBAC** — the shared access model, enforced **independently at every tier and deny-by-default**, so a
  permission gap never accidentally exposes personal data (AD-13).

**The one exception is authentication, which we *build*:** a shared **Keycloak** identity provider (AD-18,
detailed in §2) — realizing the whole-of-government single sign-on. No app builds its own login.

**MuleSoft is kept deliberately small (AD-19).** Because Salesforce owns the process and Keycloak owns
identity, MuleSoft is just *one thin portal API + one adapter per backend* — there is **no separate
orchestration tier**. Orchestration lives in Salesforce; integration lives in MuleSoft; they don't overlap.

The contributions capability is a neighbour, not part of this scope; it reads person data from the shared
ODS.

---

## 6. Delivery phasing (how the architecture rolls out)

Phase order is itself an architectural rule (AD-16): a control's automation never ships before its
baseline, and nothing goes live before the legal gate clears.

- **Phase 0 — Unblock & profile.** NIMS data profiling (counter, distribution, duplicates); resolve the
  legal blockers (Privacy Policy, GM digital-signature standing); confirm office readiness (decides the
  minting fallback); incorporate client-doc inputs.
- **Phase 1 — Close the transaction (MVP).** React portal + Salesforce console + ODS minting, with
  **officer-gated** issuance (manual verify + sign-off + core deny-by-default RBAC). Employer and
  employed-person registration issue real numbers online. Core data model + reference data live.
- **Phase 2 — Verify & instrument.** Automate document verification, add once-only cross-registry checks,
  digital case-tracking + SLAs, notifications, the full RBAC grant matrix.
- **Phase 3 — Complete personas & credential.** Self-employed compliance-first path, voluntary
  contributors, digital credential, lifetime self-service forms.

---

## 7. Key risks (architecture view)

| Risk | How the design handles it |
|---|---|
| NIMS cutover corrupts the system of record | Parallel run, one-minter target, origin-owns edits, settlement-clock reconciliation, reversible until parity (AD-9/10/11) |
| A number minted twice or lost across the cloud↔on-prem hop | Durable issuance saga + idempotency on case ID (AD-4/AD-14) |
| Someone obtains a number without proper sign-off | Verifiable sign-off assertion checked at the ODS adapter (`sys-ods`) before minting (AD-5) |
| Personal data exposed via a permission gap | RBAC enforced at every tier, deny-by-default (AD-13) |
| PII leaves Guyana via the foreign cloud (sovereignty breach) | PII never stored in / sent through / rendered by Salesforce; on-prem ODS/Mayan + on-prem officer PII panel (AD-20) |
| Not enough room in the number space for the fallback | Phase 0 profiling decides before we commit; one-minter target avoids the question |
| Digitisation excludes low-connectivity users | Assisted/offline capture joins the same governed pipeline (AD-15, NFR-01) |

---

## 8. Open items carried from the spine

- **Coexistence-minting fallback** (disjoint number bands) — decided at Phase 0 by data profiling.
- **OD-1 foreign-national/illegal-entrant handling** — pending client ruling; partial Phase 1 blocker.
- **Legal go-live gates** — Privacy Policy and GM digital-signature standing (design around, resolve in Phase 0).
- **Digital credential** legal weight; **document storage** limits; **SLA** durations — configuration/policy set with NIS.
- **Exact platform versions** — pinned at Phase 0 (guidance: PostgreSQL 16/17/18 not 14; Mule 4.x LTS; Mayan 4.11.x).

---

*Prepared by Winston (System Architect). The authoritative build contract is `ARCHITECTURE-SPINE.md`;
this document explains it. Recommended next: adopt the spine as a spec companion, then break Phase 1 into
epics & stories. The cutover/reconciliation and the ODS minting service are the two components to
prototype earliest — they carry the most risk.*

---
name: 'NIS Registration Modernization'
type: architecture-spine
purpose: build-substrate
altitude: initiative
paradigm: 'API-led connectivity (MuleSoft) with strict system-of-record separation'
scope: 'Registration capability — React portal + Salesforce process/console + on-prem MuleSoft + ODS (enterprise MDM) + Mayan EDMS, replacing legacy NIMS'
status: final
created: '2026-07-09'
updated: '2026-07-09'
binds: [C_ACCOUNT, C_EMPLOYER_REG, C_EMPLOYEE_REG, C_SELFEMP_REG, C_VC_REG, C_REG_APPROVAL, C_REG_DATA, C_REG_DOCS]
sources:
  - outputs/registration/prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md
  - outputs/registration/Registration_BRD.md
  - outputs/registration/Registration_AsIs_ToBe_Analysis.md
  - inputs/registration/ (01_asis .. 06_tobe)
companions: []
---

# Architecture Spine — NIS Registration Modernization

## Design Paradigm

**API-led connectivity with strict system-of-record (SoR) separation.** No system talks to another
except through the on-premise MuleSoft layer, kept deliberately thin: **one Experience API** for the
React public portal plus **one System API per backend** — and **no Process/orchestration tier**, because
**Salesforce owns the process** (AD-17) and MuleSoft is kept to integration only (AD-19). Identity is
provided by a shared **Keycloak** service (OIDC/OAuth2, AD-18) that every surface and service federates
to. Each backend owns one kind of truth and nothing else owns it: presentation (React), process/case
(Salesforce), canonical master data (ODS/PostgreSQL — the enterprise MDM), documents (Mayan EDMS). The
legacy NIMS is a further backend during coexistence, reachable only by batch CSV. The System-API adapter
tier is the anti-corruption layer that makes "consume shared services, don't rebuild them" enforceable.

## Invariants & Rules

Dependency direction (who may call whom — all inter-system arrows pass through MuleSoft):

```mermaid
flowchart LR
  React["React portal<br/>(public)"] --> MExp["MuleSoft<br/>Experience API (thin)"]
  SF["Salesforce<br/>owns process + officer console<br/>(public cloud)"] --> MSys["MuleSoft<br/>System APIs"]
  MExp --> MSys
  MSys --> ODS["ODS / PostgreSQL<br/>enterprise MDM<br/>(on-prem)"]
  MSys --> Mayan["Mayan EDMS<br/>documents<br/>(on-prem)"]
  MSys --> NIMS["NIMS (legacy)<br/>CSV batch only<br/>(on-prem)"]
  MSys --> Shared["Shared gov services<br/>rulesengine · notify · interop"]
  MSys --> Ext["External registries<br/>(GRA / Commercial Registry)"]
  React -. OIDC .-> KC["Keycloak<br/>shared IdP (OIDC/OAuth2)"]
  SF -. SSO .-> KC
  MExp -. validate token .-> KC
  MSys -. client-credentials .-> KC
```

### AD-1 — API-led connectivity is the only integration style *(ADOPTED)*
- **Binds:** all
- **Prevents:** point-to-point and DB-to-DB coupling; shared-service schemas leaking into registration code
- **Rule:** every inter-system call routes through MuleSoft; each backend is fronted by exactly one System API; no component calls another backend's database or API directly. MuleSoft is kept minimal — a thin Experience API for the public portal plus one System API per backend, with **no Process/orchestration tier** (Salesforce owns orchestration — AD-17, AD-19).

### AD-2 — System-of-record separation *(ADOPTED)*
- **Binds:** all
- **Prevents:** split ownership of a datum across systems
- **Rule:** React holds no data of record; **Salesforce** is SoR for process/case state (registration cases, approval, queues) — which is **PII-free** (AD-20); **ODS** is SoR for all canonical master data **and PII** (person, employer, identifiers, reference data), including in-flight draft records; **Mayan** is SoR for documents. A datum has exactly one SoR; other systems hold read replicas or transient on-demand views only.

### AD-3 — ODS is the shared enterprise MDM *(ADOPTED)*
- **Binds:** C_REG_DATA, reg_person, reg_employer, reg_identifier, reg_refdata
- **Prevents:** per-capability duplicate identity stores; cross-capability duplicate persons (legacy pain)
- **Rule:** the ODS is the single canonical person/employer store for the whole scheme; contributions, benefits, and claims **consume** it and never fork it. Registration is the authoritative source for registration-origin attributes; cross-capability identity resolution happens inside the ODS.

### AD-4 — The ODS is the sole minter; allocation is idempotent per case *(ADOPTED)*
- **Binds:** reg_identifier, C_EMPLOYEE_REG, C_EMPLOYER_REG, C_SELFEMP_REG
- **Prevents:** duplicate, gapped, colliding, or **double-minted** identifiers; the legacy suspense/invalid-number failure mode
- **Rule:** only the ODS allocation service mints a number, and it is the **single** minter (AD-9). The invariant is *exact fidelity to the legacy `CHK_FOR_UPDATE` output* (same base sequence, check digit, A/B prefix) with **zero collisions** — the SQL primitive that achieves it is **seed** (see Structural Seed), not the invariant. Allocation is **idempotent keyed on `case_id`**, enforced by a UNIQUE constraint in the allocation ledger: a case maps to at most one number, so any retry (Salesforce Flow, MuleSoft redelivery) returns the same number rather than minting another. React and Salesforce may *request* a number; neither may compute or assign one.

### AD-5 — Persona-appropriate gate, verified at the minting System API *(ADOPTED)*
- **Binds:** C_REG_APPROVAL, P_REG_APPROVE, FR-24a, FR-17, FR-22, FR-10, FR-04
- **Prevents:** a number committed without the required human authority; and (with AD-13) minting for any caller who can reach the minting System API
- **Rule:** minting is gated by the **persona-appropriate authority** — Records Supervisor sign-off (employed/employer), Compliance bona-fide determination *before* any number (self-employed, FR-17), or General-Manager approval (VC, FR-22). The gate emits a **verifiable sign-off assertion** (a signed, traceable token tied to `case_id` + approver identity, carried on the Keycloak-authenticated call); the **`sys-ods` System API validates that assertion before minting** and rejects any allocation request lacking it — it does **not** trust that the caller already gated (per AD-13). Manual verification (FR-28a) and the duplicate check (FR-08/13) are gate preconditions.

### AD-6 — Deployment trust zones *(ADOPTED)*
- **Binds:** all
- **Prevents:** ungoverned cross-zone traffic and hidden latency/trust boundaries
- **Rule:** on-premise trust zone = {MuleSoft, ODS, Mayan, NIMS}; public cloud = Salesforce; public = React. All cloud↔on-prem and public↔on-prem traffic crosses **only** through MuleSoft. The number-issuance path therefore crosses one cloud→on-prem hop (Salesforce → MuleSoft → ODS), all within acceptable on-prem latency for the ODS leg.

### AD-7 — Centralised single Salesforce org *(ADOPTED — resolves OD-6)*
- **Binds:** Salesforce process layer, C_REG_APPROVAL, NFR-08
- **Prevents:** per-office data partitioning that reintroduces cross-office invisibility and duplicate numbers
- **Rule:** one Salesforce org; the 13 offices are modelled as territories + queues with sharing rules, not separate data stores. Case routing and record access are role/territory-driven; no physical file transfer between offices.

### AD-8 — NIMS integration is batch CSV only *(ADOPTED — client hard constraint)*
- **Binds:** coexistence, cutover, sync
- **Prevents:** designing any real-time dependency on a system that cannot serve one
- **Rule:** NIMS has no synchronous API. Its only I/O is manual CSV extract/import, mediated by a MuleSoft file-based System API with schema validation on ingest. No component may assume a real-time NIMS call.

### AD-9 — Coexistence minting: NIMS stops minting at cutover *(ADOPTED — target; fallback in Deferred)*
- **Binds:** cutover, reg_identifier, C_EMPLOYEE_REG, C_EMPLOYER_REG
- **Prevents:** two independent minters and the number-collision risk
- **Rule:** at cutover NIMS stops minting new numbers; the ODS becomes sole minter unconditionally (AD-4 holds without qualification). Creating a **new** registration moves to the Salesforce console for all offices (a narrow big-bang on the new-registration flow only). NIMS continues to update existing records and run un-migrated legacy downstream until sunset.

### AD-10 — Coexistence conflict model: origin-owns-until-migrated *(ADOPTED)*
- **Binds:** sync, reg_person, reg_employer
- **Prevents:** dual-authority write conflicts and lossy last-writer-wins on identity records
- **Rule:** every record has exactly one authoritative writer — the system that created it — until formally migrated. Existing records: NIMS authoritative → CSV → ODS replica. New records: ODS authoritative → CSV → NIMS replica (so un-migrated legacy downstream sees ODS-minted numbers). Ownership flips NIMS→ODS on batch migration; the non-owning side is read-only.

### AD-11 — Reconciliation with a settlement clock; reversible until parity *(ADOPTED)*
- **Binds:** cutover, migration, sync
- **Prevents:** decommissioning the legacy SoR before parity; and mistaking a CSV-lagged record for an orphaned one (false nightly parity breach)
- **Rule:** the **ODS allocation ledger is a state machine** (`PENDING_ACK → ISSUED → REPLICATED → RECONCILED`) and the source of truth: every number traces to an ODS (or pre-cutover NIMS) issue. Reconciliation applies a **settlement clock** — a record/number is *orphaned* (a defect) only if it misses ack past a defined settlement window; within the window it is *lagged* (expected), so the nightly batch never falsely breaches parity. **Cutover is reversible** (rollback path retained) until parity is proven and the window has closed; NIMS is not decommissioned before then.

### AD-12 — Consume shared services, never rebuild (auth excepted) *(ADOPTED)*
- **Binds:** C_ACCOUNT, all cross-cutting touchpoints, AD-18
- **Prevents:** a registration-local reimplementation of rules, notification, or interop
- **Rule:** shared services `rulesengine`, `notify`, and `interop` (once-only) are consumed only through their MuleSoft System APIs — no rules engine or notification channel is built inside registration. **Authentication is the one exception: it is *built* as a shared Keycloak service (AD-18)**, not a pre-existing service to consume — realizing the whole-of-government shared-auth intent (`BM-01A`). Identity and role claims originate in Keycloak, are carried in the access token, and are enforced deny-by-default at each tier (AD-13).

### AD-13 — RBAC enforced at every tier, deny-by-default *(ADOPTED)*
- **Binds:** NFR-02, FR-38a, FR-38, all PII
- **Prevents:** PII exposure and unauthorised actions when one tier assumes another enforced access; a deferred grant matrix defaulting *open*
- **Rule:** the shared RBAC model is enforced **independently and deny-by-default** at each tier it passes — React (UI gating), MuleSoft (API authorization), Salesforce (record/field access), ODS (data access). No tier trusts an upstream tier to have enforced access on its behalf. Because the full grant matrix (FR-38) is deferred, Phase 1 core role-gating (FR-38a) **must fail closed** — a field or action with no explicit grant is denied, never exposed.

### AD-14 — Issuance is a durable saga across the trust boundary *(ADOPTED)*
- **Binds:** number issuance, AD-4, AD-5, AD-6
- **Prevents:** an orphaned number when ODS commits but the Salesforce↔MuleSoft leg fails (the cloud→on-prem hop is not one transaction)
- **Rule:** issuance spans three zones and cannot be one ACID transaction, so it runs as a **durable saga**: the ODS ledger records the allocation `PENDING_ACK` at commit; Salesforce persists the number and returns an ack (idempotent on `case_id`, AD-4); the ledger advances to `ISSUED` only on ack. Unacked allocations are re-driven from the ledger (a durable outbox), never silently dropped or re-minted. No committed case holds a number without a matching `ISSUED` ledger entry, and none is minted twice for one case.

### AD-15 — Assisted/offline capture converges on the governed pipeline *(ADOPTED)*
- **Binds:** NFR-01, C_ACCOUNT, all registration journeys
- **Prevents:** a second, ungoverned front door that mints numbers or writes master data outside the officer-gate + SoR path
- **Rule:** any assisted-digital or offline-capture channel (hinterland, offshore, in-office) feeds the **same** Salesforce case pipeline, the **same** persona gate (AD-5), and the **same** ODS minter (AD-4). Offline capture may defer submission, but on submission it joins the one governed path — it never mints, never writes master data directly, and never bypasses the gate.

### AD-16 — Phase order is an invariant; no go-live before the legal gate *(ADOPTED)*
- **Binds:** all, PRD phasing P0–P3, NFR-03, NFR-04
- **Prevents:** shipping an automation ahead of its baseline control, or going live before the legal blockers clear
- **Rule:** within each control, the Phase-1 baseline precedes its later automation — FR-28a before FR-28, FR-24a before FR-24, FR-38a before FR-38 (an automated control may not replace a baseline that is not yet live). No production go-live occurs until the **Phase 0 legal gate** — Privacy Policy (NFR-03) and GM digital-signature legal standing (NFR-04) — is cleared.

### AD-17 — Salesforce owns the canonical process; surfaces are thin *(ADOPTED)*
- **Binds:** all registration journeys, React portal, Salesforce officer console, P_* processes
- **Prevents:** the registration process being implemented twice (once per surface) and drifting; a surface bypassing the canonical Case lifecycle or gate
- **Rule:** the registration process — Case lifecycle, state transitions, authoritative validation, the persona gate (AD-5), and orchestration of cross-system steps — lives **once**, in Salesforce (Flows/Apex). Every surface is a thin experience layer over that one process: the **officer console** is the native Salesforce UI; the **React portal** calls a MuleSoft Experience API that delegates to the *same* Salesforce process (React never calls Salesforce directly, per AD-1). No surface implements an authoritative validation rule or state transition — client-side checks are cosmetic UX hints, always re-validated by the Salesforce process. Salesforce orchestrates over **PII-free** case state (AD-20): it owns *process/workflow* validation and routing, but **data-dependent** checks that need PII — duplicate match (name+DOB), canonical-reference validation, eligibility — execute in the **ODS/rules engine via MuleSoft**, invoked by the Salesforce process, never performed in Salesforce. Every registration is one Case carrying a `channel` attribute (`portal` | `console`) with an identical downstream lifecycle regardless of channel.

### AD-18 — Keycloak is the shared authentication service (single IdP) *(ADOPTED)*
- **Binds:** C_ACCOUNT, FR-01, FR-02, NFR-02, all surfaces & services
- **Prevents:** per-app identity silos; passwords stored in NIS apps; a bespoke login on any surface
- **Rule:** a **Keycloak** deployment is the single identity provider (OIDC/OAuth2) for the whole platform (realizing `BM-01A`) — as the **identity store and token issuer only; it hosts no user-facing screens**. All auth UI — **signup, login, password reset — is owned and rendered by the React portal** (NIS-branded), integrating with Keycloak via its APIs: **signup** creates the user through a Mule-fronted **Keycloak registration/Admin API** call (never direct browser→Admin-API); **login** exchanges credentials for tokens via the portal's auth integration (grant pattern — themed redirect vs token-endpoint via BFF — is a dev-lead implementation choice; the invariant is Keycloak issues every token and verifies every credential). The **Salesforce** officer console **SSO-federates** to Keycloak (OIDC/SAML); **MuleSoft** and the **ODS/services** **validate** Keycloak-issued tokens and reject unauthenticated calls; **service-to-service** uses **client-credentials**. **Roles/RBAC claims are sourced from Keycloak** and carried in the token, enforced deny-by-default per tier (AD-13). No NIS component other than Keycloak stores or verifies a password. A realm defines clients for `portal`, `salesforce`, `mule`, and backend services; token lifetimes, refresh, and logout are realm-configured.

### AD-19 — MuleSoft footprint is minimal (no Process tier) *(ADOPTED)*
- **Binds:** AD-1, AD-17, the integration surface
- **Prevents:** duplicating orchestration in MuleSoft when Salesforce already owns the process; API sprawl
- **Rule:** because Salesforce owns the process (AD-17) and Keycloak owns identity (AD-18), MuleSoft is limited to two concerns: **(1) one thin Experience API** for the React portal (token validation, request shaping, accept-and-ack), and **(2) one System API per integrated backend** — `sys-ods`, `sys-mayan`, `sys-nims`, `sys-rules`, `sys-notify`, `sys-interop`. **No MuleSoft Process/orchestration tier is built**; Salesforce orchestrates and calls the System APIs directly. Adding a new MuleSoft API requires a backend it adapts or the single portal Experience API — orchestration logic never accretes in MuleSoft.

### AD-20 — PII stays in Guyana; never in, through, or rendered by Salesforce *(ADOPTED — data-sovereignty law)*
- **Binds:** AD-2, AD-6, AD-17, NFR-02, all person/employer PII
- **Prevents:** PII leaving Guyana via a foreign-hosted cloud; conflating "owns the process" with "stores/handles the data"
- **Rule:** Guyana's data-sovereignty law requires **PII to remain in Guyana**. PII (name, DOB, mother's maiden name, TIN, address) and documents are mastered **on-prem** in the **ODS** and **Mayan** from the moment of capture (a draft record is created in the ODS at submission via MuleSoft). Because **Salesforce public cloud is outside Guyana**, PII must **never be stored in, transit, or render through** Salesforce. The Salesforce Case holds **only** a reference to the ODS record plus **non-PII** process/routing attributes (registration type, office/territory, status, timestamps, approver identity, `case_id`) — **non-PII operational data in Salesforce cloud is permitted** (the sovereignty law restricts PII, not process metadata). The **officer's PII view is served from an on-prem component** embedded in the one Salesforce console (**Option A**, chosen): a web component / iframe micro-frontend that queries the ODS **client-side from the officer's in-country browser** (via MuleSoft, presenting the officer's Keycloak token) — data path ODS → MuleSoft → browser, bypassing Salesforce servers. It must **never** use a **server-side Apex callout** (that executes on Salesforce's foreign servers and would route PII abroad) nor Salesforce **External Objects/OData** (same reason). PII lives only transiently in browser memory — never written to a Salesforce field, cache, or log. The NIS/Employer number, being a personal identifier, is likewise **PII: stored in the ODS, not Salesforce** (the Case only flips to "Registered" and holds the `case_id`). Data-dependent checks (duplicate/eligibility) run in the ODS/rules engine and return only a **non-PII verdict** to Salesforce, never the matched person's data.

## Consistency Conventions

| Concern | Convention |
| --- | --- |
| Entity naming | Canonical entities `reg_person`, `reg_employer`, `reg_identifier`, `reg_refdata`, `reg_accessmatrix`, `reg_document`, `reg_case`, `reg_credential` (from the To-Be graph). Salesforce objects map to these names; MuleSoft System APIs are named `sys-<backend>` — `sys-ods`, `sys-mayan`, `sys-nims`, `sys-rules`, `sys-notify`, `sys-interop` (no `sys-auth`: identity is Keycloak, AD-18); the single portal API is the Experience API. |
| Identity & auth | Keycloak is the single IdP (AD-18): React uses OIDC Authorization Code + PKCE and sends a bearer token; Salesforce SSO-federates; MuleSoft and ODS validate tokens; service-to-service uses OAuth2 client-credentials; roles are Keycloak claims enforced per tier (AD-13). No component stores a password of record. |
| Data residency (PII) | Sovereignty: PII stays in Guyana. PII + documents live in ODS/Mayan (on-prem) **only**; the Salesforce Case holds references + non-PII process attributes (AD-20). PII is never stored in, transits, or renders through Salesforce's foreign cloud — the officer PII view is served from an **on-prem panel** (not Salesforce External Objects). Data-dependent checks (duplicate/eligibility) run in ODS, not Salesforce. |
| NIS/Employer number | `A/B prefix + 7-digit base + check digit`; prefix and check digit are **derived** by the ODS (AD-4), never entered or computed elsewhere. Employer number is a separate 6-digit space, same rule. |
| Names & text | Full Unicode/UTF-8; extended length (no legacy 20/15-char truncation); distinct searchable `alias` field separate from legal name (FR-33/34). |
| Reference data | Governed & versioned in the ODS; international standards where they exist (ISO 3166 for countries); no flat-file lists (FR-32). |
| Dates & errors | ISO 8601 dates end-to-end; a single canonical error envelope defined at the MuleSoft tier and returned to all callers. |
| State mutation | Numbers mutate only via the ODS allocation service; case state mutates only in Salesforce; documents only in Mayan. Cross-system change propagates by the defined sync (real-time via MuleSoft for modern systems; batch CSV for NIMS). |
| Idempotency & atomicity | Allocation is idempotent on `case_id` (UNIQUE in the ledger); issuance runs as a ledger-backed saga (`PENDING_ACK→ISSUED`) with a durable outbox re-driving unacked allocations (AD-4, AD-14). |
| Surface responsibilities | Salesforce owns the process (AD-17); React is a thin experience layer over a MuleSoft Experience API; the Experience API **accepts-and-acknowledges** public submissions durably so a transient Salesforce outage never loses an applicant's submission. A Case carries `channel` (`portal`\|`console`). |
| Audit | Every number issuance and every approval action carries a who/when/outcome audit record (NFR-06). |

## Stack

<!-- Client-mandated platforms; exact patch versions are set by the NIS/Ksquare environment and confirmed at Phase 0. -->

| Name | Version |
| --- | --- |
| React (public portal SPA; OIDC Auth Code + PKCE) | current LTS (client-environment pinned) |
| Salesforce (process + officer console, public cloud; SSO to Keycloak) | current release |
| Keycloak (shared IdP / OIDC-OAuth2, on-prem) | current release (verify at Phase 0) |
| MuleSoft Anypoint (on-prem; Experience API + System APIs only — no Process tier) | current LTS (on-prem) |
| PostgreSQL (ODS / enterprise MDM, on-prem) | current supported major |
| Mayan EDMS (documents, on-prem) | current release |

## Structural Seed

**Container / trust-zone view:**

```mermaid
flowchart TB
  subgraph public["Public"]
    React["React portal — applicants/employers"]
  end
  subgraph cloud["Public cloud"]
    SF["Salesforce — cases, approval, officer console"]
  end
  subgraph onprem["On-premise trust zone"]
    KC["Keycloak — shared IdP (OIDC/OAuth2)"]
    Mule["MuleSoft — Experience API + System APIs (no Process tier)"]
    ODS["ODS / PostgreSQL — enterprise MDM + number minting"]
    Mayan["Mayan EDMS — documents"]
    NIMS["NIMS (legacy) — CSV batch only"]
  end
  React --> Mule
  SF --> Mule
  Mule --> ODS
  Mule --> Mayan
  Mule --> NIMS
  Mule --> Shared["Shared services: rulesengine · notify · interop"]
  React -. OIDC .-> KC
  SF -. SSO .-> KC
  Mule -. token validation .-> KC
```

**Core entity relationships (names + ownership only; attributes are owned by the code):**

```mermaid
erDiagram
  reg_person ||--o{ reg_identifier : "holds"
  reg_employer ||--o{ reg_identifier : "holds"
  reg_person ||--o{ reg_case : "subject of"
  reg_employer ||--o{ reg_case : "subject of"
  reg_case ||--o{ reg_document : "attaches"
  reg_case ||--o| reg_credential : "issues"
  reg_person }o--o{ reg_employer : "employed by"
  reg_refdata ||--o{ reg_person : "codes"
  reg_accessmatrix ||--o{ reg_case : "governs"
```

**Issuance + coexistence sequence (the load-bearing flow):**

```mermaid
sequenceDiagram
  participant O as Officer (SF console)
  participant SF as Salesforce (owns process)
  participant M as MuleSoft (sys-ods System API)
  participant ODS as ODS (minter + MDM)
  participant NIMS as NIMS (CSV batch)
  O->>SF: verify docs (FR-28a) + review; Records Supervisor sign-off
  SF->>M: allocate(case_id) + signed sign-off assertion (Keycloak token)
  M->>M: validate token + sign-off assertion (AD-5)
  M->>ODS: FOR NO KEY UPDATE counter → base+check+prefix → commit (PENDING_ACK)
  ODS-->>M: NIS/Employer number
  M-->>SF: number; case → Registered; ledger → ISSUED on ack (AD-14)
  Note over ODS,NIMS: nightly batch CSV via MuleSoft
  ODS-->>NIMS: new records (ODS-minted) → NIMS replica
  NIMS-->>ODS: existing-record updates → ODS replica (until migrated)
```

**Number-minting mechanics (seed — the code owns this):** a single counter row locked with
`SELECT … FOR NO KEY UPDATE` (not a `SEQUENCE` — `nextval` leaves gaps), a minimal locked transaction
under `READ COMMITTED`, the check-digit + A/B-prefix computation, and a UNIQUE `case_id` column on the
allocation ledger for idempotency (AD-4). The invariant is the *output fidelity + no collision + saga
state*, not these primitives.

**Minimal source/component layout:**

```text
registration/
  portal-web/         # React SPA (public) — presentation only; OIDC Auth Code + PKCE
  keycloak/           # realm + clients (portal, salesforce, mule, services), roles/claims, token config — shared IdP (AD-18)
  mule/
    experience/       # ONE thin Experience API (portal): token validation, shaping, accept-and-ack
    system/           # System APIs: sys-ods, sys-mayan, sys-nims, sys-rules, sys-notify, sys-interop  (no Process tier — AD-19)
  salesforce/         # objects (reg_case, approval), Flows/Apex (owns process + orchestration), officer console; SSO to Keycloak
  ods/                # PostgreSQL schema (canonical entities), allocation service (CHK_FOR_UPDATE port + sign-off-assertion check), migration/reconciliation jobs
```

## Capability → Architecture Map

| Capability / Area | Lives in | Governed by |
| --- | --- | --- |
| C_ACCOUNT (accounts/auth, bot mitigation) | React + Keycloak (IdP) + MuleSoft | AD-1, AD-12, AD-13, AD-18 |
| C_EMPLOYER_REG / C_EMPLOYEE_REG / C_SELFEMP_REG / C_VC_REG | React (capture) → Salesforce (case) → ODS (mint/master) | AD-2, AD-4, AD-5, AD-9 |
| C_REG_APPROVAL (approval, queues, SLA) | Salesforce | AD-5, AD-7 |
| C_REG_DATA (master data, reference, number) | ODS | AD-3, AD-4 |
| C_REG_DOCS (documents, verification) | Mayan + Salesforce (flag) | AD-2, AD-1 |
| Number issuance | ODS allocation service + issuance saga | AD-4, AD-5, AD-9, AD-14 |
| Assisted / offline capture | React / in-office → same Salesforce pipeline | AD-15, NFR-01 |
| Coexistence / migration | MuleSoft (CSV) ↔ NIMS/ODS | AD-8, AD-9, AD-10, AD-11 |
| Identity & authentication | Keycloak (shared IdP) | AD-18, AD-13 |
| Integration surface | MuleSoft: 1 Experience API + System APIs (no Process tier) | AD-1, AD-19 |
| Cross-cutting (rules, notify, interop) | Shared services via MuleSoft System APIs | AD-12 |

## Deferred

- **Coexistence-minting fallback (disjoint number bands + two minters).** Documented alternative to AD-9,
  adopted **only if** Phase 0 proves the 13 offices cannot switch new-registration creation to the console
  at cutover. Itself gated on a Phase 0 headroom/distribution check of NIMS `TB_NEXT_NEWNO`.
- **Phase 0 data profiling (blocks band decision + migration).** Read NIMS counter value; profile the
  allocated-number distribution and the duplicate/suspense/invalid legacy numbers (OD-8). Owns the B-vs-fallback call.
  **Algorithm itself no longer a design gap:** the client's TDD Part 6 (PostgreSQL ODS Specification)
  confirms the minting design end-to-end — `generate_nis_number()` (SERIALIZABLE + `FOR UPDATE` lock,
  single active A/B series, exhaustion-triggered switch + SysAdmin alert), the Luhn check-digit function,
  and the legacy-number resolution model (`legacy_number_map` typed PERMANENT/INVALID/SUSPENSE/
  GLOBAL_TRANSFER/VOLUNTARY/ELECTRONIC_ERROR + `global_transfer()` merge). What remains open is purely
  operational/data: (1) the live seed value — current `TB_NEXT_NEWNO` high-water mark, read at migration
  time; (2) the exact legacy number-type prefix/merge edge-case write-up (multiple merges onto one
  permanent number etc.) — still open on the client side per their own gap register (their GAP-REG-003,
  owner NIS IT). REG-FND-11 (GATE-P0) should be scoped against this narrower remainder, not a from-scratch
  algorithm design.
- **OD-1 foreign-national / illegal-entrant handling** — PENDING FROM CLIENT; partial Phase 1 blocker for that sub-scenario.
- **PII rendering — RESOLVED (data sovereignty, AD-20):** because PII may not leave Guyana, it may not transit or render through Salesforce's foreign cloud; the officer PII view is served from an **on-prem component** (embedded panel; ODS → on-prem → in-country browser), not Salesforce External Objects. Confirmed: officer browsers are in-country (NIS offices).
- **Go-live legal blockers** — Privacy Policy (NFR-03) and GM digital-signature standard/CA/platform (NFR-04); design around, not resolved here.
- **Digital credential (FR-35)** format/legal weight (OD-9); document storage limits (FR-31); SLA durations (FR-26) — configuration/policy values, set with NIS.
- **Exact platform patch versions** — pinned to the NIS/Ksquare environment at Phase 0. Web-verified
  guidance (2026-07): PostgreSQL 16/17/18 (**avoid 14 — EOL Nov 2026**); MuleSoft Mule 4.x on an LTS/Edge
  channel; Mayan EDMS 4.11.x; React current LTS.
- **Contributions-capability internals** — hand-off boundary only (gap G-7); consumes ODS, owned elsewhere.

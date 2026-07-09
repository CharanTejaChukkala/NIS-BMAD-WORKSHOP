---
name: 'Adversarial Review — NIS Registration Architecture Spine'
type: architecture-review-adversarial
target: ARCHITECTURE-SPINE.md
scope: 'Registration capability spine (AD-1 .. AD-13)'
reviewer-stance: adversary (compatible-but-broken hunt)
created: '2026-07-09'
---

# Adversarial Review — Architecture Spine (NIS Registration)

## Verdict

The spine is strong on *topology* (AD-1/AD-2/AD-6 are airtight) but leaks badly on *timing, atomicity, and cross-tier state agreement*: two teams can each obey every AD to the letter and still double-mint a number, orphan one, resurrect a deleted person, or expose PII. The officer-gate (AD-5) and the idempotency clause (AD-4) are asserted but not made mechanically enforceable across the cloud→on-prem hop, and the coexistence conflict model (AD-10) has an unowned window and a reconciliation blind spot. **Nine holes; the number-issuance atomicity and idempotency-key ownership holes are ship-blockers.**

## Findings

Counts: **critical 3 · high 3 · medium 2 · low 1**

---

### H1 — [critical] The idempotency token has no owner: Salesforce and MuleSoft each generate a "client token" and neither AD says which

**Two units:** Team A builds the Salesforce approval Flow (AD-5); Team B builds the MuleSoft Process API `issue` orchestration (AD-4). AD-4 says the allocation API is "idempotent per client token" and "a retry never burns a second number." It does **not** say *who mints the token or when*.

**The collision, obeying every AD:** Team A's Flow, on Records Supervisor sign-off, calls the Process API. Team A treats the *Case* as the natural idempotency anchor and reasonably regenerates a fresh token on each *user click / Flow re-entry* (Salesforce Flows retry and re-fire on governor-limit rollback and on "resume" of a paused interview). Team B, seeing no token on some legacy path, defensively mints its own token per inbound HTTP request (also compliant — "may request a number"). Outcome: sign-off fires, Flow times out at the Salesforce 120s callout limit, Salesforce rolls back and the supervisor clicks "sign off" again → **new token → second live number minted** for one case. Both teams obeyed AD-4/AD-5. ODS did its `FOR UPDATE` correctly *twice*.

**Close it — tighten AD-4:** The idempotency key MUST be the `reg_case` id (the SoR-of-process key from AD-2), minted once by Salesforce and immutable for the life of the case; the ODS allocation ledger enforces a **UNIQUE constraint on (case_id)** so a second allocation for the same case returns the *already-minted* number, never a new one. No tier may generate a fresh token on retry. State this as a rule, not an adjective.

---

### H2 — [critical] Non-atomic across the hop: ODS commits the number, Salesforce never records it (orphaned number)

**Two units:** Team B (MuleSoft Process API) and Team D (ODS allocation service). AD-6 explicitly routes issuance across one cloud→on-prem hop (Salesforce → MuleSoft → ODS). AD-4 makes the ODS commit atomic *inside ODS* (`FOR UPDATE` in one transaction). Nothing makes the **round trip** atomic.

**The collision:** ODS mints number `A1234567`, commits the counter row, returns to MuleSoft. The MuleSoft→Salesforce leg (crossing on-prem→cloud) times out or Salesforce is mid-maintenance. The Case never transitions to `Registered`; the number is committed and burned in the ODS ledger but **attached to no case**. Per AD-11 that number "must trace to an ODS issue and appear in both systems" — reconciliation will see it in the ODS ledger, find no Salesforce case, and cannot tell an *orphan* from a *legitimately-issued-but-CSV-lagged* number (H7). Meanwhile H1's retry, if the token rule isn't fixed, mints a *second* number for a case that already silently owns `A1234567`.

**Close it — new AD-14 (issuance is a saga with a durable outbox):** The allocation is a two-phase durable exchange: ODS writes the number to its ledger in `PENDING_ACK` state keyed by case_id; the number is not considered *issued* (and not exported to NIMS, H7) until Salesforce confirms attachment and MuleSoft flips it to `CONFIRMED`. A reconciliation-visible `PENDING_ACK` older than N minutes is an alert, not a valid number. On idempotent retry the pending row is returned, not a new mint.

---

### H3 — [critical] AD-5 gate is enforced in Salesforce only; MuleSoft will mint for anyone who can call the Process API

**Two units:** Team A (Salesforce, owns the sign-off transition) and Team B (MuleSoft Process API). AD-5: "a number is minted only as the effect of the Records Supervisor sign-off ... that transition is the sole trigger of the ... allocation call." AD-13: "no tier trusts an upstream tier to have enforced access." These two ADs **contradict each other** at the issuance path: AD-5 makes Salesforce the sole gate, but AD-13 forbids MuleSoft from trusting Salesforce to have gated.

**The collision:** Team B builds the Process API to faithfully implement AD-5 as "whoever calls me with a valid case id + token gets a number" — because *Salesforce is supposed to be the gate*. Team B is obeying AD-5 (Salesforce is the trigger). But any principal with an OAuth token to the Process API tier — a misconfigured integration user, a QA harness, a compromised service account, a second capability team reusing `sys-ods` — can now mint a permanent number with **no sign-off**, and AD-13 was supposed to prevent exactly this ("unauthorised actions when one tier assumes another enforced access"). AD-5 told Team B to assume; AD-13 told Team B not to. Both cannot be satisfied as written.

**Close it — tighten AD-5 + AD-13:** The Process API MUST independently verify the sign-off, not merely receive a call from Salesforce: the allocation request MUST carry a **verifiable sign-off assertion** (signed claim / Case state token that MuleSoft validates against Salesforce via `sys-*`, or a supervisor-role RBAC claim from authgw checked at the Process tier). "Sole trigger" (AD-5) means *cryptographically attributable to a real sign-off*, not *arrives from the Salesforce host*. Resolve the AD-5/AD-13 contradiction explicitly in the spine.

---

### H4 — [high] Two writers of one datum during the coexistence window: the NIS number lives in both ODS (minted) and NIMS (replica) with no lock on the flip

**Two units:** Team C (MuleSoft CSV sync / NIMS System API, AD-8) and Team D (ODS). AD-10: "every record has exactly one authoritative writer — the system that created it — until formally migrated ... Ownership flips NIMS→ODS on batch migration; the non-owning side is read-only." AD-9: NIMS "continues to update existing records" post-cutover.

**The collision:** Consider an *existing* person (NIMS-authoritative) who, post-cutover, files a **new** self-employment registration. AD-9 routes the new registration to the console → ODS mints a new *identifier* for it. But the *person* record is still NIMS-authoritative (existing, un-migrated). So one `reg_person` now has: an existing NIMS-owned core record AND a new ODS-owned `reg_identifier` hanging off it (the ER diagram: `reg_person ||--o{ reg_identifier`). Team C's nightly CSV import (NIMS→ODS for existing records) overwrites the ODS person replica, potentially clobbering the linkage to the ODS-minted identifier; Team D assumes its identifier row is safe because *it* owns identifiers. AD-10 assigns ownership *per record* but the real world has **one entity spanning two owners** (person owned by NIMS, its new identifier owned by ODS). Both teams obey AD-10; the join gets corrupted.

**Close it — tighten AD-10:** Ownership is per *(entity, attribute-set)*, not per record, OR: the moment an existing person acquires an ODS-minted identifier, that person is **auto-promoted to ODS-authoritative** (forced early migration of exactly that record), so no entity ever straddles two owners. Define the ownership grain and the straddle rule explicitly.

---

### H5 — [high] Reconciliation (AD-11) cannot distinguish an orphaned/failed number from a legitimately CSV-lagged one

**Two units:** Team C (CSV batch, nightly) and Team E (reconciliation/migration jobs, AD-11). AD-11: "every number ... must appear in both systems until migration completes"; AD-8: NIMS I/O is nightly CSV; AD-10: new ODS-minted records propagate to the NIMS replica by batch.

**The collision:** A number minted at 2pm is in ODS but not in NIMS until the ~2am batch — a **12-hour legitimate window** where the number exists in exactly one system. AD-11's parity check ("appear in both systems") is *by design violated every afternoon*. So the reconciliation job cannot use "present in ODS, absent in NIMS" as its orphan/error signal — that signal is indistinguishable from normal lag (and from the H2 orphan, and from an in-flight `PENDING_ACK`). If reconciliation is tuned loose enough to ignore the lag window, it also ignores real orphans; if tuned tight, it false-alarms nightly. AD-11 gives no timing model, so Team E will pick one and be wrong either way.

**Close it — tighten AD-11:** Parity is defined against the **ODS allocation ledger as the sole source of truth** (already stated) with an explicit **settlement clock**: a number is *expected-in-NIMS* only after its batch window has run; a number `CONFIRMED` in ODS (H2) but absent from NIMS *after* its due batch is a reconciliation failure; a `PENDING_ACK` or pre-batch number is *not* a discrepancy. State the lag tolerance as a first-class part of the invariant, keyed off H2's state machine.

---

### H6 — [high] RBAC field-grant matrix (FR-38) is deferred, but ODS and MuleSoft ship in Phase 1 assuming *someone* enforces field-level PII access

**Two units:** Team B (MuleSoft, "API authorization" tier of AD-13) and Team A (Salesforce, "record/field access" tier). AD-13 says RBAC is enforced independently at every tier, but the last line concedes "the full grant matrix (FR-38) depends on the NIS-supplied grant cells" and only "core role-gating (FR-38a)" ships in Phase 1.

**The collision:** Team A ships Salesforce with core role-gating: officers see cases. Team B ships MuleSoft Experience/Process APIs that faithfully propagate authgw claims (AD-12) and return **full canonical person records** from `sys-ods`, because the field-level grant cells that would redact PII don't exist yet (deferred). Each tier believes it did *its* level of AD-13. But no tier does *field-level* redaction in Phase 1 — so the React portal or a broad officer role receives full PII (national IDs, foreign-national data per OD-1) over an API that has role-gating but no field-gating. AD-13 says "no tier trusts an upstream tier," yet on field-level access *every* tier is trusting a matrix that doesn't exist. Both teams are compliant with what shipped.

**Close it — tighten AD-13 (Phase-1 fail-closed default):** Until the FR-38 grant matrix is supplied, every tier MUST **default-deny** field-level PII (return redacted/minimal fields), not default-open. Ship a conservative Phase-1 field allowlist per role, not "everything until the matrix arrives." Name the fail-closed posture as the invariant so no team defaults open.

---

### H7 — [medium] Reordering under batch CSV: a create-then-correct pair can land in NIMS out of order (last-writer-wins resurrects stale data)

**Two units:** Team A (Salesforce/ODS produces new-record + subsequent correction) and Team C (NIMS CSV import). AD-10 forbids "lossy last-writer-wins on identity records" — but only names the NIMS↔ODS *authority* direction. Within a single nightly ODS→NIMS export of new records, ordering of *multiple mutations to the same new record* is not specified.

**The collision:** A new ODS-minted person is created Monday, corrected Tuesday (typo in name). If the CSV export batches by entity and emits only the latest, fine — but if it emits per-transaction rows (a reasonable, AD-compliant design for auditability), and NIMS import applies them in file order or in an order NIMS chooses, a stale "create" row applied after the "correct" row resurrects the typo in the NIMS replica. AD-8's "schema validation on ingest" catches shape, not ordering/staleness. Both teams obey AD-8/AD-10.

**Close it — tighten AD-8/AD-10:** CSV rows MUST carry a monotonic **version/sequence per record** and NIMS import MUST be **idempotent and last-version-wins by that sequence**, not file-order-wins. Alternatively, export only the current snapshot per record per batch. State the ordering guarantee in AD-8.

---

### H8 — [medium] Deletion / merge has no propagation rule: identity resolution inside ODS (AD-3) is invisible to NIMS

**Two units:** Team D (ODS, which per AD-3 does "cross-capability identity resolution" — i.e. merging duplicate persons) and Team C (NIMS replica via CSV). AD-3 makes the ODS the place duplicates get resolved; AD-10 handles *updates* but the sync narrative (create/update rows) never mentions **merge or delete**.

**The collision:** ODS merges two duplicate `reg_person` records (legitimate AD-3 activity — this is the whole point of the MDM). The CSV sync vocabulary is create/update; there is no "this ID was retired into that ID" row. NIMS keeps both persons, its downstream (AD-9, "un-migrated legacy downstream") keeps issuing against the stale one, and the next reconciliation (AD-11) sees a number in NIMS with no matching *live* ODS person and flags a false orphan — or worse, the merge silently diverges the two systems. No AD covers tombstones/merges.

**Close it — new AD-15 (lifecycle completeness):** The sync contract MUST cover the full record lifecycle — create, update, **merge (survivor + retired-id mapping), and soft-delete/tombstone** — for every synced entity, and reconciliation MUST resolve retired ids through the merge map. A CSV vocabulary of only create/update is non-conformant.

---

### H9 — [low] "Request a number" from React is permitted by AD-4's wording, contradicting AD-5's officer gate

**Two units:** Team F (React portal) and Team A (Salesforce gate). AD-4: "React and Salesforce may *request* a number." AD-5: a number is minted *only* as the effect of supervisor sign-off. Read literally, AD-4 authorizes the React portal to *request* (and per H3's weak gate, potentially receive) a number pre-approval.

**The collision:** A React team, obeying AD-4, wires a "get my number" call into the applicant flow (e.g. optimistic UI), reasoning that AD-4 explicitly lets React request one. This is dead against AD-5 but not against AD-4's letter. Combined with H3 (MuleSoft doesn't independently gate), this becomes a real pre-approval mint path.

**Close it — tighten AD-4:** Strike React from the list of things that may request an *allocation*. React may request/display an *already-issued* number for a case; only the Salesforce post-sign-off transition may request an *allocation*. Align AD-4's "may request" list with AD-5's sole-trigger rule so they cannot be read in conflict.

---

## Cross-cutting note

H1, H2, H3, H9 are one interlocking wound at the issuance path: **the mint is a distributed transaction across three trust zones with an under-specified key, no round-trip atomicity, a single-tier gate, and an over-broad requester list.** Fixing them piecemeal leaves gaps; they should be closed together as a single "issuance saga" invariant (proposed AD-14) plus tightened AD-4/AD-5. H5 and H7/H8 are the coexistence counterpart: reconciliation and sync need an explicit state machine, settlement clock, and full lifecycle vocabulary or AD-10/AD-11 are unenforceable in practice.

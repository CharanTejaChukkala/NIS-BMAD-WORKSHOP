# STORY REG-OPS-03 — DevOps | Monitoring & alerting for the async machinery

**Summary:** `DevOps | REG-OPS-03 | Monitoring & alerting — saga, NIMS sync, reconciliation, auth`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Operational visibility for the parts that fail silently: the issuance saga, the NIMS CSV jobs, reconciliation, and authentication. Without this, a stuck allocation or a missed CSV window is discovered by an angry applicant, not an alert.
*Layer / Team:* DevOps / Platform (+ ODS, Mule).
*Alerts (page someone):*
- Issuance saga: any allocation in PENDING_ACK beyond the threshold (stuck mint — a person is waiting on a number).
- NIMS sync: CSV import/export job failed or missed its scheduled window; quarantined-row count spike.
- Reconciliation: any ORPHANED number/record (past the settlement window) — a parity defect by definition.
- Auth: Keycloak unavailable; abnormal login-failure spike (possible attack).
*Dashboards:* service health + latency per component (React endpoints, Mule APIs, ODS, Mayan, Keycloak); business counters (registrations submitted/issued per day, queue depth per office).
*Acceptance Criteria:*
- Given each alert condition above, when it occurs in any environment, then an alert fires to the on-call channel with actionable context (case_id / job id / counts).
- Given the dashboards, then current health and the business counters are visible per environment.
- Given an alert, then a documented runbook entry exists for its response (incl. re-driving a stuck saga entry).
*Technical Context:*
- Issuance-saga alert backs onto `reg_allocation_ledger` (§4): `case_id` UNIQUE, `state` ∈ {PENDING_ACK, ISSUED, REPLICATED, RECONCILED}. "Stuck mint" = a row stuck in PENDING_ACK past threshold; the runbook re-drives via the durable outbox rather than re-minting, since allocation is idempotent on `case_id` (AD-4/AD-14).
- Reconciliation alert encodes AD-11's settlement clock: a number/record is ORPHANED (defect) only once it misses ack past the defined settlement window — within the window it is LAGGED (expected), so the alert must not fire on lag alone. Backing ops: `sys-ods GET /ledger/{case_id}` and `sys-nims GET /reconcile` (parity feed vs ledger).
- NIMS-sync alert backs onto `sys-nims POST /import` / `GET /export` (nightly batch CSV, AD-8); "quarantined rows" = schema-validation failures on ingest.
- Auth alert targets Keycloak realm `nis` availability and login-failure spikes (AD-18) — relevant given `portal`/`officer-pii-panel` are public clients reachable from outside NIS offices.
- Dashboards should cover: React, the Mule Experience API + the 6 System APIs (`sys-ods`, `sys-mayan`, `sys-nims`, `sys-rules`, `sys-notify`, `sys-interop`), ODS, Mayan, Keycloak; business counters align to Salesforce `Registration_Case__c.Status__c` transitions and per-office/territory queue depth (AD-7).
*Coverage (traceability):* operationalizes the saga (idempotent re-drive), NIMS coexistence, and settlement-clock reconciliation.
*Blockers:* SOFT-02 (thresholds TBC).
```

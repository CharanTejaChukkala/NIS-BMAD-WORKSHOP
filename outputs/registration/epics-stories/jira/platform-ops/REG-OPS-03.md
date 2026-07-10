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
*Coverage (traceability):* operationalizes the saga (idempotent re-drive), NIMS coexistence, and settlement-clock reconciliation.
*Blockers:* SOFT-02 (thresholds TBC).
```

# Spine Web-Check — Technology Fact-Check

**Reviewed:** `ARCHITECTURE-SPINE.md` (NIS Registration Modernization) Stack section
**Date:** 2026-07-09
**Method:** Web verification of current version / support status and role-fit. All five named technologies are client-mandated; this check verifies existence, currency, role-fit, and showstoppers — it does not second-guess the selection.

## Verdict

All five client-mandated technologies exist, are current and supported as of July 2026, and fit the roles the spine assigns them. The only substantive concern is a well-known nuance (not a showstopper) in the PostgreSQL `SELECT … FOR UPDATE` minting pattern: it is a **sound and standard** way to get a gapless counter, but it is a deliberate throughput/serialization trade-off and must use `FOR NO KEY UPDATE` and a dedicated single counter row.

## Per-Technology

| Technology | Current version / status (Jul 2026) | Fit |
| --- | --- | --- |
| **React** (public portal SPA) | Actively maintained; current major line supported. "Current LTS, client-pinned" is fine (React has no formal LTS, but versions are long-lived). | Confirmed — standard, correct choice for a presentation-only public SPA. |
| **Salesforce** (process + officer console) | Continuous release (public cloud, always current). Service Cloud provides Case object, queues, Omni-Channel routing, Approval Processes, and the Service/Agent Console. | Confirmed — Cases + Queues + Approval Processes + Console map 1:1 to the officer-console + case/approval/queue model (AD-5, AD-7). |
| **MuleSoft Anypoint** (on-prem runtime) | Mule Runtime 4.x on Edge/LTS channels; standalone on-premise install fully supported; one LTS/year (~Feb) with 18 mo standard + 6 mo extended support. File Connector + Batch module support CSV file-based System APIs on-prem. | Confirmed — on-prem standalone runtime and file/CSV System APIs both first-class (AD-1, AD-8). |
| **PostgreSQL** (ODS / MDM, on-prem) | Latest stable 18.4; versions 14–18 supported; 5-year support policy; PG 14 approaches EOL Nov 2026. "Current supported major" is safe — pin 16, 17, or 18. | Confirmed — correct as canonical MDM store; FOR UPDATE minting pattern supported (see finding F1). |
| **Mayan EDMS** (documents, on-prem) | 4.11.4 (May 2026); actively maintained since 2011; 4.11 moved to Django 5.2; Docker/K8s deploy, REST API, workflow, versioning. | Confirmed — current, maintained, self-hostable on-prem, fits document system-of-record (AD-2, C_REG_DOCS). |

## Findings

### [medium] F1 — `SELECT … FOR UPDATE` gapless counter is sound but a deliberate serialization trade-off
The `CHK_FOR_UPDATE` port (AD-4) — a single counter row locked and incremented in one transaction — **is the standard, correct pattern** for a truly gapless sequential number in PostgreSQL, and it faithfully reproduces the legacy lock semantics. Confirmed pitfalls to design around, none of them showstoppers:
- **Do not use a PostgreSQL `SEQUENCE`/`nextval` for the NIS number.** Sequences are explicitly non-gapless: `nextval` is never rolled back, so an aborted transaction burns a value permanently → gaps. Gapless requires the row-lock approach the spine already chose. (This is the right call for a regulator-issued permanent identifier.)
- **Use `SELECT … FOR NO KEY UPDATE`, not `FOR UPDATE`,** on the counter row. Plain `FOR UPDATE` takes a lock strong enough to block inserts of rows that FK-reference the counter row; `FOR NO KEY UPDATE` is the correct, weaker lock for an increment-only counter. Recommend making this explicit in the ODS allocation-service implementation note.
- **Throughput ceiling by design:** all minting transactions serialize on the one counter row. For officer-gated issuance (AD-5, human sign-off rate) this is a non-issue — the volume is low and the lock is held briefly. Keep the locked transaction minimal (lock → compute base+check+prefix → commit); do not do slow work (e.g. external calls) while the row is locked.
- **Isolation:** works correctly under the default READ COMMITTED; the row lock (not the isolation level) provides the serialization. No need for SERIALIZABLE.

### [low] F2 — Idempotency-per-token is an application concern, not a DB primitive
AD-4 requires the allocation API to be idempotent per client token (a retry must not burn a second number). The FOR UPDATE row lock alone does **not** provide this — it must be implemented in the allocation service (e.g. a unique constraint on the client token in the ledger, returning the prior number on a duplicate token). The spine states the requirement correctly; flagging only that the DB pattern and the idempotency guarantee are two separate mechanisms that must both be built.

### [low] F3 — Version-pinning notes are safe as written
"Current LTS / current supported major / current release" placeholders are all defensible against live support status. Concrete guidance for Phase 0 pinning: PostgreSQL → 16/17/18 (avoid 14, EOL Nov 2026); MuleSoft → the annual LTS channel (not Edge) for a long-lived on-prem gov deployment; Mayan → 4.11.x line. No technology is discontinued, deprecated, or unsupported.

## Sources
- Mayan EDMS: [docs.mayan-edms.com](https://docs.mayan-edms.com/index.html), [forum releases](https://forum.mayan-edms.com/t/version-4-11/6303)
- PostgreSQL: [endoflife.date/postgresql](https://endoflife.date/postgresql), [postgresql.org versioning policy](https://www.postgresql.org/support/versioning/)
- PostgreSQL FOR UPDATE / gapless: [CYBERTEC — FOR UPDATE considered harmful](https://www.cybertec-postgresql.com/en/select-for-update-considered-harmful-postgresql/), [CYBERTEC — gaps in sequences](https://www.cybertec-postgresql.com/en/gaps-in-sequences-postgresql/)
- MuleSoft: [Mule Runtime release notes](https://docs.mulesoft.com/release-notes/mule-runtime/mule-esb), [Run Mule on-premises](https://docs.mulesoft.com/mule-runtime/4.3/mule-standalone), [File Connector](https://docs.mulesoft.com/file-connector/1.3/), [Batch Processing](https://docs.mulesoft.com/mule-runtime/latest/batch-processing-concept)
- Salesforce: [Service Cloud / Service Console](https://www.salesforce.com/service/cloud/), [Automate Case Management (Trailhead)](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_case_manage)

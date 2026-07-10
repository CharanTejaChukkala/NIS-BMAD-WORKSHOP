# STORY REG-VI-06 — Salesforce | Full notifications & employer-notify finalization

**Summary:** `Salesforce | REG-VI-06 | Full notification design & employer-notify finalization`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Finalize the full notification set and the employer-notified-on-employee-number decision.
*Layer / Team:* Salesforce + Mule (notify).
*Acceptance Criteria:* all stage notifications with fallback; employer-notify per the confirmed policy.
*Technical Context:*
- Endpoint (`sys-notify` System API, BM-10, Interface_Data_Design.md §2.2): `POST /notify` (stage notifications, email fallback), consumed by Salesforce (case-stage transitions) and MuleSoft.
- Experience API surface (§2.1): `GET /me/notifications` (applicant notifications list, P-19).
- AD-12 (ARCHITECTURE-SPINE.md): `notify` is a shared service consumed only through this MuleSoft System API — no notification channel is built inside registration.
- AD-20 applies to payload shape: notification triggers should carry non-PII case refs/template codes from `Registration_Case__c.Status__c` transitions; recipient contact detail resolution (e.g., email) against PII in the ODS must route via MuleSoft, never be stored or rendered through Salesforce.
- Employer-notify-on-employee-number policy is an explicit open blocker (per story's own Blockers line) — no ODS/Salesforce field or endpoint yet designates this; finalize policy before wiring the trigger.
*Coverage (traceability):* FR-36, FR-37.
*Blockers:* employer-notify decision TBD.
```

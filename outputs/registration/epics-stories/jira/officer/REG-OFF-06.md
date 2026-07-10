# STORY REG-OFF-06 — Salesforce | Persona sign-off → mint trigger (officer-gated)

**Summary:** `Salesforce | REG-OFF-06 | Persona-appropriate sign-off → ODS mint (officer-gated)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* The persona-appropriate sign-off is the sole trigger for minting; the assertion is verified before the ODS mints.
*Layer / Team:* Salesforce (+ Mule/ODS).
*Screens:* O-06.
*Approval chain (from records):* Records Supervisor (employed/employer intake), Inspector -> Senior Inspector (Georgetown only) -> Chief Inspector/Office Manager (self-employed), General Manager (VC, sole authority).
*Acceptance Criteria:*
- Given verification complete and duplicates resolved, when the authorised role signs off, then a confirmation modal states the effect ("issues a permanent number") and, on confirm, a verifiable sign-off assertion is emitted; the ODS allocate call is REJECTED without it.
- Given no sign-off, then no number is minted.
- Given the persona, then the correct chain applies.
*States:* OK, Block(preconditions), Modal(confirm), SysErr.
*Technical Context:*
- Mint call: `sys-ods POST /allocate` — **idempotent on `case_id`** (UNIQUE constraint on `reg_allocation_ledger.case_id`), `FOR NO KEY UPDATE` counter lock, check-digit + A/B-prefix computation; writes ledger row at `PENDING_ACK` (AD-4/AD-14, REG-BR-4).
- Gate enforcement is at the API, not the caller (AD-5): the sign-off action emits a verifiable, signed sign-off assertion tied to `case_id` + approver identity (carried on the Keycloak-authenticated call); `sys-ods` validates that assertion **before** minting and rejects `/allocate` outright if it's missing or invalid — Salesforce having "gated" is not trusted (AD-13).
- Salesforce fields involved: `Registration_Case__c.Approver__c` (User), `Status__c` transition guard, and the approval-process/queue chain per REG-PROC-7 (Records Supervisor / Inspector→Senior Inspector(GT)→Chief Inspector/Office Manager / General Manager depending on persona) — modelled as Salesforce Approval Processes/Flows, Territory-scoped (AD-7).
- No number is computed or assigned client-side or in Salesforce — only the ODS allocation service mints (AD-4); Salesforce receives back only the minted number reference to persist against the case on ack (REG-OFF-07).
*Coverage (traceability):* FR-24a (officer-gated sign-off), officer-gate invariant; REG-PROC-7; touchpoint T-OFF4.
*Blockers:* none.
```

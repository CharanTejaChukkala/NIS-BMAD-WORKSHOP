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
*Coverage (traceability):* FR-24a (officer-gated sign-off), officer-gate invariant; REG-PROC-7; touchpoint T-OFF4.
*Blockers:* none.
```

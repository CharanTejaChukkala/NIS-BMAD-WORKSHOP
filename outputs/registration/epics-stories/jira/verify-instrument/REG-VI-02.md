# STORY REG-VI-02 — Mule | Once-only cross-registry verification (TIN / business)

**Summary:** `Mule | REG-VI-02 | Once-only cross-registry TIN & business-registration verification`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Verify TIN and business registration electronically against source registries at submission (once-only), instead of paper attachment.
*Layer / Team:* MuleSoft (interop).
*Acceptance Criteria:* TIN/business-registration validated against the source registry where the integration is available; paper attachment no longer required for those.
*Technical Context:*
- Endpoints (`sys-interop` System API, once-only, BM-02, Interface_Data_Design.md §2.2): `POST /verify/tin`, `POST /verify/business-registration`.
- Sequence (§6): "Once-only: submit → `sys-interop /verify/tin` + `/verify/business-registration` (BM-02)." Called at submission, replacing the paper TIN/business-registration attachment.
- Fields verified: person TIN held in `reg_person_tin` (child of `reg_person`, folded from `REG-DE-16..24`); employer TIN held in `reg_employer_tin` (child of `reg_employer`, folded from `REG-DE-26..30`) — §4.
- AD-12: `sys-interop` is a shared government service consumed only through this MuleSoft System API — registration must not rebuild or duplicate the registry-verification logic; per AD-1, only MuleSoft (not React/Salesforce directly) calls the external registry.
*Coverage (traceability):* FR-30, NFR-07.
*Blockers:* external registry integration availability.
```

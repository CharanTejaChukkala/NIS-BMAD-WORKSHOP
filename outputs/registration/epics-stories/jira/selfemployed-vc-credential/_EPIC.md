# EPIC — Self-Employed, Voluntary Contributor & Digital Credential (Phase 3, outline)

**Summary:** `Epic | Self-Employed, Voluntary Contributor & Digital Credential (Phase 3)`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

> Phase-3 outline. Self-contained context below.

**Description:**
```
*Goal:* The remaining personas + credential — self-employed compliance-first registration, voluntary contributor (existing-holder + GM), the digital NIS card/verifiable credential, insured-person lifetime self-service, and the foreign-national path.

===================== FORMS & DOCUMENTS (NIS, from records) =====================
- Self-employed: R400F4A R0 (Self-Employed Persons Application for Registration); on registration -> R400F2A R0 (Notification of Registration as Self-Employed) + R400F2A-1 R0 (letter). Required docs: application form + birth certificate + business registration + TIN certificate + one ID. Statement of Income (C100F1A CS R0) and Self-Employed Contribution Schedule (F200F1 CS R0) are CONTRIBUTIONS — OUT OF SCOPE here.
- Voluntary Contributor: R400F1 VC R0 (Application for Certificate of Voluntary Insurance); on approval R400F5 VC R0 (Notice of Issue, signed by GM); on rejection R400F6 VC R0 (Notice of Disallowance, signed by GM); R400F7 VC R0 (Payment Voucher for Voluntary Contributors) — note the source also shows an "R400F7 VC R0(a)" variant.
- Lifetime self-service: R400F13 R0 (replacement card), R400F23 R0 (change of name), R400F23A R0 (change of address).

*Eligibility (VC, from records):* holder of a NIS number; was employed/self-employed; >=100 paid contributions; applies within 1 year of last employment.
*Blockers:* BLK-03 (foreign-national path PENDING FROM CLIENT); BLK-05 (digital-credential format/legal weight).
```

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components

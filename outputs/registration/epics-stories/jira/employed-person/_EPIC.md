# EPIC — Employed-Person Registration (J-EE)

**Summary:** `Epic | Employed-Person Registration (J-EE) — register online and issue a lifetime NIS number`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Self-contained context for the child stories. Same platform as the programme (React portal → on-prem
> MuleSoft → ODS[PII+minting] / Mayan[docs] / Salesforce[process, NON-PII] / Keycloak). PII stays in Guyana.

**Description:**
```
*Goal:* An employed person registers online (self- or employer-initiated) and, after officer sign-off, receives a lifetime NIS number — Unicode names + alias, duplicate detection, one-number-per-person, and late-registration routing.

===================== FORMS & DOCUMENTS (NIS, from records) =====================
- R400F4 R0 — employee registration form (this journey digitizes it; completed by employer or employee to register a new employee).
- Required documents (Records Section list, employed person): application form (R400F4 R0); birth certificate (the NAME-verification document); one form of ID (ID card | valid passport | driver's licence | new Government ID) — photo ID is identity-only.
- Lifetime forms (Phase 3, in the SE/VC/Credential epic): R400F13 R0 (replacement card), R400F23 R0 (change of name), R400F23A R0 (change of address).
- NIS number: A/B prefix + 7-digit base + check digit, minted by the ODS (CHK_FOR_UPDATE / TB_NEXT_NEWNO).

===================== INTERFACES =====================
Experience API (bearer Keycloak token): POST /registrations {regType:"employed"}; GET/PATCH /registrations/{id}; POST /registrations/{id}/documents; POST /registrations/{id}/submit; GET /reference/{maritalStatus|occupations|countries|idTypes}.
Backend: ODS duplicate-check {surname, firstName, dob, previousName?, motherName?} -> {verdict, candidateRef?} (NON-PII); ODS allocate {caseId} (idempotent) for the NIS number.

===================== DATA =====================
Salesforce (NON-PII): Registration_Case__c (RegType=employed) + Duplicate_Flag__c; late-registration routing.
ODS (PII): reg_person cluster — reg_person(nis_number, surname, first_name, middle_name, previous_name, alias_name, sex, date_of_birth, mother_name, mother_maiden_name, place_of_birth_code, nationality_code, marital_status_code, occupation_code, status), reg_person_address, reg_person_tin, reg_person_employer(person->regno).

===================== UX =====================
Screens P-13 personal details, P-14 identity & documents, P-15 employer link, P-16 review & submit, P-17 confirmation. State model + notification rules + WCAG 2.1 AA + full Unicode name rendering — as in the Employer epic's UX section (same standard).

===================== BLOCKERS =====================
- BLK-03: foreign-national / illegal-entrant sub-path PENDING FROM CLIENT (Guyanese-national registration proceeds).
- Exact per-field validation rules to confirm.
```

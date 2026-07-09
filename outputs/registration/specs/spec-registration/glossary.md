# Glossary — NIS Registration

Downstream skills and readers use these terms exactly. Companion to `SPEC.md`.

- **NIS Number** — the permanent, lifetime social-security identifier for an Insured Person; format `A/B prefix + 7-digit base + check digit`, minted only by the ODS via the ported `CHK_FOR_UPDATE` algorithm. One per person, for life.
- **Employer Registration Number** — the 6-digit identifier issued to a registered Employer; also minted only by the ODS.
- **Insured Person** — any person registered in the scheme (employed, self-employed, or voluntary).
- **Employer** — an entity (or individual acting as one) that employs Insured Persons and registers them.
- **Self-Employed Person** — an Insured Person working for themselves; must pass Compliance bona-fide assessment before a number is issued.
- **Voluntary Contributor (VC)** — a prior Insured Person continuing contributions after leaving employment; must already hold a NIS Number.
- **Registration Officer** — NIS staff who process, data-enter, and sign off registrations (Records Officer, Records Supervisor, Records Clerk).
- **Inspector** — statutory officer (s.31 Cap. 36:01) certifying self-employed bona-fide status; tiers: Inspector, Senior Inspector (Georgetown), Chief Inspector.
- **Compliance Assessment** — the bona-fide determination for self-employed registration, which must complete **before** an NIS Number is minted.
- **Registration Case** — the tracked unit of work for one registration application through the approval workflow; the Salesforce system-of-record for process state.
- **Approval Chain / Gate** — the persona-appropriate sign-off sequence a Case follows; the sign-off is the sole trigger of number minting.
- **Sign-off Assertion** — the verifiable, `case_id`-bound token a gate emits, validated by the MuleSoft Process tier before minting.
- **Digital Credential** — a verifiable digital NIS card/certificate (e.g. QR-PDF or W3C VC), issued alongside or ahead of the physical Social Security Card.
- **Document Verification Flag** — the digital successor to the manual "Y-flag" paper-sighting practice; records that a document was verified and by what evidence.
- **Reference Data** — governed, versioned code lists (countries, marital status, occupation/sector, regions, wards/districts, ILO classes) replacing the legacy flat `.TXT` files.
- **Access Matrix (RBAC)** — the role × action × registration-type permission model; enforced deny-by-default at every tier.
- **ODS (Operational Data Store)** — the on-premise PostgreSQL enterprise **MDM**; canonical system-of-record for person/employer/identifier/reference data and the **sole minter** of numbers.
- **MDM** — Master Data Management; here, the ODS as the single canonical identity store consumed scheme-wide.
- **Keycloak** — the shared single-sign-on identity provider (OIDC/OAuth2) for the whole platform; issues tokens and role claims consumed by React, Salesforce, MuleSoft, and the backend services (AD-18).
- **Data sovereignty / PII residency** — the legal requirement that personal data (PII) remain in Guyana; drives PII being mastered on-prem (ODS/Mayan) and never stored in, transiting, or rendering through Salesforce's foreign cloud (AD-20). Non-PII operational data in Salesforce cloud is permitted.
- **On-prem PII panel** — the in-country-served component through which an officer views an applicant's PII (data path ODS → on-prem → in-country browser), used instead of Salesforce External Objects so PII never crosses the foreign cloud.
- **NIMS** — the legacy 4GL back-office system being replaced; integrates only by manual CSV.
- **Portal** — the new React public self-service front door (applicants/employers).
- **Officer Console** — the Salesforce Lightning application NIS staff use to process registrations.
- **CHK_FOR_UPDATE** — the legacy 4GL procedure defining NIS-number generation; ported exactly into the ODS.
- **TB_NEXT_NEWNO** — the legacy counter table for the next number; its value/seed is a Phase 0 profiling input.
- **Settlement clock** — the reconciliation window that distinguishes an expected CSV-lagged record from an orphaned (defective) one.
- **SLA** — a maximum turnaround-time commitment for a Case stage, with escalation on breach.
- **Phase 0 / 1 / 2 / 3** — delivery phases: Unblock & profile / Close the transaction (MVP) / Verify & instrument / Complete personas & credential.

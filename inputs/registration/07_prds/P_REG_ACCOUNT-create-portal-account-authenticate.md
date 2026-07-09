# PRD -- Create portal account & authenticate (P_REG_ACCOUNT)

**Capability (Epic):** C_ACCOUNT -- Self-service account creation & portal access · domain: Registration (line of business) · reuse tier: core

**System of record / integration:** NIS self-service portal (REG-SYS-1, Drupal-style account module) (PORTAL, type: channel)

**Trigger:** User action — create account / sign in

**Kind:** Journey-integrated (triggered by one or more persona-facing touchpoints)

**Trace:** REG-SYS-1/REG-01/BM-01A &nbsp;·&nbsp; **Mode:** to-be

## Provenance

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-9/10, REG-FRM-6..9, REG-SYS-1; new-from-standard REG-01; reuse BM-01A | 05_decision_log.md | §1 REG-PROC-9/10; 2a REG-FRM-6..9/REG-SYS-1; 2d REG-01; 2d-x BM-01A; 2e G-5/G-6 |

## Purpose

Certified account-creation/login flows (REG-PROC-9/10; screens REG-FRM-6..9 on REG-SYS-1) with bot/abuse mitigation added to both create-account forms (REG-01). Authentication reuses the shared whole-of-government auth layer (BM-01A). The provisional esched.nis.org.gy domain (G-5) and the placeholder portal form codes (G-6) are NOT asserted here.

## In-Scope Journeys & Touchpoints

| Touchpoint | Seq | Journey (Persona) | Initiator | Channel | Name -- Description |
|---|---|---|---|---|---|
| T-EE1 | 1 | J-EE -- Register as an employed person & get my NIS number (Employed Person) | user | Self-service portal | **Create insured-person account & sign in** -- Employed person creates a portal account (IP create-account screen REG-FRM-6, incl. NIS Number format A1234567, DOB YYYY/MM/DD, CAPTCHA) and authenticates via the shared whole-of-government login (BM-01A). |
| T-ER1 | 1 | J-ER -- Register my business & get an Employer Number online (Employer) | user | Self-service portal | **Create employer account & sign in** -- Employer creates a portal account (ER create-account screen, REG-FRM-8) and authenticates via the shared whole-of-government login (BM-01A). Bot/abuse mitigation (REG-01) is added to the ER form, closing the as-is asymmetry where the insured-person form (REG-FRM-6) has a CAPTCHA and the employer form does not. |
| T-SE1 | 1 | J-SE -- Register as self-employed (compliance-first) (Self-Employed Person) | user | Self-service portal | **Create account & sign in** -- Self-employed applicant creates a portal account and authenticates via the shared whole-of-government login (BM-01A). Remote/hinterland applicants are served through the assisted-digital / offline-parity channel (BM-12). |
| T-VC1 | 1 | J-VC -- Register as a Voluntary Contributor (Voluntary Contributor) | user | Self-service portal | **Sign in as an existing NIS holder** -- Voluntary-contributor registration appears ONLY for existing NIS-number holders and never on the first-time/new-user flow (REG-EXP-040). Authentication reuses the shared whole-of-government login (BM-01A). |

## Process Steps

**Step 1: Authenticate via shared government login**

- Actor: Applicant
- System: authgw
- Input: Credentials
- Output: SSO token
- Rules:
  - (BM-01A/REG-01, policy) Portal authentication uses the shared, Keycloak-based whole-of-government auth layer (cross-cutting BM-01A); registration builds no bespoke NIS login/SSO. REG-01 is a separate pre-authentication abuse control, not an identity system.

**Step 2: Create IP / ER portal account**

- Actor: Applicant
- System: portal
- Input: Account details
- Output: Account created

## Data Entities

| Entity | Operations | Master system | Description |
|---|---|---|---|
| Insured-person registration record (reg_person) | CR | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| Employer registration record (reg_employer) | CR | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical employer registration record folding the 6 legacy ER_* schemas (REG-DE-25..30: ER_MASTER 6 with REGNO*/NAME*/TRADE_NAME* composite indexes, ER_BASIC 38, ER_BASIC2 10, ER_OWNER 4, ER_TIN 2, ER_NOTES 4), image-verified. New Trade Name field (REG-EXP-060). Corresponds to cross-cutting canonical `employer` (BM-07) — Weaver resolves. mode=to-be. |

## Functional Requirements (Business Rules)

| Ref | Type | Step | Requirement |
|---|---|---|---|
| REG-FRM-6/REG-FRM-8 | validation | (process-level) | IP 'Create new account' captures Username / E-mail / Password / Confirm / Full Name / DOB (YYYY/MM/DD) / Mother's Maiden Name / Place of Birth / Current Location (country dropdown) / NIS Number (format A1234567) / Self-Employed (Yes/No, default No) + CAPTCHA; ER 'Create new account' captures Employer Registration Number / E-mail / Password / Confirm / Business Name / Address / Contact Person / Telephone / Position. |
| REG-01 | validation | (process-level) | Apply bot/abuse mitigation (CAPTCHA, rate-limiting and/or risk-based challenge) to BOTH create-account forms — closing the certified as-is asymmetry where the employer form (REG-FRM-8) has no CAPTCHA while the insured-person form (REG-FRM-6) does. |
| BM-01A/REG-01 | policy | Authenticate via shared government login | Portal authentication uses the shared, Keycloak-based whole-of-government auth layer (cross-cutting BM-01A); registration builds no bespoke NIS login/SSO. REG-01 is a separate pre-authentication abuse control, not an identity system. |

## Acceptance Criteria

**AC-P_REG_ACCOUNT-1** (ref REG-FRM-6/REG-FRM-8, type: validation)
- GIVEN the create portal account & authenticate process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "IP 'Create new account' captures Username / E-mail / Password / Confirm / Full Name / DOB (YYYY/MM/DD) / Mother's Maiden Name / Place of Birth / Current Location (country dropdown) / NIS Number (format A1234567) / Self-Employed (Yes/No, default No) + CAPTCHA; ER 'Create new account' captures Employer Registration Number / E-mail / Password / Confirm / Business Name / Address / Contact Person / Telephone / Position."

**AC-P_REG_ACCOUNT-2** (ref REG-01, type: validation)
- GIVEN the create portal account & authenticate process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Apply bot/abuse mitigation (CAPTCHA, rate-limiting and/or risk-based challenge) to BOTH create-account forms — closing the certified as-is asymmetry where the employer form (REG-FRM-8) has no CAPTCHA while the insured-person form (REG-FRM-6) does."

**AC-P_REG_ACCOUNT-3** (ref BM-01A/REG-01, type: policy, step: Authenticate via shared government login)
- GIVEN the create portal account & authenticate process is invoked
- WHEN the conditions in the rule apply
- THEN the system enforces: "Portal authentication uses the shared, Keycloak-based whole-of-government auth layer (cross-cutting BM-01A); registration builds no bespoke NIS login/SSO. REG-01 is a separate pre-authentication abuse control, not an identity system."

## Cross-Process Dependencies

_No co-triggered processes recorded at the same touchpoint._

## Open Items Flagged in the Graph

_None flagged against this process._

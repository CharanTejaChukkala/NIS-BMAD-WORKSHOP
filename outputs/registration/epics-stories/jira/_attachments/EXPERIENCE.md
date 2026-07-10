---
title: NIS Registration — Experience Spec (Phase 1)
status: draft
created: 2026-07-09
updated: 2026-07-09
design_ref: DESIGN.md
sources:
  - ../../specs/spec-registration/SPEC.md
  - ../../architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/ARCHITECTURE-SPINE.md
  - ../../prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md
  - inputs/registration/06_tobe.md (journeys/touchpoints)
  - inputs/registration/01_asis.md (forms/fields)
  - inputs/registration/03_expectations.md (future-state workflows REG-EXP-064/065)
---

> **Grounded in the To-Be knowledge graph.** Every screen maps to a To-Be **touchpoint** (`T-ER1…T-OFF4`)
> and its process (`P_*`), and its fields trace to certified form/data nodes (`REG-FRM-*`, `REG-DE-*`,
> `REG-BR-*`) and future-state workflows (`REG-EXP-064/065`). Behaviour obeys the architecture spine
> (`AD-*`). DESIGN.md owns visual identity (deferred to NIS brand); this spec owns how it works. Spine
> wins on conflict.

# Foundation

**Three surfaces** (per AD-2 / AD-17 / AD-20):

1. **React public portal** — applicants & employers, in-browser, in Guyana. Captures PII directly to the
   on-prem ODS via MuleSoft (never Salesforce). Auth screens are **our own React screens** (NIS-branded);
   **Keycloak is backend-only** — identity store + token issuer, no hosted pages (AD-18, amended).
2. **Salesforce officer console** (Lightning) — NIS staff. Holds/displays **non-PII process state only**
   (case id, type, office, status, approver, timestamps). Officer SSO via Keycloak.
3. **Embedded on-prem PII panel** — a component inside the console that fetches/writes PII **client-side**
   from the officer's in-country browser to the ODS via MuleSoft (AD-20). All PII the officer sees or
   enters flows through this panel, never through Salesforce servers.

**UI systems.** Public portal: an accessible component library aligned to the NIS/Guyana government design
system `[ASSUMPTION — brand & system TBD, see DESIGN.md]`. Officer console: Salesforce Lightning Design
System (SLDS). PII panel: same public component library, served on-prem.

# Information Architecture — Screen Inventory (Phase 1)

**Counts:** React portal **22** · Salesforce console **11** · on-prem PII panel **5** = **38 screens/views**
for Phase 1 deep (J-ER, J-EE, J-OFF). J-SE / J-VC add ~6 more when built (Phase 3, outlined at end).

Legend: each screen cites its **touchpoint** and the source nodes for its content.

## A. React public portal (22)

### A0. Shell & account (shared across journeys)
| # | Screen | Touchpoint | Content / key elements | Source |
|---|---|---|---|---|
| P-01 | Portal landing / start | — (entry) | Sign in · Register · language; "what you'll need" | `[ASSUMPTION]` |
| P-02 | Create account | T-ER1 / T-EE1 | **Our React screen**: full name, e-mail (username), password + confirm (policy feedback), accept-terms, **bot challenge**. Minimal by design — identity/PII lives in the wizard, not signup. Creates the user in Keycloak via the Mule-fronted API | REG-FRM-8/6, REG-01/FR-01, AD-18 |
| P-03 | Sign in | T-VC1 + all | **Our React screen**: e-mail, password, forgot-password link. Keycloak verifies & issues the token (backend-only) | REG-FRM-7/9, AD-18 |
| P-04 | Password reset | — | **Our React screen**: e-mail → reset link → new password + confirm | REG-FRM-7/9 |
| P-05 | Applicant dashboard | T-ER3/T-EE-entry | My registrations, status chips, resume draft, start new | REG-04/FR-25 |
| P-06 | Registration type select | T-ER2/T-EE2 entry | Employer · Employed person · (Self-employed / VC light) | S-2a personas |

### A1. Employer registration wizard — J-ER (T-ER2, `P_ER_SUBMIT`)
| # | Screen | Content / key elements | Source |
|---|---|---|---|
| P-07 | Business details | Legal name, **Trade Name**, entity type (sole trader/partnership/incorporated/cooperative → drives checklist), TIN, business-registration/incorporation no., **business-activity description** (free text → legacy ACTIVITY_TYPE), region/district (address) — **real-time validation** (TIN format, date, region lookup). *Compliance District / Industry / Sector codes are OFFICER-assigned (legacy "FOR OFFICIAL USE ONLY", REG-PROC-6) — not applicant inputs; see O-04* | R400F1 (FRM-2)/REG-PROC-6, REG-EXP-060, FR-05/06/06a, REG-EXP-064 |
| P-08 | Contact & address | Contact person, telephone, email, business address(es) | REG-FRM-8, ER_BASIC (REG-DE-26) |
| P-09 | Employees (optional) | Add existing employees: manual rows **or** bulk CSV | FR-14, REG-EXP-065 |
| P-10 | Bulk CSV upload & validation | Upload, column mapping, per-row validation results, error report | FR-14, REG-EXP-065 |
| P-11 | Documents | Entity-type **checklist**, upload (PDF/JPG/PNG ≤5MB), **block-on-incomplete**; state-allowance carve-out (R1+ID only) | REG-BR-2, FR-07/09, REG-EXP-064 |
| P-12 | Review & submit | Summary, declaration/consent, **Privacy Policy & Terms acceptance** | NFR-03, REG-EXP-064 |

### A2. Employed-person registration wizard — J-EE (T-EE2, `P_EE_SUBMIT`)
| # | Screen | Content / key elements | Source |
|---|---|---|---|
| P-13 | Personal details | Full name (**Unicode**) + **alias/call-name**, DOB, sex, mother's name & maiden name, place & country of birth, marital status, occupation — validation | REG-DE-13/14 (IP_MASTER/IP_BASIC), FR-33/34, FR-05, REG-05 |
| P-14 | Identity & documents | ID type (passport/national ID/driver's/gov EID), **birth certificate** (name proof), photo ID (identity); checklist upload | REG-BR-2, REG-EXP-038, FR-29 |
| P-15 | Employer link | Employer registration number / employer lookup | IP_EMPLOYER (REG-DE-17) |
| P-16 | Review & submit | Summary + declaration; **one-number-per-person** — existing person → status-change branch, not new number | FR-12, REG-EXP-039 |

### A3. Confirmation, tracking, notifications (shared, J-ER/J-EE)
| # | Screen | Touchpoint | Content | Source |
|---|---|---|---|---|
| P-17 | Submission confirmation | T-ER3/T-EE… | Case reference, "what happens next", SLA expectation | REG-04 |
| P-18 | Case status / tracking | T-ER3 (`P_REG_CASE`) | Timeline: received → documents verified → approved → **number issued**; requests for info | REG-04/FR-25/26 |
| P-19 | Notifications / messages | T-ER4 / T-EE4 | Stage notices, number-issued notice, "more info needed" (email fallback) | FR-36, BM-10, S-5d |

### A4. Insured-person self-service — J-EE downstream (T-EE3, `P_EE_SELFSERVE`)
| # | Screen | Content | Source |
|---|---|---|---|
| P-20 | Self-service hub | Replacement card · change of address · change of name | REG-EXP-058, S-2c |
| P-21 | Replacement card / change-of-address form | R400F13 fields / R400F23A fields | REG-FRM-1 / REG-FRM-2 |

### A5. Portal-wide
| # | Screen | Content | Source |
|---|---|---|---|
| P-22 | Help / assisted-digital · Privacy/Terms · error/session-expired | Office locations & offline fallback; legal pages; error states | NFR-01/BM-12, NFR-03 |

## B. Salesforce officer console — J-OFF (11, non-PII chrome)

| # | Screen | Touchpoint | Content (NON-PII) | Source |
|---|---|---|---|---|
| O-01 | Officer home / dashboard | T-OFF1 | My queues, SLA-breach alerts, counts by office/type | REG-04, REG-EXP-061 |
| O-02 | Case queue / list | T-OFF1 (`P_REG_CASE`) | Territory/office/type/status filters, routing, assignment | REG-PROC-7, AD-7 |
| O-03 | Case detail (chrome) | T-OFF1 | case_id, type, office, status, timeline, approver, actions — **hosts the PII panel** | AD-17/AD-20 |
| O-04 | Document verification & classification workspace | T-OFF2 (`P_REG_DOCVERIFY`) | Required-docs checklist by type, verify/flag actions (docs shown in panel); **for employer cases: officer assigns Compliance District / Industry Code / Sector Code** from governed lists (legacy "FOR OFFICIAL USE ONLY", REG-PROC-6) | REG-BR-2, REG-07, FR-28, REG-PROC-6 |
| O-05 | Duplicate review | T-OFF4 | **Non-PII verdict** (name+DOB / business+owner) + "compare" → panel | FR-13, REG-EXP-062 |
| O-06 | Sign-off / approval action | T-OFF4 (`P_REG_APPROVE`) | Persona-appropriate authority (Records Supervisor / Inspector chain / GM-for-VC); triggers ODS mint | REG-PROC-7/8, AD-5, REG-BR-4 |
| O-07 | Issuance confirmation | T-OFF4 | Case → **Registered**; number issued (in ODS); certificate/credential dispatch | REG-PROC-8, REG-09, REG-EXP-064 |
| O-08 | Reject / request more info | T-OFF4 | Distinct **automated** vs **human** rejection; reason capture | REG-EXP-062/063, FR-27 |
| O-09 | Reassign / escalate | T-OFF1 | Route to Senior/Chief Inspector, Georgetown-only step | REG-PROC-7 |
| O-10 | SE compliance assessment *(light, Phase 3)* | T-OFF3 (`P_SE_COMPLIANCE`) | Bona-fide determination **before** number | REG-EXP-029 |
| O-11 | Reports / SLA dashboard | — | Turnaround, breach, volume | REG-04/FR-26 |

## C. Embedded on-prem PII panel (5, client-side, in Guyana)

| # | View | Content (PII — ODS/Mayan, client-side fetch) | Source |
|---|---|---|---|
| D-01 | Person / Employer PII view (read) | Name, alias, DOB, mother's maiden, addresses, occupation, TIN | REG-DE-13/14/26, AD-20 |
| D-02 | PII entry / edit form | Officer-assisted capture / correction → writes ODS | AD-15/AD-20 |
| D-03 | Document viewer | Uploaded documents from Mayan | REG-BR-2, AD-2 |
| D-04 | Duplicate candidate comparison | Side-by-side PII of potential match | FR-13, REG-EXP-062 |
| D-05 | Issued credential / number view | **NIS/Employer number** (PII → ODS) + card/certificate preview | REG-BR-4, REG-09, AD-20 |

# Voice and Tone

Plain, reassuring **Guyanese-English** government-service voice. Instructional, low-jargon (avoid "NIS
number check-digit"; say "your National Insurance number"). Error microcopy is specific and
recovery-oriented ("Your TIN should be 9 digits — check and re-enter"). Officer console is terse and
functional. `[ASSUMPTION — final microcopy with NIS]`

# Component Patterns (behavioural)

- **Multi-step wizard** (employer/employee): progress indicator, save-draft-and-resume, back without loss,
  block-on-incomplete before submit (REG-EXP-064).
- **Document upload + checklist**: per-entity-type required list, format/size guard (PDF/JPG/PNG ≤5MB),
  status per document (missing / uploaded / verified) (REG-BR-2, FR-07/28).
- **Bulk CSV**: template download, upload, column map, per-row pass/fail, partial-accept report (FR-14).
- **Case timeline**: applicant-facing status stages; officer-facing queue/route (REG-04).
- **Embedded PII panel**: client-side fetch with the officer's Keycloak token; transient-only, no caching;
  clear visual "on-prem / in-country" affordance so staff know PII lives here (AD-20).
- **Sign-off action**: persona-appropriate, confirms authority, single mint trigger (AD-5).

# State Patterns

Empty · loading (skeleton) · error (field & page) · success · **blocked-on-incomplete** (submit disabled
with reasons) · **pending verification / in-queue** · **draft-saved** · **offline / degraded** (queue the
submission, accept-and-ack — AD-17 resilience) · **duplicate-flagged** (non-permanent, reversible).

# Error, validation & notification patterns

**The rule (what appears, and how):**

| Situation | Pattern | Blocking? |
|---|---|---|
| Field input invalid (format/required/range) | **Inline marker** on the field + entry in the **error summary** | No |
| Form submitted with errors | **Error summary** box at top, focus moves to it | No (submit halted) |
| Transient success (draft saved, doc uploaded, submitted) | **Toast** (auto-dismiss) + persistent log | No |
| Persistent system/status (save failed, offline, "more info needed", duplicate flagged) | **Inline banner** on the page/case | No |
| Consequential action (officer **sign-off→mint**, reject, delete draft, cancel registration) | **Modal (popup) confirmation** — confirm-then-commit | Yes |
| Session expired / auth lost | **Modal** → re-auth via Keycloak, **draft preserved** | Yes |

**Popups (modals) are used ONLY for the last two rows — never for field validation.** Validation is always
inline + summary, so the user isn't interrupted mid-typing.

**Field-level markers.** Validate on-blur and on-submit (authoritative validation is server-side, FR-05 /
AD-17). An invalid field shows: red border **+ error icon + error text below the field** (never colour
alone), `aria-invalid="true"`, and `aria-describedby` pointing to the message. Real-time format checks:
TIN, email, date, region/district lookup (FR-05, REG-EXP-064).

**Form-level error summary.** On a submit with errors, a summary box appears at the top listing every error
as a link that moves focus to the offending field; focus jumps to the summary on failure (WCAG 3.3.1
Error Identification, 3.3.3 Error Suggestion; GOV.UK error-summary pattern). Used on every wizard step and
the officer sign-off screen.

**Toasts (transient, non-blocking).** Success/confirmation only ("Draft saved", "Document uploaded",
"Registration submitted — ref NIS-…"). Auto-dismiss, mirrored in the notifications log (P-19), and
announced via `aria-live="polite"`. Never used for errors that need an action.

**Inline banners (persistent, page-level).** For things the user must notice but that aren't a single
field: save/submit failure with retry; **offline/degraded** ("Working offline — your submission is queued
and will send automatically", the accept-and-ack behaviour, AD-17); "more information needed"; and the
officer **duplicate-flag** warning (non-permanent/reversible, FR-27 / REG-EXP-062). Error banners use
`aria-live="assertive"`.

**Upload & checklist errors.** Per-file inline error (wrong format / >5MB) with the checklist item marked
*missing*; the **block-on-incomplete** summary lists what's outstanding and keeps submit disabled with
reasons (FR-07, REG-BR-2).

**Officer console specifics.** Sign-off (O-06) and reject/request-info (O-08) open a **confirmation modal**
stating the authority and the effect ("This issues a permanent NIS number"); the duplicate verdict (O-05)
is a **banner + compare** action, not a blocker (the officer decides). Distinct **automated** vs **human**
rejection copy (FR-27, REG-EXP-062/063).

**Accessibility for all of the above.** Every error is programmatically associated with its control; error
summaries and banners are focus-managed; toasts/banners use the correct `aria-live` politeness; modals trap
focus and are dismissible by keyboard; nothing is signalled by colour alone (WCAG 2.1 AA, incl. 4.1.3
Status Messages).

# Screen × State coverage matrix

**Purpose:** the completeness guarantee — every screen's applicable states are named here so nothing is
discovered ad hoc. Story creation turns each ✓ into a testable acceptance criterion; it does **not** get
to *invent* which states exist. States: **Load**=loading · **Empty**=no-data · **OK**=success/next ·
**FErr**=field validation (inline + summary) · **SysErr**=system/banner error · **Off**=offline/queued
(AD-17) · **Block**=blocked-on-incomplete · **Dup**=duplicate-flag · **Modal**=confirm/blocking dialog.
(Auth/session-expiry modal + generic error/404 page apply globally — P-22.)

| Screen | Load | Empty | OK | FErr | SysErr | Off | Block | Dup | Modal |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| P-01 landing | ✓ | | ✓ | | | | | | |
| P-02/03/04 account (Keycloak) | ✓ | | ✓ | ✓ | ✓ | | | | ✓ (session) |
| P-05 dashboard | ✓ | ✓ | ✓ | | ✓ | | | | |
| P-06 type select | | | ✓ | | | | | | |
| P-07 business details | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| P-08 contact & address | | | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| P-09 employees | | ✓ | ✓ | ✓ | | ✓ | | | |
| P-10 bulk CSV | ✓ | | ✓ | ✓ (row) | ✓ | ✓ | ✓ | | |
| P-11 documents | ✓ | | ✓ | ✓ (file) | ✓ | ✓ | ✓ | | |
| P-12 review & submit | | | ✓ | ✓ (summary) | ✓ | ✓ (queued) | ✓ | | ✓ (confirm) |
| P-13 personal details | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| P-14 identity & documents | ✓ | | ✓ | ✓ (file) | ✓ | ✓ | ✓ | | |
| P-15 employer link | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | |
| P-16 employee review & submit | | | ✓ | ✓ (summary) | ✓ | ✓ (queued) | ✓ | ✓ (existing person → status-change) | ✓ (confirm) |
| P-17 confirmation | | | ✓ | | ✓ | | | | |
| P-18 case tracking | ✓ | ✓ | ✓ | | ✓ | | | | |
| P-19 notifications | ✓ | ✓ | ✓ | | ✓ | | | | |
| P-20 self-service hub | | ✓ | ✓ | | ✓ | | | | |
| P-21 self-service forms | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ (confirm) |
| P-22 help / legal / error page | | | ✓ | | ✓ (error/404) | | | | ✓ (session) |
| O-01 officer home | ✓ | ✓ | ✓ | | ✓ | | | | |
| O-02 case queue | ✓ | ✓ | ✓ | ✓ (filter) | ✓ | | | | |
| O-03 case detail (chrome) | ✓ | | ✓ | | ✓ | | | | |
| O-04 document verification | ✓ | | ✓ | ✓ | ✓ | | ✓ (can't sign off unverified) | | |
| O-05 duplicate review | ✓ | | ✓ | | ✓ | | | ✓ | |
| O-06 sign-off / approval | | | ✓ | | ✓ | | ✓ (preconditions) | | ✓ (confirm → mint) |
| O-07 issuance confirmation | ✓ | | ✓ | | ✓ (mint failed → retry saga) | | | | |
| O-08 reject / request info | | | ✓ | ✓ (reason) | ✓ | | | | ✓ (confirm) |
| O-09 reassign / escalate | | | ✓ | | ✓ | | | | ✓ (confirm) |
| O-10 SE compliance *(P3 light)* | ✓ | | ✓ | ✓ | ✓ | | ✓ | | ✓ |
| O-11 reports / SLA | ✓ | ✓ | ✓ | | ✓ | | | | |
| D-01 PII view (panel) | ✓ | | ✓ | | ✓ (on-prem fetch fail) | | | | |
| D-02 PII entry / edit | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| D-03 document viewer | ✓ | | ✓ | | ✓ | | | | |
| D-04 duplicate compare | ✓ | | ✓ | | ✓ | | | ✓ | |
| D-05 credential / number view | ✓ | | ✓ | | ✓ | | | | |

**Reading it:** a story for, say, P-07 must deliver acceptance criteria for Load, OK, FErr, SysErr, Off,
and Block — six state paths, not just the happy path. The matrix is the checklist; the story writes the
tests.

# Interaction Primitives

Validate-on-blur + on-submit (authoritative validation server-side, FR-05/AD-17); autosave drafts;
optimistic file-upload with retry; Keycloak redirect for auth; officer actions are confirm-then-commit.

# Accessibility Floor

**WCAG 2.1 AA** (government service). Full keyboard operation; screen-reader labels on every field/action;
visible focus; error identification by text not colour alone; **full Unicode name rendering** incl.
accents/hyphens (FR-33); **low-bandwidth / assisted-digital mode** and an in-office/offline path so no user
is excluded (NFR-01, BM-12). Officer PII panel meets the same floor.

# Key Flows

**J-ER — Anita registers her construction firm.** *(T-ER1→T-ER4)*
Anita signs up (Keycloak, bot-challenged), lands on the dashboard, starts an Employer registration. She
fills Business details (real-time validation catches a mistyped TIN), adds her 40 staff via **bulk CSV**
(the results screen flags 2 bad rows to fix), uploads incorporation + TIN documents against the checklist
(submit stays disabled until complete), accepts the Privacy Policy, and submits. **Climax:** a confirmation
screen with her case reference and "what happens next." She later watches the status timeline and, on
approval, gets the **Employer Number** notification. *Realizes J-ER.*

**J-EE — Marcus gets his NIS number.** *(T-EE1→T-EE4)*
Marcus signs up, enters personal details (his hyphenated surname renders correctly; he adds a call-name),
uploads his birth certificate + ID, links his employer, and submits. The system detects he's new (not a
status change). **Climax:** confirmation + tracking; on Records-Supervisor sign-off he and his employer are
notified of his **NIS number**. Later he uses the self-service hub to change his address. *Realizes J-EE.*

**J-OFF — Inspector Grant reviews a queue.** *(T-OFF1→T-OFF4)*
Grant opens his queue (SLA breaches surfaced), opens a case — the Salesforce chrome shows non-PII status;
the **embedded on-prem panel** loads the applicant's details and documents (client-side, in-country). He
verifies documents, checks the duplicate verdict, and signs off. **Climax:** sign-off triggers the ODS to
mint the number; the case flips to **Registered** and the credential dispatches. *Realizes J-OFF.*

**J-SE / J-VC (light, Phase 3).** J-SE: insured-person account (Self-Employed = Yes) → submit →
**Compliance bona-fide assessment before any number** (REG-EXP-029, T-OFF3) → notification. J-VC:
**sign in as existing NIS holder** (no new account, REG-EXP-040) → eligibility check (≥100 contributions,
within 1 year) → **GM approval** → notice of issue/disallowance. ~6 screens total; detailed when built.

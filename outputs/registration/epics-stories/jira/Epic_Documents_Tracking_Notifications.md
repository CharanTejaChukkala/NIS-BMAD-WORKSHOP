# Jira Work Items — Epic: Documents, Case Tracking & Notifications

**Pattern:** matches `GNP1-531` — all detail in Description, ACs folded in, Summary leads with tech, label `NISPHASE-1`.
Shared cross-journey capability (used by Employer & Employed-Person epics).

---

## EPIC

**Summary:** `Epic | Documents, Case Tracking & Notifications — shared applicant experience`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Goal:* The shared applicant-facing capability — document upload against a checklist into Mayan with storage rules, the applicant case-status timeline, and automated stage notifications with email fallback.
*Coverage:* FR-07(component) | FR-25 | FR-31 | FR-36 | FR-37 | NFR-06 | NFR-09
```

---

## STORIES

### UX-1. UX | Tracking, notifications & document-upload — screen & state design
**Summary:** `UX | REG-DOC-UX1 | Tracking, notifications & document-upload — screen & state design`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Design the shared document-upload component, the case-status timeline, and the notifications view with all states.
*Layer / Team:* UX / Design.
*Screens:* P-18 case tracking, P-19 notifications, document-upload component (used in P-11/P-14).
*Depends on:* EXPERIENCE.md; DESIGN.md.
*Acceptance Criteria:*
- Given the timeline, then received -> documents verified -> approved -> number issued is designed, plus empty/loading/error states.
- Given the document component, then upload, checklist status, and per-file error states are designed.
- Given notifications, then list/empty/loading states and the "more info needed" case are designed.
- WCAG 2.1 AA met.
*States (designed):* Load, Empty, OK, FErr, SysErr.
*Coverage:* UX-DR1/4/7 | FR-25 | FR-31 | FR-36
*Blockers:* SOFT-01 (NIS brand)
```

### 1. React | Document upload component + checklist (shared)
**Summary:** `React | REG-DOC-01 | Shared document-upload component + checklist`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* A reusable upload component with a required-document checklist, used by the employer and employee wizards.
*Layer / Team:* React (public portal).
*Depends on:* UX design REG-DOC-UX1; Mule (REG-DOC-04).
*Acceptance Criteria:*
- Given a checklist, when a file is uploaded, then format/size (PDF/JPG/PNG <=5MB) are enforced with per-file inline errors and the item status updates (missing/uploaded).
- Given the component, then it is reused by employer (P-11) and employee (P-14) flows.
*States:* OK, FErr(file), SysErr, Off.
*Coverage:* FR-07 | REG-BR-2
*Blockers:* SOFT-02 (limits TBD)
```

### 2. React | Applicant case-status timeline
**Summary:** `React | REG-DOC-02 | Applicant case-status timeline`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The applicant sees their case progress through stages.
*Layer / Team:* React (public portal).
*Screens:* P-18.
*Depends on:* UX design REG-DOC-UX1; Mule (status API); Salesforce (REG-DOC-05).
*Acceptance Criteria:*
- Given a case, then a timeline shows received -> documents verified -> approved -> number issued, plus "more info needed".
- Empty/loading/error states are handled.
*States:* Load, Empty, OK, SysErr.
*Coverage:* FR-25 | T-ER3/T-EE
*Blockers:* none
```

### 3. React | Notifications view
**Summary:** `React | REG-DOC-03 | Applicant notifications view`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* The in-portal list of notifications/messages for the applicant.
*Layer / Team:* React (public portal).
*Screens:* P-19.
*Depends on:* UX design REG-DOC-UX1; Mule (REG-DOC-04).
*Acceptance Criteria:*
- Given notifications, then stage notices and "more info needed" appear in a list with empty/loading states.
*States:* Load, Empty, OK.
*Coverage:* FR-36
*Blockers:* none
```

### 4. Mule | Documents & notifications integration
**Summary:** `Mule | REG-DOC-04 | Documents (Mayan) & notifications (notify) integration`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The consolidated Mule operations for document store/retrieve (Mayan) and stage notifications (shared notify), plus verification-flag round-trip.
*Layer / Team:* MuleSoft (on-prem).
*Acceptance Criteria:*
- Given an upload, when stored, then Mayan returns an opaque reference; format/size enforced; verification flag round-trips Mayan<->Salesforce with audit.
- Given a stage transition, then a notification is sent via the shared notify service with a defined fallback for invalid email.
- Documents/PII never transit Salesforce.
*Coverage:* FR-31 | FR-36 | NFR-06 | AD-2 | AD-20 | BM-10
*Blockers:* SOFT-02 (retention/limits TBD)
```

### 5. Salesforce | Verification items, notification triggers & status data
**Summary:** `Salesforce | REG-DOC-05 | Verification items, notification triggers & case-status data`
**Issue Type:** Story · **Parent:** Documents/Tracking · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Salesforce holds the non-PII verification-item records and fires stage notifications; exposes case status to the timeline.
*Layer / Team:* Salesforce.
*Acceptance Criteria:*
- Given a case, then Verification_Item__c records document status (non-PII) and each stage transition triggers a notification (via Mule -> notify).
- Given the timeline API, then non-PII status/stage data is exposed to the portal.
- Given policy, then employer-notified-on-employee-number is applied per the confirmed decision (behind a flag).
*Coverage:* FR-25 | FR-36 | FR-37 | NFR-06 | NFR-09
*Blockers:* SOFT-02 (employer-notify decision TBD)
```

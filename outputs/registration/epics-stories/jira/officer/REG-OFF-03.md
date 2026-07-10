# STORY REG-OFF-03 — React | On-prem PII panel — document viewer & duplicate compare

**Summary:** `React | REG-OFF-03 | On-prem PII panel — document viewer & duplicate compare`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Panel views for reviewing documents (from Mayan) and comparing a duplicate candidate side-by-side — all client-side/on-prem.
*Layer / Team:* React (on-prem panel).
*Screens:* D-03 document viewer, D-04 duplicate compare.
*Interface:* GET /documents/{docRef} (Mayan via Mule); GET /cases/{caseId}/duplicates. Client-side, never Salesforce.
*Depends on:* REG-OFF-02.
*Acceptance Criteria:*
- Given a document, then it renders from Mayan via the on-prem path (never Salesforce).
- Given a duplicate verdict, then the candidate's PII is shown side-by-side to support disambiguation.
*States:* Load, OK, SysErr, Dup.
*Technical Context:*
- Endpoints: `GET /documents/{docRef}` (Experience API → `sys-mayan GET /documents/{id}` / `/metadata`, streamed); `GET /cases/{caseId}/duplicates` (Experience API, panel-only, PII candidate comparison).
- Duplicate verdict itself is computed non-PII by `sys-ods POST /duplicate-check` (name+DOB / business-name+owner match) and surfaced on Salesforce `Duplicate_Flag__c` (`Verdict__c`, `CandidateRef__c` — an opaque ref, `Resolved__c`, `ResolvedBy__c`); `CandidateRef__c` is the only thing Salesforce ever sees — no candidate PII.
- AD-20 applies to both views: documents and the duplicate candidate's PII are fetched and rendered **client-side from the officer's in-country browser** via MuleSoft, never through a Salesforce server-side callout or External Object. `CandidateRef__c` from Salesforce is passed to the panel, which resolves it to PII client-side against the ODS — Salesforce never resolves the reference itself.
*Coverage (traceability):* FR-13 (duplicate review); documents; PII residency; touchpoint T-OFF2.
*Blockers:* none.
```

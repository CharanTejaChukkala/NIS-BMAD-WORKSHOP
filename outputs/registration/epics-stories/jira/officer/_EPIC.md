# EPIC — Officer Review, Approval & Issuance (J-OFF)

**Summary:** `Epic | Officer Review, Approval & Issuance (J-OFF) — adjudicate cases and issue numbers`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Self-contained context. The officer works ONE Salesforce console (non-PII chrome) with an EMBEDDED
> ON-PREM PII PANEL (React served on-prem, in-country). PII is fetched client-side from the ODS via Mule —
> never through Salesforce servers (Guyana data-sovereignty). Sign-off is the sole trigger for minting.

**Description:**
```
*Goal:* NIS staff queue/route cases, review PII via the embedded on-prem panel, verify documents, review duplicates, and sign off (officer-gated issuance), with distinct automated vs human rejection.

===================== FORMS & DOCUMENTS (NIS) =====================
- On approval, the system generates R400F2 R0 (Notification of Registration of Employer) for employers, or R400F2A R0 / R400F2A-1 R0 (self-employed notification/letter); Social Security Cards R400F6 R0 are issued to employees.
- GM-signed certificate on issuance (subject to the GM digital-signature blocker).
- Approval chain (from records, REG-PROC-7): Inspector (s.31 Cap. 36:01) -> Senior Inspector (Georgetown Local Office ONLY) -> Chief Inspector / Office Manager / Supervisor -> Records Officer; Voluntary Contributor -> General Manager (sole authority).

===================== INTERFACES =====================
- Officer PII panel (client-side, on-prem): GET/PUT /persons/{ref}, GET/PUT /employers/{ref}, GET /cases/{caseId}/duplicates, GET /documents/{docRef} — all browser->Mule->ODS/Mayan; officer's Keycloak token.
- Sign-off -> Salesforce emits a verifiable sign-off assertion -> Mule/ODS allocate {caseId} (idempotent) -> ledger PENDING_ACK -> ISSUED on ack.
- Duplicate verdict from ODS is NON-PII (possible/none + candidateRef).

===================== DATA =====================
Salesforce (NON-PII): Registration_Case__c (Status, Approver, RejectionType[automated|human], RejectionReasonCode), Verification_Item__c (DocType, Status, MayanRef, VerifiedBy/At), Duplicate_Flag__c (Verdict, CandidateRef, Resolved). No PII.
ODS (PII, via panel): reg_person / reg_employer / reg_identifier / reg_document metadata.

===================== UX =====================
Screens O-01 home, O-02 queue, O-03 case detail (chrome), O-04 doc verification, O-05 duplicate review, O-06 sign-off, O-07 issuance confirmation, O-08 reject/request-info, O-09 reassign/escalate; PII panel D-01 view, D-02 edit, D-03 doc viewer, D-04 duplicate compare, D-05 credential. State model + WCAG 2.1 AA as in the Employer epic; PII panel has an on-prem-fetch-failure error state.

===================== BLOCKERS =====================
- BLK-02: GM digital-signature legal standing (certificate on issuance) — go-live.
```

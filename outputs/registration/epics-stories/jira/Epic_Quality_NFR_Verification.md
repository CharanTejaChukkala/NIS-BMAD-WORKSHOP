# Jira Work Items — Epic: Quality & NFR Verification

**Pattern:** matches `GNP1-531`. Cross-cutting; gates Phase-1 acceptance. Summary leads with tech/team (QA), label `NISPHASE-1`.

---

## EPIC
**Summary:** `Epic | Quality & NFR Verification — make the invariants executable`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Goal:* Executable verification of the NFR invariants feature ACs assert but don't test — data-residency negative test, WCAG 2.1 AA, low-bandwidth performance, and the end-to-end issuance-saga/idempotency harness. A feature story is "done" only when the relevant check passes.
*Coverage:* NFR-01 | NFR-02 | NFR-11 | AD-4 | AD-5 | AD-14 | AD-20
```

---

## STORIES

### 1. QA | Data-residency negative test (PII never transits Salesforce)
**Summary:** `QA | REG-QA-01 | Data-residency negative test — PII never transits Salesforce`
**Issue Type:** Story · **Parent:** Quality & NFR · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* An automated test that fails the build if any PII reaches Salesforce, proving the sovereignty invariant.
*Layer / Team:* QA / Security.
*Acceptance Criteria:*
- Given an end-to-end case, then a CI/network assertion confirms no PII appears in any Salesforce-bound payload, field, or log.
- Given the PII panel, then its fetch originates client-side from the on-prem gateway (never a Salesforce server-side/Apex/External-Object path).
- Introducing a server-side PII path fails the build.
*Coverage:* NFR-11 | AD-20 · Verifies: REG-OFF-02
*Blockers:* none
```

### 2. QA | Accessibility conformance (WCAG 2.1 AA)
**Summary:** `QA | REG-QA-02 | Accessibility conformance (WCAG 2.1 AA) across screens & states`
**Issue Type:** Story · **Parent:** Quality & NFR · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Automated + manual a11y verification across all screens and their state variants (not only happy paths).
*Layer / Team:* QA / UX.
*Acceptance Criteria:*
- Given the 38 screens and their states, then keyboard, screen-reader labelling, focus management, aria-live/aria-invalid, and non-colour error identification pass.
- Given names, then accented/Unicode rendering is correct.
- Error/empty/loading states are covered.
*Coverage:* NFR-01 | UX-DR4/5/7 · *Blockers:* SOFT-01 (brand for contrast)
```

### 3. QA | Performance — client-side PII fetch & portal (low-bandwidth)
**Summary:** `QA | REG-QA-03 | Performance — client-side PII fetch & portal under low bandwidth`
**Issue Type:** Story · **Parent:** Quality & NFR · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Verify acceptable performance of the officer PII fetch and the portal under representative Guyana connectivity.
*Layer / Team:* QA.
*Acceptance Criteria:*
- Given representative bandwidth/latency, then load/interaction times meet targets (TBD) and the panel fetch degrades gracefully (loading/timeout states); assisted/low-bandwidth mode is exercised.
*Coverage:* NFR-01 | AD-20 · *Blockers:* SOFT-02 (targets TBD)
```

### 4. QA | End-to-end issuance saga & idempotency harness
**Summary:** `QA | REG-QA-04 | End-to-end issuance-saga & idempotency test harness`
**Issue Type:** Story · **Parent:** Quality & NFR · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* An automated harness for the cross-epic issuance transaction, proving officer-gated minting is safe under failure.
*Layer / Team:* QA.
*Acceptance Criteria:*
- Given the full path submit->verify->sign-off->mint->ack, then the harness proves: no number without a valid sign-off (AD-5); exactly one number per case under retry/duplicate-request (AD-4); no orphaned number when the ack leg fails (AD-14); a mint-failure surfaces a retry state, never a duplicate.
*Coverage:* AD-4 | AD-5 | AD-14 · Verifies: REG-FND-06/07, REG-OFF-06/07, employer/employee issuance
*Blockers:* none
```

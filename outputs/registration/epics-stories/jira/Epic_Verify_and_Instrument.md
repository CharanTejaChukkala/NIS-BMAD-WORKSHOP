# Jira Work Items — Epic: Verify & Instrument (Phase 2, outline)

**Pattern:** matches `GNP1-531`. Phase-2 outline stories — detailed when scheduled. Summary leads with tech, label `NISPHASE-1`.

---

## EPIC
**Summary:** `Epic | Verify & Instrument (Phase 2) — automate the Phase-1 baseline controls`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Goal:* Automate and instrument the Phase-1 baselines — digital document verification, once-only cross-registry checks, the full digital approval workflow, SLAs, full notifications, and the full RBAC grant matrix.
*Coverage:* FR-24 | FR-26 | FR-28 | FR-30 | FR-37 | FR-38 | NFR-07
```

---

## STORIES (outline)

### 1. Salesforce | Digital document verification (evidence-scored)
**Summary:** `Salesforce | REG-VI-01 | Digital document verification (evidence-scored, replaces manual)`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Replace baseline manual sighting with a scored digital-evidence check (GPG45-style).
*Layer / Team:* Salesforce (+ Mule/verification service).
*Acceptance Criteria:* documents are scored/flagged against a defined evidence standard; birth-cert=name, photo-ID=identity; audit retained.
*Coverage:* FR-28 | NFR-06 · *Blockers:* evidence standard TBD
```

### 2. Mule | Once-only cross-registry verification (TIN / business)
**Summary:** `Mule | REG-VI-02 | Once-only cross-registry TIN & business-registration verification`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Verify TIN and business registration electronically against source registries at submission (sys-interop / BM-02).
*Layer / Team:* MuleSoft.
*Acceptance Criteria:* TIN/business-registration validated against the source registry where the integration is available; no paper attachment required.
*Coverage:* FR-30 | NFR-07 | BM-02 · *Blockers:* registry integration availability
```

### 3. Salesforce | Full digital persona-specific approval workflow
**Summary:** `Salesforce | REG-VI-03 | Full digital persona-specific approval workflow`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Instrument the baseline sign-off into the full persona-specific approval workflow (chains, states, transitions).
*Layer / Team:* Salesforce.
*Acceptance Criteria:* each persona's chain is modelled and enforced; rejections typed; state visible.
*Coverage:* FR-24 | REG-EXP-061/062/063
```

### 4. Salesforce | SLA targets & escalation
**Summary:** `Salesforce | REG-VI-04 | SLA targets & escalation on breach`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Configurable SLA turnaround targets with escalation.
*Layer / Team:* Salesforce.
*Acceptance Criteria:* a case exceeding its stage SLA escalates/flags; targets configurable.
*Coverage:* FR-26 · *Blockers:* SOFT-02 (durations TBD)
```

### 5. Security | Full enforced RBAC grant matrix
**Summary:** `Security | REG-VI-05 | Full enforced RBAC grant matrix`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Populate and enforce the full role x action x registration-type grant matrix, extending Phase-1 core role-gating.
*Layer / Team:* Security (+ all tiers).
*Acceptance Criteria:* every grant behaves per the matrix; still deny-by-default.
*Coverage:* FR-38 | AD-13 · *Blockers:* BLK-04 (grant cells)
```

### 6. Mule/Salesforce | Full notifications & employer-notify finalization
**Summary:** `Salesforce | REG-VI-06 | Full notification design & employer-notify finalization`
**Issue Type:** Story · **Parent:** Verify & Instrument · **Labels:** NISPHASE-1 · **Priority:** Low
**Description:**
```
*Description:* Finalize the full notification set and the employer-notified-on-employee-number decision.
*Layer / Team:* Salesforce + Mule (notify).
*Acceptance Criteria:* all stage notifications with fallback; employer-notify per confirmed policy.
*Coverage:* FR-36 | FR-37 · *Blockers:* SOFT-02
```

# STORY REG-FND-03 — React | Bot/abuse mitigation on account creation

**Summary:** `React | REG-FND-03 | Bot/abuse mitigation on account-creation forms`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Add a bot challenge and rate control to both create-account forms (employer and insured-person).
*Layer / Team:* React + Security.
*Screens:* P-02 create account.
*Acceptance Criteria:*
- Given account creation, then a bot challenge (CAPTCHA/risk) must pass on both forms.
- Given excessive attempts, then submissions beyond a configured rate are challenged/blocked.
*States:* FErr, SysErr.
*Coverage (traceability):* FR-01 (account-creation bot mitigation).
*Blockers:* rate/challenge thresholds TBD.
```

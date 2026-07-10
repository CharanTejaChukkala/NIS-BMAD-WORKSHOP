# STORY REG-FND-03 — React | Bot/abuse mitigation on account creation

**Summary:** `React | REG-FND-03 | Bot/abuse mitigation on account-creation forms`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Add a bot challenge and rate control to both create-account forms (employer and insured-person).
*Layer / Team:* React + Security.
*Depends on:* none for build — implements the UX contract (REG-FND-UX1) and calls the API contract from REG-FND-09; buildable in parallel against the documented contract / a stubbed endpoint.
*Screens:* P-02 create account (design contract: REG-FND-UX1).
*Acceptance Criteria:*
- Given account creation, then a bot challenge (CAPTCHA/risk) must pass on both forms.
- Given excessive attempts, then submissions beyond a configured rate are challenged/blocked.
*States:* FErr, Block (rate-limited), SysErr.
*Technical Context:*
- **Forms in scope:** Insured Person create-account (legacy `REG-FRM-6` — distorted-text CAPTCHA already present) and Employer create-account (legacy `REG-FRM-8` — no CAPTCHA step observed in the legacy portal); both must carry the challenge going forward.
- **Call path:** account creation submits via the React signup screen to the Mule-fronted Keycloak registration/Admin API (AD-18) — the bot challenge/rate gate sits in front of that call on both forms; never a direct browser→Admin-API path.
- **Error states:** on challenge failure or rate-block, surface `FErr`/`SysErr` using the canonical error envelope `{ error: { code, message, field?, traceId } }`.
*Coverage (traceability):* FR-01 (account-creation bot mitigation).
*Blockers:* none — default rate/challenge thresholds ship configurable (tunable post-launch); does not block build or start.
```

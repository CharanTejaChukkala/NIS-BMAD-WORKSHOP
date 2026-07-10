# STORY REG-FND-UX1 — UX | Account-creation & bot-challenge screen design

**Summary:** `UX | REG-FND-UX1 | Account-creation (P-02) & bot-challenge screen — design & states`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Design the P-02 create-account screen (employer and insured-person entry) — layout, fields, and all security/challenge states — the design contract the React build (REG-FND-03) implements. This is the Foundation-scoped auth entry point; it pairs with the Keycloak setup (REG-FND-01) and the bot-mitigation build (REG-FND-03).
*Layer / Team:* UX / Design.
*Depends on:* none for design — design-only; produces the contract REG-FND-03 builds against. Buildable in parallel with all other Foundation stories.
*Screens:* P-02 create account (employer + insured-person variants).
*Fields to design:* full name; e-mail (username); password + confirm (with strength/policy feedback reflecting the Keycloak realm password policy, REG-FND-01); accept-terms; bot challenge. Minimal by design — identity/PII lives in the registration wizard, NOT at signup.
*Acceptance Criteria:*
- P-02 create-account layout and fields are designed for both the employer and insured-person entry, with all applicable states — not only the happy path.
- The bot-challenge interaction is designed accessibly (CAPTCHA / risk challenge with a non-visual alternative); its challenge-failure state (FErr) and the rate-limit / too-many-attempts block state (Block) are designed — these are the states REG-FND-03 implements.
- Password strength / policy feedback reflects the Keycloak realm password policy (REG-FND-01).
- Validation uses inline field markers + error summary (no popup for field validation); the canonical error envelope surfaces as FErr / SysErr.
- WCAG 2.1 AA.
*States (designed):* Load, OK, FErr, Block (rate-limited), SysErr.
*Technical Context:*
- **Design-only story** — no API calls are made here; it fixes the states REG-FND-03 (React) builds against.
- **Call path:** P-02 submits to the Mule-fronted Keycloak registration/Admin API (AD-18); the bot-challenge / rate gate sits in front of that call on both forms (never a direct browser→Admin-API path).
- **No overlap with REG-DOC-UX2:** DOC-UX2 owns the portal shell + the remaining auth/support screens (P-01/03/04/05/06/22). P-02 is owned HERE so the Foundation React story (REG-FND-03) is self-contained within this epic.
*Coverage (traceability):* UX for FR-01 (account-creation bot mitigation); pairs with REG-FND-03 / REG-FND-01.
*Blockers:* SOFT-01 (NIS brand — final visuals).
```
---
title: NIS Registration — Design Spec (baseline, pending NIS brand)
status: draft
created: 2026-07-09
updated: 2026-07-09
colors:
  # [ASSUMPTION] Neutral accessible government-service baseline — REPLACE with NIS brand tokens.
  primary: "#1F5C8C"        # placeholder institutional blue
  primary_contrast: "#FFFFFF"
  surface: "#FFFFFF"
  surface_alt: "#F4F6F8"
  text: "#1A1A1A"
  text_muted: "#5A6572"
  border: "#D0D5DD"
  success: "#2E7D32"
  warning: "#B26A00"
  error: "#B3261E"
  focus: "#1F5C8C"
typography:
  # [ASSUMPTION] System/gov-standard font pending NIS brand.
  font_family: "system-ui, 'Segoe UI', Roboto, Arial, sans-serif"
  scale: "1.25 major-third"
  base_size: "16px"
rounded: "6px"
spacing: "4px base (4/8/12/16/24/32)"
components: "Public: accessible library aligned to a Guyana government design system (TBD). Officer console: Salesforce Lightning Design System (SLDS). PII panel: public library, served on-prem."
---

> **This is a baseline placeholder, not the identity.** NIS brand (logo, colours, typography, any Guyana
> government design-system mandate) is **not yet supplied** — every token above is a neutral,
> WCAG-AA-minded default flagged `[ASSUMPTION]` to be replaced once NIS provides brand guidance. Behaviour,
> IA, and flows live in `EXPERIENCE.md`; this file owns only *how it looks*.

# Brand & Style

Restrained, trustworthy, accessible **government-service** aesthetic — clarity over decoration. Conveys
official legitimacy (this issues a lifetime national identifier) without visual noise. Final direction
awaits NIS brand. `[ASSUMPTION]`

# Colors

Placeholder palette in frontmatter. Requirement that survives rebranding: all text/interactive pairs meet
**WCAG 2.1 AA contrast**; state is never signalled by colour alone (pair with icon/text).

# Typography

Legible at 16px base minimum; scalable to 200% without loss (a11y). Full **Unicode** glyph coverage for
accented/foreign names (FR-33). Final typeface pending NIS brand.

# Layout & Spacing

4px spacing base; generous form spacing for data-entry density; single-column forms on mobile, two-column
review summaries on desktop. Officer console follows SLDS layout norms.

# Components

Public library components (buttons, inputs, file-upload, stepper, status chip, timeline, data table for
bulk-CSV results) themed from the tokens above. Officer console uses SLDS. The on-prem PII panel reuses
the public library so PII UI is visually consistent though served in-country.

# Do's and Don'ts

- **Do** keep the "official / in-country" affordance on the PII panel so staff know PII lives on-prem.
- **Do** design for low-bandwidth (light assets) per assisted-digital (NFR-01).
- **Don't** hard-code the placeholder palette into components — theme via tokens so the NIS rebrand is a
  token swap.
- **Don't** rely on colour alone for validation/status.

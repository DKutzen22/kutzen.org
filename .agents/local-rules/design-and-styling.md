---
trigger: glob
globs: "assets/**, brand/**, brand/_brand.yml, assets/styles.css, assets/custom.scss"
description: Design tokens, typography roles, and styling scope boundaries
---

# Design & Styling Standards

- **Design System Tokens:** Reference colors and fonts through `brand/_brand.yml` tokens. Never introduce hardcoded duplicate hex colors.
- **Theme Foundation:** Dual themes `flatly` (light) and `darkly` + `assets/custom.scss` (dark). Test all styling in both appearances.
- **Typography:**
  - Raleway: headings (`h1`–`h6`)
  - Nunito: body prose
  - IBM Plex Mono: code blocks and syntax tokens
  - Georgia / Times New Roman: poetry display (`.poem`)
- **Styling Scope:** Scope page-specific CSS tightly. Place shared styles in `assets/styles.css`. Never accumulate redundant overrides.

Context Reference: `@.agents/context/design-system.md`

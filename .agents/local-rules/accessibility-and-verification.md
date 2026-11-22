---
trigger: glob
globs: "*.qmd, _quarto.yml, assets/**, brand/**"
description: Accessibility evaluation and completion verification workflow
---

# Accessibility & Verification Standards

- **Accessibility Requirements:** Maintain valid semantic heading hierarchy (`h1` -> `h2` -> `h3`), visible keyboard focus indicators, descriptive alt text for meaningful images, and compliant contrast in both light and dark modes.
- **Axe Core Auditing:** Ensure Quarto automated accessibility evaluation passes (`axe: true`). Never claim WCAG compliance without verification.
- **Verification Workflow:** Check light/dark modes, narrow/wide viewports, link integrity, and asset downloads (`assets/docs/`).
- **Reporting:** In completion summaries, state exactly what changed, what was verified, what limitations were encountered, and any user decisions needed.

Context Reference: `@.agents/context/repo-governance-spec.md`

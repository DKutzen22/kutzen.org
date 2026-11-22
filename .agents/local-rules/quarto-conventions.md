---
trigger: glob
globs: "*.qmd, _quarto.yml, _metadata.yml"
description: Architectural and Quarto standards for navigation, layouts, and page templates
---

# Quarto & Architecture Standards

- **Top-Level Navigation Invariance:** Never modify primary navbar routes (`Home`, `About`, `Projects`, `Blog`, `CV`, `Contact`) in `_quarto.yml` without explicit approval.
- **URL & Slug Consistency:** Use lowercase kebab-case for projects (`projects/<slug>/index.qmd`) and date-prefixed slugs for blog entries (`blog/YYYY-MM_<slug>/index.qmd`).
- **Layout Templates:** Use `jolla` for `index.qmd` and `contact.qmd`; use custom responsive containers for `about.qmd`; use card listings for `projects/index.qmd` and `blog/index.qmd`.
- **Minimal Changes:** Reuse existing Quarto capabilities and components before introducing new abstractions or JavaScript. Never edit generated `_site/` files directly.

Context Reference: `@.agents/context/site-architecture.md`

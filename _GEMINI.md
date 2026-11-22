# AI Agent Instructions

- Standards: Read and obey all rules in `.agents/rules/` and project-specific rules in `.agents/local-rules/`.
- Continuity: Check `@.agents/state/handoff.md` before making multi-file changes or architecture plans.
- Schemas & Specs: Reference `@.agents/context/repo-governance-spec.md` and `.agents/context/` for canonical specifications.
- Edge Cases: Check `.agents/memory/` and `.agents/state/` before modifying parsers or data contracts.
- Lifecycle Hooks: Native hooks in `.agents/hooks.json` enforce spec protection and script hygiene.

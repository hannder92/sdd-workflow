# Real-World Examples

## personal-finance — Full SDD End-to-End

[github.com/hannder92/personal-finance](https://github.com/hannder92/personal-finance)

A Vue 3 + TypeScript personal finance dashboard built entirely with SDD+SDT:

| Artifact | Location |
|----------|----------|
| Constitution | `constitution.md` |
| Feature specs | `specs/20260514-project-refactor/` |
| State tracking | `specs/20260514-project-refactor/_state.yaml` |
| Agent context | `AGENTS.md`, `CLAUDE.md` |
| Tests | Vitest (unit) + Playwright (E2E) |

### What it demonstrates

- **Constitution-driven development** — immutable rules enforced across all AI sessions
- **Feature-slice architecture** — views → components → composables → stores → lib (pure)
- **Test-first delivery** — unit tests for calculations, E2E for user flows
- **Context economy** — lazy loading per task during implementation
- **Bilingual i18n** — es/en with all strings via `t('key')`

### Stack

Vue 3.5 · Vite 6 · TypeScript strict · Pinia · Tailwind v4 · Zod · Vitest · Playwright

---

## How to use these examples

1. Clone [personal-finance](https://github.com/hannder92/personal-finance)
2. Read `constitution.md` for project rules
3. Browse `specs/` for artifact structure
4. Compare spec ACs with test files for traceability

This is the reference implementation for SDD+SDT in a real production-quality project.

# Command Reference

Commands designed for AI coding agents (Claude Code, Cursor, Copilot). Each command reads `_state.yaml` first, produces only its phase artifact, and ends with a self-check + next-step suggestion.

## Core Commands

| Command | Flags | Output | When |
|---------|-------|--------|------|
| `/sdd.start` | `"<desc>" [--solo\|--team] [--resume] [--force]` | `_state.yaml` + `_ids.yaml` + `_journal.yaml` + branch | New feature |
| `/sdd-go` | `"<desc>" [--auto-approve]` | End-to-end XS/S in solo mode | Small features (≤10 ACs) |
| `/sdd.constitution` | `[--stack <stack>] [--update]` | `constitution.md` | Once; `--update` to amend |
| `/sdd.specify` | `["<brief>"] [--resume]` | `1-spec.md` | New feature |
| `/sdd.clarify` | `[--skip]` | Q&A → `1-spec.md` | Before spec sign-off |
| `/sdd.plan` | `[--resume] [--force]` | `2-plan.md` + assumptions | Spec approved |
| `/sdt.test-plan` | `[--bdd] [--resume]` | `3-test-plan.md` + challenge log | Plan approved |
| `/sdd.tasks` | `[--resume] [--force]` | `4-tasks.md` + risk scores | Test plan approved |
| `/sdd.implement` | `<T-NNN \| next> [--all \| --batch N]` | Code + tests | Per task |
| `/sdd.verify` | `[--quick] [--ac <AC-N.M>]` | AC-by-AC report | All tasks done |
| `/sdd.review` | `[--pr <url>] [--ci <url>]` | `6-review.md` | Before merge |

## Support Commands

| Command | Flags | Output | When |
|---------|-------|--------|------|
| `/sdd.check` | `[--strict] [--json]` | Consistency report | Anytime |
| `/sdd.fix-drift` | — | Spec/plan/test diffs | When check reports FAILs |
| `/sdd.feedback` | `[--incident <id>]` | Spec-first diffs + T-REG | After prod incident |
| `/sdd.signoff` | `<phase> [--by <name>] [--force]` | Updates `_state.yaml` | After approving artifact |
| `/sdd.metrics` | `[--last N] [--feature <slug>] [--json]` | Methodology metrics | After completed features |

## Conventions

- Every command reads `_state.yaml` first (auto-discovery via `specs/.active` or git branch)
- Every command produces only its phase artifact
- Ambiguity → abort and ask one question; never invent
- IDs preserved across all phases; retired IDs keep `status: retired`
- `--force` always logs reason in `_journal.yaml`

## `/sdd-go` — End-to-End Shortcut

For XS/S features in solo mode, runs the full pipeline:

```text
start → constitution → specify → plan → test-plan → tasks → implement → verify → review
```

Use `--auto-approve` to skip interactive sign-offs (solo mode only).

**Do NOT use on M/L features** — context overflow risk. Use phased commands instead.

## Implement Modes

| Invocation | Behavior |
|------------|----------|
| `/sdd.implement next` | Asks mode (single/batch/range/auto-S) |
| `/sdd.implement T-NNN` | Specific task, single mode |
| `/sdd.implement next --all` | All pending; pauses on M-size |
| `/sdd.implement next --batch N` | Next N tasks |
| `/sdd.implement next --range T-NNN T-MMM` | Specific range |

## Lazy Loading (Implement)

Per task, load only:

1. `_state.yaml` (~30 lines) → get `progress.next_pending`
2. Grep `### T-NNN` block in `4-tasks.md` (~30 lines)
3. For test/impl: grep TC-IDs in `3-test-plan.md`
4. `constitution.md`: session cache

Target: ~500 tokens per task vs ~18,000 without lazy loading.

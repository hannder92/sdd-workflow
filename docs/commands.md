# Command Reference

Commands for AI coding agents. Read `_state.yaml` first. End with self-check + `Next:`.

> Quick reference: [QUICKSTART.md](./QUICKSTART.md)

## Entry points

| Command | When |
|---------|------|
| `/sdd-start` | Standard new feature |
| `/sdd-fast` | XS/S bootstrap + canonical spec skeleton |
| `/sdd-go [--auto-approve]` | XS/S end-to-end solo |

## Core commands

| Command | Output | When |
|---------|--------|------|
| `/sdd-constitution [--update]` | `constitution.md` | Once / amend |
| `/sdd-discovery` | `0-discovery.md` | User-facing features (see FEATURE-BRIEF) |
| `/sdd-specify` | `1-spec.md` (AC tables required) | Phase 1 |
| `/sdd-clarify` | Q&A → spec + clarify packs (UX/Domain/Data/Security) | OQs or brief &lt;6/8 |
| `/sdd-plan` | `2-plan.md` + assumptions | Spec approved |
| `/sdt-test-plan` | `3-test-plan.md` + challenge log | Plan approved |
| `/sdd-tasks` | `4-tasks.md` (4 standard phases) | Test plan approved |
| `/sdd-verify` | AC verification report | All tasks done |
| `/sdd-review` | `6-review.md` | Before merge |
| `/sdd-check [--strict]` | Consistency + **spec-lint** | Anytime / before sign-off |
| `/sdd-signoff <phase>` | Updates `_state.yaml` | After gate pass |
| `/sdd-fix-drift` | Spec/plan diffs | After check FAIL |
| `/sdd-feedback` | Spec-first diffs | Post-release |
| `/sdd-metrics` | Methodology metrics | Retrospectives |

## `/sdd-implement`

| Invocation | Scope | Auto-continue |
|------------|-------|---------------|
| `/sdd-implement` | All pending | Yes |
| `/sdd-implement task T-001` | Single task | No |
| `/sdd-implement phase N` | Phase N (1=Setup, 2=Tests, 3=Impl, 4=Regression) | Yes |
| `/sdd-implement --layer N` | Layer order ≤ N | Yes |
| `/sdd-implement --resume` | Saved session | Yes |
| `/sdd-implement --next` | One next task | No |

Layer order: cross(0) → domain(1) → app(2) → infra(3).

## Spec-lint (`/sdd-check`)

Before spec sign-off, run `/sdd-check --strict`:

- Every AC has Given/When/Then table
- No vague Then terms
- AC format `AC-N.M` (not `AC-1`)
- All ACs in `_ids.yaml`

## Task phases (`4-tasks.md`)

```markdown
## Phase 1 — Setup
## Phase 2 — Tests
## Phase 3 — Implementation
## Phase 4 — Regression   ← T-LAST
```

## `/sdd-go`

End-to-end XS/S: start → specify → plan → test-plan → tasks → implement → verify → review.

Implement defaults to `/sdd-implement` (all pending). Spec step requires Given/When/Then AC tables — see [templates/1-spec.md](../templates/1-spec.md).

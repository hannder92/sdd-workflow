# Command Reference

Commands for AI coding agents. Read `_state.yaml` first. End with self-check + `Next:`.

> Quick reference: [QUICKSTART.md](./QUICKSTART.md)

## Entry points

| Command | When |
|---------|------|
| `/project-planning "idea"` | **New SaaS product idea** (greenfield) — before SDD |
| `/project-planning --quick "idea"` | Quick validation only (phases 0–3 + verdict) |
| `/sdd-start` | Standard new feature (after planning Proceed, or existing product) |
| `/sdd-fast` | XS/S bootstrap + canonical spec skeleton |
| `/sdd-go [--auto-approve]` | XS/S end-to-end solo |

## Project planning (greenfield — v2.3)

Skills in `~/.agents/skills/project-planning*/`. Output: `docs/plans/{slug}/`.

| Command | Phases | Sub-skill |
|---------|--------|-----------|
| `/project-planning` | 0–18 (orchestrator) | all |
| `/project-planning-product` | 0–3, 7–8, 16–18 | product & business |
| `/project-planning-ux` | 4–6 | UX, UI, PRD |
| `/project-planning-engineering` | 9–14 | architecture → DevOps |
| `/project-planning-ai` | 15 | AI & agents |

**Handoff:** Proceed → `/sdd-start` → `/sdd-specify --from-prd docs/plans/{slug}/06-prd.md`

See [PROJECT-PLANNING.md](./PROJECT-PLANNING.md).

## Core commands

| Command | Output | When |
|---------|--------|------|
| `/sdd-constitution [--update]` | `constitution.md` | Once / amend |
| `/sdd-discovery` | `0-discovery.md` | User-facing features (see FEATURE-BRIEF) |
| `/sdd-specify` | `1-spec.md` (AC tables required) | Phase 1 |
| `/sdd-specify --from-prd <path>` | `1-spec.md` from planning `06-prd.md` | After `/project-planning` |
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

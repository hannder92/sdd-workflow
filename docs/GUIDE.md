# SDD+SDT — Full Methodology Guide

> AI-first spec-driven delivery with test-first implementation and full traceability.

---

## 1. Principles

| # | Principle | Practical implication |
|---|-----------|----------------------|
| 1 | **Spec = source of truth** | Code expresses the spec; spec survives merges |
| 2 | **Test-first** | No production code without a failing test first |
| 3 | **Traceability by IDs** | `AC-N.M` ↔ `TC-*` ↔ `T-NNN` |
| 4 | **Human-in-the-loop** | AI generates, human approves — no sign-off, no advance |
| 5 | **No ambiguity** | Two interpretations = spec not ready |
| 6 | **Short iterations** | 5 small specs > 1 giant spec; >25 ACs = split |
| 7 | **Explicit feedback loops** | Test plan challenges spec; prod feedback updates spec first |
| 8 | **Measurable methodology** | Metrics after each completed feature |
| 9 | **Structured memory in repo** | State lives in `specs/`, not chat |

---

## 2. Modes

| | `solo` | `team` |
|---|--------|--------|
| **For** | Personal projects | Teams / enterprise |
| **Sign-offs** | Self checkboxes | Distinct approvers per phase |
| **ADRs** | Optional if obvious | Required with alternatives |
| **Test Plan** | Inline for XS/S | Separate artifact + sign-off |
| **Post-impl** | Quick checklist | Full `6-review.md` |

Set `mode: solo` or `mode: team` in `_state.yaml`.

---

## 3. Phases

### Phase 0 — Constitution

Immutable project rules. Written once, referenced in every phase.

**Must contain:** allowed/forbidden stack, architecture pattern, testing policy, code style, security rules.

**Must NOT contain:** feature-specific decisions.

Amendments require version bump + impact analysis. See `templates/constitution.md`.

### Phase 1 — Specify (WHAT)

Define behavior **without technology**. Every AC **must** use the table schema:

```markdown
##### AC-1.1 — Title
| **Given** | ... |
| **When** | ... |
| **Then** | ... |  ← externally observable only
| **Negative** | ... |
```

Validate with `/sdd-check --strict` before sign-off. Score ≥85 required.

If open questions exist → set `phase.current: 1.5` and run `/sdd-clarify`.

**Spec Completeness Score** (required before sign-off):

```text
AC_measurability  = measurable ACs / total ACs × 40
questions         = resolved OQs / total OQs × 25
story_complete    = complete US / total US × 20
sections          = (goals + metrics + out_of_scope present) / 3 × 15

≥ 85 → proceed | 70–84 → warn | < 70 → block
```

### Phase 1.5 — Clarify

Mandatory if open questions exist. One question at a time. Answers go to `## Clarifications` in spec.

### Phase 2 — Plan + Assumption Register (HOW)

Translate spec to architecture.

**Must contain:** architecture diagram, components, data model, API contracts, ADRs (≥2 alternatives), assumption register, rollout/rollback, risks.

### Phase 3 — Test Plan + Spec Challenge (SDT)

The phase that converts SDD into SDT.

Before writing scenarios, challenge each AC:

- **SPEC-CHALLENGE** — Given/Then not observable → fix spec first
- **SPEC-GAP** — missing edge case → propose new AC

Output: traceability matrix covering 100% of ACs + spec challenge log.

### Phase 4 — Tasks + Risk Scoring

Four **standard** sections (required):

| Phase | Title | Content |
|-------|-------|---------|
| 1 | Setup | Scaffolding, empty test stubs |
| 2 | Tests | RED tests for all ACs |
| 3 | Implementation | GREEN + REFACTOR |
| 4 | Regression | T-LAST + docs |

Each `impl` task gets `risk: H | M | L`. Order: H → M → L within parallel groups.

### Phase 5 — Implement (TDD)

```text
RED → confirm test FAILS with clear message
GREEN → minimum code to pass
REFACTOR → clean up, tests still green
GATES → lint + coverage delta ≥ 0
```

**Command interface** — scope is defined by the invocation, no interactive prompts:

| Command | Behavior |
|---------|----------|
| `/sdd-implement` | All pending tasks; auto-continue |
| `/sdd-implement task T-001` | Single task; stop after |
| `/sdd-implement phase N` | All pending in `## Phase N`; auto-continue |
| `/sdd-implement --layer N` | Pending with layer order ≤ N; auto-continue |
| `/sdd-implement --resume` | Continue saved session |
| `/sdd-implement --next` | One next pending task |

Layer order: cross(0) → domain(1) → app(2) → infra(3).

Persist `implement_session` in `_state.yaml`. Between auto-continued tasks: one-line progress only — never re-prompt.

**Pause when:** M-size impl, drift, test failure → then `/sdd-implement --resume`.

**Non-negotiable:**
- NEVER write production code without a failing test first
- NEVER modify a test to make it pass — fix production code
- NEVER add behavior outside current task scope

### Phase 5.5 — Verify

AC-by-AC verification before review. Not automated tests — directed verification:

- Covered by automated tests → `AUTO-VERIFIED`
- Visible user flow → manual spot-check with Given/When/Then script
- Deferred in test plan → `DEFERRED` (documented, not silent)

Also verifies rollback procedure and assumption status.

### Phase 6 — Post-Implementation Review

Checklist with GREEN/YELLOW/RED tagging. RED blocks merge.

Categories: Code & Tests, Sync (spec ↔ code), Operations/Security, Assumptions, Handover, Retro.

### Phase 7 — Feedback Loop

After release. Spec diff **before** code diff. Always.

Triggers: prod bug, metric miss, requirement change, flaky test, violated assumption.

---

## 4. State Files

Three files with distinct access patterns:

| File | Purpose | Max size |
|------|---------|----------|
| `_state.yaml` | Hot state — phase, sign-offs, progress | ≤ 50 lines |
| `_ids.yaml` | ID registry — AC, TC, task, ADR, OQ, assumptions | 100–300 lines |
| `_journal.yaml` | Append-only event history | Unlimited |

Splitting from a monolithic state file reduces implement bootstrap from ~18k to ~500 tokens per task.

---

## 5. Quality Gates

| Phase | Gate |
|-------|------|
| Constitution | Every rule enforceable; coverage number defined |
| Spec | No tech; AC testable with IDs; score ≥ 85 |
| Plan | Every AC has a component; ADRs with ≥2 options; assumptions populated |
| Test Plan | 100% AC coverage; spec challenge passed |
| Tasks | Every impl has test in deps; no L-size; T-LAST present |
| Implement | Tests green + coverage ≥ threshold + lint |
| Verify | All ACs verified; rollback tested |
| Review | Checklist with evidence; no RED items |
| Feedback | Spec diff before code diff |

---

## 6. Anti-Patterns

| Anti-pattern | Why it hurts | Fix |
|--------------|-------------|-----|
| Vibe specs | AI invents missing requirements | Score ≥ 85 + Spec Challenge |
| Tech leak in spec | Couples logic to stack | Ban framework names in spec |
| Tests after code | Confirms what exists, not spec | impl requires test in deps |
| Plan without ADRs | Invisible decisions | ≥2 options per non-trivial choice |
| Giant tasks | Can't parallelize or review | Tasks < 1 day; L = split |
| Abandoned spec | Living lie | Feedback: spec diff mandatory |
| Mock everything | Tests pass, prod fails | Justify each mock |
| Skip verify | Gap between "tests pass" and "works" | Verify before review |
| Chat as memory | Requirements drift | Write to artifacts |
| Feature class L | Context overflow | Block and split |

---

## 7. Spec Versioning

| Change type | Action |
|-------------|--------|
| Clarification (no behavior change) | Edit in place + journal append |
| Minor AC change | Bump version, log diff, re-approve |
| Scope change / new user story | New spec folder, reference previous |

**Rule:** no silent changes to an approved spec.

---

## 8. Adoption Checklist

- [ ] Constitution published with `## Version: v1`
- [ ] Templates in repo (`specs/templates/`)
- [ ] CI: coverage gate at constitution threshold
- [ ] CI: block merge without `6-review.md` sign-off
- [ ] Postmortem template includes spec diff section
- [ ] Feature flags default off per feature
- [ ] Metrics review in retrospectives

---

For canonical agent behavior, see [conventions.md](./conventions.md).  
For command reference, see [commands.md](./commands.md).

*SDD+SDT v2 · Based on [github/spec-kit](https://github.com/github/spec-kit) · MIT License*

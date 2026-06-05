# SDD+SDT Conventions (Canonical)

> SDD+SDT v2.3 — 2026-06-04 · [github/spec-kit](https://github.com/github/spec-kit)  
> When this file conflicts with user-facing guides, **this file wins** for agent behavior.  
> Adoption detail: [reference.md](./reference.md)

## Principles

1. **Spec = source of truth** — code expresses the spec; spec survives merges.
2. **Test-first (SDT)** — no production code without a failing test first.
3. **Traceability** — `AC-N.M` ↔ `TC-*` ↔ `T-NNN`; every test cites AC; every impl task cites IDs.
4. **Human-in-the-loop** — no phase advance without explicit sign-off.
5. **No ambiguity** — two interpretations = spec not ready.
6. **Short iterations** — prefer small features; **>25 ACs = BLOCK** (split feature).
7. **Explicit feedback loops** — test plan challenges spec; prod feedback updates spec first.
8. **Measurable methodology** — use `sdd-metrics` after completed features.
9. **Structured memory in repo** — durable state lives in `specs/` artifacts, not chat; load the minimum per phase (see [Context economy](#context-economy)).

## Phases (numeric `phase.current`)

| `current` | Name | Artifact | Skill |
|-----------|------|----------|-------|
| 0 | constitution | `constitution.md` (repo root) | `sdd-constitution` |
| 0.5 | discovery | `0-discovery.md` | `sdd-discovery` |
| 1 | specify | `1-spec.md` | `sdd-specify` |
| 1.5 | clarify | updates `1-spec.md` | `sdd-clarify` |
| 2 | plan | `2-plan.md` (+ optional `2-*`) | `sdd-plan` |
| 3 | test-plan | `3-test-plan.md` | `sdt-test-plan` |
| 4 | tasks | `4-tasks.md` | `sdd-tasks` |
| 5 | implement | code + tests | `sdd-implement` |
| 5.5 | verify | verify report (chat or appendix in `6-review.md`) | `sdd-verify` |
| 6 | review | `6-review.md` | `sdd-review` |
| 7 | feedback | spec/test diffs | `sdd-feedback` |

**Golden rule:** phase N+1 does not start until phase N is signed off.

**Clarify gate:** if `_ids.yaml` has unresolved `open_questions`, set `phase.current: 1.5` / `phase.name: clarify` and run `/sdd-clarify` before spec sign-off.

**Verify → review:** `/sdd-review` requires completed `/sdd-verify` (no separate `sign_offs.verify` in `_state.yaml`).

## Discovery gate (v2.2)

| Situation | `0-discovery.md` | Sign-off `discovery` |
|-----------|------------------|----------------------|
| **User-facing** (any `size_class` XS–M) | **Required** | Before spec sign-off |
| **M+** user-facing | Required | Before spec sign-off |
| Fix / refactor / migration sin UX | Skip | Journal: `discovery_skipped` + reason |
| Cálculo interno sin UI | Skip | Same |

Skip only with explicit user approval. See [PRODUCT-UX-FLOW.md](./PRODUCT-UX-FLOW.md).

### Greenfield vs feature discovery (v2.3)

| Context | Use |
|---------|-----|
| **New SaaS product idea** (no existing product/repo) | `/project-planning` → artifacts in `docs/plans/{slug}/` |
| **Feature inside existing product** | `/sdd-discovery` → `0-discovery.md` in `specs/{slug}/` |

When `docs/plans/{slug}/04-ux-experience.md` exists, `sdd-discovery` **imports** User Moments and UI Intent — refines for feature scope; journal `discovery_from_planning`.

### PRD import (v2.3)

`/sdd-specify --from-prd docs/plans/{slug}/06-prd.md` — maps `FR-N` to user stories and Given/When/Then AC tables. See [PROJECT-PLANNING.md](./PROJECT-PLANNING.md).

## Feature brief & context manifest (v2.2)

- **Brief:** [FEATURE-BRIEF.md](./FEATURE-BRIEF.md) — ≥6/8 campos obligatorios antes de discovery/specify; si no, agente usa **AskQuestion** (no rellena huecos).
- **Context manifest:** opcional `specs/<slug>/CONTEXT.md` (≤20 líneas, paths por fase). El agente lo lee en bootstrap además de `_state.yaml`.

## Clarify packs (phase 1.5, v2.2)

Además de `open_questions`, aplicar packs **una pregunta a la vez** cuando el brief o discovery dejen huecos:

| Pack | Cuándo | Ejemplos |
|------|--------|----------|
| **UX** | Pantallas, dashboard, copy | P0 fold, empty state, héroe por card |
| **Domain** | Reglas de negocio, finanzas, legal | “Hoy” timezone, redondeo, definición de liquidez |
| **Data** | Persistencia, schema | Migración, rollback localStorage/DB |
| **Security** | Inputs, auth, PII | Authz endpoints, datos en logs/tests |

## Constitution-driven tests (v2.2)

En fase 3, si el spec no tiene AC de seguridad pero el plan toca persistencia, APIs o formularios: añadir TC desde `constitution.md` (Security + Testing Policy). Documentar en matriz con nota `constitution-driven`.

## Modes

Set `feature.mode` in `_state.yaml`:

| | `solo` | `team` |
|---|--------|--------|
| Sign-offs | self checkboxes | distinct approvers |
| ADRs | optional if obvious | required with ≥2 options |
| Test plan | inline in tasks for XS/S | separate artifact + sign-off |
| Post-impl | quick checklist | full `6-review.md` |

## Workspace layout

```text
Branch:  feature/YYYYMMDD-feature-slug
Folder:  specs/YYYYMMDD-feature-slug/
```

```text
specs/
├── .active                    # single line: slug
└── YYYYMMDD-feature-slug/
    ├── _state.yaml            # hot state ≤50 lines
    ├── _ids.yaml              # AC / TC / task / ADR / OQ / assumptions
    ├── _journal.yaml          # append-only events (no `note` field)
    ├── 0-discovery.md         # required user-facing; optional solo fix/refactor
    ├── CONTEXT.md             # optional ≤20 lines — paths to read per phase
    ├── 1-spec.md
    ├── 2-plan.md
    ├── 2-contracts/           # optional
    ├── 2-data-model.md        # optional
    ├── 2-research.md          # optional
    ├── 3-test-plan.md
    ├── 3-scenarios.feature    # optional BDD
    ├── 4-tasks.md
    └── 6-review.md
```

Templates: `~/.agents/skills/sdd-common/templates/`

## Active feature discovery (first hit wins)

1. `specs/.active` file content (slug)
2. Git branch `feature/<slug>` → `specs/<slug>/`
3. Newest `specs/*/` by mtime (fallback only)

## Three state files

### `_state.yaml` (≤50 lines)

```yaml
feature:
  slug: "YYYYMMDD-feature-slug"
  name: "Human Name"
  branch: "feature/YYYYMMDD-feature-slug"
  created: "YYYY-MM-DD"
  mode: solo          # solo | team
  size_class: S       # XS | S | M | L

phase:
  current: 1
  name: specify
  blocked: false

sign_offs:
  constitution: { approved: false }
  discovery: { approved: false }   # required M+ user-facing; optional XS/S
  spec: { approved: false }
  plan: { approved: false }
  test_plan: { approved: false }
  tasks: { approved: false }
  review: { approved: false }

artifacts:
  constitution: constitution.md
  spec: specs/.../1-spec.md
  plan: null
  test_plan: null
  tasks: null
  review: null

progress:
  tasks_done: 0
  tasks_total: 0
  next_pending: null
  last_update: "ISO-8601"
  implement_session: null       # set on /sdd-implement; see Implement command interface

drift: []    # overwritten each sdd-check run (not append)
```

### `_ids.yaml`

- `ac[]` — `{ id, desc }`
- `tc[]` — `{ id, covers[], kind: unit|integration|e2e }`
- `tasks[]` — `{ id, status, type, size, layer?, risk?, covers[], deps[] }`
  - status: `pending | in_progress | done | retired`
  - layer: `cross | domain | app | infra` (mirror of 4-tasks.md header)
  - risk (impl only): `H | M | L`
- `adr[]`, `open_questions[]`, `assumptions[]`

Assumption entry:

```yaml
- id: "A-001"
  stated_in: plan
  text: "..."
  impact_if_wrong: H    # H | M | L
  verify_by: "..."
  status: unverified    # unverified | verified | violated
```

### `_journal.yaml`

Append-only `entries[]` with `at`, `event`, optional `phase`, `by`, `task`, `spec_score`, `count`. **No `note` field** — narrative belongs in commit messages.

Standard events: `feature_initialized`, `feature_size_classified`, `spec_generated`, `spec_regenerated`, `clarify_run`, `plan_generated`, `assumption_register_populated`, `test_plan_generated`, `tasks_generated`, `phase_signed_off`, `force_bypass`, `task_started`, `task_finished`, `task_paused`, `check_run`, `drift_fixed`, `verify_run`, `review_generated`, `feedback_applied`, `assumption_violated`, `constitution_amended`, `metrics_run`

## Feature size classification

| Class | ACs | Tasks | Action |
|-------|-----|-------|--------|
| XS | ≤3 | ≤5 | OK; may inline test plan in solo |
| S | 4–10 | 6–15 | Standard flow |
| M | 11–25 | 16–35 | Lazy read during implement |
| L | >25 | >35 | **BLOCK** — propose split; do not create folder |

## Spec completeness score (sign-off spec)

```
AC_measurability = measurable_ACs / total_ACs * 40
questions        = resolved_OQs / max(total_OQs, 1) * 25
story_complete   = complete_US / total_US * 20
sections         = (goals + metrics + out_of_scope) / 3 * 15
total = sum  [0-100]
```

- ≥85: proceed
- 70–84: WARN, confirm proceed
- <70: BLOCK unless `--force` with reason in journal (`force_bypass`)

Measurable: error codes, numeric deltas, visible UI — not "works well" / "handles correctly".

## ID formats

- AC: `AC-N.M` · US: `US-N` · EC: `EC-N`
- TC: `TC-U-NNN` | `TC-I-NNN` | `TC-E-NNN`
- Task: `T-NNN` (T-LAST = regression gate) · T-REG-* for feedback fixes
- ADR: `ADR-N` · OQ: `OQ-N` · Assumption: `A-NNN`

Retired IDs keep `status: retired` in `_ids.yaml`.

## Spec challenge (phase 3)

| Class | Action |
|-------|--------|
| **SPEC-CHALLENGE** | **Stop** — fix spec/clarify: Given assumes undeclared state; Then not observable; tech belongs in plan |
| **SPEC-GAP** | Propose new AC/EC (do not stop) |
| OK | Document "no challenges" in log |

## Risk scoring (impl tasks)

| Risk | Triggers |
|------|----------|
| H | external API, new lib, schema migration, auth, novel algorithm |
| M | complex business logic, multi-AC, new store, cross-layer refactor |
| L | direct UI, pure function, CRUD on existing store |

Order parallel impl tasks: H → M → L.

## Quality gates (summary)

| Phase | Gate |
|-------|------|
| constitution | Enforceable rules; coverage number; Forbidden non-empty |
| spec | Score ≥85; spec-lint PASS (`/sdd-check --strict`); no open OQs |
| plan | Every AC has component; ADRs ≥2 options; assumptions populated |
| test_plan | Matrix 100% AC; challenge log complete |
| tasks | Four standard phases; impl→test deps; T-LAST in Phase 4; no L tasks |
| implement | RED→GREEN→REFACTOR; lint; coverage delta ≥0 |
| verify | Each AC AUTO/MANUAL/DEFERRED; rollback checked |
| review | No RED; assumptions documented |
| feedback | Spec diff before code; violated A-NNN marked first |

## Context economy

**Goal:** keep agent bootstrap small; **repo artifacts = memory**, chat = ephemeral.

### Bootstrap (every command)

1. Resolve active slug ([discovery](#active-feature-discovery-first-hit-wins))
2. Read `_state.yaml` only (≤50 lines)
3. Load **one** phase artifact or task slice (table below)
4. Never treat chat history as requirements — if it is not in an approved artifact, it does not exist

### Per-phase load (minimum)

| Phase | Load | Skip unless needed |
|-------|------|-------------------|
| specify | brief, `constitution.md` (cache), existing `1-spec.md` | `2-plan.md`, `4-tasks.md`, broad repo scan |
| plan | `1-spec.md`, `_ids.yaml` (ac, oq) | full `3-test-plan.md`, `4-tasks.md` |
| test-plan | `1-spec.md`, `2-plan.md` (components/ADRs), `_ids.yaml` ac | `_journal.yaml`, unrelated specs |
| tasks | AC list from `_ids.yaml` or spec headers, test-plan matrix | full plan prose |
| implement | see [Implement lazy loading](#implement-lazy-loading) | full `1-spec.md`, full `3-test-plan.md` |
| verify | `1-spec.md` AC sections, `_ids.yaml`, test output | entire `2-plan.md` |
| review | artifact paths + targeted grep | whole codebase tree |

### Session handoff (new chat / compacted context)

1. `specs/.active` → `_state.yaml`
2. If `phase.current` is 5: `progress.next_pending` → grep `### T-NNN` in `4-tasks.md`
3. For unclear AC: grep `AC-N.M` in `1-spec.md` — not the full file
4. Do not paste prior-session chat summaries; update `_state.yaml` / `_journal.yaml` instead

### Writes that preserve memory

- After each phase: update `_state.yaml` (`phase`, `sign_offs`, `artifacts`, `progress`)
- Register IDs in `_ids.yaml` — short `desc` fields are the index for later greps
- `_journal.yaml`: events only (no narrative essays)
- Optional repo convention: `specs/<slug>/SESSION.md` (≤30 lines, pointers only — **not** a spec substitute)

### `/sdd-go` (XS/S)

Same economy rules. Between internal phases: write artifact → update `_state` / `_ids` → do **not** re-read entire prior artifacts; use `_ids.yaml` for IDs. Keep `2-plan.md` and `3-test-plan.md` lean for XS/S.

## Implement lazy loading

Per task, load only:

1. `_state.yaml`
2. `### T-NNN` block in `4-tasks.md`
3. TC rows in `3-test-plan.md` (grep TC IDs only — not the full file)
4. `constitution.md` (session cache OK)
5. Source files listed in the task DoD

Do **not** load `1-spec.md` unless the task AC is ambiguous; then grep the single `AC-N.M` block only.

## TDD (phase 5)

RED → GREEN → REFACTOR → GATES (lint, coverage delta ≥0)

Non-negotiable:

- Never production code without failing test first
- Never change test to pass — fix production code
- Never scope beyond current task
- Never auto-check DoD without evidence

### Implement command interface

| Command | Scope | Auto-continue |
|---------|-------|---------------|
| `/sdd-implement` | All pending (deps-respecting) | Yes |
| `/sdd-implement task T-001` | Single task | No |
| `/sdd-implement phase N` | Pending in `## Phase N` of `4-tasks.md` | Yes |
| `/sdd-implement --layer N` | Pending with layer order ≤ N | Yes |
| `/sdd-implement --resume` | Saved `implement_session` scope | Yes |
| `/sdd-implement --next` | One next pending task | No |

**Layer order:** cross(0) → domain(1) → app(2) → infra(3). `--layer 2` includes cross, domain, app.

**Session:** persist `progress.implement_session` on start/pause. `--resume` continues without re-prompt. Between auto-continued tasks: one-line progress only — never ask user to re-invoke.

**Pause:** M-size impl, drift, test failure. Then `/sdd-implement --resume`.

Phases in `4-tasks.md` use `## Phase N — <title>` headers (`sdd-tasks` generates them).

## Commands → skills

| Command | Skill |
|---------|-------|
| `/sdd-go` | `sdd-go` |
| `/sdd-start` | `sdd-start` |
| `/sdd-constitution` | `sdd-constitution` |
| `/sdd-specify` | `sdd-specify` |
| `/sdd-clarify` | `sdd-clarify` |
| `/sdd-plan` | `sdd-plan` |
| `/sdt-test-plan` | `sdt-test-plan` |
| `/sdd-tasks` | `sdd-tasks` |
| `/sdd-implement` | `sdd-implement` |
| `/sdd-verify` | `sdd-verify` |
| `/sdd-review` | `sdd-review` |
| `/sdd-check` | `sdd-check` |
| `/sdd-fix-drift` | `sdd-fix-drift` |
| `/sdd-feedback` | `sdd-feedback` |
| `/sdd-signoff` | `sdd-signoff` |
| `/sdd-metrics` | `sdd-metrics` |

Every command: read `_state.yaml` first; one artifact per phase; end with self-check + `Next:`; `--force` → journal `force_bypass`.

## Versioning specs

- Clarification: edit in place + journal
- Minor AC change: bump `## Spec version: vN+1`, re-sign affected phases
- Scope change: new folder `YYYYMMDD-feature-v2` with `<!-- replaces: slug-v1 -->`

Never silent edits to approved specs.

## Cross-phase contracts

Each phase consumes specific inputs and produces guaranteed outputs for the next phase. **Do not skip fields.**

| From → To | Required handoff |
|-----------|------------------|
| specify → plan | Every `AC-N.M` has Given/When/Then table; all AC in `_ids.yaml`; no open OQs |
| plan → test-plan | Components table `Covers` column lists AC IDs; assumptions in `_ids.yaml` |
| test-plan → tasks | Traceability matrix 100% AC; challenge log complete; TC IDs in `_ids.yaml` |
| tasks → implement | Every `impl` has `test` in deps; task block cites `Covers: AC-*, TC-*` |
| implement → verify | All tasks `done`; tests green; T-LAST passed |
| verify → review | Verify table with AUTO/MANUAL/DEFERRED per AC |

If handoff incomplete, **do not sign off** — fix upstream artifact first.

## Command syntax

Use **slash** form consistently: `/sdd-specify`, `/sdd-implement`, `/sdt-test-plan` (not dot notation).

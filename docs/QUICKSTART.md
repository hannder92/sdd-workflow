# SDD+SDT Quick Start

One-page cheat sheet. Canonical behavior: [docs/conventions.md](./conventions.md).

---

## Which command do I use?

| Situation | Command |
|-----------|---------|
| **New SaaS product idea** | `/project-planning "idea"` → Proceed? → `/sdd-start` |
| Quick idea validation | `/project-planning --quick "idea"` |
| New standard feature | `/sdd-start` → phased skills + sign-offs |
| XS/S quick bootstrap | `/sdd-fast` → `/sdd-signoff spec` → `/sdd-plan` |
| XS/S end-to-end (solo) | `/sdd-go` or `/sdd-go --auto-approve` |
| Resume coding | `/sdd-implement --resume` |

---

## Phase flow

```text
[Greenfield] /project-planning → Proceed? → Brief (FEATURE-BRIEF) → …
[Feature]    Brief → 0 Constitution → 0.5 Discovery (user-facing)
→ 1 Specify → 1.5 Clarify (OQs + packs) → 2 Plan → 3 Test Plan
→ 4 Tasks → 5 Implement → 5.5 Verify → 6 Review → 7 Feedback
```

**Rule:** no phase advance without sign-off. Chat is not memory — `specs/` artifacts are.

---

## `/sdd-implement` scopes

| Command | Behavior |
|---------|----------|
| `/sdd-implement` | All pending tasks; auto-continue |
| `/sdd-implement task T-001` | Single task |
| `/sdd-implement phase N` | Tasks in Phase N (1=Setup, 2=Tests, 3=Impl, 4=Regression) |
| `/sdd-implement --layer N` | Tasks with layer order ≤ N |
| `/sdd-implement --next` | One next pending task |
| `/sdd-implement --resume` | Continue saved session |

Layer order: cross(0) → domain(1) → app(2) → infra(3).

---

## AC format (anti-hallucination)

Every AC **must** use this table in `1-spec.md`:

```markdown
##### AC-1.1 — Short title

| Field | Value |
|-------|-------|
| **Given** | Precondition (observable state) |
| **When** | Single action |
| **Then** | Observable outcome (metric, status, visible UI) |
| **Negative** | What must NOT happen (optional) |
```

**Invalid Then:** "works well", "handles correctly", "is optimized".

Validate before spec sign-off: `/sdd-check --strict`

---

## Task phases (4-tasks.md)

```markdown
## Phase 1 — Setup
## Phase 2 — Tests      ← RED tests only
## Phase 3 — Implementation
## Phase 4 — Regression  ← T-LAST here
```

---

## Key files

| File | Purpose |
|------|---------|
| `specs/.active` | Active feature slug |
| `_state.yaml` | Hot state (≤50 lines) |
| `_ids.yaml` | AC / TC / task / ADR / OQ / assumption registry |
| `_journal.yaml` | Append-only event log |
| `constitution.md` | Immutable project rules |

---

## Before merge

1. `/sdd-implement` (all tasks done)
2. `/sdd-verify`
3. `/sdd-review`
4. `/sdd-signoff review`

---

## Templates

Copy from [templates/](./templates/) into `specs/<slug>/`.

*SDD+SDT v2.3 · [github.com/hannder92/sdd-workflow](https://github.com/hannder92/sdd-workflow)*

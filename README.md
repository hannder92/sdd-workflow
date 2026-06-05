# SDD + SDT Workflow

![SDD](https://img.shields.io/badge/SDD-Spec--Driven_Development-6366F1?style=flat)
![SDT](https://img.shields.io/badge/SDT-Test--First-22C55E?style=flat)
![AI](https://img.shields.io/badge/AI--Assisted-Cursor%20%7C%20Claude-F59E0B?style=flat)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

**Spec-Driven Development + Spec-Driven Testing** — an AI-first methodology for building production software with clean architecture, test-first delivery, and full traceability from spec to code.

Inspired by [github/spec-kit](https://github.com/github/spec-kit), extended with feedback loops, assumption registers, spec challenge, and context-efficient agent workflows.

---

## Why SDD+SDT?

Most AI-assisted development today is **vibe coding** — prompt, generate, hope it works. SDD+SDT inverts that:

| Vibe coding | SDD+SDT |
|-------------|---------|
| Chat is the source of truth | **Specs in the repo** are the source of truth |
| Tests written after code | **Tests written before code** (RED → GREEN → REFACTOR) |
| No traceability | `AC-N.M` ↔ `TC-*` ↔ `T-NNN` full traceability |
| AI invents missing requirements | **Human sign-off** at every phase gate |
| Context bloat (~18k tokens/task) | **Lazy loading** (~500 tokens/task) |

---

## The Flow

```text
[Greenfield] /project-planning → Proceed? → SDD flow below
[Feature]    0. Constitution → 0.5 Discovery → 1. Specify → 1.5 Clarify → 2. Plan → 3. Test Plan
             → 4. Tasks → 5. Implement → 5.5 Verify → 6. Review → 7. Feedback
     ↓ sign-off at each gate
```

**Golden rule:** no phase advances without explicit sign-off on the previous one.

### How SDD, SDT, TDD, and BDD relate

| Concept | Question it answers | Where |
|---------|---------------------|-------|
| **SDD** | Where does code come from? → the spec | Phases 0–7 |
| **SDT** | Where do tests come from? → the spec, before code | Phase 3 |
| **TDD** | When do I write the test? → first | Phase 5 |
| **BDD** | How do I describe behavior? → user language | Optional in Phase 3 |

---

## Quick Start

### 1. Copy templates into your project

```bash
mkdir -p specs/templates
cp templates/* specs/templates/
cp templates/constitution.md ./constitution.md
```

### 2. Start a feature

```bash
# Create workspace
mkdir -p specs/20260529-my-feature
cp templates/_state.yaml specs/20260529-my-feature/
cp templates/_ids.yaml specs/20260529-my-feature/
cp templates/_journal.yaml specs/20260529-my-feature/
echo "20260529-my-feature" > specs/.active
```

### 3. Follow the phases

1. Write `1-spec.md` — every AC uses Given/When/Then table (see [templates/1-spec.md](templates/1-spec.md))
2. Run `/sdd-check --strict` before spec sign-off
3. Write `2-plan.md` → `3-test-plan.md` → `4-tasks.md` (Phase 1–4 sections)
4. `/sdd-implement` (or `phase N` / `--next` / `--resume`)
5. `/sdd-verify` → `/sdd-review` → merge

See [docs/QUICKSTART.md](docs/QUICKSTART.md) for the one-page cheat sheet.

---

## Workspace Structure

```text
specs/
├── .active                          # pointer to active feature slug
└── YYYYMMDD-feature-slug/
    ├── _state.yaml                  # hot state (≤50 lines)
    ├── _ids.yaml                    # AC / TC / task / ADR / OQ / assumptions
    ├── _journal.yaml                # append-only event log
    ├── 0-discovery.md               # Product/UX discovery (user-facing)
    ├── CONTEXT.md                   # optional — paths to read per phase
    ├── 1-spec.md                    # Functional spec (WHAT)
    ├── 2-plan.md                    # Technical plan (HOW)
    ├── 3-test-plan.md               # Test strategy (SDT)
    ├── 4-tasks.md                   # Ordered task list
    └── 6-review.md                  # Post-implementation review
constitution.md                      # Immutable project rules (repo root)
```

---

## Key Concepts

### Spec Challenge (Phase 3)

Before writing a single test scenario, the test plan **challenges the spec**:

- **SPEC-CHALLENGE** — AC is vague, Given/Then not observable → stop and fix spec
- **SPEC-GAP** — edge case missing → propose new AC

This makes the test plan a **spec validator**, not just a test generator.

### Assumption Register (Phase 2)

Every plan captures implicit assumptions:

```yaml
- id: A-001
  text: "Payment API p95 < 500ms at peak load"
  impact_if_wrong: H
  verify_by: "Load test before release"
  status: unverified
```

Violated assumptions trigger spec-first feedback loops.

### Context Economy (Phase 5)

Instead of loading the entire spec (~18k tokens) per task, implement loads only:

1. `_state.yaml` (~30 lines)
2. The current `T-NNN` block from `4-tasks.md` (~30 lines)
3. Referenced TC entries from `3-test-plan.md` (grep only)

Result: **~500 tokens per task** instead of ~18,000.

### Feature Size Classification

| Class | ACs | Action |
|-------|-----|--------|
| XS | ≤3 | Can inline test plan |
| S | 4–10 | Standard flow |
| M | 11–25 | Lazy reading required |
| L | >25 | **BLOCK** — split feature |

---

## Real-World Example

This methodology is used in production on [personal-finance](https://github.com/hannder92/personal-finance) — a Vue 3 + TypeScript finance dashboard built entirely with SDD end-to-end, including constitution, specs, and Playwright E2E tests.

See [examples/README.md](examples/README.md) for more details.

---

## Documentation

| Document | Description |
|----------|-------------|
| **[docs/QUICKSTART.md](docs/QUICKSTART.md)** | **One-page cheat sheet — start here** |
| [docs/PROJECT-PLANNING.md](docs/PROJECT-PLANNING.md) | Greenfield SaaS planning before SDD (v2.3) |
| [docs/GUIDE.md](docs/GUIDE.md) | Full methodology guide (phases, gates, anti-patterns) |
| [docs/conventions.md](docs/conventions.md) | Canonical conventions (IDs, formats, state files) |
| [docs/FEATURE-BRIEF.md](docs/FEATURE-BRIEF.md) | Intake template before `/sdd-start` |
| [docs/PRODUCT-UX-FLOW.md](docs/PRODUCT-UX-FLOW.md) | Discovery, Product Challenge, review §G |
| [docs/commands.md](docs/commands.md) | Command reference for AI agent skills |
| [docs/SKILLS-INSTALL.md](docs/SKILLS-INSTALL.md) | Install agent skills locally |
| [templates/](templates/) | Copy-paste templates for all artifacts |

---

## AI Agent Integration

SDD+SDT works with AI coding agents (Claude, Cursor, Copilot). Use **slash notation** consistently.

### Entry points

| Situation | Command |
|-----------|---------|
| **New SaaS product idea** | `/project-planning "idea"` → validate → `/sdd-start` on Proceed |
| Quick idea validation | `/project-planning --quick "idea"` |
| Standard feature | `/sdd-start` → phased skills + sign-offs |
| XS/S quick bootstrap | `/sdd-fast` → `/sdd-signoff spec` → `/sdd-plan` |
| XS/S end-to-end (solo) | `/sdd-go` or `/sdd-go --auto-approve` |
| Resume implementation | `/sdd-implement --resume` |

### Project planning sub-skills (greenfield)

| Command | Domain |
|---------|--------|
| `/project-planning-product` | Business, validation, MVP, roadmap |
| `/project-planning-ux` | UX, UI, PRD |
| `/project-planning-engineering` | Architecture, API, DB, DevOps |
| `/project-planning-ai` | AI & agents |

Handoff: `/sdd-specify --from-prd docs/plans/{slug}/06-prd.md` — see [docs/PROJECT-PLANNING.md](docs/PROJECT-PLANNING.md).

### Phase commands

| Command | Phase | Output |
|---------|-------|--------|
| `/sdd-constitution` | 0 | `constitution.md` |
| `/sdd-discovery` | 0.5 | `0-discovery.md` |
| `/sdd-specify` | 1 | `1-spec.md` (Given/When/Then AC tables) |
| `/sdd-clarify` | 1.5 | Q&A → spec |
| `/sdd-plan` | 2 | `2-plan.md` |
| `/sdt-test-plan` | 3 | `3-test-plan.md` |
| `/sdd-tasks` | 4 | `4-tasks.md` (4 standard phases) |
| `/sdd-verify` | 5.5 | AC verification report |
| `/sdd-review` | 6 | `6-review.md` |
| `/sdd-check --strict` | any | Consistency + spec-lint |
| `/sdd-signoff <phase>` | any | Updates `_state.yaml` |

### `/sdd-implement` scopes

| Command | Behavior |
|---------|----------|
| `/sdd-implement` | All pending tasks; auto-continue |
| `/sdd-implement task T-001` | Single task |
| `/sdd-implement phase N` | Phase N (1=Setup, 2=Tests, 3=Impl, 4=Regression) |
| `/sdd-implement --layer N` | Tasks with layer order ≤ N |
| `/sdd-implement --next` | One next pending task |
| `/sdd-implement --resume` | Continue saved session |

Layer order: cross(0) → domain(1) → app(2) → infra(3).

Full reference: [docs/commands.md](docs/commands.md) · Cheat sheet: [docs/QUICKSTART.md](docs/QUICKSTART.md)

Agent skills live in `~/.agents/skills/`. This repo provides the **methodology, templates, and conventions**.

---

## Adoption Path

| Week | Focus |
|------|-------|
| 1–2 | Constitution + Specify + sign-off |
| 3–4 | Add Plan + Test Plan |
| Month 2 | Tasks + Implement with lazy loading |
| Month 3 | Verify + Metrics |
| Month 4+ | Refine constitution from metrics signals |

---

## Author

**Johann Medina** — Senior Software Engineer @ Mercado Libre  
Building production systems with AI-assisted Spec-Driven Development.

- [GitHub](https://github.com/hannder92)
- [LinkedIn](https://www.linkedin.com/in/medina-johann/)
- [personal-finance](https://github.com/hannder92/personal-finance) — SDD in action

---

## License

MIT — see [LICENSE](LICENSE).

Based on [github/spec-kit](https://github.com/github/spec-kit) · SDD+SDT v2.3 · 2026

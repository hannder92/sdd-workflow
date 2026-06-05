# Project Planning (Greenfield)

> SDD+SDT v2.3 — pre-SDD layer for **new SaaS product ideas**  
> Skills live in `~/.agents/skills/project-planning*/` (not in this repo)

Use **`/project-planning`** before `/sdd-start` when the idea is a **new product**, not a feature inside an existing codebase.

---

## When to use

| Situation | Command |
|-----------|---------|
| New SaaS idea — full analysis | `/project-planning "idea"` |
| Quick validation only (business) | `/project-planning --quick "idea"` |
| Single domain slice | `/project-planning-product` · `-ux` · `-engineering` · `-ai` |
| Resume interrupted pack | `/project-planning --continue` |

**Do not use** for features inside an existing product → use `/sdd-discovery` + `/sdd-specify` instead.

---

## Sub-skills (domain agents)

| Sub-skill | Phases | Output dir |
|-----------|--------|------------|
| `project-planning-product` | 0–3, 7–8, 16–18, 17, verdict | `docs/plans/{slug}/` |
| `project-planning-ux` | 4–6 (UX, UI, PRD) | same |
| `project-planning-engineering` | 9–14 (arch → DevOps) | same |
| `project-planning-ai` | 15 (AI & agents) | same |

Orchestrator sequence (full pack):

```text
product (0–3) → gate Kill/Pivot
     ↓
ux (4–6) → product (7–8)
     ↓
engineering (9–14) + ai (15)   ← --parallel OK after phase 8
     ↓
product (16–18 + 99-verdict)
```

---

## Output structure

```text
docs/plans/{slug}/
├── README.md
├── _state.yaml
├── assumption-register.md
├── 00-red-team.md … 18-execution-plan.md
└── 99-verdict.md          # Proceed | Pivot | Kill
```

---

## Handoff to SDD

Only proceed to SDD when verdict is **Proceed** or **Pivot** (with refined idea).

| Planning artifact | SDD usage |
|-------------------|-----------|
| `06-prd.md` | `/sdd-specify --from-prd docs/plans/{slug}/06-prd.md` |
| `04-ux-experience.md`, `05-ui.md` | Seed `0-discovery.md` for first feature |
| `08-mvp.md` v1 | Brief for `/sdd-start "{slug}: {MVP v1 one-liner}"` |
| `09-architecture.md` … `14-devops.md` | Inform `2-plan.md` (do not copy wholesale) |
| `15-ai-agents.md` | AI ACs in spec + plan |

---

## Discovery: greenfield vs feature

| Context | Tool |
|---------|------|
| New product (no repo yet) | `/project-planning` phases 1, 4–5 |
| Feature in existing product | `/sdd-discovery` → `0-discovery.md` |

If a planning pack exists, `/sdd-discovery` **imports** User Moments and UI Intent from `04-ux-experience.md` — refines for feature scope; does not restart from zero.

---

## Critical stance

Project planning is **skeptical by design**:

- Confidence tags: `High` | `Medium` | `Low` | `Unknown`
- Assumption register with IDs `A-NNN`
- Explicit **Kill** recommendation when viability + desirability ≤ 2/5 (Phase 0 gate)
- AI-first lens: flag `[AI-GIMMICK-RISK]` when AI adds no real value

---

## Install skills

Project-planning skills are installed separately under `~/.agents/skills/`:

```text
project-planning/
project-planning-product/
project-planning-ux/
project-planning-engineering/
project-planning-ai/
```

Cursor commands: `~/.cursor/commands/project-planning*.md`

See [SKILLS-INSTALL.md](./SKILLS-INSTALL.md).

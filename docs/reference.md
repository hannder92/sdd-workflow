# SDD+SDT v2 — Reference (User Guide Extract)

> For agent behavior, [conventions.md](./conventions.md) wins. This file holds adoption, anti-patterns, and team ops detail.

## Document hierarchy

| Layer | Location | Audience | Authority |
|-------|----------|----------|-----------|
| User guide | Notion / team wiki | Humans | Concepts, when to use |
| Canonical | `sdd-common/conventions.md` | Skills | Formats, IDs, gates |
| Implementation | `sdd-*/SKILL.md` | Agent | Steps, self-checks |

## Methodology map

| Concept | Question | Phase |
|---------|----------|-------|
| SDD | Where does code come from? | 0–7 |
| SDT | Where do tests come from? | 3 |
| TDD | Test before code? | 5 |
| BDD | User-language behavior? | Optional in 3 (`3-scenarios.feature`) |

## Flow cycles (not linear)

```text
Constitution → Spec → Clarify → Plan → Test Plan → Tasks → Impl → Verify → Review
     ▲              ◄── spec challenge (invalidates vague ACs)
     │                    ◄── drift fix during impl
     │                         ◄── feedback post-prod (spec diff first)
     └────────────────────────── metrics → constitution amendment
```

## Time budget (orientative)

| Phase | Solo | Team |
|-------|------|------|
| Constitution | 30 min | 1–2 h |
| Specify | 1–2 h | 2–4 h |
| Clarify | 15–30 min | 30–60 min |
| Plan | 1–2 h | 2–4 h |
| Test plan | 45 min | 1.5–2.5 h |
| Tasks | 15–30 min | 30–60 min |
| Verify | 15–30 min | 30–60 min |
| Review | 15 min | 30 min |

## Sign-off matrix

| Phase | Solo | Team |
|-------|------|------|
| Constitution | Author | Tech lead + architect (PR) |
| Spec | Author (score ≥85) | PO + tech lead |
| Plan | Author + assumptions | Tech lead (+ architect) |
| Test plan | Author + challenge passed | QA + tech lead |
| Tasks | Author | Team |
| Implement | Self-review on PR | Code review |
| Verify | Author per AC | Author + reviewer spot-check |
| Review | Author | Author + reviewer + PO/QA |
| Feedback | Author | PO + tech lead |

## Anti-patterns

| Anti-pattern | Fix |
|--------------|-----|
| Vibe specs | Score ≥85 + Spec Challenge |
| Tech leak in spec | Ban frameworks in `1-spec.md` |
| Tests after code | impl requires test in deps |
| Plan without ADRs | ≥2 options per non-trivial choice |
| Tasks size L | Split; L is build error |
| Spec abandoned | Feedback: spec diff before code |
| Mock everything | Justify each mock; prefer real |
| Skip verify | `/sdd-verify` before `/sdd-review` |
| `_state.yaml` >50 lines | Move IDs/journal to split files |
| Implicit assumptions | Register in plan; check in implement |
| Feature class L | `sdd-start` blocks and proposes split |
| Constitution never updated | `--update` amendment protocol |
| Chat as memory | Requirements drift; tokens wasted | Write decisions to artifacts; bootstrap from `_state.yaml` |
| Reload full spec every task | ~18k tokens per implement step | Lazy load: `_state` + `T-NNN` + TC grep ([conventions](./conventions.md#context-economy)) |
| Load `_journal.yaml` during implement | History bloat | Journal only for review, feedback, metrics |
| `/sdd-go` on M/L scope | Context overflow | `/sdd-start` + split; phased commands |

## `/sdd-go` (XS/S shortcut)

End-to-end solo delivery for **XS/S** only: start → spec → plan → test plan → tasks → implement → verify → review.

| Flag | Behavior |
|------|----------|
| (none) | Pause at each sign-off boundary |
| `--auto-approve` | Record sign-offs in `_state.yaml` as you go; still stop if scope grows or spec is ambiguous |

**When to use:** ≤7–10 ACs, clear scope. **When not:** class M/L, team mode, or >25 ACs → `/sdd-start` + phased skills.

Skill: `~/.agents/skills/sdd-go/SKILL.md`

## Context economy (summary)

- **Memory** = `specs/<slug>/` + `_state.yaml` / `_ids.yaml`, not the conversation.
- **Target:** ~500 tokens bootstrap per implement task vs loading all artifacts.
- **Handoff:** `specs/.active` + `progress.next_pending` in a new session.

Full rules: [conventions.md § Context economy](./conventions.md#context-economy).

## Progressive adoption

1. Weeks 1–2: Constitution + Specify + signoff only
2. Weeks 3–4: Plan + Test Plan
3. Month 2: Tasks + Implement (lazy load)
4. Month 3: Verify + Metrics
5. Month 4+: Constitution amendments from metrics signals

## CI / team checklist

- [ ] `constitution.md` with `## Version: v1`
- [ ] Templates in repo or symlink to `sdd-common/templates/`
- [ ] Coverage gate per constitution
- [ ] Optional: ID linter for AC/TC/T/A traceability
- [ ] Block merge without `6-review.md` sign-off
- [ ] Block merge if `A-NNN` violated without T-REG
- [ ] Postmortem includes spec/test-plan diff
- [ ] `/sdd.metrics` on retro agenda

## Spec versioning actions

| Change | Action |
|--------|--------|
| Clarification (no behavior change) | Edit in place + journal |
| Minor AC change | Bump `Spec version: vN+1`, re-sign affected |
| Scope / new US | New folder `YYYYMMDD-feature-v2`, `<!-- replaces: v1 -->` |

Never silent edits to approved specs.

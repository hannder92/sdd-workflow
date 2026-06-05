# Changelog

## v2.3 — 2026-06-04

### Added

- **Project Planning** — greenfield SaaS layer before SDD (`/project-planning`)
- Domain sub-skills: `project-planning-product`, `-ux`, `-engineering`, `-ai`
- `docs/PROJECT-PLANNING.md` — handoff guide planning → SDD
- `/sdd-specify --from-prd` — import functional PRD from `06-prd.md`

### Changed

- Entry points: greenfield ideas → `/project-planning` before `/sdd-start`
- `sdd-discovery`: distinguishes greenfield vs per-feature discovery; import from planning pack
- `SKILLS-INSTALL.md`: documents project-planning skill family

### Docs

- Notion guía: sección v2.3 (project-planning + handoff)
- README, QUICKSTART, commands.md updated

## v2.2 — 2026-06-04

### Added

- Phase **0.5 Discovery** in canonical flow (user-facing features, all sizes)
- `templates/0-discovery.md`, `CONTEXT.md` in workspace layout
- `docs/FEATURE-BRIEF.md` — intake gate (≥6/8 fields before specify)
- `docs/PRODUCT-UX-FLOW.md` — Product Challenge Log, review §G
- `docs/SKILLS-INSTALL.md` — local agent skills setup
- Clarify **packs**: UX, Domain, Data, Security
- Plan template: **Moment → component**, **Reuse**, **Security & privacy**
- Constitution-driven TCs when spec omits security but plan touches data/API/forms

### Changed

- `sign_offs.discovery` in `_state.yaml` template
- `3-test-plan.md` includes Product Challenge Log (synced from skills)
- `6-review.md` includes section G (Product & UX)

### Docs

- Notion guía: sección v2.2 (actualizada en paralelo)
- README flow diagram includes Discovery

## v2.1 — 2026-05-29

- AC Given/When/Then tables mandatory
- `/sdd-check --strict`, four task phases, `/sdd-implement` scopes

## v2.0 — 2026-05-20

- Initial public release (spec-kit × SDD+SDT)

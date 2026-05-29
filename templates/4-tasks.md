# Tasks: <Feature Name>

> [Spec](./1-spec.md) · [Plan](./2-plan.md) · [Tests](./3-test-plan.md)

## Legend

- Type: `setup` | `test` | `impl` | `refactor` | `docs`
- Layer: `domain` | `app` | `infra` | `cross`
- Size: S (<2h) | M (<1d) | L (FORBIDDEN)
- Risk (impl only): H | M | L

## Standard phases (required)

Use exactly these four sections. `/sdd-implement phase N` targets tasks within each section.

| Phase | Title | Contains |
|-------|-------|----------|
| 1 | Setup | Scaffolding, config, empty test files |
| 2 | Tests | RED tests for all ACs (no impl yet) |
| 3 | Implementation | GREEN + REFACTOR per AC group |
| 4 | Regression | T-LAST gate + docs if needed |

## Phase 1 — Setup

### T-001 — Setup scaffolding

- Type: setup · Layer: cross · Deps: — · Size: S
- DoD:
  - [ ] Folder structure created
  - [ ] Empty test files in place

## Phase 2 — Tests

### T-002 — Test: AC-1.1 happy path

- Type: test · Layer: app · Deps: T-001 · Size: S
- Covers: AC-1.1, TC-U-001
- DoD:
  - [ ] Test written and fails with clear message (RED)

## Phase 3 — Implementation

### T-003 — Impl: AC-1.1

- Type: impl · Layer: app · Deps: T-002 · Size: S · Risk: M
- Covers: AC-1.1, TC-U-001
- DoD:
  - [ ] Minimal code; test green; lint pass

## Phase 4 — Regression

### T-LAST — Regression + coverage

- Type: test · Layer: cross · Deps: all impl · Size: S
- DoD:
  - [ ] Full suite green
  - [ ] Coverage delta ≥ 0

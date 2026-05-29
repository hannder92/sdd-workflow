# Tasks: <Feature Name>

> [Spec](./1-spec.md) · [Plan](./2-plan.md) · [Tests](./3-test-plan.md)

## Legend

- Type: `setup` | `test` | `impl` | `refactor` | `docs`
- Layer: `domain` | `app` | `infra` | `cross`
- Size: S (<2h) | M (<1d) | L (FORBIDDEN)
- Risk (impl only): H | M | L

## Tasks

## Phase 1 — <title>

### T-001 — Setup scaffolding

- Type: setup · Layer: cross · Deps: — · Size: S
- DoD:
  - [ ] Structure created

### T-LAST — Regression + coverage

- Type: test · Deps: all impl · Size: S
- DoD:
  - [ ] Full suite green
  - [ ] Coverage delta ≥ 0

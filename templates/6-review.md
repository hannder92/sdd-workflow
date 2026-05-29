# Post-Implementation Review: <Feature Name>

> Spec: [1-spec.md](./1-spec.md) · Plan: [2-plan.md](./2-plan.md) · Mode: solo | team

Tag each checklist item: **GREEN** | **YELLOW** | **RED** (RED blocks merge).

## Verify summary

| AC | Status | Evidence |
|----|--------|----------|
| AC-1.1 | AUTO-VERIFIED | |

Rollback: ✅ / ❌ · Assumptions: _ verified, _ unverified

## A. Code & Tests

| Item | Tag | Notes |
|------|-----|-------|
| Coverage ≥ constitution | | |
| Linter clean | | |
| No orphan TODO/FIXME | | |
| No skipped tests without issue | | |

## B. Sync (spec ↔ code)

| Item | Tag | Notes |
|------|-----|-------|
| 1-spec.md accurate | | |
| 2-plan.md accurate | | |
| Traceability matrix complete | | |
| 4-tasks.md all done + DoD | | |
| Drift → retro ADR if needed | | |

## C. Operations / Security / Performance

| Item | Tag | Notes |
|------|-----|-------|
| SAST + secrets clean | | |
| Authz on new endpoints | | |
| Performance baseline (if critical path) | | |
| Feature flag + rollback | | |

## D. Assumptions

| Item | Tag | Notes |
|------|-----|-------|
| Unverified A-NNN documented | | |
| No violated without T-REG | | |

## E. Handover

| Item | Tag | Notes |
|------|-----|-------|
| Docs / CHANGELOG | | |
| PR links spec + rollout | | |

## F. Retro

- Better than expected:
- Would do differently:
- Tech debt:

## Verdict

- [ ] GREEN — merge ready
- [ ] YELLOW — merge with noted risks
- [ ] RED — block merge

## Sign-off

- [ ] Author — date
- [ ] Reviewer — date  <!-- team mode -->

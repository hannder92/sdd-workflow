# Technical Plan: <Feature Name>

> Spec: [1-spec.md](./1-spec.md) · Mode: solo

## Architecture

```text
<diagram>
```

### Components

| Component | Responsibility | Layer | Covers |
|-----------|----------------|-------|--------|
| | | domain/app/infra | AC- |

### Moment → component map (user-facing)

| User Moment | UI block | Covers |
|-------------|----------|--------|
| UM-1 | | AC- |

## Existing assets & reuse

| Existing module / store / util | Reuse / extend / replace | Notes |
|-------------------------------|--------------------------|-------|
| | | |

## Security & privacy

| Surface | Threat / concern | Mitigation | TC ref |
|---------|------------------|------------|--------|
| Inputs | Injection, XSS | Validation, encoding | |
| Persistence | Data loss on migration | Schema version + rollback steps | |
| Logs / tests | PII leakage | Fixtures anonymized | |

## Data Model

## Contracts

## ADRs

### ADR-1: <Decision>

- **Context**:
- **Options**:
  1. Option A — pros / cons
  2. Option B — pros / cons
- **Decision**:
- **Consequences**:
- **Covers**: AC-

## Assumption Register

| ID | Assumption | Impact if wrong | Verify by | Status |
|----|------------|-----------------|-----------|--------|
| A-001 | | H/M/L | | unverified |

## Dependencies

## Rollout / Rollback

- Feature flag: <name> (default: off)
- Rollback: <executable steps for someone who did not write the code>

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|

## Sign-off

- [ ] Author — date

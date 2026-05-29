# Project Constitution

## Version: v1

## Amendment History

- v1 (YYYY-MM-DD): Initial constitution — by <Author>

## Stack

- Language:
- Runtime:
- Framework:
- Testing:

## Architecture

- Pattern:
- Dependency rule: inward only (domain ← application ← infrastructure)

## Testing Policy (SDT)

- Pyramid: 70% unit / 20% integration / 10% e2e
- Coverage minimum: 80%
- Test-first: MUST (no impl without prior RED test)
- Mocking: justify every mock; prefer real components

## Code Style

- Linter:
- Errors: typed; never swallowed silently

## Security

- No hardcoded secrets (env vars)
- Input validation at all boundaries

## Forbidden

- <!-- e.g. any, global mutable state, console.log in prod -->

## Sign-off

- [ ] Tech lead / Author: — date

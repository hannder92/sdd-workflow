# Spec: <Feature Name>

## Spec version: v1
## Mode: solo | team

## Problem

<!-- 2–3 sentences: WHO has the problem, WHAT hurts, WHY it matters. No technology. -->

## Goals / Non-Goals

- **Goal 1:** <measurable outcome>
- **Non-goal:** <explicit exclusion — prevents scope creep>

## Personas

- **<Persona>:** <context + motivation in one line>

## User Moments

> From [0-discovery.md](./0-discovery.md). Every user story references at least one `UM-N`.

| ID | When | Question | Horizon | P0 visible |
|----|------|----------|---------|------------|
| UM-1 | | | today \| week \| month \| year | |

## UI Intent

> What the user sees — observable in review, no framework names.

| Priority | Content | Hierarchy (label → hero → detail) |
|----------|---------|-------------------------------------|
| P0 | | |
| P1 | | |

**Emotional target:** relief \| clarity \| urgency \| confidence

**Recommended layout:** <!-- Option A/B from discovery + one-line rationale -->

## Feedback Loops

| Loop | States | Closed by |
|------|--------|-----------|
| | | |

## Decision Surfaces

> Omit section if feature is read-only input with no comparison.

| Decision | Scenarios | Benefit visible to user |
|----------|-----------|-------------------------|
| | | |

## User Stories

### US-1: <Title>

**Ref:** UM-1  
**As a** <persona>, **I want** <action>, **So that** <benefit>.

#### Acceptance Criteria

<!-- REQUIRED AC schema — every AC MUST follow this block. No free-form bullets. -->

##### AC-1.1 — <short title>

| Field | Value |
|-------|-------|
| **Given** | <precondition the system/user state before action — must be observable or definable> |
| **When** | <single user or system action> |
| **Then** | <externally observable outcome — numeric, status code, visible UI state, or error message> |
| **Negative** | <optional: what must NOT happen> |

<!-- Repeat AC-1.2, AC-1.3 under same US. New US → AC-2.1 -->

## Edge Cases

- **EC-1:** <condition> → <expected behavior per AC style>

## Success Metrics

- <quantifiable: error rate, latency, conversion, score threshold>

## Out of Scope

- <explicit exclusion>

## Open Questions

- [ ] **OQ-1:** <unresolved decision>

## Clarifications

<!-- Populated by /sdd-clarify. Format: OQ-N → decision -->

## Sign-off

- [ ] Author — date
- [ ] Tech lead — date  <!-- omit in solo mode -->

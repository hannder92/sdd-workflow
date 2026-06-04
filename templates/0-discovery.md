# Discovery: <Feature Name>

> Feature: `<slug>` · Date: `YYYY-MM-DD`  
> Prerequisite for `size_class` **M+** · Recommended for all user-facing features  
> Benchmark corpus: `finanzas ej/` · [Black Control](https://blackwebdigital.com/Lab/Control/)

## 1. Moment & question

| Field | Value |
|-------|-------|
| **When** | <!-- e.g. 8am before work, end of month, before a purchase --> |
| **Horizon** | `today` \| `week` \| `month` \| `year` |
| **Trigger** | <!-- what event makes the user open this? --> |
| **Question (1 sentence)** | <!-- human language, not entity names --> |
| **Feature type** | `habit` \| `decision` \| `overview` \| `input` \| `read-only` |

## 2. What the user must see (UI intent)

Answer before writing ACs — this drives layout, not stores.

| Priority | User sees | User must NOT see first |
|----------|-----------|-------------------------|
| **P0** (above fold mobile) | | |
| **P1** (same screen, scroll) | | |
| **P2** (secondary / drill-down) | | |

### Emotional target

- [ ] Relief (nothing due / covered)
- [ ] Clarity (one number answers the question)
- [ ] Urgency (shortfall visible with amount)
- [ ] Confidence (comparison shows benefit of action)

## 3. Benchmark teardown

| Reference | Pattern | Adopt / Adapt / Reject | Why |
|-----------|---------|------------------------|-----|
| Black Control — Mi Día | | | |
| Our app — current | | | |
| <!-- other --> | | | |

## 4. Feedback loop

```text
<!-- e.g. pending → available → covered / shortfall -->
State A → State B → User action (optional)
```

| State | Visible signal | Color / copy intent |
|-------|----------------|---------------------|
| | | |

## 5. AI proposals (mandatory — pick one)

> Agent **MUST** propose ≥2 options and recommend one. User confirms or overrides in Clarifications.

### Option A — <name>

- **Layout:** <!-- card order, hero metric -->
- **Pros:**
- **Cons:**
- **Best when:**

### Option B — <name>

- **Layout:**
- **Pros:**
- **Cons:**
- **Best when:**

### ✅ Recommendation

**Option _** because …

**Rejected for now:** …

## 6. Feature-type questionnaire

Check the type from §1 and answer the matching block.

### If `habit` (daily return)

- ¿Por qué abriría esto mañana?
- ¿Cuál es el micro-logro visible (%, badge, streak)?
- Empty state: ¿alivio o invitación a configurar?

### If `decision` (compare before acting)

- ¿Qué escenarios A vs B?
- ¿Beneficio en lenguaje humano (tiempo / dinero)?
- ¿Cuál es el CTA después de comparar?

### If `overview` (month/year)

- ¿Proyectado vs real vs pendiente?
- ¿Qué acción desbloquea si el estado es malo?

### If `input` (CRUD)

- ¿Toggle para activar sección (solo lo relevante)?
- ¿Placeholder que enseña qué poner?
- ¿Confirmación antes de destructivo?

## 7. Anti-patterns & scope guard

| Risk | Mitigation |
|------|------------|
| Another metric without action | |
| Duplicates dashboard without new loop | |
| Spreadsheet density on mobile | |

## 8. Open questions → spec

- [ ] **OQ-1:** …
- [ ] **OQ-2:** …

## Sign-off

- [ ] Author — date
- [ ] Recommendation confirmed — date

## Next

`/sdd-specify` using User Moments from this doc → `1-spec.md`

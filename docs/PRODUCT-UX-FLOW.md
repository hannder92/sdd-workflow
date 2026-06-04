# Product & UX Flow — guía para SDD

Integra descubrimiento de producto en el flujo SDD sin perder trazabilidad ni tests. Copia o adapta este archivo en cada repo (`docs/PRODUCT-UX-FLOW.md`) y enlázalo desde `CONTEXT.md` del feature.

## Problema que resuelve

El SDD clásico produce specs **correctas en lógica** pero a menudo **planas en experiencia**: muchas métricas del mismo peso, poco “qué hago hoy”, pocas comparaciones que inviten a actuar.

## Flujo ampliado

```text
FEATURE-BRIEF.md (o chat equivalente)
  ↓
0-discovery.md     ← momentos, benchmark, 2 propuestas UI, recomendación
  ↓ sign-off discovery
1-spec.md          ← User Moments, UI Intent, ACs observables de copy/layout
  ↓
1.5 clarify        ← packs UX / Domain / Data / Security (si aplica)
  ↓
2-plan.md          ← moment → component map + reuse + security/privacy
  ↓
3-test-plan.md     ← Spec Challenge + Product Challenge Log
  ↓
4-tasks.md         ← DoD: copy de beneficio + empty states
  ↓
Implement (TDD)
  ↓
6-review.md        ← sección G: Product & UX feel
```

## Preguntas por tipo de feature

| Tipo | Preguntas clave | La IA debe proponer |
|------|-----------------|---------------------|
| **Habit** | ¿Por qué abrir mañana? ¿Micro-logro visible? | Card de progreso, empty state aliviado |
| **Decision** | ¿Escenario A vs B? ¿Beneficio en palabras? | Comparación lado a lado + badge de ahorro |
| **Overview** | ¿Proyectado vs pagado vs pendiente? | Tres totales con color semántico |
| **Input** | ¿Placeholder educativo? ¿Secciones activables? | Bloques colapsables, ejemplos en copy |

## ACs observables de UI (cuando aplique)

- P0 visible en 390×844 sin scroll
- Badge de estado con copy i18n concreto (clave o texto literal en Then)
- Un héroe por card; secundarios más pequeños
- Empty state con tono (no solo “Sin datos”)
- Línea de contexto bajo métrica no obvia
- Comparaciones con beneficio humano

## Product Challenge Log (en `3-test-plan.md`)

| ID | Pregunta |
|----|----------|
| PC-1 | ¿Acción clara en 30 s sin tutorial? |
| PC-2 | ¿Retorno diario (habit)? |
| PC-3 | ¿Beneficio visible (decision)? |
| PC-4 | ¿Empty state con tono? |
| PC-5 | ¿Evita duplicar UI sin loop nuevo? |

## Review — sección G

Ver plantilla `templates/6-review.md`. **RED** en P0 visibility o beneficio de decisión ausente = bloqueador de merge.

## Referencia en producción

[personal-finance](https://github.com/hannder92/personal-finance) — piloto `specs/20260530-mi-dia-cobertura/`.

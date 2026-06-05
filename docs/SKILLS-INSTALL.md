# Instalar skills SDD+SDT en Cursor / Claude

Los **skills** (comportamiento del agente por fase) viven en `~/.agents/skills/`. Este repo publica **convenciones, plantillas y guías**.

## Opción A — Sincronizar desde este repo (manual)

```bash
# Convenciones y plantillas en un proyecto
mkdir -p specs/templates docs
cp templates/* specs/templates/
cp docs/FEATURE-BRIEF.md docs/PRODUCT-UX-FLOW.md docs/ 2>/dev/null || true
```

Copia las skills desde tu backup o clona el paquete de skills que mantengas junto a este repo.

## Opción B — Estructura esperada en `~/.agents/skills/`

```text
~/.agents/skills/
├── project-planning/              # greenfield orchestrator (v2.3)
├── project-planning-product/
├── project-planning-ux/
├── project-planning-engineering/
├── project-planning-ai/
├── sdd-workflow/SKILL.md          # orquestador SDD
├── sdd-common/
│   ├── conventions.md         # canónico (sincronizar con docs/conventions.md)
│   ├── reference.md
│   ├── QUICKSTART.md
│   └── templates/
├── sdd-discovery/
├── sdd-specify/
├── sdd-clarify/
├── sdd-plan/
├── sdt-test-plan/
├── sdd-tasks/
├── sdd-implement/
├── sdd-verify/
├── sdd-review/
├── sdd-start/
├── sdd-go/
├── sdd-fast/
├── sdd-check/
├── sdd-signoff/
├── sdd-fix-drift/
├── sdd-feedback/
├── sdd-metrics/
└── sdd-constitution/
```

Cursor commands: `~/.cursor/commands/project-planning*.md` and `sdd-*.md`.

Tras actualizar `hannder92/sdd-workflow` en GitHub:

```bash
# Ejemplo: alinear conventions locales con el repo público
curl -sL https://raw.githubusercontent.com/hannder92/sdd-workflow/master/docs/conventions.md \
  -o ~/.agents/skills/sdd-common/conventions.md
# Sincronizar plantillas:
# cp -r /path/to/sdd-workflow/templates/* ~/.agents/skills/sdd-common/templates/
```

## Comandos en Cursor

Usa **slash notation** en el chat: `/project-planning`, `/sdd-start`, `/sdd-discovery`, `/sdd-specify`, …

Guía greenfield: [docs/PROJECT-PLANNING.md](./PROJECT-PLANNING.md)

Reglas de proyecto (opcional): `.cursor/rules/sdd-project.mdc` con enlace a `docs/PRODUCT-UX-FLOW.md` y `specs/.active`.

## Versión

Alinea `docs/conventions.md` (repo) con `sdd-common/conventions.md` (skills). Versión actual: **v2.3**.

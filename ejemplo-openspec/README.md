# Ejemplo OpenSpec

Proyecto de práctica para aprender el flujo de OpenSpec (spec-driven development).

- `openspec/specs/`: comportamiento vigente (vacío hasta archivar el primer cambio)
- `openspec/changes/agregar-consulta-feriados/`: primer cambio en vuelo (proposal, specs delta, design, tasks)
- `.agents/skills/` y `.claude/skills/`: skills que genera `openspec init` para Claude Code

Comandos útiles (desde esta carpeta): `openspec list`, `openspec validate <cambio> --strict`, `openspec archive <cambio>`.

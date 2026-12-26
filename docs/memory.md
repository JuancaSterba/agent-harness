# Memoria de trabajo

Máximo unas 50 líneas. Resumí lo viejo en lugar de acumular.

## Estado actual
- Flujo SDD configurado. Última spec completada: `specs/001-quitar-soporte-cursor/` (quitar soporte de Cursor), mergeada a `develop` por squash (`a1c1bc3`).

## Decisiones técnicas clave
- [2026-12-26] Adopción de SDD, contexto en `docs/` y PR obligatorio hacia `develop`.
- [2026-12-26] Spec 001: se discontinuó el módulo de Cursor en la fuente de la skill (`skills/groundwork/`) y en los artefactos de este repo (README, AGENTS.md, SKILL.md). No se desinstala Cursor en repos de terceros que ya lo tengan instalado por una versión anterior de `groundwork`: eso queda fuera de alcance de la spec.

## Aprendizajes y errores a evitar
- [2026-12-26] Durante la spec 001, los encargos de `/sdd-implement` por tarea no pidieron explícitamente el commit `feat: cumple RF-x` al cerrar un requisito, aunque la constitución y `sdd-implement.md` sí lo piden (commits en 2 niveles). Se resolvió dejando que el commit de squash del PR llevara ese prefijo (`feat: cumple RF-1 a RF-7 — quita soporte de Cursor`), sin reescribir la rama de feature. A futuro, quien delegue cada tarea debe recordar explícitamente ese segundo commit cuando una tarea cierre un requisito.

## Próximos pasos
- Ninguno puntual todavía; la próxima spec la define el usuario.

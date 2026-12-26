# Memoria de trabajo

Máximo unas 50 líneas. Resumí lo viejo en lugar de acumular.

## Estado actual
- Flujo SDD configurado. Última spec completada: `specs/002-mejoras-proceso-coordinador/` (6 correcciones de proceso al coordinador), mergeada a `develop` por squash (`aaf3171`).

## Decisiones técnicas clave
- [2026-12-26] Adopción de SDD, contexto en `docs/` y PR obligatorio hacia `develop`.
- [2026-12-26] Spec 001: se discontinuó el módulo de Cursor en la fuente de la skill (`skills/groundwork/`) y en los artefactos de este repo (README, AGENTS.md, SKILL.md). No se desinstala Cursor en repos de terceros que ya lo tengan instalado por una versión anterior de `groundwork`: eso queda fuera de alcance de la spec.
- [2026-12-26] Spec 002: se instalaron las 6 correcciones de proceso del coordinador (RF-1 a RF-6) tanto en la fuente de la skill (`assets/nucleo/`) como en las copias ya aplicadas de este propio repo (`.agents/`, `AGENTS.md`, `docs/constitution.md`).

## Aprendizajes y errores a evitar
- [2026-12-26] Spec 001: los encargos de `/sdd-implement` por tarea no pidieron explícitamente el commit `feat: cumple RF-x` al cerrar un requisito. Se resolvió dejando que el commit de squash del PR llevara ese prefijo, sin reescribir la rama de feature.
- [2026-12-26] Spec 002: a diferencia de la 001, el mecanismo de detección automática de cierre de RF (RF-5, que ya no depende de que quien encarga la tarea lo mencione) funcionó en la práctica durante su propia implementación — los commits `feat: cumple RF-x` se hicieron solos en las tareas que cerraban requisitos.

## Próximos pasos
- Ninguno puntual todavía; la próxima spec la define el usuario.

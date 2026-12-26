# Memoria de trabajo

Máximo unas 50 líneas. Resumí lo viejo en lugar de acumular.

## Estado actual
- Flujo SDD configurado. Última spec completada: `specs/003-verificar-git-inicializado/` (chequeo de Git inicializado en el Paso 1 de SKILL.md), mergeada a `develop` por squash (`4d311e0`).

## Decisiones técnicas clave
- [2026-12-26] Adopción de SDD, contexto en `docs/` y PR obligatorio hacia `develop`.
- [2026-12-26] Spec 001: se discontinuó el módulo de Cursor en la fuente de la skill y en los artefactos de este repo. No se desinstala Cursor en repos de terceros instalado por una versión anterior.
- [2026-12-26] Spec 002: se instalaron las 6 correcciones de proceso del coordinador (RF-1 a RF-6) tanto en `assets/nucleo/` como en las copias ya aplicadas de este repo (`.agents/`, `AGENTS.md`, `docs/constitution.md`).
- [2026-12-26] Spec 003: el chequeo de Git inicializado se agregó solo en `skills/groundwork/SKILL.md` (Paso 1), sin copia aplicada paralela en este repo porque ya tiene Git inicializado desde antes.

## Aprendizajes y errores a evitar
- [2026-12-26] Spec 001: los encargos de `/sdd-implement` por tarea no pidieron explícitamente el commit `feat: cumple RF-x`. Se resolvió dejando que el commit de squash del PR llevara ese prefijo.
- [2026-12-26] Spec 002: el mecanismo de detección automática de cierre de RF (RF-5) funcionó en la práctica — los commits `feat: cumple RF-x` se hicieron solos en las tareas que cerraban requisitos.
- [2026-12-26] Spec 003: primera de las tres specs con VEREDICTO: APROBADO sin ningún hallazgo, ni de contenido ni de proceso — tanto el cierre automático de RF como el commit en rama corta de retro ya venían rodados de las specs anteriores.

## Próximos pasos
- Ninguno puntual todavía; la próxima spec la define el usuario.

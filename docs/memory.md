# Memoria de trabajo

Máximo unas 50 líneas. Resumí lo viejo en lugar de acumular.

## Estado actual
- Flujo SDD configurado. Última spec completada: `specs/004-renombrar-agent-harness/` (renombre de "groundwork" a "agent-harness" en todo el contenido vivo del repo), VEREDICTO: APROBADO, **pendiente de PR**: todavía no hay remoto de GitHub configurado (ver "Próximos pasos").

## Decisiones técnicas clave
- [2026-12-26] Adopción de SDD, contexto en `docs/` y PR obligatorio hacia `develop`.
- [2026-12-26] Spec 001: se discontinuó el módulo de Cursor en la fuente de la skill y en los artefactos de este repo. No se desinstala Cursor en repos de terceros instalado por una versión anterior.
- [2026-12-26] Spec 002: se instalaron las 6 correcciones de proceso del coordinador (RF-1 a RF-6) tanto en `assets/nucleo/` como en las copias ya aplicadas de este repo (`.agents/`, `AGENTS.md`, `docs/constitution.md`).
- [2026-12-26] Spec 003: el chequeo de Git inicializado se agregó solo en `skills/groundwork/SKILL.md` (Paso 1), sin copia aplicada paralela en este repo porque ya tiene Git inicializado desde antes.
- [2026-12-26] Spec 004: repo y skill renombrados a "agent-harness" (`skills/groundwork` → `skills/agent-harness` con `git mv`, frontmatter, `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/constitution.md`, `.gitignore` y junction local). Menciones históricas en `docs/memory.md` y specs 001-003 quedan intactas a propósito.

## Aprendizajes y errores a evitar
- [2026-12-26] Spec 001: los encargos de `/sdd-implement` por tarea no pidieron explícitamente el commit `feat: cumple RF-x`. Se resolvió dejando que el commit de squash del PR llevara ese prefijo.
- [2026-12-26] Spec 002: el mecanismo de detección automática de cierre de RF (RF-5) funcionó en la práctica — los commits `feat: cumple RF-x` se hicieron solos en las tareas que cerraban requisitos.
- [2026-12-26] Spec 003: primera de las tres specs con VEREDICTO: APROBADO sin ningún hallazgo, ni de contenido ni de proceso — tanto el cierre automático de RF como el commit en rama corta de retro ya venían rodados de las specs anteriores.
- [2026-12-26] Spec 004: al llegar a `/sdd-validate` se descubrió que este repo no tiene remoto de GitHub configurado (`git remote -v` vacío) y que no existe ningún repo `groundwork`/`agent-harness` en la cuenta `JuancaSterba` — RF-9b asumía un remoto ya existente para renombrar. El usuario eligió no crear el remoto todavía, así que el PR de esta spec queda pendiente hasta que decida hacerlo.

## Próximos pasos
- Crear el repo remoto en GitHub (o indicar uno existente) para poder pushear y abrir el PR de `specs/004-renombrar-agent-harness/` hacia `develop`.
- Una vez mergeado ese PR: renombrar la carpeta raíz local (`C:\dev\personal\groundwork` → `agent-harness`, con la sesión cerrada) y, si corresponde, el repo remoto en GitHub (instrucciones exactas en `specs/004-renombrar-agent-harness/plan.md`, RF-9a/RF-9b).

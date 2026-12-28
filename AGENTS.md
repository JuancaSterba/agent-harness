# AGENTS.md — agent-harness
Skill de Claude Code (con adaptadores para OpenCode, Gemini CLI y Copilot) que inicializa repos para Spec-Driven Development (SDD) con agentes de IA.

## Stack y estructura
- Tecnologías: Ninguno — repo de contenido (Markdown, YAML, JSON, TOML) para una skill de Claude Code; sin runtime ni dependencias.
- Estructura: `skills/agent-harness/{SKILL.md,assets/,references/}` (fuente de la skill), más `.agents/` y `docs/` para el propio flujo SDD de este repo; `specs/` para SDD.

## Comandos esenciales
- Tests: `No hay suite automatizada; verificar a mano con el Paso 5 de SKILL.md (marcadores, sintaxis y rama de integración)`
- Build / Run: `No aplica (no hay build)`

## Contexto
- Constitución: leé `docs/constitution.md` antes de proponer cambios o código.
- Memoria: consultá `docs/memory.md` al iniciar y actualizala al cerrar cada funcionalidad.
- Parking lot: las ideas fuera de alcance van a `docs/todo.md`, sin implementarlas.
- Higiene: no crear Markdown de control sueltos en la raíz.

## Flujo SDD
`/sdd-spec` → `/sdd-clarify` → aprobación → `/sdd-plan` → `/sdd-tasks` → aprobación → `/sdd-implement` → `/sdd-validate` → `/sdd-retro` → PR
Procedimientos en `.agents/commands/`, roles en `.agents/roles/`, método y plantillas en `.agents/skills/sdd/SKILL.md`.
Si te piden un `/sdd-*` y tu herramienta no lo tiene como comando, seguí su archivo en `.agents/commands/`.

## Git
- `develop` es la rama de integración y la base de los PR de trabajo; `main` solo recibe PR desde `develop`.
- Prohibido commit, push o merge directo a esas ramas. Se trabaja en `feat/NNN-nombre` (funcionalidades) o en una rama corta `chore/...` (cambios de documentación o de proceso), y se integra por PR aprobado (squash).
- Commits en 2 niveles: `task: ...` por tarea y `feat: cumple RF-x` al completar un requisito.
- Validar habilita la retro, y el PR se abre después de ella; validar no autoriza merge ni deploy.

## Guardarraíles
- SIEMPRE: test antes que código; suite en verde.
- PREGUNTAR ANTES: dependencias nuevas, contratos de API, esquemas de datos.
- PROHIBIDO: código sin spec aprobada; secretos, tokens o credenciales.

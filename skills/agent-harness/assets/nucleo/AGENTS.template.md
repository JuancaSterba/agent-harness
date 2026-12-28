# AGENTS.md — {{PROYECTO}}
{{DESCRIPCION}}

## Stack y estructura
- Tecnologías: {{STACK}}
- Estructura: {{ESTRUCTURA}}; `specs/` para SDD.

## Comandos esenciales
- Tests: `{{CMD_TESTS}}`
- Build / Run: `{{CMD_BUILD}}`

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
- `{{RAMA_INTEGRACION}}` es la rama de integración y la base de los PR de trabajo; `{{RAMA_PRINCIPAL}}` solo recibe PR desde `{{RAMA_INTEGRACION}}`.
- Prohibido commit, push o merge directo a esas ramas. Se trabaja en `feat/NNN-nombre` (funcionalidades) o en una rama corta `chore/...` (cambios de documentación o de proceso), y se integra por PR aprobado (squash).
- Commits en 2 niveles: `task: ...` por tarea y `feat: cumple RF-x` al completar un requisito.
- Validar habilita la retro, y el PR se abre después de ella; validar no autoriza merge ni deploy.

## Guardarraíles
- SIEMPRE: test antes que código; suite en verde.
- PREGUNTAR ANTES: dependencias nuevas, contratos de API, esquemas de datos.
- PROHIBIDO: código sin spec aprobada; secretos, tokens o credenciales.

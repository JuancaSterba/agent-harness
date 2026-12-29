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

## Clasificar antes de empezar
- Todo pedido de cambio se clasifica como ajuste simple o SDD completo. Explicá el motivo en una línea y no empieces hasta que el usuario confirme; el silencio no es confirmación. Si prefiere SDD completo, seguilo sin discutirlo.
- Ajuste simple: no cambia el comportamiento esperado (textos, estilos, documentación, refactor, configuración, o un bug con causa clara y alcance acotado). Seguí `.agents/commands/sdd-fix.md`, leído antes de redactar la propuesta; si la presentás en el mismo mensaje que la clasificación, una sola respuesta puede confirmar las dos.
- SDD completo: comportamiento nuevo, contratos de API, esquemas de datos, seguridad, dependencias nuevas, requisitos ambiguos o cualquier duda; no decidas solo por la cantidad de líneas. Seguí `.agents/commands/sdd-spec.md`.
- No se clasifican: las consultas y pedidos de solo lectura, las anotaciones en `docs/todo.md`, los comandos `/sdd-*` invocados por el usuario ni el trabajo de una spec en curso.

## Flujo SDD
`/sdd-spec` → `/sdd-clarify` → aprobación → `/sdd-plan` → `/sdd-tasks` → aprobación → `/sdd-implement` → `/sdd-validate` → `/sdd-retro` → PR
Procedimientos en `.agents/commands/`, roles en `.agents/roles/`, método y plantillas en `.agents/skills/sdd/SKILL.md`.
Si te piden un `/sdd-*` y tu herramienta no lo tiene como comando, seguí su archivo en `.agents/commands/`.

## Git
- `develop` es la rama de integración y la base de los PR de trabajo; `main` solo recibe PR desde `develop`.
- Prohibido commit, push o merge directo a esas ramas: todo entra por PR aprobado y con merge commit, para conservar los commits por tarea y por requisito. Única excepción: un commit que solo toque `docs/todo.md` va directo a `develop`, con el commit y el push hechos cada uno a pedido explícito del usuario.
- SDD completo: rama `feat/NNN-nombre` y commits en 2 niveles, `task: ...` por tarea y `feat: cumple RF-x` al completar un requisito.
- Ajuste simple: rama `fix/...` (bugs) o `chore/...` (los demás), con commits que usan el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`. También van por `chore/...` y PR, con commits `chore: ...`, los cambios de `/sdd-constitution` y las anotaciones sueltas en `docs/todo.md` que no vayan directo a la rama de integración.
- En SDD completo, validar habilita la retro, y el PR se abre después de ella. En los dos caminos, ninguna aprobación, validación ni auditoría autoriza merge ni deploy.

## Guardarraíles
- SIEMPRE: test que falla primero para comportamiento nuevo y bugs; si se toca código sin cambiar el comportamiento, tests existentes en verde antes y después; si no se toca código, alcanza con la verificación final. La suite completa termina en verde, salvo en una rama que se conserva sin integrar.
- PREGUNTAR ANTES: dependencias nuevas, contratos de API, esquemas de datos.
- PROHIBIDO: código sin spec aprobada, salvo un ajuste simple con propuesta aprobada; secretos, tokens o credenciales.

---
name: agent-harness
description: Prepara un repositorio, nuevo o existente, para trabajar con Spec-Driven Development (SDD) y agentes de IA, sin romper lo que ya hay. Crea o fusiona AGENTS.md, docs/constitution.md, docs/memory.md, docs/todo.md, los comandos /sdd-* y los roles planner, implementer y reviewer, y los adapta a las IA que elija el usuario (Claude Code, OpenCode, Gemini CLI, Copilot u otra). Usala siempre que el usuario pida inicializar un proyecto con IA, configurar SDD, armar o adaptar AGENTS.md, montar el arnés o los guardarraíles, configurar Claude Code u OpenCode multiagente, ordenar los markdown de la raíz o aplicar el manual de inicialización, aunque no diga "SDD". No la uses para programar una funcionalidad en un repo que ya tiene el flujo montado; ahí van los comandos /sdd-*.
---

# Inicializar un repo con SDD

Dejás el repositorio listo para que cualquier IA trabaje con specs aprobadas, TDD, roles separados y Pull Requests. La prioridad es no destruir nada: el repo puede tener reglas, comandos y specs que costaron trabajo y que no están en ningún otro lado. Por eso se audita, se propone, se espera el visto bueno y recién entonces se escribe.

La estructura tiene dos capas:

- **Núcleo**, igual para todos: `AGENTS.md`, `docs/`, `specs/` y `.agents/` (procedimientos, roles y método). Funciona con cualquier IA.
- **Módulos**, uno por herramienta y solo los que el usuario elija: archivos finos que conectan esa IA con el núcleo. Las reglas viven una sola vez, así que cambiar o sumar una IA no obliga a reescribir nada.

Esta skill configura; no toca código de la aplicación ni implementa funcionalidades.

## Paso 1. Auditar, solo lectura

Averiguá en el repo, sin preguntar lo que se puede leer:

- **Git inicializado:** confirmá esto primero, antes de cualquier otra comprobación de este paso, con `git rev-parse --is-inside-work-tree` (o un chequeo equivalente). Si no tiene Git, preguntale al usuario —con la herramienta de opciones del Paso 2 si está disponible ("Si tenés una herramienta de preguntas con opciones, usala")— si querés que la skill lo inicialice o si prefiere seguir sin Git; no asumas ninguna de las dos, y si no responde con claridad volvé a preguntar antes de seguir. Si elige inicializar, corré `git init`, confirmá con el usuario el nombre de la rama principal (proponé `main`) y creala, y si también quiere rama de integración creala desde esa rama principal con el nombre que confirme (proponé `develop`); si Git no está instalado o `git init` falla, informá el error concreto y frená ahí. Recién con esto resuelto seguís con el resto de este paso, incluido el caso de proyecto vacío de abajo.
- **Contexto existente:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, constitución, memoria y backlog (en la raíz o en `docs/`, con cualquier combinación de mayúsculas), y `specs/`.
- **Arnés existente:** `.agents/`, `.claude/`, `.opencode/`, con sus comandos y skills. También `opencode.json` u `opencode.jsonc`.
- **Stack y comandos reales** de test, build y lint, sacados de manifiestos, CI o README. No los inventes: si no hay tests, decilo.
- **Git:** si lo tiene, `git status --short`, rama actual y `git branch -a`. Anotá los cambios previos sin commitear, incluidos los borrados: son del usuario, no los reviertas ni los mezcles.
- **Rama de integración:** puede ser `dev`, `develop` u otra, o no existir (se integra directo a `main`). Se escribe en muchos archivos, así que definila antes de generar nada. Si hay dos candidatas, preguntá. No crees ramas de integración, salvo la del bullet "Git inicializado" de arriba; si ahí ya quedó definida, no vuelvas a preguntar.
- **Herramientas de IA:** qué indicios hay en el repo y qué CLIs están instaladas. Sirve para sugerir, no para decidir.

En un proyecto vacío no hay qué auditar: preguntá qué problema resuelve, para quién, el stack y la rama de integración (salvo que ya hayan quedado definidos en el bullet "Git inicializado").

## Paso 2. Elegir las herramientas

Preguntá con qué IA va a trabajar, salvo que ya lo haya dicho. Puede elegir varias. Si tenés una herramienta de preguntas con opciones, usala; marcá las que detectaste.

| Elección | Leé |
|---|---|
| Claude Code | `references/claude-code.md` |
| OpenCode | `references/opencode.md` |
| Gemini CLI, Copilot | su sección en `references/otras-herramientas.md` |
| Otra, o no sabe todavía | modo universal, en `references/otras-herramientas.md` |

Leé solo las referencias elegidas. Si la herramienta permite un modelo por rol, preguntá también eso, ofreciendo solo modelos que estén disponibles de verdad. No instales módulos "por las dudas": se pueden sumar después volviendo a usar esta skill.

## Paso 3. Proponer y esperar aprobación

Mostrá una tabla corta con cada archivo y su acción (crear, fusionar, mover, sin cambios), más:

- la rama de integración y los comandos detectados, o —si el repo sigue sin Git (Paso 1)— que la propuesta no incluye rama, commit ni Pull Request;
- los módulos elegidos y, si corresponde, el modelo de cada rol;
- cualquier contradicción entre las reglas existentes y las del estándar, para que decida el usuario.

Preguntá en el mismo mensaje lo que falte y **frená hasta que apruebe**.

## Paso 4. Aplicar

Las plantillas están en `assets/`. Copialas, reemplazá los `{{MARCADORES}}` y fusioná con lo que haya.

| Plantilla del núcleo | Destino |
|---|---|
| `assets/nucleo/AGENTS.template.md` | `AGENTS.md` |
| `assets/nucleo/docs/*.md` | `docs/` |
| `assets/nucleo/commands/*.md` | `.agents/commands/` |
| `assets/nucleo/roles/*.md` | `.agents/roles/` |
| `assets/nucleo/sdd-skill.template.md` | `.agents/skills/sdd/SKILL.md` |

Después aplicá cada módulo según su referencia. Los adaptadores de comandos salen de una sola plantilla por herramienta: generá uno por cada archivo de `.agents/commands/`, con `{{COMANDO}}` (su nombre sin extensión) y `{{DESCRIPCION_COMANDO}}` (su primera frase).

Antes de definir el valor de cada marcador, revisá cómo la plantilla ya lo usa en su contexto inmediato (por ejemplo, si ya está entre comillas invertidas o seguido de una frase fija que la plantilla agrega después), para que el valor elegido no anide comillas invertidas rotas ni repita esa frase.

Otros marcadores: `{{PROYECTO}}`, `{{DESCRIPCION}}`, `{{STACK}}`, `{{ESTRUCTURA}}`, `{{CMD_TESTS}}`, `{{CMD_BUILD}}`, `{{RAMA_INTEGRACION}}`, `{{RAMA_PRINCIPAL}}`, `{{FECHA}}` y `{{MODELO_COORDINATOR}}`, `{{MODELO_PLANNER}}`, `{{MODELO_IMPLEMENTER}}`, `{{MODELO_REVIEWER}}`.

### Reglas de fusión

- **AGENTS.md:** conservá stack, comandos y reglas propias. Agregá solo las secciones que falten. Apuntá a menos de 40 líneas, porque se carga en cada sesión, pero no borres reglas del usuario para llegar.
- **Constitución:** preservá los principios existentes y su numeración; sumá los que falten.
- **Memoria y backlog:** conservá el contenido. Si están en la raíz, movelos a `docs/` con `git mv` y actualizá las referencias.
- **Mayúsculas:** en Windows y macOS, renombrá en dos pasos (`git mv docs/MEMORY.md docs/tmp.md` y `git mv docs/tmp.md docs/memory.md`), porque el sistema de archivos no distingue el cambio.
- **Arnés existente:** los comandos, agentes y skills que ya haya en `.claude/`, `.opencode/` u otra carpeta se quedan donde están. Si alguno cumple la misma función que uno nuevo, mostralo en la propuesta.
- **Comandos ya existentes con el mismo nombre:** comparalos y proponé el cambio; no los pises.
- **Sin Git:** no generes la sección `## Git` en `AGENTS.md` ni propongas rama, commit o Pull Request en el Paso 6. Documentá la limitación con una nota breve en la sección `## Contexto` del `AGENTS.md` generado, por ejemplo: "Git: no inicializado en este repo; no hay ramas, commits ni PR hasta que se inicialice (Paso 1 de `SKILL.md`)." Quitá también la excepción de `docs/todo.md` de `docs/constitution.md` y `.agents/roles/implementer.md`: sin Git no hay commits ni push. De ese rol quitá también la viñeta de ramas ("En SDD completo, trabajá en..."), que remite a la sección Git.
- **Sin rama de integración:** quitá la promoción entre ramas y usá la principal como base de los PR. Quitá también la excepción de `docs/todo.md` de todos los archivos generados que la incluyen (`AGENTS.md`, `docs/constitution.md` y `.agents/roles/implementer.md`): habilitaría commits directos a la principal. Donde las plantillas citan las dos ramas (`AGENTS.md`, `docs/constitution.md` y `.agents/roles/implementer.md`), nombrá la principal una sola vez y ajustá la frase al singular. En la sección Git de `AGENTS.md`, quitá también "que no vayan directo a la rama de integración". Dejá su primera viñeta como "`main` es la base de los PR de trabajo", con el nombre real de la principal.
- **Sin specs de muestra ni carpetas de código vacías.** Ensucian el repo y confunden a los agentes.

### Raíz limpia

La regla alcanza a los Markdown de control sueltos (`MEMORY.md`, `TODO.md`, `NOTES.md`). No alcanza a `README.md`, `LICENSE`, `CHANGELOG.md`, manifiestos ni configuraciones: reducir la raíz a `AGENTS.md` rompería el proyecto.

La excepción son `CLAUDE.md` y `GEMINI.md`, cuando la herramienta elegida los necesita. Que importen `AGENTS.md` con la sintaxis de su referencia, sin copiar reglas. Si ya existe uno con contenido propio, no lo reduzcas sin acordar antes a dónde va ese contenido.

## Paso 5. Verificar

1. No quedan marcadores: buscá `{{[A-Z_]+}}` en todo lo que escribiste.
2. Ningún archivo menciona una rama de integración que no existe.
3. `git diff --check` pasa y los JSON, TOML y encabezados YAML se pueden parsear.
4. `git status` muestra solo archivos de configuración y documentación, más los cambios previos del usuario intactos.
5. Hacé la verificación de cada módulo. Si no podés ejecutar esa herramienta acá, decilo y dejale los pasos al usuario.
6. Las carpetas de los módulos se versionan, pero revisá que no contengan tokens, cachés ni `node_modules`.

## Paso 6. Entregar

Informá qué se creó, fusionó y movió, qué se verificó y qué no. Después:

- **Commit:** si el repo tiene Git, proponé una rama `chore/setup-sdd` y `chore: configura flujo SDD`, con los archivos nombrados uno por uno. No uses `git add -A`, que arrastraría los cambios previos. Commiteá solo si el usuario lo pide. Si el repo sigue sin Git (Paso 1), no propongas ninguna rama ni commit: los archivos ya quedaron escritos, y el usuario decide cómo versionarlos.
- **Protección de ramas:** avisá que las reglas en `AGENTS.md` orientan a la IA pero no bloquean nada. El bloqueo real (exigir PR, prohibir push directo) se activa en GitHub o GitLab.
- **Primer uso:** reiniciar la herramienta y empezar con `/sdd-spec 001-nombre "objetivo"`, o con el pedido equivalente del modo universal.

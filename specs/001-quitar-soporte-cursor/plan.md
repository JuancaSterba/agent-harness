# Plan 001
Estado: aprobada
Rama: feat/001-quitar-soporte-cursor. Base del PR: develop

## Arquitectura y archivos afectados

Es un cambio de contenido (Markdown), sin código ni runtime: se borran archivos, se editan líneas puntuales y se borra una sección entera. No se tocan `assets/nucleo/` (ya están limpios de Cursor, confirmado por auditoría) ni ningún otro módulo (`claude-code`, `opencode`, `gemini-cli`, `copilot`): esos quedan intactos, por "Fuera de alcance".

Nota de idioma (aclara RNF-1 para el implementer): cada archivo se edita en su propio idioma actual, no se lo cambia. `AGENTS.md`, `skills/groundwork/SKILL.md`, `skills/groundwork/references/otras-herramientas.md` y `README.md` están en español; `CLAUDE.md` ya está en inglés desde antes de esta spec. "Seguir en español, igual que el resto de la skill" se interpreta como "no romper el idioma de cada archivo", no como traducir `CLAUDE.md`.

### RF-3: borrar la carpeta de plantillas de Cursor

- Borrar `skills/groundwork/assets/cursor/` completa, con sus 4 archivos:
  - `skills/groundwork/assets/cursor/agents/implementer.md`
  - `skills/groundwork/assets/cursor/agents/planner.md`
  - `skills/groundwork/assets/cursor/agents/reviewer.md`
  - `skills/groundwork/assets/cursor/comando.template.md`

### RF-4 y RF-1 y RF-2: `skills/groundwork/SKILL.md`

- Línea 3 (frontmatter `description`): "...y los adapta a las IA que elija el usuario (Claude Code, OpenCode, Gemini CLI, Cursor, Copilot u otra)." → quitar ", Cursor" de esa enumeración. (RF-4)
- Línea 22 (Paso 1, "Arnés existente"): "`.agents/`, `.claude/`, `.opencode/`, `.cursor/`, con sus comandos y skills." → quitar "`.cursor/`, " dejando `.agents/`, `.claude/`, `.opencode/`. (RF-2)
- Línea 38 (tabla del Paso 2): fila "| Gemini CLI, Cursor, Copilot | su sección en `references/otras-herramientas.md` |" → editar solo esa celda a "Gemini CLI, Copilot", sin tocar la fila de Claude Code ni la de OpenCode ni la de "Otra, o no sabe todavía". No borrar la fila completa (RF-1 lo prohíbe explícitamente). (RF-1)

### RF-5: `skills/groundwork/references/otras-herramientas.md`

- Línea 1 (título): "# Gemini CLI, Cursor, Copilot y otras" → quitar "Cursor, " del título (por ejemplo "# Gemini CLI, Copilot y otras"; la redacción exacta queda abierta, ver spec).
- Línea 3 (introducción): no menciona a Cursor por nombre, no requiere cambio salvo que al releerla completa (Paso de verificación) siga leyendo bien sin Cursor.
- Líneas 13 a 19 (sección `## Cursor` completa: encabezado, 4 bullets y el enlace de documentación, más su línea en blanco final): borrar ese bloque entero. El resultado debe dejar la línea en blanco ya existente antes de `## Cursor` (la actual línea 12) funcionando como separador antes de `## GitHub Copilot`, sin blancos dobles ni encabezados huérfanos.

### RF-6: `README.md`

- Línea 16 (tabla "Qué instala"): fila "| Gemini CLI, Cursor, GitHub Copilot | Formato validado, sin prueba en vivo |" → editar solo esa celda a "Gemini CLI, GitHub Copilot". No borrar la fila ni tocar las filas de OpenCode, Claude Code u "Otra IA".

### RF-7 y RNF-3: `AGENTS.md` y `CLAUDE.md`

`AGENTS.md`:
- Línea 2: "Skill de Claude Code (con adaptadores para OpenCode, Gemini CLI, Cursor y Copilot) que inicializa repos..." → "...con adaptadores para OpenCode, Gemini CLI y Copilot) que inicializa repos...".

`CLAUDE.md` (la auditoría encontró 4 líneas, no 1; las 4 deben quedar resueltas para que valga RF-7/RNF-3):
- Línea 9: "...adapted to whichever AI tool(s) the target repo's user picks (Claude Code, OpenCode, Gemini CLI, Cursor, Copilot, or a tool-agnostic "universal mode")." → quitar ", Cursor".
- Línea 20: "`assets/{claude-code,opencode,cursor,gemini-cli,copilot}/`" → quitar "cursor," de la lista (ya no existe esa carpeta tras RF-3).
- Línea 28: "existing `.agents/`/`.claude/`/`.opencode/`/`.cursor/` harness" (describe el Paso 1 de SKILL.md) → quitar "/`.cursor/`" para que siga describiendo correctamente el Paso 1 ya editado por RF-2.
- Línea 47: "**Gemini CLI / Cursor / Copilot / universal** (`references/otras-herramientas.md`): ..." → quitar "Cursor / " de ese encabezado de bullet.

## Datos y contratos

No aplica: no hay API, esquema de datos ni formato de intercambio involucrado. Es edición de Markdown y borrado de archivos de plantilla; no se definen contratos nuevos.

## Estrategia de tests (RF → test)

No hay suite automatizada en este repo (confirmado en `AGENTS.md`). La verificación es manual, con comandos concretos que el `reviewer` puede correr tal cual en `/sdd-validate`. Todos los `grep` son case-insensitive y se corren desde la raíz del repo.

- RF-1: `grep -n "Cursor" skills/groundwork/SKILL.md` debe devolver vacío, y la fila del Paso 2 debe decir exactamente "Gemini CLI, Copilot" en su primera columna, con las demás filas de esa tabla (Claude Code, OpenCode, Otra) intactas.
- RF-2: en `skills/groundwork/SKILL.md`, la línea de "Arnés existente" del Paso 1 debe seguir listando `.agents/`, `.claude/` y `.opencode/`, sin `.cursor/`.
- RF-3: `Test-Path "skills/groundwork/assets/cursor"` (PowerShell) debe devolver `False`; `git status --short` debe listar los 4 archivos borrados (o la carpeta) como `D`.
- RF-4: leer las primeras 4 líneas de `skills/groundwork/SKILL.md` (frontmatter) y confirmar que `description` enumera "Claude Code, OpenCode, Gemini CLI, Copilot u otra", sin "Cursor".
- RF-5: `grep -in "cursor" skills/groundwork/references/otras-herramientas.md` debe devolver vacío; releer el archivo completo y confirmar que los encabezados `## Gemini CLI`, `## GitHub Copilot` y `## Modo universal, para cualquier otra IA` quedan en orden, con una sola línea en blanco entre secciones (sin encabezados huérfanos ni blancos dobles — RNF-2).
- RF-6: `grep -in "cursor" README.md` debe devolver vacío; la fila de la tabla "Qué instala" debe decir "Gemini CLI, GitHub Copilot" en su primera columna, con las demás filas intactas.
- RF-7: `grep -in "cursor" AGENTS.md CLAUDE.md` debe devolver vacío. Releer `CLAUDE.md` completo y confirmar en particular que las 4 líneas detectadas en esta auditoría (la enumeración de herramientas, la lista de carpetas de módulos, la descripción del Paso 1 y el bullet de "Gemini CLI / Copilot / universal") ya no mencionan a Cursor.
- RNF-1: releer cada archivo tocado y confirmar que mantiene su idioma original (español en `AGENTS.md`, `SKILL.md`, `otras-herramientas.md` y `README.md`; inglés en `CLAUDE.md`, sin traducirlo).
- RNF-2: además de los checks de encabezados de RF-5, correr `git diff --check` sobre todos los archivos tocados (debe no reportar nada) y abrir a ojo las dos tablas editadas (Paso 2 de `SKILL.md` y "Qué instala" de `README.md`) para confirmar que cada fila sigue teniendo la misma cantidad de columnas `|` que antes.
- RNF-3 y casos de error (ambos de la spec): `grep -ril "cursor" . -- ':!specs/'` (o el equivalente en PowerShell, por ejemplo `Get-ChildItem -Recurse -Exclude .git | Where-Object { $_.FullName -notmatch '\\specs\\' } | Select-String -Pattern cursor -List`) debe devolver una lista vacía. Si aparece cualquier archivo fuera de `specs/`, la funcionalidad se considera incompleta (tal como dice la spec) y no se cierra RF-7/RNF-3.

## Riesgos y dependencias nuevas

- **Filas compartidas (RF-1 y RF-6):** el riesgo ya señalado en `/sdd-clarify` es real en la implementación, no solo en la redacción de la spec: al editar la fila "Gemini CLI, Cursor, Copilot" (SKILL.md) y "Gemini CLI, Cursor, GitHub Copilot" (README.md), es fácil borrar la fila entera en vez de solo la palabra "Cursor" y su separador. El implementer debe hacer un reemplazo de texto acotado a esa celda (no reescribir la fila ni la tabla completa) y revisar el diff línea por línea antes de cada commit, para confirmar que Gemini CLI y Copilot siguen presentes.
- **Mención dispersa en `CLAUDE.md`:** hay 4 líneas con "Cursor" en ese archivo (9, 20, 28, 47), no una sola. Si el implementer corrige solo la más obvia (línea 9), el grep global de cierre (ver RNF-3 arriba) lo va a detectar, pero conviene que la tarea de `CLAUDE.md` liste las 4 líneas explícitamente para no depender solo del grep final.
- **Markdown roto (RNF-2):** borrar la sección `## Cursor` de `otras-herramientas.md` a mano tiene riesgo de dejar una línea en blanco de más o de menos entre `## Gemini CLI` y `## GitHub Copilot`; se mitiga con el check de encabezados de la estrategia de tests.
- **Dependencias nuevas:** ninguna. El cambio no agrega librerías, manifiestos ni herramientas; es coherente con "Simplicidad radical" (constitución, principio 2).
- **Fuera de alcance confirmado:** no hay `.cursor/` instalado en este repo (la auditoría no encontró esa carpeta), así que no hay desinstalación de arnés real que hacer aquí, solo limpieza de fuente y documentación.

## Observación para quien coordine (fuera del plan, no se escribió en ningún otro archivo)

`specs/001-quitar-soporte-cursor/spec.md` sigue con `Estado: borrador` en su encabezado, aunque el encargo de este plan y el historial de la sesión indican que ya fue aprobada. No se corrigió ese campo porque el encargo pidió no tocar nada fuera de este `plan.md`; conviene que quien coordina actualice `Estado: aprobada` en `spec.md` para que el registro quede consistente con lo que ya se decidió.

# Plan 004
Estado: aprobada
Rama: feat/004-renombrar-agent-harness. Base del PR: develop

## Arquitectura y archivos afectados

Cambio de contenido puro (sin tocar lógica, roles ni plantillas de la skill), más un rename de carpeta y una junction local. Orden recomendado de ejecución (cada paso depende del anterior para que las rutas citadas ya existan):

1. **RF-1 — `git mv skills/groundwork skills/agent-harness`**
   Preserva `SKILL.md`, `assets/` y `references/` completos, con historial de Git. Verificar después con `git status` que aparece como rename (`R`), no como borrado + alta.
   - *Contingencia (no debería aplicar acá):* si el rename fallara por un conflicto de mayúsculas/minúsculas en algún archivo interno, usar el patrón de dos pasos que ya documenta `SKILL.md` línea 77 ("Mayúsculas: ... renombrá en dos pasos", ej. `git mv archivo.md archivo-tmp.md` y después al nombre final) — esto es para colisiones de *case* en un mismo nombre, no para un rename de palabra completa como este, así que no se espera que haga falta.

2. **RF-2 — `skills/agent-harness/SKILL.md` línea 2 del frontmatter**
   Cambiar `name: groundwork` → `name: agent-harness`. Confirmado por grep: es la única mención de "groundwork" en todo `SKILL.md` (no hay otras en el cuerpo del archivo).

3. **RF-3 — `AGENTS.md`**
   - Línea 1: `# AGENTS.md — groundwork` → `# AGENTS.md — agent-harness`.
   - Línea 6: `` `skills/groundwork/{SKILL.md,assets/,references/}` `` → `` `skills/agent-harness/{SKILL.md,assets/,references/}` ``.
   Confirmado por grep: son las únicas dos menciones en el archivo.

4. **RF-4 — `CLAUDE.md`**
   - Línea 9 (texto completo de la línea, tres menciones en la misma oración):
     `` `groundwork` is a single Claude Code **skill** (`skills/groundwork/`), distributed via `npx skills add JuancaSterba/groundwork`. ``
     → `` `agent-harness` is a single Claude Code **skill** (`skills/agent-harness/`), distributed via `npx skills add JuancaSterba/agent-harness`. ``
   - Línea 26: `` `skills/groundwork/SKILL.md` is the entry point... `` → `` `skills/agent-harness/SKILL.md` is the entry point... `` (resto de la línea sin cambios).
   Confirmado por grep: son las únicas dos líneas con "groundwork" en el archivo.

5. **RF-5 — `README.md`**
   - Línea 1: `# groundwork` → `# agent-harness`.
   - Línea 22: `npx skills add JuancaSterba/groundwork` → `npx skills add JuancaSterba/agent-harness`.
   - Línea 25: `` También podés copiar `skills/groundwork/` a la carpeta de skills de tu herramienta... `` → `` `skills/agent-harness/` ``.
   - Línea 42 (dentro del árbol de la sección "Estructura"): `skills/groundwork/` → `skills/agent-harness/`.
   Confirmado por grep: son las únicas cuatro líneas con "groundwork" en el archivo.

6. **RF-6 — `docs/constitution.md`**
   - Línea 1: `# Constitución — groundwork` → `# Constitución — agent-harness`.
   Confirmado por grep: es la única mención en el archivo.

7. **RF-7 — `.gitignore`**
   - Líneas 8-9 (comentario, dos menciones):
     ```
     # Junction/symlink local a skills/groundwork/ (dogfooding): no versionar,
     # el contenido real ya está trackeado en skills/groundwork/.
     ```
     → mismo texto cambiando `skills/groundwork/` por `skills/agent-harness/` en ambas apariciones.
   - Línea 10, la regla en sí (`.claude/skills/`), **no se toca**: ya es genérica y cubre cualquier nombre de carpeta bajo `.claude/skills/`.

8. **RF-8 — Junction local `.claude/skills/`**
   La junction vieja es `.claude/skills/groundwork` → `skills/groundwork/` (verificado: resuelve y lee contenido real hoy, antes del RF-1). Tras el `git mv` de RF-1 quedará rota (apunta a una carpeta que ya no existe).
   - Borrar la junction vieja: en PowerShell, `Remove-Item .claude\skills\groundwork` (una junction se borra como un directorio; no hace falta `-Recurse` porque no sigue el contenido del destino, pero si `Remove-Item` simple no alcanza por quedar "en uso", el comando de contingencia es `cmd /c rmdir .claude\skills\groundwork`, que es el que trata explícitamente un reparse point de Windows sin tocar el destino).
   - Crear la nueva: `New-Item -ItemType Junction -Path .claude\skills\agent-harness -Target C:\dev\personal\groundwork\skills\agent-harness`.
   - *Target confirmado:* el coordinador verificó directo con `ls -la .claude/skills/groundwork` que el `-Target` de la junction original es **absoluto** (`C:\dev\personal\groundwork\skills\groundwork`), no relativo. La nueva junction debe crearse con `-Target` absoluto, `C:\dev\personal\groundwork\skills\agent-harness`, manteniendo el mismo patrón que la original. No queda nada por chequear acá en tiempo de implementación.
   - Caso de error (ya cubierto por la spec): si falla la creación de la junction nueva, informar el error concreto y dejarlo como pendiente manual del usuario — no bloquea el resto de la spec, porque no está versionada.

9. **RF-9a y RF-9b — texto a entregar, no código**
   Ninguna tarea de implementación ejecuta estos pasos. Son texto fijo que el `coordinator` debe decir al usuario en su mensaje final después de `/sdd-retro` de esta spec. Texto propuesto (en español, tal como debe decirse):

   **RF-9a (carpeta raíz local):**
   > Para terminar de renombrar la carpeta raíz local del repo, una vez que el PR de esta spec esté mergeado: cerrá esta sesión de la IA (el directorio de trabajo está fijado en `C:\dev\personal\groundwork` y no se puede renombrar la carpeta mientras una sesión activa sigue apuntando ahí). Con la sesión cerrada y sin otros programas usando esa carpeta (editor, terminal, Explorador), ejecutá en PowerShell:
   > ```
   > Rename-Item -Path "C:\dev\personal\groundwork" -NewName "agent-harness"
   > ```
   > Después abrí una nueva sesión en `C:\dev\personal\agent-harness`.

   **RF-9b (repo remoto en GitHub):**
   > Para renombrar el repositorio remoto en GitHub: entrá a `https://github.com/JuancaSterba/groundwork` → **Settings** → **General** → campo **Repository name** → cambiá `groundwork` por `agent-harness` → **Rename**. GitHub deja un redirect automático desde la URL vieja (`JuancaSterba/groundwork`) hacia la nueva (`JuancaSterba/agent-harness`), así que clones y remotes existentes van a seguir resolviendo. Igual conviene actualizar el remote local después: `git remote set-url origin https://github.com/JuancaSterba/agent-harness.git` (o la URL SSH equivalente si usás esa).

   Estas instrucciones van en `tasks.md` como una tarea que redacta/confirma este texto para que el `coordinator` lo use, no como una tarea que lo ejecuta.

## Datos y contratos

No aplica: no hay esquemas de datos, API ni contratos nuevos. Es texto Markdown/YAML/gitignore y un rename de carpeta + junction del sistema de archivos.

## Estrategia de tests (RF → test)

Sin suite automatizada (repo de contenido). Verificación manual por grep, en PowerShell o Bash, excluyendo siempre `.git/`:

- **Verificación global (RNF-4, al final de todo):**
  `grep -rli "groundwork" . --exclude-dir=.git`
  Resultado esperado tras aplicar RF-1 a RF-8: **únicamente**
  - `docs/memory.md` (línea 12, mención histórica — Fuera de alcance)
  - `specs/001-quitar-soporte-cursor/spec.md` y `plan.md`
  - `specs/002-mejoras-proceso-coordinador/spec.md` y `plan.md`
  - `specs/003-verificar-git-inicializado/spec.md` y `plan.md`
  - `specs/004-renombrar-agent-harness/spec.md`, este mismo `plan.md` y `tasks.md` — **confirmado** (misma lógica que specs 001-003, ya excluidas): esta spec también queda excluida del grep final, porque necesariamente describe el nombre viejo para documentar el cambio; no son una referencia viva al nombre viejo.
  Cualquier otro archivo que aparezca en este grep final es un caso de error de la spec (sección "Casos de error"): hay que sumarlo al RF correspondiente antes de cerrar.

- **RF-1:** `git status` muestra `skills/groundwork/` como rename a `skills/agent-harness/` (prefijo `R`), y `Test-Path skills/groundwork` (PowerShell) da `False`.
- **RF-2:** `grep -n "^name:" skills/agent-harness/SKILL.md` devuelve `name: agent-harness`.
- **RF-3:** `grep -n "groundwork" AGENTS.md` sin resultados; `grep -n "agent-harness" AGENTS.md` devuelve las líneas 1 y 6 actualizadas.
- **RF-4:** `grep -n "groundwork" CLAUDE.md` sin resultados; líneas 9 y 26 con "agent-harness" en su lugar.
- **RF-5:** `grep -n "groundwork" README.md` sin resultados; líneas 1, 22, 25 y 42 con "agent-harness".
- **RF-6:** `grep -n "groundwork" docs/constitution.md` sin resultados; línea 1 con "agent-harness".
- **RF-7:** `grep -n "groundwork" .gitignore` sin resultados; comentario de líneas 8-9 con "agent-harness"; línea 10 (`.claude/skills/`) sin cambios.
- **RF-8:** `Test-Path .claude/skills/groundwork` da `False`; `Test-Path .claude/skills/agent-harness` da `True` y resuelve contenido real (por ejemplo, leer `.claude/skills/agent-harness/SKILL.md` y que coincida con `skills/agent-harness/SKILL.md`).
- **RF-9a / RF-9b:** no son verificables por grep ni test — se verifican a ojo, confirmando que el texto exacto de este plan aparece en el mensaje final del `coordinator` tras `/sdd-retro`.

## Riesgos y dependencias nuevas

Sin dependencias nuevas.

Riesgos:

- **`git mv` en Windows con archivos abiertos:** si algún archivo dentro de `skills/groundwork/` está abierto por otro proceso (editor, indexador), el rename puede fallar a medias. Mitigación: cerrar editores/visores de esa carpeta antes de correr RF-1; si falla, la spec exige frenar e informar sin dejar la skill repartida entre las dos carpetas (no improvisar un estado intermedio).
- **Orden RF-1 antes de RF-8:** la junction nueva (`New-Item -ItemType Junction ... -Target C:\dev\personal\groundwork\skills\agent-harness`) solo puede crearse después de que `skills/agent-harness/` ya exista (post RF-1). Si se invierte el orden, la junction nueva queda rota desde el día uno. El orden de este plan (RF-1 primero, RF-8 al final) ya lo respeta; la tarea de `tasks.md` debe mantenerlo.
- **Junction vieja — target confirmado:** el coordinador ya verificó con `ls -la .claude/skills/groundwork` que el `-Target` original es absoluto (`C:\dev\personal\groundwork\skills\groundwork`). No queda incertidumbre: la nueva junction se crea con `-Target` absoluto equivalente (ver RF-8).
- **RF-9a / RF-9b son texto, no ejecución:** ninguna tarea de `/sdd-implement` debe correr `Rename-Item` sobre la carpeta raíz del repo ni tocar la configuración de GitHub. Si una tarea de `tasks.md` propusiera ejecutar alguno de esos dos pasos, es un error de alcance de la propia tarea, no algo a resolver en `/sdd-implement` — hay que frenar y avisar.

## Preguntas abiertas

Ninguna pendiente. Las dos dudas que tenía esta sección (target de la junction original relativo vs. absoluto; si `specs/004-renombrar-agent-harness/` propia queda excluida del grep final de RNF-4) ya fueron confirmadas por el coordinador y están resueltas en RF-8 y en "Estrategia de tests" respectivamente.

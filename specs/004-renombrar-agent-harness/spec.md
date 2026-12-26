# Spec 004: Renombrar groundwork a agent-harness
Estado: aprobada

## Problema y objetivo

El nombre actual de la skill y del repo, "groundwork", no transmite lo que realmente instala: no es solo el flujo de Spec-Driven Development (SDD), sino también los archivos de contexto que le dan memoria y guardarraíles a la IA (`docs/constitution.md`, `docs/memory.md`, `docs/todo.md`) y el arnés de roles y comandos (`.agents/`) que los conecta. "agent-harness" sí comunica eso: un arnés para agentes de IA, no solo un método de especificación.

El objetivo de esta spec es renombrar de forma consistente toda mención viva de "groundwork" a "agent-harness" dentro del contenido del repo (carpeta de la skill, frontmatter, documentación propia, comando de instalación), y dejar documentado como paso manual posterior —fuera de esta implementación— el renombre de la carpeta raíz local del repo y del repo remoto en GitHub.

Esta decisión de alcance (repo + skill, ambos a "agent-harness") ya fue tomada por el usuario antes de esta spec; no es una pregunta abierta.

## Usuarios

- Quien mantiene este repositorio (edita la skill, lee `AGENTS.md`/`CLAUDE.md`/`README.md` como referencia).
- Quien instala o usa la skill en otro repo vía `npx skills add JuancaSterba/agent-harness` (una vez que el repo remoto también se renombre, lo cual es un paso manual fuera de esta spec).

## Requisitos funcionales

- RF-1: El sistema DEBE renombrar la carpeta `skills/groundwork/` a `skills/agent-harness/` usando `git mv`, preservando todo su contenido (`SKILL.md`, `assets/`, `references/`) sin pérdida de archivos ni de historial de Git.
- RF-2: El sistema DEBE cambiar el campo `name:` del frontmatter de `skills/agent-harness/SKILL.md` (línea 2, hoy `name: groundwork`) a `name: agent-harness`.
- RF-3: El sistema DEBE actualizar en `AGENTS.md` el título ("# AGENTS.md — groundwork") a "# AGENTS.md — agent-harness" y la ruta de estructura (`skills/groundwork/{SKILL.md,assets/,references/}`) a `skills/agent-harness/{SKILL.md,assets/,references/}`.
- RF-4: El sistema DEBE actualizar en `CLAUDE.md` toda mención viva al nombre del repo o de la skill: la descripción de "qué es este repo" (hoy menciona `groundwork` y la carpeta `skills/groundwork/`), el comando de instalación `npx skills add JuancaSterba/groundwork` (→ `npx skills add JuancaSterba/agent-harness`), y cualquier otra ruta que cite `skills/groundwork/` (por ejemplo la referencia a `skills/groundwork/SKILL.md` como entry point).
- RF-5: El sistema DEBE actualizar en `README.md`: el título ("# groundwork" → "# agent-harness"), el comando `npx skills add JuancaSterba/groundwork` (→ `npx skills add JuancaSterba/agent-harness`), y toda ruta que cite `skills/groundwork/` (incluyendo el árbol de estructura de carpetas que hoy muestra `skills/groundwork/`).
- RF-6: El sistema DEBE actualizar en `docs/constitution.md` el título ("# Constitución — groundwork" → "# Constitución — agent-harness").
- RF-7: El sistema DEBE actualizar el comentario de `.gitignore` que hoy dice "Junction/symlink local a skills/groundwork/ (dogfooding): no versionar, el contenido real ya está trackeado en skills/groundwork/." para que diga `skills/agent-harness/` en vez de `skills/groundwork/`, sin modificar la regla de ignorar en sí (`.claude/skills/`), que ya es genérica y no necesita cambios.
- RF-8: El sistema DEBE eliminar la junction vieja `.claude/skills/groundwork` (quedará apuntando a una ruta inexistente tras el `git mv` de RF-1) y crear la nueva junction `.claude/skills/agent-harness`, apuntando a la carpeta ya renombrada `skills/agent-harness/` (uso local de dogfooding, no versionado).
- RF-9a: El `coordinator` DEBE incluir en el mensaje final que le da al usuario después de `/sdd-retro` de esta spec instrucciones explícitas y manuales para renombrar, **después** de mergear esta spec, la carpeta raíz local del repo (`C:\dev\personal\groundwork` → una ruta equivalente con `agent-harness`). El sistema NO DEBE ejecutar esta acción por su cuenta, ni tratarla como tarea de `tasks.md` que `/sdd-implement` deba completar. Verificación: ese mensaje final menciona explícitamente esta instrucción de renombre de carpeta local.
- RF-9b: El `coordinator` DEBE incluir en ese mismo mensaje final instrucciones explícitas y manuales para renombrar, **después** de mergear esta spec, el repositorio remoto en GitHub (`JuancaSterba/groundwork` → `JuancaSterba/agent-harness`), por ejemplo desde la configuración del repo en GitHub, lo que además deja un redirect automático desde la URL vieja. El sistema NO DEBE ejecutar esta acción por su cuenta sobre GitHub, ni tratarla como tarea de `tasks.md` que `/sdd-implement` deba completar. Verificación: ese mensaje final menciona explícitamente esta instrucción de renombre del repo remoto.

## Requisitos no funcionales

- RNF-1: Todo el contenido agregado o modificado DEBE quedar en español, igual que el resto del repo.
- RNF-2: La solución NO DEBE romper ningún link ni ruta relativa existente (por ejemplo, el `@AGENTS.md` import de `CLAUDE.md`, o las rutas que `SKILL.md` referencia dentro de `assets/` y `references/`): toda ruta que cambie de nombre DEBE actualizarse en todos los archivos que la citan.
- RNF-3: La solución NO DEBE reescribir historial: `docs/memory.md` (entrada fechada de la spec 003, línea 12) y las specs `001-quitar-soporte-cursor/`, `002-mejoras-proceso-coordinador/` y `003-verificar-git-inicializado/` quedan intactas, porque sus menciones a "groundwork" son registro de lo que pasó en su momento, no referencias vivas.
- RNF-4: Verificación final: una corrida de `grep -rli "groundwork"` sobre el repo (fuera de `.git/`) después de aplicar todos los RF NO DEBE encontrar menciones salvo las excluidas explícitamente en "Fuera de alcance".

## Casos de error

- SI el `git mv` de `skills/groundwork/` a `skills/agent-harness/` falla (por ejemplo porque algún archivo dentro está abierto por otro proceso, o porque el destino ya existe), ENTONCES el sistema DEBE informar el error concreto y frenar, sin dejar la skill repartida a medio camino entre `skills/groundwork/` y `skills/agent-harness/`.
- SI recrear la junction de Windows `.claude/skills/agent-harness` (RF-8) falla, ENTONCES el sistema DEBE informar el error concreto y dejarlo documentado como paso manual pendiente del usuario, sin bloquear el resto de esta spec — la junction no está versionada y no afecta el contenido trackeado en Git. A diferencia de los symlinks de directorio, las junctions de Windows normalmente NO requieren privilegios elevados para crearse; la excepción es una política restrictiva del sistema operativo (por ejemplo, una directiva de grupo que bloquee la creación de junctions), que sí puede requerir permisos que el usuario no tenga.
- SI, tras aplicar todos los RF, una nueva corrida de `grep -rli "groundwork"` (fuera de `.git/`) encuentra menciones no cubiertas por ningún RF ni por "Fuera de alcance", ENTONCES el sistema NO DEBE dar la spec por completa: DEBE sumar esas menciones a los RF correspondientes (o, si cambia el alcance, señalarlo en "Preguntas abiertas") antes de cerrar.

## Fuera de alcance

- Reescribir `docs/memory.md:12` (mención histórica a `skills/groundwork/SKILL.md` dentro de la entrada fechada de la spec 003): queda intacta.
- Reescribir cualquier mención a "groundwork" dentro de `specs/001-quitar-soporte-cursor/`, `specs/002-mejoras-proceso-coordinador/` o `specs/003-verificar-git-inicializado/` (`spec.md` y `plan.md` de cada una): quedan intactas como registro histórico.
- Renombrar la carpeta raíz local del repo (`C:\dev\personal\groundwork`) y el repositorio remoto en GitHub (`JuancaSterba/groundwork`): son acciones que no pueden hacerse de forma segura desde esta misma sesión de trabajo (que tiene su directorio de trabajo fijado a la ruta vieja) ni debe hacerlas la IA sobre GitHub sin pedido aparte del usuario. Quedan como paso manual posterior, cubierto solo como instrucción documentada por RF-9 — no se implementan acá.
- Cualquier cambio de contenido, estructura o comportamiento de la skill más allá del renombre (por ejemplo, no se tocan los pasos de `SKILL.md`, los roles, ni las plantillas de `assets/`, salvo en lo que haga falta para que el nombre quede consistente).

## Preguntas abiertas

- Ninguna: el alcance (repo + skill → "agent-harness"), las exclusiones (historial de memory.md y specs 001-003) y el tratamiento del renombre de carpeta raíz/repo remoto como paso manual ya fueron confirmados por el usuario antes de esta spec.

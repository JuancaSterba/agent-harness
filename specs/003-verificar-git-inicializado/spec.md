# Spec 003: Verificar que el repo tenga Git inicializado
Estado: aprobada

## Problema y objetivo

El Paso 1 ("Auditar, solo lectura") de `skills/groundwork/SKILL.md` audita hoy, en dos bullets separados, el estado de Git (**Git:** `git status --short`, rama actual, `git branch -a`) y la rama de integración (**Rama de integración:** `dev`, `develop` u otra, o ninguna), pero da por sentado que el repo ya tiene Git inicializado. Si no lo tiene, esos dos bullets fallan o no tienen sentido, y gran parte de lo que la skill instala después depende de que exista Git: la convención de ramas (`feat/NNN-nombre`, rama de integración, rama principal) de `AGENTS.md`, los commits en dos niveles (`task:` / `feat:`) de la constitución, y la propuesta de Pull Request del Paso 6. Hoy la skill no detecta este caso ni le avisa al usuario antes de avanzar.

El objetivo es que el Paso 1 detecte explícitamente si el repo tiene Git inicializado y, si no lo tiene, le pregunte al usuario qué quiere hacer —que la skill lo inicialice o seguir sin Git— antes de continuar con el resto del procedimiento, en vez de asumir uno de los dos casos en silencio. Este chequeo nuevo también debe ocurrir antes del caso "proyecto vacío" que el Paso 1 ya contempla (línea 28: "preguntá qué problema resuelve, para quién, el stack y la rama de integración"), para no terminar preguntando por la rama de integración antes de saber si el usuario quiere Git siquiera, ni preguntando dos veces por nombres de rama.

Esta idea surgió durante la spec 002 (mejoras al proceso de coordinación SDD), al notar que este mismo repo había arrancado sin Git inicializado al principio de esa sesión de trabajo, pero se anotó aparte en `docs/todo.md` porque no es una de las 6 debilidades que cubre esa spec. Esta spec 003 es independiente: no es continuación ni corrección de la spec 002, y no vuelve a tocar nada de lo que esa spec ya resolvió.

## Usuarios

- Quien ejecuta la skill `groundwork` por primera vez sobre un repositorio que puede no tener Git inicializado (proyecto nuevo, carpeta recién creada, o un repo existente sin control de versiones).

## Requisitos funcionales

- RF-1: CUANDO el Paso 1 de `skills/groundwork/SKILL.md` audite un repositorio, el sistema DEBE verificar primero si tiene Git inicializado (por ejemplo con `git rev-parse --is-inside-work-tree` o un chequeo equivalente), antes de ejecutar el resto de las comprobaciones de ese paso: tanto el bullet **Git** (`git status --short`, rama actual, `git branch -a`) como el bullet **Rama de integración**, y antes también del caso "proyecto vacío" (línea 28), que pregunta por la rama de integración y hoy se ejecutaría sin saber todavía si el usuario quiere Git.
- RF-2: SI esa verificación determina que el repo no tiene Git inicializado, ENTONCES el sistema DEBE preguntarle explícitamente al usuario, en ese mismo paso y antes de pasar al Paso 2, si quiere que la skill inicialice Git o si prefiere seguir sin Git, usando la misma herramienta de preguntas con opciones que ya menciona el Paso 2 de `SKILL.md` ("Si tenés una herramienta de preguntas con opciones, usala") cuando esté disponible. El sistema NO DEBE decidir esto por su cuenta ni asumir ninguna de las dos opciones.
- RF-3a: SI el usuario elige que la skill inicialice Git, ENTONCES el sistema DEBE ejecutar `git init` y crear la rama principal, con el nombre que el usuario confirme (proponiendo `main` si no tiene preferencia; no existe hoy en `SKILL.md` un valor por defecto para este caso, es una convención nueva que introduce esta spec), antes de continuar con el Paso 2 del procedimiento.
- RF-3b: SI, además de inicializar Git, el usuario también quiere rama de integración, ENTONCES el sistema DEBE crearla a partir de la rama principal recién creada, con el nombre que el usuario confirme (proponiendo `develop` si no tiene preferencia), antes de continuar con el Paso 2.
- RF-4: SI el usuario elige seguir sin Git, ENTONCES el sistema DEBE ajustar el Paso 3 de esa corrida de la skill para que la propuesta no incluya rama, commit ni Pull Request.
- RF-5: SI el usuario elige seguir sin Git, ENTONCES el sistema DEBE ajustar el Paso 6 de esa corrida de la skill para que no proponga ninguna rama (`chore/setup-sdd` u otra) ni commit.
- RF-6: El sistema DEBE sumar una regla de fusión nueva a la sección "Reglas de fusión" de `skills/groundwork/SKILL.md`, junto a las reglas ya existentes (por ejemplo "Sin rama de integración: quitá la promoción entre ramas y usá la principal como base de los PR"), con el mismo patrón: algo como "Sin Git: no generes la sección `## Git` en `AGENTS.md` ni propongas rama o PR en el Paso 6; documentá la limitación con una nota breve en el `AGENTS.md` generado." Esta regla es la que deja registrada la limitación "seguir sin Git" en el `AGENTS.md` resultante para sesiones futuras, cumpliendo RF-4 y RF-5 sin tocar `AGENTS.template.md` ni ninguna otra plantilla.

## Requisitos no funcionales

- RNF-1: Todo el contenido agregado o modificado DEBE quedar en español, igual que el resto de `SKILL.md`.
- RNF-2: La solución NO DEBE agregar herramientas ni dependencias nuevas: la detección se resuelve con comandos de Git ya disponibles en cualquier entorno que ejecute la skill.
- RNF-3: La redacción agregada DEBE mantener el estilo conciso del resto de `SKILL.md` (frases cortas, sin checklists extensas ni sub-listas nuevas que no sigan el formato existente del Paso 1).

## Casos de error

- SI el usuario no responde a la pregunta de RF-2, o responde de forma ambigua (por ejemplo, ni confirma inicializar ni confirma seguir sin Git), ENTONCES el sistema NO DEBE asumir ninguna de las dos opciones: DEBE volver a preguntar o frenar el procedimiento hasta obtener una respuesta clara, antes de avanzar al Paso 2.
- SI el usuario elige inicializar Git pero el entorno no tiene Git instalado o `git init` falla (RF-3a), ENTONCES el sistema DEBE informar el error concreto y frenar, sin continuar el resto del Paso 1 como si Git ya existiera.

## Fuera de alcance

- Cualquier debilidad de proceso de la spec 002 (mejoras al proceso de coordinación SDD): esta spec 003 es una idea separada y no depende de esa spec ni la modifica.
- No se toca nada bajo `.agents/` de este propio repo (`groundwork`), porque ya tiene Git inicializado: este cambio vive en la fuente de la skill. Cuáles partes exactas de `skills/groundwork/SKILL.md` tocar, más allá de lo que ya exigen los RF de esta spec, es una decisión de `plan.md`, no de esta spec.
- Definir o cambiar la convención de nombres de ramas más allá de confirmar con el usuario los nombres de la rama principal y de integración al inicializar (eso ya está cubierto por el Paso 1 existente para repos que ya tienen Git).
- Migrar o adaptar repos que ya tienen Git pero con historial o configuración irregular (por ejemplo, sin ningún commit, o con `HEAD` roto): esta spec solo cubre la ausencia total de inicialización.

## Preguntas abiertas

- RF-4 y RF-5 no definen el texto exacto ni la ubicación dentro del `AGENTS.md` generado donde debe quedar documentada la limitación "sin Git" (por ejemplo, en la sección de Git existente o en una nota aparte), algo que ahora depende de cómo se redacte la regla de fusión de RF-6: eso queda para `plan.md`.

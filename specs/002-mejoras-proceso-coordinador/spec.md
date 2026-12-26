# Spec 002: Mejoras al proceso de coordinación SDD
Estado: aprobada

## Problema y objetivo

Durante la spec 001 ("quitar soporte de Cursor") se usó por primera vez la skill `groundwork` para gestionar su propio desarrollo (dogfooding). Esa primera corrida expuso 6 debilidades de proceso en la propia skill: 1 en el Paso 4 de `SKILL.md` (marcadores), 1 en `/sdd-plan`, 2 en el rol `coordinator`, 1 en `/sdd-implement` y 1 en `/sdd-retro`. Ninguna es un error de contenido de la spec 001; todas son fallas del propio método o de los procedimientos que lo describen, que ya causaron un incidente concreto durante esa spec (backticks anidados rotos o frase duplicada al definir un marcador, una rama de feature creada desde una rama de integración desactualizada, una spec aprobada que quedó con `Estado: borrador`, ediciones de `planner` sin commitear durante varios turnos, un requisito cerrado sin el commit `feat: cumple RF-x` en la rama de feature, y un commit de retro hecho directo en la rama de integración).

El objetivo es que ninguna de estas 6 fallas se repita, ni en este repo ni en ningún otro que instale o reaplique `groundwork` por primera vez. Por eso el alcance incluye tanto la fuente de la skill (`skills/groundwork/assets/nucleo/`, con `skills/groundwork/assets/nucleo/AGENTS.template.md` para RF-6, y el propio `skills/groundwork/SKILL.md` para el Paso 4) como las copias ya aplicadas en este repo (`.agents/commands/`, `.agents/roles/`, y `AGENTS.md` para RF-6), de forma simétrica a como se corrigió Cursor en la spec 001.

## Usuarios

- Quien mantiene la skill `groundwork` (edita su fuente en `skills/groundwork/`).
- Quien coordina el flujo SDD (rol `coordinator`) en este repo o en cualquier otro que haya instalado `groundwork`.
- Quien planifica (rol `planner`) y define los valores de los marcadores `{{...}}` al aplicar el Paso 4 de `SKILL.md`.
- Quien implementa (rol `implementer`) al ejecutar `/sdd-implement` y `/sdd-retro`.

## Requisitos funcionales

- RF-1: CUANDO alguien vaya a definir el valor de un marcador `{{...}}` siguiendo el Paso 4 de `skills/groundwork/SKILL.md`, el sistema DEBE advertirle antes de que lo defina que revise cómo esa plantilla ya usa ese marcador en su contexto inmediato (por ejemplo, si ya está envuelto en comillas invertidas o seguido de una frase fija que la plantilla agrega después), para que el valor elegido no produzca comillas invertidas anidadas rotas ni repita una frase que la plantilla ya pone.
- RF-2: CUANDO `/sdd-plan` (tanto `skills/groundwork/assets/nucleo/commands/sdd-plan.md` como su copia aplicada `.agents/commands/sdd-plan.md`) vaya a crear o confirmar la rama `feat/NNN-nombre`, el sistema DEBE verificar explícitamente, antes de ramificar, que la rama de integración está al día (sin trabajo de configuración o de otra rama que debiera haberse mergeado y no lo fue, y sincronizada con su remoto si existe). SI no puede confirmar que está al día, ENTONCES el sistema DEBE avisarlo y frenar en lugar de ramificar en silencio desde una base potencialmente desactualizada.
- RF-3: CUANDO el usuario apruebe una spec, un plan o las tareas, el sistema (rol `coordinator`, tanto en `skills/groundwork/assets/nucleo/roles/coordinator.md` como en `.agents/roles/coordinator.md`) DEBE delegar explícitamente a `planner` el cambio de la línea `Estado:` del archivo correspondiente. Esta cláusula ya existe, idéntica, en ambas copias de `coordinator.md` desde antes de la spec 001 (confirmado por historial de Git) y no requiere cambio. Lo único que agrega este requisito es que el sistema, además, NO DEBE delegar ninguna acción de la fase siguiente (crear rama, escribir plan, escribir tareas, implementar) mientras ese cambio de `Estado:` no se haya hecho; este bloqueo no existe hoy en ninguna de las dos copias.
- RF-4: CUANDO `planner` termine de escribir o editar `spec.md`, `plan.md` o `tasks.md` (y dado que, según `coordinator.md` —tanto `skills/groundwork/assets/nucleo/roles/coordinator.md` como `.agents/roles/coordinator.md`—, es `implementer` quien hace una tarea por vez y las operaciones de Git, no `planner`), el sistema (rol `coordinator`) DEBE asegurarse de que esos cambios queden commiteados, delegando a `implementer` el commit correspondiente, antes de avanzar a la fase siguiente del flujo o de delegar una nueva tarea de implementación.
- RF-5: CUANDO `/sdd-implement` (tanto `skills/groundwork/assets/nucleo/commands/sdd-implement.md` como `.agents/commands/sdd-implement.md`) complete una tarea, el sistema DEBE determinar por sí mismo, a partir de la asociación tarea-RF que ya exige el método en `tasks.md` (por ejemplo "T1 (RF-1): ..."), si con esa tarea queda cerrado el último pendiente de algún RF, sin depender de que el encargo de esa tarea lo mencione explícitamente. SI la tarea cierra un RF, ENTONCES el sistema DEBE hacer también el commit `feat: cumple RF-x` en la rama de feature, además del `task: ...` de esa tarea. La acción de hacer ese commit ya existe tal cual en `sdd-implement.md` (ambas copias), desde antes de la spec 001; lo único nuevo que agrega este requisito es el mecanismo de determinación automática a partir de la asociación tarea-RF, no la acción de commit en sí.
- RF-6: CUANDO `/sdd-retro` (tanto `skills/groundwork/assets/nucleo/commands/sdd-retro.md` como `.agents/commands/sdd-retro.md`) genere o delegue cambios propios (por ejemplo en `docs/memory.md`, `docs/todo.md`, `AGENTS.md` o `docs/constitution.md`), el sistema DEBE dejar explícito que esos cambios se commitean en una rama corta distinta de la de integración y de la principal, y se integran por PR, igual que cualquier otro cambio del flujo, nunca directo en la rama de integración ni en la principal, aunque se trate solo de documentación. Como `AGENTS.md` y `skills/groundwork/assets/nucleo/AGENTS.template.md` hoy solo sancionan `feat/NNN-nombre` como rama válida para PR, el sistema DEBE ampliar ahí la convención de ramas para admitir también ramas cortas `chore/...` (por ejemplo, para cambios de documentación o proceso) como alternativa válida.

## Requisitos no funcionales

- RNF-1: Todo el contenido tocado DEBE seguir en español, igual que el resto de la skill.
- RNF-2: Cada corrección DEBE quedar reflejada tanto en la fuente de la skill (`skills/groundwork/assets/nucleo/`, con `skills/groundwork/assets/nucleo/AGENTS.template.md` para RF-6, o, para RF-1, `skills/groundwork/SKILL.md`) como en la copia ya aplicada en este repo bajo `.agents/` o, para RF-6, `AGENTS.md`, de forma consistente entre ambas (misma intención, sin contradecirse). Para RF-1 esta regla no aplica tal cual: `skills/groundwork/SKILL.md` no tiene copia aplicada en ningún otro lado del repo.
- RNF-3: Ningún archivo Markdown resultante DEBE quedar con enlaces rotos, encabezados huérfanos o listas/tablas mal formadas a causa de estos cambios.
- RNF-4: Las correcciones DEBEN mantener el estilo conciso de los procedimientos existentes (`.agents/commands/*.md`, `.agents/roles/*.md`), sin convertirlos en checklists extensas: cada corrección debe caber en, como mucho, una oración o un paso agregado al numerado existente de cada procedimiento, no una sub-lista nueva.

## Casos de error

- SI, tras aplicar el cambio, alguna corrección queda solo en la fuente de la skill pero no en la copia aplicada en este repo (o viceversa, donde corresponda tener ambas), ENTONCES el sistema DEBE considerarse incompleto y no se debe dar por cerrada la funcionalidad.
- SI `/sdd-plan` detecta que la rama de integración no está al día (RF-2), el sistema NO DEBE abortar sin explicar qué falta mergear o sincronizar: DEBE informar la causa para que `coordinator` decida cómo resolverlo con el usuario, en línea con "la IA frena y pregunta" de `docs/constitution.md`.
- SI una tarea de `/sdd-implement` no tiene asociado ningún RF en `tasks.md` (incumpliendo el formato del método), ENTONCES el sistema NO DEBE inventar un RF para esa tarea ni omitir el aviso: DEBE frenar y señalar la inconsistencia antes de decidir si corresponde el commit `feat: cumple RF-x`.

## Fuera de alcance

- Cualquier otra debilidad de proceso detectada en el camino que no sea una de estas 6: se anota en `docs/todo.md`, no se implementa acá.
- Cambiar la notación EARS o las plantillas de `spec.md`, `plan.md` o `tasks.md` del método (`.agents/skills/sdd/SKILL.md` y `skills/groundwork/assets/nucleo/sdd-skill.template.md`) más allá de lo que ya cubre RF-5 sobre la asociación tarea-RF, que ya existe en el formato actual.
- Crear un bloqueo técnico real (hooks de Git, branch protection, CI) para impedir commits directos a la rama de integración o a la principal: sigue valiendo que las reglas en `AGENTS.md` orientan a la IA pero no bloquean nada por sí solas (Paso 6 de `SKILL.md`).
- Rehacer o corregir retroactivamente el historial de Git de la spec 001 (eso ya se resolvió aparte, fuera de esta spec).

## Preguntas abiertas

- RF-2 no define con qué mecanismo exacto `/sdd-plan` debe verificar que la rama de integración está al día (por ejemplo, comparar contra el remoto, o preguntar al usuario si hay ramas de configuración pendientes de mergear): eso queda para `plan.md`.
- RF-5 asume que todas las tareas de `tasks.md` siempre declaran su RF entre paréntesis, como ya exige el formato del método. El comportamiento de hoy ante una tarea sin RF asociado ya queda resuelto por el caso de error de esta spec (frenar y señalar la inconsistencia); lo único pendiente de confirmar es si en algún momento se querría cambiar el FORMATO del método para permitir tareas sin RF (por ejemplo, tareas puramente técnicas), lo cual ya queda fuera de alcance de esta spec.

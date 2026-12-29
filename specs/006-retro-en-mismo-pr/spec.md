# Spec 006: Retro en el mismo PR de la funcionalidad
Estado: aprobada

## Problema y objetivo

Hoy cada spec se cierra con dos Pull Requests hacia la rama de integración: el de `feat/NNN-nombre` y, después del merge, otro de una rama `chore/...` solo para la retro (en la spec 005 fueron los PR #3 y #4). Eso duplica la revisión y el merge, y deja la rama de integración con la memoria desactualizada entre uno y otro.

El objetivo es que cada spec se cierre con un único PR. La retro pasa a hacerse en la rama de la funcionalidad, después de una validación aprobada y antes de abrir el PR: `/sdd-validate` aprobado → `/sdd-retro` → PR → merge.

Esta misma spec se cierra con el flujo nuevo: su retro va en `feat/006-retro-en-mismo-pr`.

## Usuarios

- Quien mantiene este repositorio y cierra sus specs con el flujo SDD.
- Quien inicializa otro repositorio con la skill `agent-harness` y recibe el flujo desde el núcleo.

## Requisitos funcionales

Salvo que se indique otra cosa, cada requisito rige para la plantilla en `skills/agent-harness/assets/nucleo/` y para su copia aplicada en este repositorio.

### Orden del flujo

- RF-1: El sistema DEBE mostrar el tramo final del flujo como `/sdd-validate` → `/sdd-retro` → PR en `AGENTS.template.md`, `AGENTS.md`, `README.md` y `CLAUDE.md` (los dos últimos, solo en la raíz de este repositorio).
- RF-2: La sección Git de `AGENTS.template.md` y `AGENTS.md` DEBE indicar que validar habilita la retro y que el PR se abre después de ella, en lugar de "Validar habilita el PR".
- RF-3: La sección Git de `AGENTS.template.md` y `AGENTS.md` DEBE mantener las ramas `chore/...` para cambios de documentación o de proceso, sin citar a `/sdd-retro` como ejemplo.

### Validación previa al PR

- RF-4: CUANDO la validación termine en `VEREDICTO: APROBADO` y el PR no esté abierto, `commands/sdd-validate.md` DEBE indicar que se redacten título y descripción del PR con base en la rama de integración, sin abrirlo.
- RF-5: CUANDO la validación termine en `VEREDICTO: APROBADO` y el PR no esté abierto, `commands/sdd-validate.md` DEBE indicar `/sdd-retro` como paso siguiente.

### Retro en la rama de la funcionalidad

- RF-6: CUANDO se ejecute la retro, `commands/sdd-retro.md` DEBE indicar que sus cambios se commiteen en la misma rama `feat/NNN-nombre`, sin rama ni PR propios.
- RF-7: CUANDO la retro actualice `docs/memory.md`, `commands/sdd-retro.md` DEBE indicar que la funcionalidad se registre como validada, sin afirmar si está mergeada ni citar número de PR, porque ese estado se consulta en Git.
- RF-8: CUANDO la retro esté commiteada, `commands/sdd-retro.md` DEBE indicar que sus cambios los revisa el usuario antes de confirmar el PR, sin auditoría de `reviewer`.

### Apertura del PR

- RF-9: CUANDO la retro esté commiteada, `commands/sdd-retro.md` DEBE indicar que el PR se abra solo con la confirmación explícita del usuario.
- RF-10: El sistema DEBE ubicar en la fila `sdd-retro` de la tabla de `roles/coordinator.md`, y ya no en la fila `sdd-validate`, la delegación del push y del PR a `implementer`, solo con confirmación.
- RF-11: MIENTRAS el PR esté abierto, `roles/coordinator.md` DEBE exigir la confirmación explícita del usuario para cada push posterior.

### Cambios durante la revisión del PR

- RF-12: CUANDO la revisión del PR obligue a cambiar la implementación, `commands/sdd-validate.md` DEBE indicar que se repita `/sdd-validate`.
- RF-13: MIENTRAS no haya un nuevo `VEREDICTO: APROBADO` posterior a ese cambio, `commands/sdd-validate.md` DEBE indicar que el PR no se mergea.
- RF-14: CUANDO se revalide con la retro ya commiteada, `commands/sdd-validate.md` DEBE indicar que los commits de la retro quedan fuera de la auditoría.
- RF-15: CUANDO una revalidación termine en `VEREDICTO: APROBADO` con el PR ya abierto, `commands/sdd-validate.md` DEBE indicar que se continúe en ese mismo PR.
- RF-16: CUANDO una revalidación termine en `VEREDICTO: APROBADO` con el PR ya abierto, `commands/sdd-validate.md` DEBE indicar que `docs/memory.md` se actualice solo si cambió lo registrado.
- RF-17: CUANDO la revisión del PR obligue a cambios que alteren lo registrado por la retro, `commands/sdd-retro.md` DEBE indicar que `docs/memory.md` se actualice en la misma rama antes del merge.

## Requisitos no funcionales

- RNF-1: Cada plantilla modificada y su copia aplicada DEBEN ser equivalentes, salvo los marcadores `{{...}}` reemplazados y el contenido propio de este repositorio.
- RNF-2: `commands/sdd-validate.md` y la sección Git de `AGENTS.template.md` y `AGENTS.md` DEBEN conservar la regla de que validar no autoriza merge ni deploy.
- RNF-3: `commands/sdd-retro.md` DEBE conservar la regla de que la retro no modifica código fuente.
- RNF-4: `commands/sdd-retro.md` DEBE conservar la regla de que los cambios a `docs/constitution.md` se proponen y esperan aprobación.
- RNF-5: La primera frase descriptiva de `commands/sdd-validate.md` y `commands/sdd-retro.md` NO DEBE cambiar, porque es la descripción que copian los adaptadores.
- RNF-6: Los adaptadores por herramienta (`.claude/`, `.opencode/`, `.gemini/` y los módulos de `skills/agent-harness/assets/` distintos de `nucleo/`) NO DEBEN cambiar.
- RNF-7: El texto nuevo o modificado DEBE estar en español y mantener el estilo conciso existente, salvo la prosa en inglés que ya tiene `CLAUDE.md`.

## Casos de error

- CE-1: SI la validación termina en `VEREDICTO: CAMBIOS NECESARIOS`, ENTONCES `commands/sdd-validate.md` DEBE indicar que no se avance a la retro ni a la apertura del PR.
- CE-2: SI no consta en la conversación, ni lo confirma el usuario, un `VEREDICTO: APROBADO` posterior al último cambio de implementación, ENTONCES `commands/sdd-retro.md` DEBE indicar que se frene sin escribir cambios y se informe el motivo.
- CE-3: SI la rama actual no es la `feat/NNN-nombre` de la funcionalidad, ENTONCES `commands/sdd-retro.md` DEBE indicar que se frene sin escribir cambios.

## Fuera de alcance

- Qué hacer si la rama de la funcionalidad ya se mergeó sin retro: el usuario definió que no debería suceder, así que no se documenta camino alternativo ni excepción.
- Reescribir el historial de Git, las specs anteriores o las entradas históricas de `docs/memory.md`.
- Migrar repositorios ya inicializados con una versión anterior de la skill.
- Cambiar la estrategia de merge o la promoción de la rama de integración a la principal.

## Preguntas abiertas

Ninguna.

# Spec 007: Clasificar cada pedido antes de empezar
Estado: aprobada

## Problema y objetivo

Hoy todo cambio de código exige el ciclo completo: spec, plan, tareas, validación y retro. Para un texto mal escrito o un bug de causa clara es desproporcionado, y lleva a saltearse el flujo.

El objetivo es que el coordinador clasifique cada pedido de cambio, antes de empezar, en uno de dos caminos:

- **Ajuste simple:** un ciclo corto con el comando nuevo `/sdd-fix`, sin carpeta en `specs/`.
- **SDD completo:** el flujo actual, desde `/sdd-spec`.

Los dos conservan la aprobación humana, la suite en verde y el PR. Además, las reglas de Git se alinean con el uso real: integración por merge commit y una excepción acotada para anotar ideas en `docs/todo.md`.

## Usuarios

- Quien mantiene este repositorio y pide cambios de distinto tamaño.
- Quien inicializa otro repositorio con la skill `agent-harness` y recibe el flujo desde el núcleo.

## Requisitos funcionales

Salvo que se indique otra cosa, cada requisito rige para la plantilla en `skills/agent-harness/assets/nucleo/` y para su copia aplicada en este repositorio. "`AGENTS.md`" incluye a `AGENTS.template.md`.

### Clasificación, en `AGENTS.md`

- RF-1: CUANDO el usuario pida un cambio, `AGENTS.md` DEBE indicar que se clasifique como ajuste simple o SDD completo.
- RF-2: CUANDO el pedido esté clasificado, `AGENTS.md` DEBE indicar que se explique el motivo en una línea y no se empiece ningún camino hasta que el usuario confirme; el silencio no es confirmación.
- RF-3: CUANDO la clasificación como ajuste simple y su propuesta se presenten en el mismo mensaje, `AGENTS.md` DEBE indicar que una sola respuesta del usuario puede confirmar las dos.
- RF-4: `AGENTS.md` DEBE indicar, junto a la clasificación, el archivo que se sigue en cada camino aunque el usuario no haya escrito el comando: `.agents/commands/sdd-fix.md`, leído antes de redactar la propuesta, o `.agents/commands/sdd-spec.md`.
- RF-5: `AGENTS.md` DEBE definir el ajuste simple como el que no cambia el comportamiento esperado: textos, estilos, documentación, refactor, configuración, o un bug con causa clara y alcance acotado.
- RF-6: `AGENTS.md` DEBE reservar el SDD completo para comportamiento nuevo, contratos de API, esquemas de datos, seguridad, dependencias nuevas o requisitos ambiguos, y para los casos de duda, sin decidir solo por la cantidad de líneas.
- RF-7: `AGENTS.md` DEBE excluir de la clasificación las consultas y pedidos de solo lectura, las anotaciones en `docs/todo.md`, los comandos `/sdd-*` invocados por el usuario y el trabajo de una spec en curso.
- RF-8: La regla de clasificación DEBE estar fuera de la sección `## Git` de `AGENTS.md`, para que siga vigente en repositorios sin Git.

### Procedimiento, en `commands/sdd-fix.md`

- RF-9: El sistema DEBE incluir el comando `/sdd-fix` en el núcleo, con su adaptador en `.claude/commands/`, `.opencode/commands/` y `.gemini/commands/` de este repositorio.
- RF-10: MIENTRAS el usuario no haya aprobado una propuesta breve, presentada en la conversación (qué cambia, en qué archivos y cómo se verifica), `commands/sdd-fix.md` DEBE indicar que no se cree la rama ni se modifiquen archivos.
- RF-11: CUANDO la propuesta esté aprobada, `commands/sdd-fix.md` DEBE indicar que se cree una rama nueva desde la rama de integración: `fix/...` si corrige un bug, `chore/...` en los demás casos.
- RF-12: `commands/sdd-fix.md` DEBE definir, como único lugar del núcleo, que un ajuste "toca código" si cambia código, estilos, tests, configuración o instrucciones que ejecuta una IA (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.agents/`, skills y `docs/constitution.md`). No lo toca si solo cambia el resto de la documentación, o la redacción de un texto, visible o interno, sin alterar comportamiento ni instrucciones.
- RF-13: CUANDO el ajuste corrija un bug, `commands/sdd-fix.md` DEBE exigir un test que lo reproduzca y falle antes de la corrección.
- RF-14: CUANDO el ajuste toque código sin corregir un bug (estilos, refactor, configuración), `commands/sdd-fix.md` DEBE exigir la suite en verde también antes del cambio, sin pedir un test nuevo que falle.
- RF-15: CUANDO el cambio esté hecho, `commands/sdd-fix.md` DEBE exigir la suite completa en verde antes del commit, salvo en el commit de avance de CE-12.
- RF-16: Solo CUANDO el ajuste toque código, `commands/sdd-fix.md` DEBE exigir un `VEREDICTO: APROBADO` de `reviewer` posterior al último cambio de código, antes de dar el ajuste por listo o de continuar con un PR abierto; en los demás casos alcanza con la revisión del usuario.
- RF-17: `commands/sdd-fix.md` DEBE indicar que el texto completo de la propuesta aprobada se incluya en cada encargo a `implementer` y a `reviewer`, y en la descripción del PR.
- RF-18: CUANDO el ajuste esté listo, `commands/sdd-fix.md` DEBE indicar que el push y el PR hacia la rama de integración se hagan solo con la confirmación explícita del usuario.
- RF-19: `commands/sdd-fix.md` DEBE limitar la actualización del contexto, hecha en la misma rama, a eliminar de `docs/todo.md` el ítem resuelto y a registrar en `docs/memory.md` una decisión o un aprendizaje, solo si los hay.
- RF-20: DONDE el repositorio no tenga Git, `commands/sdd-fix.md` DEBE indicar que se omitan rama, commit, push y PR, y se mantenga el resto del procedimiento.
- RF-21: DONDE el repositorio no tenga Git, `commands/sdd-fix.md` DEBE indicar que `reviewer` audite los archivos nombrados en la propuesta.

### Roles y otros comandos

- RF-22: La tabla de `roles/coordinator.md` DEBE incluir la fila `sdd-fix`: propuesta y aprobación a cargo del coordinador; comprobaciones de Git, rama, ajuste, commits, push y PR delegados a `implementer`; auditoría a `reviewer` si toca código.
- RF-23: DONDE la herramienta no tenga subagentes, `roles/coordinator.md` DEBE extender a la auditoría de `sdd-fix` la recomendación de usar una sesión nueva u otra IA.
- RF-24: CUANDO el encargo sea un ajuste simple, `roles/implementer.md` DEBE indicar que se siga la propuesta aprobada y `commands/sdd-fix.md`, en la rama `fix/...` o `chore/...`, en lugar de la spec, el plan, las tareas y la rama `feat/NNN-nombre`.
- RF-25: CUANDO audite un ajuste simple, `roles/reviewer.md` DEBE indicar que se compare contra la propuesta aprobada, en lugar de la spec y sus RF.
- RF-26: CUANDO compruebe si hay ramas locales sin mergear, `commands/sdd-plan.md` DEBE exceptuar las que el usuario decidió conservar sin integrar, para que un ajuste pasado a spec (CE-3) no bloquee el plan.

### Reglas generales

- RF-27: El principio 1 de `docs/constitution.md` y el guardarraíl de `AGENTS.md` sobre código sin spec DEBEN admitir como única excepción el ajuste simple con propuesta aprobada.
- RF-28: El principio 4 de `docs/constitution.md` y el guardarraíl "SIEMPRE: test antes que código" de `AGENTS.md` DEBEN exigir el test que falla primero para comportamiento nuevo y bugs, admitir los tests existentes en verde antes y después cuando se toca código sin cambiar el comportamiento, y conformarse con la verificación final cuando no se toca código.
- RF-29: El principio 6 de `docs/constitution.md` y la sección Git de `AGENTS.md` DEBEN limitar los commits en 2 niveles al SDD completo e indicar para el ajuste simple el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`.
- RF-30: La sección Git de `AGENTS.md` DEBE definir las ramas de trabajo como `feat/NNN-nombre` (SDD completo), `fix/...` (bugs) y `chore/...` (demás ajustes simples).
- RF-31: La sección Git de `AGENTS.md` DEBE indicar que los PR se integran con merge commit, en lugar de squash, para conservar los commits por tarea y por requisito.
- RF-32: La sección Git de `AGENTS.md` DEBE limitar la secuencia validación → retro → PR al SDD completo.
- RF-33: El principio 5 de `docs/constitution.md`, la sección Git de `AGENTS.md` y `roles/implementer.md` DEBEN admitir como única excepción a la rama y el PR un commit que solo toque `docs/todo.md`, directo a la rama de integración, con el commit y el push hechos cada uno a pedido explícito del usuario.
- RF-34: DONDE el repositorio no tenga rama de integración, la regla de fusión "Sin rama de integración" de `skills/agent-harness/SKILL.md` DEBE indicar que se quite la excepción de `docs/todo.md` de todos los archivos generados que la incluyen, para no habilitar commits directos a la principal.
- RF-35: El principio 5 de `docs/constitution.md` DEBE exigir un PR aprobado por el usuario, en lugar de "PR validado", porque un ajuste sin código no pasa por `reviewer`.
- RF-36: El encabezado de `docs/todo.md` DEBE indicar que cada ítem se clasifica y pasa por `/sdd-spec` o `/sdd-fix`.

### Documentación de este repositorio

- RF-37: `README.md` y `CLAUDE.md` DEBEN mencionar, junto al flujo completo, que los ajustes simples van por `/sdd-fix`.

### Enmienda tras la T5

- RF-38: CUANDO el ajuste no toque código, `commands/sdd-fix.md` DEBE indicar que alcanza con la verificación final, sin comprobar la suite antes del cambio.
- RF-39: La sección Git de `AGENTS.md` DEBE indicar que los cambios de `/sdd-constitution` y las anotaciones sueltas en `docs/todo.md` que no vayan directo a la rama de integración van por una rama `chore/...` y PR, con commits `chore: ...`.
- RF-40: CUANDO se vayan a tocar `docs/todo.md` o `docs/memory.md`, `commands/sdd-fix.md` DEBE exigir que se nombren en la propuesta o, si surgen después, que se sumen a ella con el OK del usuario.
- RF-41: DONDE el repositorio tenga Git, `commands/sdd-fix.md` DEBE indicar que `reviewer` audite el diff de la rama del ajuste contra la rama de integración.
- RF-42: DONDE el repositorio no tenga Git, la regla de fusión "Sin Git" de `skills/agent-harness/SKILL.md` DEBE indicar que se quite la excepción de `docs/todo.md` de `docs/constitution.md` y de `.agents/roles/implementer.md`.
- RF-43: El principio 4 de `docs/constitution.md` y el guardarraíl "SIEMPRE" de `AGENTS.md` DEBEN admitir la suite en rojo solo en una rama que se conserva sin integrar, para no contradecir a CE-12.
- RF-44: `roles/implementer.md` DEBE limitar la rama `feat/NNN-nombre` al SDD completo y remitir los demás cambios a la rama que indica la sección Git de `AGENTS.md`.

## Requisitos no funcionales

- RNF-1: Cada plantilla modificada o creada y su copia aplicada DEBEN ser equivalentes, salvo los marcadores `{{...}}` reemplazados y el contenido propio de este repositorio.
- RNF-2: `AGENTS.template.md` y `AGENTS.md` DEBEN quedar en menos de 40 líneas cada uno.
- RNF-3: Las plantillas de adaptador y los adaptadores ya existentes NO DEBEN cambiar.
- RNF-4: La constitución DEBE conservar la cantidad y la numeración de sus principios.
- RNF-5: `commands/sdd-fix.md` y la sección Git de `AGENTS.md` DEBEN indicar que ninguna aprobación, validación ni auditoría autoriza merge ni deploy, en ninguno de los dos caminos.
- RNF-6: El texto nuevo o modificado DEBE estar en español y mantener el estilo conciso existente, salvo la prosa en inglés que ya tiene `CLAUDE.md`.

## Casos de error

- CE-1: SI el pedido se clasificó como ajuste simple y el usuario prefiere SDD completo, ENTONCES `AGENTS.md` DEBE indicar que se siga SDD completo sin discutirlo.
- CE-2: SI el ajuste excede la propuesta aprobada o se cumple un criterio de SDD completo, aunque el usuario haya invocado `/sdd-fix`, ENTONCES `commands/sdd-fix.md` DEBE indicar que se frene, sin descartar lo hecho, y se proponga pasarlo a `/sdd-spec`.
- CE-3: SI un ajuste con rama ya creada pasa a spec, ENTONCES `commands/sdd-fix.md` DEBE indicar que se pregunte al usuario si esa rama se conserva sin integrar o se descarta, antes de crear `feat/NNN-nombre`.
- CE-4: SI el usuario insiste con el ajuste simple aunque se cumpla un criterio de SDD completo, ENTONCES `commands/sdd-fix.md` DEBE indicar que solo se continúe con una propuesta de alcance menor, aprobada, en la que ningún criterio aplique.
- CE-5: SI la rama de integración no coincide con la del remoto (atrasada, adelantada o divergente), o hay remoto y no se puede comprobar, ENTONCES `commands/sdd-fix.md` DEBE indicar que se avise y se frene antes de ramificar.
- CE-6: SI hay cambios previos del usuario sin commitear, ENTONCES `commands/sdd-fix.md` DEBE indicar que queden intactos y fuera de los commits del ajuste.
- CE-7: SI el ajuste necesita modificar un archivo con cambios previos sin commitear, o esos cambios impiden crear la rama, ENTONCES `commands/sdd-fix.md` DEBE indicar que se frene y se consulte al usuario, sin usar `git stash` por cuenta propia.
- CE-8: SI la suite ya está en rojo por un motivo ajeno al ajuste, ENTONCES `commands/sdd-fix.md` DEBE indicar que se frene y se consulte al usuario.
- CE-9: SI la auditoría termina en `VEREDICTO: CAMBIOS NECESARIOS`, ENTONCES `commands/sdd-fix.md` DEBE indicar que se corrija dentro de la propuesta aprobada y se audite de nuevo.
- CE-10: SI el repositorio no tiene suite automatizada, ENTONCES `commands/sdd-fix.md` DEBE pedir, en lugar del test y la suite, una comprobación reproducible definida en la propuesta, que falle antes del cambio si corrige un bug y pase después en todos los casos.
- CE-11: SI `reviewer` no puede ejecutar esa comprobación, ENTONCES `roles/reviewer.md` DEBE indicar que lo informe y la contraste leyendo los archivos.
- CE-12: SI el ajuste pasa a spec, su rama se conserva y tiene cambios del ajuste sin commitear, ENTONCES `commands/sdd-fix.md` DEBE indicar que, con el OK del usuario, se haga en ella un commit de avance antes de crear `feat/NNN-nombre`, aunque la suite no esté en verde, porque esa rama no se integra.
- CE-13: SI la rama del ajuste se descarta, ENTONCES `commands/sdd-fix.md` DEBE exigir el OK explícito del usuario para borrarla con sus cambios.
- CE-14: SI el ajuste sigue con un alcance menor, ENTONCES `commands/sdd-fix.md` DEBE indicar que lo ya hecho que sobra se quite solo con el OK del usuario.
- CE-15: SI se frenó antes de crear la rama y de modificar archivos, ENTONCES `commands/sdd-fix.md` DEBE indicar que no hay nada que guardar ni descartar y se siga con el camino elegido.

## Fuera de alcance

- Migrar repositorios ya inicializados con una versión anterior de la skill.
- El comando `/sdd-resume` y la detección o migración de bitácora.
- Fijar el mensaje de commit de la retro.
- Registrar qué ramas se conservaron sin integrar y detectar cambios previos en repositorios sin Git.
- Evitar que un commit de `docs/todo.md` sin push frene `/sdd-fix` (CE-5).
- Configurar protecciones de rama o el método de merge en GitHub.
- Reescribir el historial de Git, las specs anteriores o las entradas históricas de `docs/memory.md`.

## Preguntas abiertas

Ninguna.

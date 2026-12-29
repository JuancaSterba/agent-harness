# /sdd-fix

Resuelve un ajuste simple sin spec, con propuesta aprobada y PR.

Argumentos: qué hay que ajustar.

Un ajuste **toca código** si cambia código, estilos, tests, configuración o instrucciones que ejecuta una IA (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.agents/`, skills y `docs/constitution.md`). No lo toca si solo cambia el resto de la documentación, o la redacción de un texto, visible o interno, sin alterar comportamiento ni instrucciones.

En cualquier paso, si el ajuste excede la propuesta aprobada o cumple un criterio de SDD completo de `AGENTS.md`, aunque el usuario haya invocado `/sdd-fix`, frená sin descartar lo hecho y proponé pasarlo a `/sdd-spec`:

- Si el usuario insiste con el ajuste simple, continuá solo con una propuesta de alcance menor, aprobada, en la que ningún criterio aplique. Lo ya hecho que sobra se quita solo con su OK.
- Si pasa a spec con la rama ya creada, preguntale si esa rama se conserva sin integrar o se descarta, antes de crear `feat/NNN-nombre`. Si se conserva y tiene cambios del ajuste sin commitear, con su OK hacé en ella un commit de avance, aunque la suite no esté en verde: esa rama no se integra. Si se descarta, borrala con sus cambios solo con su OK explícito.
- Si frenaste antes de crear la rama y de modificar archivos, no hay nada que guardar ni descartar: seguí con el camino elegido.

Si el repositorio no tiene Git, omití rama, commit, push y PR, y mantené el resto; `reviewer` audita los archivos nombrados en la propuesta.

1. Presentá en la conversación una propuesta breve: qué cambia, en qué archivos y cómo se verifica. Si se van a tocar `docs/todo.md` o `docs/memory.md`, nombralos ahí; si surgen después, sumalos con el OK del usuario. No crees la rama ni modifiques archivos hasta que el usuario la apruebe. Incluí su texto completo en cada encargo a `implementer` y a `reviewer`, y en la descripción del PR.
2. Antes de ramificar, si hay remoto, corré `git fetch` y compará `develop` con `origin/develop`. Si no coinciden (atrasada, adelantada o divergente) o no podés comprobarlo, avisá y frená.
3. Los cambios previos del usuario sin commitear quedan intactos y fuera de los commits del ajuste. Si están en un archivo que necesitás modificar o impiden crear la rama, frená y consultá, sin usar `git stash` por tu cuenta.
4. Creá una rama nueva desde `develop`: `fix/...` si corrige un bug, `chore/...` en los demás casos.
5. Prepará la verificación antes de cambiar nada. Suite: `No hay suite automatizada; verificar a mano con el Paso 5 de SKILL.md (marcadores, sintaxis y rama de integración)`.
   - Si corrige un bug, escribí un test que lo reproduzca y comprobá que falla.
   - Si toca código sin corregir un bug (estilos, refactor, configuración), comprobá que la suite está en verde; no hace falta un test nuevo que falle.
   - Si no toca código, alcanza con la verificación final del paso 7.
   - Si la suite ya está en rojo por un motivo ajeno al ajuste, frená y consultá.
   - Si no hay suite automatizada, usá en lugar del test y la suite una comprobación reproducible definida en la propuesta: falla antes del cambio si corrige un bug, y pasa después en todos los casos.
6. Hacé solo el cambio aprobado. Del contexto, actualizá en la misma rama únicamente lo que corresponda: eliminá de `docs/todo.md` el ítem resuelto y registrá en `docs/memory.md` una decisión o un aprendizaje, solo si los hay.
7. Corré la suite completa y, con todo en verde, commiteá nombrando los archivos uno por uno.
8. Solo si toca código, pedí la auditoría de `reviewer`: hace falta un `VEREDICTO: APROBADO` posterior al último cambio de código antes de dar el ajuste por listo o de continuar con un PR abierto. `reviewer` audita `git diff develop...HEAD`. Si el veredicto es `VEREDICTO: CAMBIOS NECESARIOS`, corregí dentro de la propuesta aprobada y auditá de nuevo. En los demás casos alcanza con la revisión del usuario.
9. Con el ajuste listo, hacé el push y abrí el PR hacia `develop` solo con la confirmación explícita del usuario.

Ninguna aprobación, validación ni auditoría autoriza merge ni deploy.

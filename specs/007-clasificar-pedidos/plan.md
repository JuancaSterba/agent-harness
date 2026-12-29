# Plan 007
Estado: aprobado
Rama: feat/007-clasificar-pedidos. Base del PR: develop

La promoción a `main` va en un PR separado.

## Arquitectura y archivos afectados

La regla de clasificar vive en `AGENTS.md`, que se lee siempre; el procedimiento, en el comando nuevo `sdd-fix.md`. Roles, constitución y `sdd-plan.md` solo se ajustan donde hoy contradicen ese camino. Cada archivo del núcleo se edita dos veces: la plantilla en `skills/agent-harness/assets/nucleo/` y su copia aplicada.

| Archivo (plantilla / copia) | Acción | Cubre |
|---|---|---|
| `commands/sdd-fix.md` / `.agents/commands/sdd-fix.md` | crear | RF-9 a RF-21, RF-38, RF-40, RF-41, RNF-5, CE-2 a CE-10, CE-12 a CE-15 |
| `.claude/commands/sdd-fix.md`, `.opencode/commands/sdd-fix.md`, `.gemini/commands/sdd-fix.toml` (sin plantilla propia: salen de las existentes) | crear | RF-9 |
| `AGENTS.template.md` / `AGENTS.md` | editar | RF-1 a RF-8, RF-27 a RF-33, RF-39, RF-43, RNF-2, RNF-5, CE-1 |
| `docs/constitution.md` / `docs/constitution.md` | editar | RF-27 a RF-29, RF-33, RF-35, RF-43, RNF-4 |
| `roles/coordinator.md` / `.agents/roles/coordinator.md` | editar | RF-22, RF-23 |
| `roles/implementer.md` / `.agents/roles/implementer.md` | editar | RF-24, RF-33, RF-44 |
| `roles/reviewer.md` / `.agents/roles/reviewer.md` | editar | RF-25, CE-11 |
| `commands/sdd-plan.md` / `.agents/commands/sdd-plan.md` | editar | RF-26 |
| `docs/todo.md` / `docs/todo.md` | editar encabezado | RF-36 |
| `skills/agent-harness/SKILL.md` (sin copia) | editar | RF-34, RF-42 |
| `README.md` y `CLAUDE.md` (raíz, sin plantilla) | editar | RF-37 |

RNF-1, RNF-3 y RNF-6 alcanzan a todos. No cambian los demás comandos, `roles/planner.md`, el método ni las referencias por herramienta: nombran los comandos de forma genérica o solo rigen para el SDD completo.

En los textos que siguen, la copia lleva `develop`, `main` y el comando de tests de este repositorio en lugar de los marcadores.

### `commands/sdd-fix.md` (completo, nuevo)

```markdown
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
2. Antes de ramificar, si hay remoto, corré `git fetch` y compará `{{RAMA_INTEGRACION}}` con `origin/{{RAMA_INTEGRACION}}`. Si no coinciden (atrasada, adelantada o divergente) o no podés comprobarlo, avisá y frená.
3. Los cambios previos del usuario sin commitear quedan intactos y fuera de los commits del ajuste. Si están en un archivo que necesitás modificar o impiden crear la rama, frená y consultá, sin usar `git stash` por tu cuenta.
4. Creá una rama nueva desde `{{RAMA_INTEGRACION}}`: `fix/...` si corrige un bug, `chore/...` en los demás casos.
5. Prepará la verificación antes de cambiar nada. Suite: `{{CMD_TESTS}}`.
   - Si corrige un bug, escribí un test que lo reproduzca y comprobá que falla.
   - Si toca código sin corregir un bug (estilos, refactor, configuración), comprobá que la suite está en verde; no hace falta un test nuevo que falle.
   - Si no toca código, alcanza con la verificación final del paso 7.
   - Si la suite ya está en rojo por un motivo ajeno al ajuste, frená y consultá.
   - Si no hay suite automatizada, usá en lugar del test y la suite una comprobación reproducible definida en la propuesta: falla antes del cambio si corrige un bug, y pasa después en todos los casos.
6. Hacé solo el cambio aprobado. Del contexto, actualizá en la misma rama únicamente lo que corresponda: eliminá de `docs/todo.md` el ítem resuelto y registrá en `docs/memory.md` una decisión o un aprendizaje, solo si los hay.
7. Corré la suite completa y, con todo en verde, commiteá nombrando los archivos uno por uno.
8. Solo si toca código, pedí la auditoría de `reviewer`: hace falta un `VEREDICTO: APROBADO` posterior al último cambio de código antes de dar el ajuste por listo o de continuar con un PR abierto. `reviewer` audita `git diff {{RAMA_INTEGRACION}}...HEAD`. Si el veredicto es `VEREDICTO: CAMBIOS NECESARIOS`, corregí dentro de la propuesta aprobada y auditá de nuevo. En los demás casos alcanza con la revisión del usuario.
9. Con el ajuste listo, hacé el push y abrí el PR hacia `{{RAMA_INTEGRACION}}` solo con la confirmación explícita del usuario.

Ninguna aprobación, validación ni auditoría autoriza merge ni deploy.
```

El prefijo de los commits no se repite acá: lo fija la sección Git de `AGENTS.md` (RF-29).

### Adaptadores nuevos

`.claude/commands/sdd-fix.md`:

```markdown
---
description: Resuelve un ajuste simple sin spec, con propuesta aprobada y PR.
disable-model-invocation: true
---

Argumentos: $ARGUMENTS

Actuá según `.agents/roles/coordinator.md` y seguí los pasos de `.agents/commands/sdd-fix.md`.
```

`.opencode/commands/sdd-fix.md`:

```markdown
---
description: Resuelve un ajuste simple sin spec, con propuesta aprobada y PR.
agent: coordinator
---

Argumentos: $ARGUMENTS

Rama actual: !`git branch --show-current`

Actuá según `.agents/roles/coordinator.md` y seguí los pasos de `.agents/commands/sdd-fix.md`.
```

`.gemini/commands/sdd-fix.toml`:

```toml
description = "Resuelve un ajuste simple sin spec, con propuesta aprobada y PR."
prompt = """
Argumentos: {{args}}

Actuá según `.agents/roles/coordinator.md` y seguí los pasos de `.agents/commands/sdd-fix.md`.
"""
```

### `AGENTS.template.md` y `AGENTS.md`

Sección nueva entre `## Contexto` y `## Flujo SDD`, seguida de una línea en blanco. Idéntica en ambos:

```markdown
## Clasificar antes de empezar
- Todo pedido de cambio se clasifica como ajuste simple o SDD completo. Explicá el motivo en una línea y no empieces hasta que el usuario confirme; el silencio no es confirmación. Si prefiere SDD completo, seguilo sin discutirlo.
- Ajuste simple: no cambia el comportamiento esperado (textos, estilos, documentación, refactor, configuración, o un bug con causa clara y alcance acotado). Seguí `.agents/commands/sdd-fix.md`, leído antes de redactar la propuesta; si la presentás en el mismo mensaje que la clasificación, una sola respuesta puede confirmar las dos.
- SDD completo: comportamiento nuevo, contratos de API, esquemas de datos, seguridad, dependencias nuevas, requisitos ambiguos o cualquier duda; no decidas solo por la cantidad de líneas. Seguí `.agents/commands/sdd-spec.md`.
- No se clasifican: las consultas y pedidos de solo lectura, las anotaciones en `docs/todo.md`, los comandos `/sdd-*` invocados por el usuario ni el trabajo de una spec en curso.
```

Sección Git: la primera viñeta no cambia; las otras tres se reemplazan por estas cuatro:

```markdown
- Prohibido commit, push o merge directo a esas ramas: todo entra por PR aprobado y con merge commit, para conservar los commits por tarea y por requisito. Única excepción: un commit que solo toque `docs/todo.md` va directo a `{{RAMA_INTEGRACION}}`, con el commit y el push hechos cada uno a pedido explícito del usuario.
- SDD completo: rama `feat/NNN-nombre` y commits en 2 niveles, `task: ...` por tarea y `feat: cumple RF-x` al completar un requisito.
- Ajuste simple: rama `fix/...` (bugs) o `chore/...` (los demás), con commits que usan el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`. También van por `chore/...` y PR, con commits `chore: ...`, los cambios de `/sdd-constitution` y las anotaciones sueltas en `docs/todo.md` que no vayan directo a la rama de integración.
- En SDD completo, validar habilita la retro, y el PR se abre después de ella. En los dos caminos, ninguna aprobación, validación ni auditoría autoriza merge ni deploy.
```

Guardarraíles, primera y tercera viñeta:

```markdown
- SIEMPRE: test que falla primero para comportamiento nuevo y bugs; si se toca código sin cambiar el comportamiento, tests existentes en verde antes y después; si no se toca código, alcanza con la verificación final. La suite completa termina en verde, salvo en una rama que se conserva sin integrar.
- PROHIBIDO: código sin spec aprobada, salvo un ajuste simple con propuesta aprobada; secretos, tokens o credenciales.
```

**Conteo:** 32 líneas hoy + 6 de la sección nueva + 1 en Git = **39 líneas**, en la plantilla y en la copia.

### `docs/constitution.md`

Principios 1, 4 y 5, idénticos en ambos salvo marcadores:

```markdown
1. **La spec manda:** no hay código sin spec aprobada; la única excepción es un ajuste simple con propuesta aprobada. Ante dudas o contradicciones, la IA frena y pregunta.
4. **TDD estricto:** para comportamiento nuevo y bugs, primero un test que falla, después el código mínimo. Si se toca código sin cambiar el comportamiento, alcanzan los tests existentes en verde antes y después; si no se toca código, alcanza con la verificación final. No se aceptan tests rotos, salvo en una rama que se conserva sin integrar.
5. **Ramas protegidas:** nada entra directo a `{{RAMA_PRINCIPAL}}` ni a `{{RAMA_INTEGRACION}}`; todo pasa por un PR aprobado por el usuario. Única excepción: un commit que solo toque `docs/todo.md` va directo a `{{RAMA_INTEGRACION}}`, con el commit y el push hechos cada uno a pedido explícito del usuario.
```

Principio 6 en la plantilla:

```markdown
6. **Commits en 2 niveles:** en SDD completo, `task:` por tarea y `feat: cumple RF-x` por requisito. El ajuste simple usa el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`.
```

Principio 6 en este repositorio, que conserva su texto propio sobre `/sdd-implement`:

```markdown
6. **Commits en 2 niveles:** en SDD completo, `task:` por tarea y `feat: cumple RF-x` por requisito. El propio `/sdd-implement` determina el cierre automáticamente a partir de la asociación tarea-RF en `tasks.md`, y hace el commit `feat: cumple RF-x` en la rama de feature sin depender de que quien encarga la tarea lo mencione. Quien encarga puede igual indicarlo como refuerzo, pero ya no es obligatorio para que el commit se haga. El ajuste simple usa el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`.
```

Los principios 2, 3 y 7 no cambian.

### `roles/coordinator.md` (idéntico en ambos)

Fila nueva, primera de la tabla:

```markdown
| sdd-fix | propuesta y aprobación | comprobaciones de Git, rama, ajuste y commits a implementer; auditoría a reviewer si toca código; push y PR a implementer, solo con confirmación |
```

En "Si la herramienta no tiene subagentes", la segunda oración queda:

```markdown
Para `sdd-validate` y para la auditoría de `sdd-fix`, recomendá una sesión nueva o, mejor, otra IA: quien escribió el código no es buen auditor de su propio trabajo.
```

### `roles/implementer.md`

Primera viñeta nueva, y reemplazo de la viñeta de la rama:

```markdown
- En un ajuste simple, seguí la propuesta aprobada y `.agents/commands/sdd-fix.md`, incluidas sus reglas de tests, en la rama `fix/...` o `chore/...`, en lugar de la spec, el plan, las tareas y la rama `feat/NNN-nombre`.
- En SDD completo, trabajá en `feat/NNN-nombre`; los demás cambios van en la rama que indica la sección Git de `AGENTS.md`. Nunca commitees en `{{RAMA_INTEGRACION}}` ni en `{{RAMA_PRINCIPAL}}`. Única excepción: un commit que solo toque `docs/todo.md` va directo a `{{RAMA_INTEGRACION}}`, con el commit y el push hechos cada uno a pedido explícito del usuario.
```

### `roles/reviewer.md` (idéntico en ambos)

Viñeta nueva, después de "Verificá que cada RF...":

```markdown
- En un ajuste simple, compará contra la propuesta aprobada que viene en el encargo, en lugar de la spec y sus RF. Si no podés ejecutar su comprobación, informalo y contrastala leyendo los archivos.
```

### `commands/sdd-plan.md`

En el paso 2, solo cambia este tramo:

```markdown
que ninguna tiene commits sin mergear, salvo las que el usuario decidió conservar sin integrar; si hay remoto configurado,
```

### `docs/todo.md` (solo la línea 3, idéntica en ambos)

```markdown
Ideas y deuda técnica. No implementar nada de acá de forma espontánea: cada ítem se clasifica y pasa por `/sdd-spec` o `/sdd-fix`. Lo que se resuelve o pasa a spec se elimina.
```

El ítem que originó esta spec lo elimina la retro, no la implementación.

### `skills/agent-harness/SKILL.md`, regla "Sin rama de integración"

```markdown
- **Sin rama de integración:** quitá la promoción entre ramas y usá la principal como base de los PR. Quitá también la excepción de `docs/todo.md` de todos los archivos generados que la incluyen (`AGENTS.md`, `docs/constitution.md` y `.agents/roles/implementer.md`): habilitaría commits directos a la principal.
```

En la regla "Sin Git", oración nueva al final:

```markdown
Quitá también la excepción de `docs/todo.md` de `docs/constitution.md` y `.agents/roles/implementer.md`: sin Git no hay commits ni push.
```

### `README.md` y `CLAUDE.md`

`README.md`, párrafo nuevo después de la línea del ciclo:

```markdown
Antes de empezar, cada pedido se clasifica. Los ajustes simples, que no cambian el comportamiento esperado, van por un ciclo corto sin spec: `/sdd-fix`.
```

`CLAUDE.md`, oración nueva justo antes de "Four roles divide the work":

```markdown
Every change request is classified first: simple adjustments, which don't change expected behavior, take a short path through `/sdd-fix`, with no `specs/` folder.
```

### Enmienda tras la T5

Motivo: al seguir `/sdd-fix` de punta a punta aparecieron casos sin respuesta y reglas que no coincidían entre archivos. Los textos de arriba ya son los finales; la T6 aplica estos cambios sobre lo implementado, sin sumar líneas a `AGENTS.md`:

- **Ajuste que crece (CE-12 a CE-15, RF-15, RF-43):** qué se hace con lo ya hecho. El commit de avance puede quedar en rojo, y el principio 4 y el guardarraíl lo admiten solo en una rama que no se integra.
- **Ramas (RF-39, RF-44):** `implementer` deja de estar atado a `feat/NNN-nombre` fuera del SDD completo; `chore/...` y PR para `/sdd-constitution` y las anotaciones sueltas en `docs/todo.md`. "Sueltas" deja afuera las que se hacen dentro de la rama de una spec o de un ajuste.
- **Suite previa (RF-28, RF-38):** solo se exige si se toca código.
- **Lista de ajustes simples (RF-5):** suma refactor y configuración.
- **Propuesta, auditoría y repositorios sin Git (RF-40 a RF-42).**

## Datos y contratos

No hay datos ni esquemas. La primera frase de `sdd-fix.md` es la descripción que copian los adaptadores: no lleva `:` ni comillas, para no romper YAML ni TOML.

## Estrategia de tests (RF → test)

Un único bloque para Windows PowerShell 5.1, desde la raíz. Cada fallo nombra el requisito y el archivo. Se corre antes de cada tarea (sus requisitos deben aparecer como fallo) y después (ya no deben aparecer). Al terminar todas, imprime `007 OK`. Un archivo que no existe cuenta como fallo. Los patrones usan `.` en lugar de tildes para no depender de la codificación.

**Punto de partida:** corrido antes de implementar, da 125 fallos: todos los requisitos nuevos y RNF-1 solo en `sdd-fix.md`, que todavía no existe. Las demás comprobaciones de conservación pasan. Con la enmienda, antes de la T6 da 29 fallos.

```powershell
$n = 'skills/agent-harness/assets/nucleo'
$fix = "$n/commands/sdd-fix.md", '.agents/commands/sdd-fix.md'
$pla = "$n/commands/sdd-plan.md", '.agents/commands/sdd-plan.md'
$coo = "$n/roles/coordinator.md", '.agents/roles/coordinator.md'
$imp = "$n/roles/implementer.md", '.agents/roles/implementer.md'
$rev = "$n/roles/reviewer.md", '.agents/roles/reviewer.md'
$age = "$n/AGENTS.template.md", 'AGENTS.md'
$con = "$n/docs/constitution.md", 'docs/constitution.md'
$tod = "$n/docs/todo.md", 'docs/todo.md'
$ski = 'skills/agent-harness/SKILL.md'
$fallos = New-Object System.Collections.ArrayList
function Leer($f) {
  if (Test-Path $f) { (Get-Content -Raw -Encoding UTF8 $f) -replace "`r", '' } else { '' }
}
function Probar($id, $archivos, $patron, [switch]$Ausente) {
  foreach ($f in $archivos) {
    if (-not (Test-Path $f)) { [void]$fallos.Add("$id falla en $f (no existe)"); continue }
    if (((Leer $f) -cmatch $patron) -eq [bool]$Ausente) { [void]$fallos.Add("$id falla en $f") }
  }
}
# Limitan la búsqueda a una sección de AGENTS.md
$cla = '(?s)\n## Clasificar antes de empezar\n(?:(?!\n## ).)*'
$git = '(?s)\n## Git\n(?:(?!\n## ).)*'
$exc = '.nica excepci.n: un commit que solo toque `docs/todo\.md` va directo a `[^`]+`, con el commit y el push hechos cada uno a pedido expl.cito del usuario'

# --- Fallan hoy, pasan después ---
Probar 'RF-1' $age ($cla + 'Todo pedido de cambio se clasifica como ajuste simple o SDD completo')
Probar 'RF-2' $age ($cla + 'Explic. el motivo en una l.nea y no empieces hasta que el usuario confirme; el silencio no es confirmaci.n')
Probar 'RF-3' $age ($cla + 'en el mismo mensaje que la clasificaci.n, una sola respuesta puede confirmar las dos')
Probar 'RF-4 (fix)' $age ($cla + 'Segu. `\.agents/commands/sdd-fix\.md`, le.do antes de redactar la propuesta')
Probar 'RF-4 (spec)' $age ($cla + 'Segu. `\.agents/commands/sdd-spec\.md`')
Probar 'RF-5' $age ($cla + 'Ajuste simple: no cambia el comportamiento esperado \(textos, estilos, documentaci.n, refactor, configuraci.n, o un bug con causa clara y alcance acotado\)')
Probar 'RF-6' $age ($cla + 'SDD completo: comportamiento nuevo, contratos de API, esquemas de datos, seguridad, dependencias nuevas, requisitos ambiguos o cualquier duda; no decidas solo por la cantidad de l.neas')
Probar 'RF-7' $age ($cla + 'No se clasifican: las consultas y pedidos de solo lectura, las anotaciones en `docs/todo\.md`, los comandos `/sdd-\*` invocados por el usuario ni el trabajo de una spec en curso')
Probar 'RF-8' $age '(?s)\n## Clasificar antes de empezar\n.*\n## Flujo SDD\n.*\n## Git\n'
Probar 'CE-1' $age ($cla + 'Si prefiere SDD completo, seguilo sin discutirlo')

Probar 'RF-9' $fix '(?m)^Resuelve un ajuste simple sin spec, con propuesta aprobada y PR\.$'
Probar 'RF-10 (propuesta)' $fix 'propuesta breve: qu. cambia, en qu. archivos y c.mo se verifica'
Probar 'RF-10 (espera)' $fix 'No crees la rama ni modifiques archivos hasta que el usuario la apruebe'
Probar 'RF-11' $fix 'rama nueva desde `[^`]+`: `fix/\.\.\.` si corrige un bug, `chore/\.\.\.` en los dem.s casos'
Probar 'RF-12 (toca)' $fix 'si cambia c.digo, estilos, tests, configuraci.n o instrucciones que ejecuta una IA \(`AGENTS\.md`, `CLAUDE\.md`, `GEMINI\.md`, `\.agents/`, skills y `docs/constitution\.md`\)'
Probar 'RF-12 (no toca)' $fix 'No lo toca si solo cambia el resto de la documentaci.n, o la redacci.n de un texto, visible o interno, sin alterar comportamiento ni instrucciones'
Probar 'RF-13' $fix 'Si corrige un bug, escrib. un test que lo reproduzca y comprob. que falla'
Probar 'RF-14' $fix 'Si toca c.digo sin corregir un bug \(estilos, refactor, configuraci.n\), comprob. que la suite est. en verde; no hace falta un test nuevo que falle'
Probar 'RF-15' $fix 'Corr. la suite completa y, con todo en verde, commite.'
Probar 'RF-16 (auditoria)' $fix 'Solo si toca c.digo, ped. la auditor.a de `reviewer`: hace falta un `VEREDICTO: APROBADO` posterior al .ltimo cambio de c.digo antes de dar el ajuste por listo o de continuar con un PR abierto'
Probar 'RF-16 (sin codigo)' $fix 'En los dem.s casos alcanza con la revisi.n del usuario'
Probar 'RF-17' $fix 'Inclu. su texto completo en cada encargo a `implementer` y a `reviewer`, y en la descripci.n del PR'
Probar 'RF-18' $fix 'hac. el push y abr. el PR hacia `[^`]+` solo con la confirmaci.n expl.cita del usuario'
Probar 'RF-19' $fix 'en la misma rama .nicamente lo que corresponda: elimin. de `docs/todo\.md` el .tem resuelto y registr. en `docs/memory\.md` una decisi.n o un aprendizaje, solo si los hay'
Probar 'RF-20' $fix 'no tiene Git, omit. rama, commit, push y PR, y manten. el resto'
Probar 'RF-21' $fix 'no tiene Git, .*`reviewer` audita los archivos nombrados en la propuesta'
Probar 'CE-2' $fix 'si el ajuste excede la propuesta aprobada o cumple un criterio de SDD completo de `AGENTS\.md`, aunque el usuario haya invocado `/sdd-fix`, fren. sin descartar lo hecho y propon. pasarlo a `/sdd-spec`'
Probar 'CE-3' $fix 'si esa rama se conserva sin integrar o se descarta, antes de crear `feat/NNN-nombre`'
Probar 'CE-4' $fix 'insiste con el ajuste simple, continu. solo con una propuesta de alcance menor, aprobada, en la que ning.n criterio aplique'
Probar 'CE-5' $fix 'Si no coinciden \(atrasada, adelantada o divergente\) o no pod.s comprobarlo, avis. y fren.'
Probar 'CE-6' $fix 'cambios previos del usuario sin commitear quedan intactos y fuera de los commits del ajuste'
Probar 'CE-7' $fix 'archivo que necesit.s modificar o impiden crear la rama, fren. y consult., sin usar `git stash` por tu cuenta'
Probar 'CE-8' $fix 'ya est. en rojo por un motivo ajeno al ajuste, fren. y consult.'
Probar 'CE-9' $fix '`VEREDICTO: CAMBIOS NECESARIOS`, correg. dentro de la propuesta aprobada y audit. de nuevo'
Probar 'CE-10' $fix 'en lugar del test y la suite una comprobaci.n reproducible definida en la propuesta: falla antes del cambio si corrige un bug, y pasa despu.s en todos los casos'

Probar 'RF-22' $coo '(?m)^\| sdd-fix \| propuesta y aprobaci.n \| comprobaciones de Git, rama, ajuste y commits a implementer; auditor.a a reviewer si toca c.digo; push y PR a implementer, solo con confirmaci.n \|$'
Probar 'RF-23' $coo 'Para `sdd-validate` y para la auditor.a de `sdd-fix`, recomend. una sesi.n nueva o, mejor, otra IA'
Probar 'RF-24' $imp 'En un ajuste simple, segu. la propuesta aprobada y `\.agents/commands/sdd-fix\.md`.*en la rama `fix/\.\.\.` o `chore/\.\.\.`, en lugar de la spec, el plan, las tareas y la rama `feat/NNN-nombre`'
Probar 'RF-25' $rev 'En un ajuste simple, compar. contra la propuesta aprobada que viene en el encargo, en lugar de la spec y sus RF'
Probar 'CE-11' $rev 'Si no pod.s ejecutar su comprobaci.n, informalo y contrastala leyendo los archivos'
Probar 'RF-26' $pla 'ninguna tiene commits sin mergear, salvo las que el usuario decidi. conservar sin integrar'

Probar 'RF-27' $con '(?m)^1\. .*sin spec aprobada; la .nica excepci.n es un ajuste simple con propuesta aprobada'
Probar 'RF-27' $age 'PROHIBIDO: c.digo sin spec aprobada, salvo un ajuste simple con propuesta aprobada'
Probar 'RF-28' $con '(?m)^4\. .*para comportamiento nuevo y bugs, primero un test que falla.*Si se toca c.digo sin cambiar el comportamiento, alcanzan los tests existentes en verde antes y despu.s; si no se toca c.digo, alcanza con la verificaci.n final'
Probar 'RF-28' $age 'SIEMPRE: test que falla primero para comportamiento nuevo y bugs; si se toca c.digo sin cambiar el comportamiento, tests existentes en verde antes y despu.s; si no se toca c.digo, alcanza con la verificaci.n final'
Probar 'RF-29' $con '(?m)^6\. .*en SDD completo, `task:` por tarea.*El ajuste simple usa el prefijo de su rama, `fix: \.\.\.` o `chore: \.\.\.`, sin `task:` ni `feat: cumple RF-x`'
Probar 'RF-29 y RF-30 (SDD)' $age ($git + 'SDD completo: rama `feat/NNN-nombre` y commits en 2 niveles')
Probar 'RF-29 y RF-30 (ajuste)' $age ($git + 'Ajuste simple: rama `fix/\.\.\.` \(bugs\) o `chore/\.\.\.` \(los dem.s\), con commits que usan el prefijo de su rama, `fix: \.\.\.` o `chore: \.\.\.`, sin `task:` ni `feat: cumple RF-x`')
Probar 'RF-31' $age ($git + 'con merge commit, para conservar los commits por tarea y por requisito')
Probar 'RF-31 (sin squash)' $age 'squash' -Ausente
Probar 'RF-32' $age ($git + 'En SDD completo, validar habilita la retro, y el PR se abre despu.s de ella')
Probar 'RF-33' $age ($git + $exc)
Probar 'RF-33' $con ('(?m)^5\. .*' + $exc)
Probar 'RF-33' $imp $exc
Probar 'RF-34' $ski 'Sin rama de integraci.n:\*\*.*Quit. tambi.n la excepci.n de `docs/todo\.md` de todos los archivos generados que la incluyen \(`AGENTS\.md`, `docs/constitution\.md` y `\.agents/roles/implementer\.md`\)'
Probar 'RF-35' $con '(?m)^5\. .*todo pasa por un PR aprobado por el usuario'
Probar 'RF-35 (sin validado)' $con 'PR validado' -Ausente
Probar 'RF-36' $tod 'cada .tem se clasifica y pasa por `/sdd-spec` o `/sdd-fix`'
Probar 'RF-37' 'README.md' 'Los ajustes simples, .*van por un ciclo corto sin spec: `/sdd-fix`'
Probar 'RF-37' 'CLAUDE.md' 'simple adjustments, .*take a short path through `/sdd-fix`'
Probar 'RNF-5' $fix 'Ninguna aprobaci.n, validaci.n ni auditor.a autoriza merge ni deploy'
Probar 'RNF-5' $age ($git + 'En los dos caminos, ninguna aprobaci.n, validaci.n ni auditor.a autoriza merge ni deploy')

# Enmienda tras la T5 (junto con RF-5 y RF-28, que cambiaron de texto)
Probar 'RF-38' $fix 'Si no toca c.digo, alcanza con la verificaci.n final del paso 7'
Probar 'RF-39' $age ($git + 'Tambi.n van por `chore/\.\.\.` y PR, con commits `chore: \.\.\.`, los cambios de `/sdd-constitution` y las anotaciones sueltas en `docs/todo\.md` que no vayan directo a la rama de integraci.n')
Probar 'RF-40' $fix 'Si se van a tocar `docs/todo\.md` o `docs/memory\.md`, nombralos ah.; si surgen despu.s, sumalos con el OK del usuario'
Probar 'RF-41' $fix '`reviewer` audita `git diff [^`]+\.\.\.HEAD`'
Probar 'RF-42' $ski 'Sin Git:\*\*.*Quit. tambi.n la excepci.n de `docs/todo\.md` de `docs/constitution\.md` y `\.agents/roles/implementer\.md`'
Probar 'RF-43' $con '(?m)^4\. .*No se aceptan tests rotos, salvo en una rama que se conserva sin integrar'
Probar 'RF-43' $age 'La suite completa termina en verde, salvo en una rama que se conserva sin integrar'
Probar 'RF-44' $imp 'En SDD completo, trabaj. en `feat/NNN-nombre`; los dem.s cambios van en la rama que indica la secci.n Git de `AGENTS\.md`\. Nunca commitees en `[^`]+` ni en `[^`]+`\. .nica excepci.n:'
Probar 'CE-12' $fix 'Si se conserva y tiene cambios del ajuste sin commitear, con su OK hac. en ella un commit de avance, aunque la suite no est. en verde: esa rama no se integra'
Probar 'CE-13' $fix 'Si se descarta, borrala con sus cambios solo con su OK expl.cito'
Probar 'CE-14' $fix 'Lo ya hecho que sobra se quita solo con su OK'
Probar 'CE-15' $fix 'Si frenaste antes de crear la rama y de modificar archivos, no hay nada que guardar ni descartar: segu. con el camino elegido'

# RF-9: cada adaptador es exactamente lo que genera su plantilla
$adaptadores = @{
  '.claude/commands/sdd-fix.md'    = 'skills/agent-harness/assets/claude-code/comando.template.md'
  '.opencode/commands/sdd-fix.md'  = 'skills/agent-harness/assets/opencode/comando.template.md'
  '.gemini/commands/sdd-fix.toml'  = 'skills/agent-harness/assets/gemini-cli/comando.template.toml'
}
foreach ($a in $adaptadores.Keys) {
  $esperado = (Leer $adaptadores[$a]).Replace('{{COMANDO}}', 'sdd-fix').Replace('{{DESCRIPCION_COMANDO}}', 'Resuelve un ajuste simple sin spec, con propuesta aprobada y PR.')
  if ((Leer $a) -cne $esperado) { [void]$fallos.Add("RF-9 falla en $a") }
}

# --- De conservación: pasan siempre (RNF-1 falla hoy solo en sdd-fix.md, porque no existe) ---
$tests = [regex]::Match((Leer 'AGENTS.md'), '- Tests: `([^`]+)`').Groups[1].Value
foreach ($par in $fix, $pla, $coo, $imp, $rev, $age, $con, $tod) {
  if (-not (Test-Path $par[0]) -or -not (Test-Path $par[1])) { [void]$fallos.Add("RNF-1 falla en $($par[1]) (falta plantilla o copia)"); continue }
  $t = (Leer $par[0]).Replace('{{CMD_TESTS}}', $tests).Replace('{{RAMA_INTEGRACION}}', 'develop').Replace('{{RAMA_PRINCIPAL}}', 'main').Replace('{{PROYECTO}}', 'agent-harness')
  $c = Leer $par[1]
  if ($par[1] -eq 'AGENTS.md') {
    # Lo anterior a "## Contexto" es propio de cada repositorio
    $t = $t.Substring($t.IndexOf('## Contexto')); $c = $c.Substring($c.IndexOf('## Contexto'))
  }
  if ($par[1] -eq 'docs/constitution.md') {
    # Texto propio de este repositorio en el principio 6
    $c = $c -creplace ' El propio `/sdd-implement` .*?el commit se haga\.', ''
  }
  if ($par[1] -eq 'docs/todo.md') {
    # Los ítems son propios de cada repositorio
    $t = $t.Substring(0, $t.IndexOf('## Futuras')); $c = $c.Substring(0, $c.IndexOf('## Futuras'))
  }
  if ($t -cne $c) { [void]$fallos.Add("RNF-1 falla en $($par[1])") }
}
Probar 'RNF-1 (principio 6 propio)' 'docs/constitution.md' '(?m)^6\. .*El propio `/sdd-implement` determina el cierre autom.ticamente.*para que el commit se haga\.'

foreach ($f in $age) {
  $lineas = @(Get-Content -Encoding UTF8 $f).Count
  if ($lineas -ge 40) { [void]$fallos.Add("RNF-2 falla en $f ($lineas líneas)") }
}

foreach ($f in $con) {
  $nums = ([regex]::Matches((Leer $f), '(?m)^(\d+)\. ') | ForEach-Object { $_.Groups[1].Value }) -join ','
  if ($nums -ne '1,2,3,4,5,6,7') { [void]$fallos.Add("RNF-4 falla en $f ($nums)") }
}
$titulos = 'La spec manda', 'Simplicidad radical', 'Separaci.n de responsabilidades', 'TDD estricto', 'Ramas protegidas', 'Commits en 2 niveles', 'Contexto limpio'
for ($i = 0; $i -lt 7; $i++) { Probar "RNF-4 (principio $($i + 1))" $con "(?m)^$($i + 1)\. \*\*$($titulos[$i]):\*\*" }

# RF-12 y RF-33: la definición y la excepción no aparecen en otros archivos; sin marcadores en las copias
$raiz = (Get-Location).ProviderPath.TrimEnd('\') + '\'
$todos = @(Get-ChildItem -Recurse -File -Filter *.md $n, '.agents' | ForEach-Object { $_.FullName.Substring($raiz.Length).Replace('\', '/') })
$todos += 'AGENTS.md', 'CLAUDE.md', 'README.md', 'docs/constitution.md', $ski
foreach ($f in $todos) {
  $x = Leer $f
  if ($fix -notcontains $f -and $x -cmatch 'instrucciones que ejecuta una IA|No lo toca si') { [void]$fallos.Add("RF-12 (definición repetida) falla en $f") }
  if (($age + $con + $imp) -notcontains $f -and $x -cmatch 'commit que solo toque `docs/todo\.md`') { [void]$fallos.Add("RF-33 (excepción de más) falla en $f") }
  if ($f -match '^(\.agents/|AGENTS\.md|docs/)' -and $x -cmatch '\{\{[A-Z_]+\}\}') { [void]$fallos.Add("Marcador sin reemplazar en $f") }
}

# RNF-3: entre los adaptadores y sus plantillas, solo las tres altas previstas
$base = git merge-base develop HEAD
$cambios = @()
if ($LASTEXITCODE -eq 0) { $cambios = @(git diff --name-status $base) }
if ($LASTEXITCODE -ne 0) { [void]$fallos.Add('RNF-3: git no pudo correr') }
foreach ($linea in $cambios) {
  $partes = $linea -split "`t"
  foreach ($r in ($partes | Select-Object -Skip 1)) {
    if ($r -match '^\.(claude|opencode|gemini)/|^skills/agent-harness/assets/(?!nucleo/)' -and -not ($partes[0] -eq 'A' -and $adaptadores.ContainsKey($r))) {
      [void]$fallos.Add("RNF-3 falla en $r ($($partes[0]))")
    }
  }
}

if ($fallos.Count) { $fallos; throw "007: $($fallos.Count) fallos" } else { '007 OK' }
```

- **RNF-1:** falla de forma transitoria entre la edición de la plantilla y la de su copia; conviene que ambas vayan en la misma tarea.
- **RNF-3:** no ve archivos nuevos sin agregar a Git; repetirlo después del último commit.

Pasos manuales:

- **Adaptadores (RF-9):** contrastar los tres nuevos con su `sdd-spec` equivalente; solo deben cambiar la descripción y el nombre del comando. Parsear el encabezado YAML de los dos `.md` y el `.toml` con la herramienta que haya disponible; si no hay ninguna, informarlo.
- **RNF-6:** releer el diff (español, estilo conciso; inglés solo en `CLAUDE.md`).
- **Paso 5 de `SKILL.md`:** `git diff --check develop...HEAD` sin salida.
- **Lectura de punta a punta:** seguir `sdd-fix.md` en orden con un caso de cada tipo (bug, estilo, texto) y comprobar que no se contradice con `AGENTS.md` ni con los roles.

## Riesgos y dependencias nuevas

- **`AGENTS.md` al límite:** 39 líneas de un máximo de 39. La próxima regla obliga a compactar.
- **Plantilla y copia desincronizadas:** lo detecta RNF-1.
- **Referencia a un archivo que no existe:** `AGENTS.md` y los roles apuntan a `sdd-fix.md`; conviene crearlo en la primera tarea.
- **Reglas que cambian durante su propio uso:** la 007 se cierra con el flujo completo (`/sdd-validate` → `/sdd-retro` → PR), no con `/sdd-fix`, y su PR se integra con merge commit.
- **Dependencias nuevas:** ninguna.

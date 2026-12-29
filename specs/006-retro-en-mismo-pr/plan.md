# Plan 006
Estado: aprobado
Rama: feat/006-retro-en-mismo-pr. Base del PR: develop

La promoción a `main` va en un PR separado.

## Arquitectura y archivos afectados

Solo cambia texto del núcleo y de la documentación. Cada archivo del núcleo se edita dos veces: la plantilla en `skills/agent-harness/assets/nucleo/` y su copia aplicada.

| Archivo (plantilla / copia) | Cubre |
|---|---|
| `commands/sdd-validate.md` / `.agents/commands/sdd-validate.md` | RF-4, RF-5, RF-12 a RF-16, CE-1, RNF-2, RNF-5 |
| `commands/sdd-retro.md` / `.agents/commands/sdd-retro.md` | RF-6 a RF-9, RF-17, CE-2, CE-3, RNF-3 a RNF-5 |
| `roles/coordinator.md` / `.agents/roles/coordinator.md` | RF-10, RF-11 |
| `AGENTS.template.md` / `AGENTS.md` | RF-1 a RF-3, RNF-2 |
| `README.md` y `CLAUDE.md` (raíz, sin plantilla) | RF-1 |

El resto del núcleo (`roles/reviewer.md`, `roles/implementer.md`, `docs/`, los demás comandos y el método) no necesita cambios: ninguno fija el orden entre retro y PR ni el lugar de la retro.

### `commands/sdd-validate.md` (completo)

La copia aplicada lleva `develop` y el comando de tests de este repositorio en lugar de los marcadores.

```markdown
# /sdd-validate

Audita la implementación contra la spec y prepara el PR.

Funcionalidad: `specs/NNN-nombre/`

1. Corré la suite completa: `{{CMD_TESTS}}`.
2. Revisá `git diff {{RAMA_INTEGRACION}}...HEAD` contra la spec y la constitución. Si la retro ya está commiteada, sus commits quedan fuera de la auditoría.
3. Mostrá una tabla RF → test → cumple o no. Señalá cambios fuera de alcance.
4. Terminá con `VEREDICTO: APROBADO` o `VEREDICTO: CAMBIOS NECESARIOS` y los hallazgos concretos. No corrijas nada vos.
5. Si hay cambios necesarios, no avances a la retro ni a la apertura del PR.
6. Si está aprobado y el PR no está abierto, redactá su título y descripción con base `{{RAMA_INTEGRACION}}`, sin abrirlo, e indicá `/sdd-retro` como paso siguiente.
7. Si la revisión del PR obliga a cambiar la implementación, repetí `/sdd-validate`; el PR no se mergea hasta un nuevo `VEREDICTO: APROBADO`. Con ese veredicto, continuá en el mismo PR; `docs/memory.md` se actualiza solo si cambió lo registrado.

Validar no autoriza merge ni deploy.
```

### `commands/sdd-retro.md` (completo, idéntico en ambos)

```markdown
# /sdd-retro

Cierra la funcionalidad y actualiza el contexto.

Funcionalidad: `specs/NNN-nombre/`

Antes de escribir, frená sin hacer cambios e informá el motivo si:

- La rama actual no es la `feat/NNN-nombre` de la funcionalidad.
- No consta en la conversación, ni lo confirma el usuario, un `VEREDICTO: APROBADO` posterior al último cambio de implementación.

1. Actualizá `docs/memory.md`: estado, decisiones y aprendizajes. Registrá la funcionalidad como validada, sin afirmar si está mergeada ni citar número de PR: eso se consulta en Git. Mantenelo en unas 50 líneas.
2. Eliminá de `docs/todo.md` lo resuelto.
3. Si cambió el stack o un comando, actualizá `AGENTS.md`.
4. Si hace falta cambiar `docs/constitution.md`, proponé el texto y esperá aprobación.
5. Commiteá estos cambios en la misma rama `feat/NNN-nombre`, sin rama ni PR propios. Los revisa el usuario antes de confirmar el PR, sin auditoría de `reviewer`.
6. Abrí el PR solo con la confirmación explícita del usuario.
7. Si la revisión del PR obliga a cambios que alteran lo registrado, actualizá `docs/memory.md` en la misma rama antes del merge.
8. No modifiques código fuente.
```

### `roles/coordinator.md` (idéntico en ambos)

Viñeta nueva, justo antes de "Nunca autorices merge ni deploy.":

```markdown
- Con el PR abierto, pedí la confirmación explícita del usuario para cada push posterior.
```

Filas de la tabla:

```markdown
| sdd-validate | decidir con el usuario | auditoría a reviewer |
| sdd-retro | revisar el resumen | retro a implementer; push y PR a implementer, solo con confirmación |
```

### `AGENTS.template.md` y `AGENTS.md`

Líneas 19, 25 y 27, idénticas en ambos:

```markdown
`/sdd-spec` → `/sdd-clarify` → aprobación → `/sdd-plan` → `/sdd-tasks` → aprobación → `/sdd-implement` → `/sdd-validate` → `/sdd-retro` → PR
- Prohibido commit, push o merge directo a esas ramas. Se trabaja en `feat/NNN-nombre` (funcionalidades) o en una rama corta `chore/...` (cambios de documentación o de proceso), y se integra por PR aprobado (squash).
- Validar habilita la retro, y el PR se abre después de ella; validar no autoriza merge ni deploy.
```

### `README.md` (línea 35) y `CLAUDE.md` (línea 41)

En ambos, solo el tramo final del flujo pasa de `/sdd-validate` → PR → `/sdd-retro` a:

```markdown
`/sdd-validate` → `/sdd-retro` → PR
```

## Datos y contratos

No hay datos ni esquemas. La primera frase de cada comando no cambia, porque los adaptadores la copian como descripción.

## Estrategia de tests (RF → test)

Un único bloque para Windows PowerShell 5.1, desde la raíz. Cada fallo nombra el requisito y el archivo. Se corre antes de cada tarea (sus requisitos deben aparecer como fallo) y después (ya no deben aparecer). Al terminar todas, imprime `006 OK`. Los patrones usan `.` en lugar de tildes y flechas para no depender de la codificación de la consola.

```powershell
$n = 'skills/agent-harness/assets/nucleo'
$val = "$n/commands/sdd-validate.md", '.agents/commands/sdd-validate.md'
$ret = "$n/commands/sdd-retro.md", '.agents/commands/sdd-retro.md'
$coo = "$n/roles/coordinator.md", '.agents/roles/coordinator.md'
$age = "$n/AGENTS.template.md", 'AGENTS.md'
$fallos = New-Object System.Collections.ArrayList
function Leer($f) { (Get-Content -Raw -Encoding UTF8 $f) -replace "`r", '' }
function Probar($id, $archivos, $patron, [switch]$Ausente) {
  foreach ($f in $archivos) {
    if (((Leer $f) -cmatch $patron) -eq [bool]$Ausente) { [void]$fallos.Add("$id falla en $f") }
  }
}

# Fallan hoy, pasan después
Probar 'RF-1' ($age + 'README.md' + 'CLAUDE.md') '`/sdd-validate` . `/sdd-retro` . PR'
Probar 'RF-2' $age 'Validar habilita la retro, y el PR se abre despu.s de ella'
Probar 'RF-3' $age '`chore/\.\.\.` \(cambios de documentaci.n o de proceso\)'
Probar 'RF-4' $val 'aprobado y el PR no est. abierto, redact. su t.tulo y descripci.n con base `[^`]+`, sin abrirlo'
Probar 'RF-5' $val 'el PR no est. abierto.*indic. `/sdd-retro` como paso siguiente'
Probar 'RF-6' $ret 'en la misma rama `feat/NNN-nombre`, sin rama ni PR propios'
Probar 'RF-6 (sin chore)' $ret 'chore/' -Ausente
Probar 'RF-7' $ret 'como validada, sin afirmar si est. mergeada ni citar n.mero de PR: eso se consulta en Git'
Probar 'RF-8' $ret 'Los revisa el usuario antes de confirmar el PR, sin auditor.a de `reviewer`'
Probar 'RF-9' $ret 'Abr. el PR solo con la confirmaci.n expl.cita del usuario'
Probar 'RF-10' $coo '(?m)^\| sdd-retro \|.*push y PR a implementer, solo con confirmaci.n \|$'
Probar 'RF-10 (fila validate)' $coo '(?m)^\| sdd-validate \|.*push' -Ausente
Probar 'RF-11' $coo 'Con el PR abierto, ped. la confirmaci.n expl.cita del usuario para cada push posterior'
Probar 'RF-12' $val 'Si la revisi.n del PR obliga a cambiar la implementaci.n, repet. `/sdd-validate`'
Probar 'RF-13' $val 'el PR no se mergea hasta un nuevo `VEREDICTO: APROBADO`'
Probar 'RF-14' $val 'Si la retro ya est. commiteada, sus commits quedan fuera de la auditor.a'
Probar 'RF-15' $val 'Con ese veredicto, continu. en el mismo PR'
Probar 'RF-16' $val '`docs/memory\.md` se actualiza solo si cambi. lo registrado'
Probar 'RF-17' $ret 'alteran lo registrado, actualiz. `docs/memory\.md` en la misma rama antes del merge'
Probar 'CE-1' $val 'Si hay cambios necesarios, no avances a la retro ni a la apertura del PR'
$antes = '(?s)Antes de escribir, fren. sin hacer cambios e inform. el motivo si:.*'
Probar 'CE-2' $ret ($antes + 'No consta en la conversaci.n, ni lo confirma el usuario, un `VEREDICTO: APROBADO` posterior al .ltimo cambio de implementaci.n.*\n1\. ')
Probar 'CE-3' $ret ($antes + 'La rama actual no es la `feat/NNN-nombre` de la funcionalidad.*\n1\. ')

# De conservación: pasan siempre
Probar 'RNF-2' ($val + $age) 'no autoriza merge ni deploy'
Probar 'RNF-3' $ret 'No modifiques c.digo fuente'
Probar 'RNF-4' $ret '`docs/constitution\.md`, propon. el texto y esper. aprobaci.n'
Probar 'RNF-5' $val '(?m)^Audita la implementaci.n contra la spec y prepara el PR\.$'
Probar 'RNF-5' $ret '(?m)^Cierra la funcionalidad y actualiza el contexto\.$'

$tests = [regex]::Match((Leer 'AGENTS.md'), '- Tests: `([^`]+)`').Groups[1].Value
foreach ($par in $val, $ret, $coo, $age) {
  $t = (Leer $par[0]).Replace('{{CMD_TESTS}}', $tests).Replace('{{RAMA_INTEGRACION}}', 'develop').Replace('{{RAMA_PRINCIPAL}}', 'main')
  $c = Leer $par[1]
  if ($par[1] -eq 'AGENTS.md') {
    # Lo anterior a "## Contexto" es propio de cada repositorio
    $t = $t.Substring($t.IndexOf('## Contexto')); $c = $c.Substring($c.IndexOf('## Contexto'))
  }
  if ($t -cne $c) { [void]$fallos.Add("RNF-1 falla en $($par[1])") }
}

$rutas = git diff --name-only develop...HEAD
if ($LASTEXITCODE -ne 0) { [void]$fallos.Add('RNF-6: git diff no pudo correr') }
$rutas | Where-Object { $_ -match '^\.(claude|opencode|gemini)/|^skills/agent-harness/assets/(?!nucleo/)' } | ForEach-Object { [void]$fallos.Add("RNF-6 falla en $_") }

if ($fallos.Count) { $fallos; throw "006: $($fallos.Count) fallos" } else { '006 OK' }
```

- **RNF-1:** falla de forma transitoria entre la edición de la plantilla y la de su copia; conviene que ambas vayan en la misma tarea.
- **RNF-6:** solo ve lo commiteado; repetirlo después del último commit.
- **RNF-7:** relectura manual del diff (español y estilo conciso).
- **Paso 5 de `SKILL.md`:** `git diff --check develop...HEAD` sin salida y ningún marcador `{{...}}` en `.agents/` ni en `AGENTS.md`.

## Riesgos y dependencias nuevas

- **Plantilla y copia desincronizadas:** lo detecta RNF-1.
- **Procedimiento que cambia durante su propio uso:** la validación y la retro de la 006 deben seguir los comandos ya modificados en esta rama.
- **Backlog:** la entrada de `docs/todo.md` que originó esta spec la elimina la retro (`/sdd-retro`, paso 2), no la implementación.
- **Dependencias nuevas:** ninguna.

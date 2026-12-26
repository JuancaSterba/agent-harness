# Plan 005
Estado: aprobado
Rama: feat/005-desactivar-atribucion-claude. Base del PR: develop

La base del Pull Request de esta funcionalidad es `develop`; la promoción posterior hacia `main` va en un Pull Request separado.

## Arquitectura y archivos afectados

Cambio puro de configuración y documentación (JSON y Markdown), sin código ejecutable, runtime ni dependencias nuevas. Respetando la arquitectura en dos capas del repositorio (`assets/nucleo/` agnóstico de herramienta vs. módulos por herramienta), todos los cambios viven dentro del módulo de Claude Code de la skill y su copia local ya aplicada en este repositorio; no se toca `skills/agent-harness/SKILL.md` ni ningún archivo de `assets/nucleo/` o `.agents/`.

Se modifican exactamente tres archivos:

1. **`skills/agent-harness/assets/claude-code/settings.json`** (`RF-1`, `RNF-2`, `RNF-4`, `RNF-5`) — plantilla de configuración del módulo Claude Code que la skill instala/fusiona en repositorios destino. Se agrega la clave de primer nivel `"attribution"` con `"commit": ""` y `"pr": ""`, conservando intacto el bloque `"permissions"`.
2. **`.claude/settings.json`** (`RF-2`, `RNF-2`, `RNF-4`, `RNF-5`) — configuración local de Claude Code ya aplicada en este propio repositorio (`agent-harness`). Recibe exactamente el mismo contenido que la plantilla anterior, manteniendo la simetría entre fuente y copia aplicada.
3. **`skills/agent-harness/references/claude-code.md`** (`RF-3`, `RF-4`, `RNF-1`, `RNF-3`, `RNF-5` y Caso de error) — guía de aplicación del módulo Claude Code, cuya tabla inicial ya indica `fusionar en .claude/settings.json` sin detallar las reglas de esa fusión. Se incorpora un único bullet conciso (`- **settings.json:** ...`) en el listado existente, inmediatamente después del bullet `- **AGENTS.md:**`, cubriendo: validación previa de JSON válido, preservación de claves ajenas y fusión aditiva de `"permissions"`, alta de `"attribution"` vacío cuando falte y preservación intacta cuando ya exista (completa o parcial).

### 1. Contenido final de `skills/agent-harness/assets/claude-code/settings.json` y `.claude/settings.json`

Ambos archivos quedan con el siguiente contenido exacto (UTF-8 sin BOM):

```json
{
  "attribution": {
    "commit": "",
    "pr": ""
  },
  "permissions": {
    "ask": ["Bash(git push *)", "Bash(git merge *)", "Bash(gh pr create *)"],
    "deny": ["Bash(gh pr merge *)"]
  }
}
```

### 2. Contenido final completo de `skills/agent-harness/references/claude-code.md`

```markdown
# Claude Code

| Plantilla | Destino |
|---|---|
| `assets/claude-code/agents/*.md` | `.claude/agents/` |
| `assets/claude-code/comando.template.md` | `.claude/commands/sdd-*.md`, uno por comando |
| `assets/claude-code/settings.json` | fusionar en `.claude/settings.json` |

La sesión principal hace de coordinador; no hay agente aparte.

- **AGENTS.md:** desde la v2.1.277 lo lee solo, pero únicamente si no hay `CLAUDE.md`. Si existe un `CLAUDE.md`, o si puede haber versiones anteriores, el archivo debe contener la línea `@AGENTS.md`. Una frase como "leé AGENTS.md" no alcanza: queda a criterio del modelo abrirlo. Las reglas propias de Claude Code van debajo del import.
- **settings.json:** si `.claude/settings.json` ya existe y no es JSON válido, informá el error concreto al usuario y frená sin sobrescribirlo ni alterarlo. Al crear o fusionar el archivo, preservá las demás claves existentes y sumá las reglas de `"permissions"` de la plantilla solo cuando falten, sin sobrescribir ni eliminar las que ya haya. Si el archivo no existe o no contiene `"attribution"`, definí `"attribution": { "commit": "", "pr": "" }`; si ya contiene `"attribution"` (completa o parcial), conservá ese bloque tal cual está, sin cambios ni agregados de subclaves.
- **Modelos:** alias `sonnet`, `opus`, `haiku`, `fable` o `inherit`, o un model ID completo (por ejemplo `claude-opus-5-5`). Sin elección del usuario, `inherit`.
- **Límites reales:** el reviewer no tiene Edit ni Write, pero sí Bash, con el que técnicamente podría escribir. El planner no tiene Bash, pero que escriba solo en `specs/` depende de la instrucción. Si el usuario quiere bloqueo estricto, proponé un hook `PreToolUse`.
- **Argumentos:** en los comandos usá `$ARGUMENTS`. Los posicionales cuentan desde `$0`, a diferencia de OpenCode.
- Los subagentes no pueden hacerle preguntas al usuario: las entrevistas quedan en la sesión principal.

**Verificación:** en una sesión nueva, `/memory` lista `AGENTS.md`, los `/sdd-*` aparecen al escribir `/` y los tres agentes responden a `@agent-planner`, etc.

Documentación: https://code.claude.com/docs/en/sub-agents y https://code.claude.com/docs/en/memory
```

## Datos y contratos

Esquema JSON de `skills/agent-harness/assets/claude-code/settings.json` y `.claude/settings.json`:

| Ruta JSON | Tipo | Valor en plantilla / repo | Contrato |
|---|---|---|---|
| `attribution` | `object` | `{ "commit": "", "pr": "" }` | Configuración vigente de Claude Code para atribución automática. |
| `attribution.commit` | `string` | `""` | Cadena vacía: desactiva el trailer `Co-Authored-By` en commits. |
| `attribution.pr` | `string` | `""` | Cadena vacía: desactiva el pie `"Generated with Claude Code"` en PRs. |
| `permissions.ask` | `string[]` | `["Bash(git push *)", "Bash(git merge *)", "Bash(gh pr create *)"]` | Sin cambios respecto del contrato previo (`RNF-2`). |
| `permissions.deny` | `string[]` | `["Bash(gh pr merge *)"]` | Sin cambios respecto del contrato previo (`RNF-2`). |

Contrato de fusión sobre `.claude/settings.json` en repositorios destino:
- **Precondición:** si `.claude/settings.json` existe, debe poder parsearse como JSON válido; en caso contrario, frenar e informar el error sin tocar el archivo (Caso de error).
- **`"attribution"` ausente (o archivo inexistente):** escribir `"attribution": { "commit": "", "pr": "" }` (`RF-3`).
- **`"attribution"` presente (completa o parcial):** no modificar el bloque `"attribution"` ni completar subclaves faltantes (`RF-4`).
- **`"permissions"` y otras claves:** preservar todas las claves ajenas y las reglas previas de `"permissions"`, agregando las reglas de la plantilla únicamente si faltan (`RNF-3`).
- **`"includeCoAuthoredBy"`:** clave deprecada; la skill no la escribe ni la introduce (`RNF-5`).

## Estrategia de tests (RF → test)

No hay suite automatizada en este repositorio; las verificaciones se ejecutan desde la raíz del repo en **Windows PowerShell 5.1**. Para cumplir TDD estricto (principio 4 de `docs/constitution.md`), `implementer` debe correr el comando de verificación de cada tarea **antes** de editar el archivo correspondiente (confirmando que falla en rojo) y volver a correrlo **después** de la edición mínima (confirmando que pasa en verde).

- **RF-1 (`skills/agent-harness/assets/claude-code/settings.json` define `"attribution"` con `"commit": ""` y `"pr": ""`):**
  ```powershell
  $j = Get-Content -Raw -Encoding UTF8 skills/agent-harness/assets/claude-code/settings.json | ConvertFrom-Json; if (($j.PSObject.Properties.Name -notcontains 'attribution') -or ($j.attribution.PSObject.Properties.Name -notcontains 'commit') -or ($j.attribution.PSObject.Properties.Name -notcontains 'pr') -or ($j.attribution.commit -cne '') -or ($j.attribution.pr -cne '')) { throw 'RF-1 fallo' } else { 'RF-1 OK' }
  ```
- **RF-2 (`.claude/settings.json` define `"attribution"` con `"commit": ""` y `"pr": ""`):**
  ```powershell
  $j = Get-Content -Raw -Encoding UTF8 .claude/settings.json | ConvertFrom-Json; if (($j.PSObject.Properties.Name -notcontains 'attribution') -or ($j.attribution.PSObject.Properties.Name -notcontains 'commit') -or ($j.attribution.PSObject.Properties.Name -notcontains 'pr') -or ($j.attribution.commit -cne '') -or ($j.attribution.pr -cne '')) { throw 'RF-2 fallo' } else { 'RF-2 OK' }
  ```
- **RF-3 (`references/claude-code.md` indica definir `"attribution": { "commit": "", "pr": "" }` cuando `.claude/settings.json` no exista o no contenga `"attribution"`):**
  ```powershell
  $c = Get-Content -Raw -Encoding UTF8 skills/agent-harness/references/claude-code.md; if (($c -notmatch '\*\*settings\.json:\*\*') -or ($c -notmatch 'no existe o no contiene `"attribution"`') -or ($c -notmatch '"attribution":\s*\{\s*"commit":\s*"",\s*"pr":\s*""\s*\}')) { throw 'RF-3 fallo' } else { 'RF-3 OK' }
  ```
- **RF-4 (`references/claude-code.md` indica conservar sin cambios ni agregados de subclaves el bloque `"attribution"` existente, completo o parcial):**
  ```powershell
  $c = Get-Content -Raw -Encoding UTF8 skills/agent-harness/references/claude-code.md; if (($c -notmatch 'ya contiene `"attribution"` \(completa o parcial\)') -or ($c -notmatch 'sin cambios ni agregados de subclaves')) { throw 'RF-4 fallo' } else { 'RF-4 OK' }
  ```
- **Caso de error (`references/claude-code.md` indica informar el error concreto y frenar sin sobrescribir ni alterar `.claude/settings.json` si no es JSON válido):**
  ```powershell
  $c = Get-Content -Raw -Encoding UTF8 skills/agent-harness/references/claude-code.md; if (($c -notmatch 'no es JSON válido') -or ($c -notmatch 'informá el error concreto al usuario y frená sin sobrescribirlo ni alterarlo')) { throw 'Caso de error fallo' } else { 'Caso de error OK' }
  ```
- **RNF-1 (español y estilo conciso en `references/claude-code.md`):**
  Releer `skills/agent-harness/references/claude-code.md` completo y confirmar que todo el texto agregado está en español y condensado en un solo bullet `- **settings.json:**` de tres oraciones, sin sub-listas ni secciones nuevas.
- **RNF-2 (bloque `"permissions"` intacto en ambos archivos JSON):**
  ```powershell
  foreach ($f in 'skills/agent-harness/assets/claude-code/settings.json', '.claude/settings.json') { $j = Get-Content -Raw -Encoding UTF8 $f | ConvertFrom-Json; if ((($j.permissions.ask -join '|') -cne 'Bash(git push *)|Bash(git merge *)|Bash(gh pr create *)') -or (($j.permissions.deny -join '|') -cne 'Bash(gh pr merge *)')) { throw "RNF-2 fallo en $f" } }; 'RNF-2 OK'
  ```
- **RNF-3 (`references/claude-code.md` indica preservar las demás claves y reglas existentes de `"permissions"`, sumando las de la plantilla solo cuando falten):**
  ```powershell
  $c = Get-Content -Raw -Encoding UTF8 skills/agent-harness/references/claude-code.md; if (($c -notmatch 'preservá las demás claves existentes') -or ($c -notmatch 'sumá las reglas de `"permissions"` de la plantilla solo cuando falten, sin sobrescribir ni eliminar las que ya haya')) { throw 'RNF-3 fallo' } else { 'RNF-3 OK' }
  ```
- **RNF-4 (validez sintáctica JSON sin BOM en ambos `settings.json`):**
  ```powershell
  foreach ($f in 'skills/agent-harness/assets/claude-code/settings.json', '.claude/settings.json') { $bytes = [System.IO.File]::ReadAllBytes((Resolve-Path $f)); if ($bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF) { throw "BOM detectado en $f" }; $null = Get-Content -Raw -Encoding UTF8 $f | ConvertFrom-Json }; 'RNF-4 OK'
  ```
- **RNF-5 (ausencia total de la clave deprecada `"includeCoAuthoredBy"`):**
  ```powershell
  $hits = Select-String -Path 'skills/agent-harness/assets/claude-code/settings.json', '.claude/settings.json', 'skills/agent-harness/references/claude-code.md', 'skills/agent-harness/SKILL.md' -SimpleMatch 'includeCoAuthoredBy'; if ($hits) { throw 'RNF-5 fallo' } else { 'RNF-5 OK' }
  ```
- **Comprobaciones del Paso 5 de `SKILL.md`:**
  1. Sin marcadores `{{[A-Z_]+}}` pendientes en los archivos tocados:
     ```powershell
     $m = Select-String -Path 'skills/agent-harness/assets/claude-code/settings.json', '.claude/settings.json', 'skills/agent-harness/references/claude-code.md' -Pattern '\{\{[A-Z_]+\}\}' -CaseSensitive; if ($m) { throw 'Marcadores pendientes' } else { 'Sin marcadores OK' }
     ```
  2. `git diff --check` sin salida y con `$LASTEXITCODE -eq 0`.
  3. Confirmar con `git status --short` que solo se modificaron los archivos esperados de esta spec.

## Riesgos y dependencias nuevas

- **Codificación UTF-8 y BOM en Windows PowerShell 5.1:** En PowerShell 5.1, `Get-Content` sin `-Encoding UTF8` lee archivos UTF-8 sin BOM como Windows-1252 (rompiendo coincidencias con tildes como `válido` o `informá`), mientras que `Set-Content -Encoding UTF8` escribe BOM (`EF BB BF`), ensuciando archivos JSON/Markdown en Git. *Mitigación:* editar archivos con las herramientas nativas de edición de archivos (no con `Set-Content`), incluir `-Encoding UTF8` en todas las lecturas de verificación y validar explícitamente la ausencia de BOM en el chequeo de `RNF-4`.
- **Desincronización entre plantilla y copia aplicada (`RF-1` vs. `RF-2`):** Existe el riesgo de modificar `skills/agent-harness/assets/claude-code/settings.json` y olvidar `.claude/settings.json` (o dejarlos con formato distinto). *Mitigación:* el plan especifica un único bloque JSON idéntico para ambos archivos y tests dedicados a cada uno más chequeos conjuntos en `RNF-2` y `RNF-4`.
- **Sobrecarga de `references/claude-code.md` (tensión con `RNF-1`):** `references/claude-code.md` tiene hoy 19 líneas muy concisas; extenderlo con ejemplos JSON largos rompería su estilo. *Mitigación:* todas las condiciones (`RF-3`, `RF-4`, `RNF-3` y Caso de error) se condensan en un solo bullet `- **settings.json:**` de tres oraciones, alineado en extensión y formato con el bullet `- **AGENTS.md:**` contiguo.
- **Dependencias nuevas:** Ninguna. No se agregan paquetes, scripts ni herramientas externas (principio 2 de `docs/constitution.md`, "Simplicidad radical").

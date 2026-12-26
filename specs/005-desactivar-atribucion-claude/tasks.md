# Tareas 005
Estado: aprobadas

- [ ] T4 (RF-4): Completar la tercera oración del bullet `- **settings.json:**` en `skills/agent-harness/references/claude-code.md` reemplazando el punto final por ``; si ya contiene `"attribution"` (completa o parcial), conservá ese bloque tal cual está, sin cambios ni agregados de subclaves.`` para dejar el archivo con el contenido final exacto de la sección 2 de `plan.md`. Verificación: ejecutar antes de editar el chequeo PowerShell de `RF-4` de `plan.md` y confirmar que falla (`RF-4 fallo`); aplicar el cambio y confirmar que pasan todos los chequeos de `plan.md` (`RF-1` a `RF-4`, `Caso de error`, `RNF-1` a `RNF-5`) más el Paso 5 de `SKILL.md` (sin marcadores `{{[A-Z_]+}}`, `git diff --check` sin salida y `git status --short`).

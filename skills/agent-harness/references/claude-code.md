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

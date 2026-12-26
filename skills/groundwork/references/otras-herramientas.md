# Gemini CLI, Cursor, Copilot y otras

Estos módulos están escritos según la documentación, sin prueba en vivo. Antes de aplicarlos, confirmá el formato en la documentación vigente, y decile al usuario qué no pudiste verificar.

## Gemini CLI

- Lee `GEMINI.md`, no `AGENTS.md`. Creá un `GEMINI.md` con la línea `@./AGENTS.md`, que lo importa.
- Comandos: `assets/gemini-cli/comando.template.toml` → `.gemini/commands/sdd-*.toml`. `{{args}}` es sintaxis de Gemini: no lo reemplaces.
- Los roles se cumplen por instrucción, en sesiones separadas.
- Verificación: `/memory show` muestra el contenido de `AGENTS.md`.
- Documentación: https://geminicli.com/docs/cli/custom-commands.md

## Cursor

- Lee `AGENTS.md` de la raíz sin configuración.
- Agentes: `assets/cursor/agents/` → `.cursor/agents/`. Cursor también lee `.claude/agents/`: si el usuario usa las dos herramientas, dejá solo los de `.claude/`. No hay agente `coordinator`: lo hace el chat principal, igual que en Claude Code.
- Comandos: `assets/cursor/comando.template.md` → `.cursor/commands/sdd-*.md`.
- Documentación: https://cursor.com/docs/subagents

## GitHub Copilot

- El agente de Copilot lee `AGENTS.md`. Si ya hay `.github/copilot-instructions.md`, conservalo y agregale una referencia a `AGENTS.md`.
- Comandos: `assets/copilot/comando.template.prompt.md` → `.github/prompts/sdd-*.prompt.md`. No funcionan en Copilot CLI ni en GitHub.com; ahí se usa el modo universal.
- Copilot también carga skills de `.agents/skills/`.
- Documentación: https://docs.github.com/en/copilot/reference/customization-cheat-sheet

## Modo universal, para cualquier otra IA

El núcleo alcanza: no hace falta ningún módulo. Si la herramienta no lee `AGENTS.md` sola, creá el archivo que sí lea con una referencia a él. Los comandos se usan pidiéndolos en el chat:

> Seguí `.agents/commands/sdd-spec.md` con: 001-exportar-csv "exportar reportes a CSV"

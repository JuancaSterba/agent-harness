# agent-harness

Skill para preparar un repositorio, nuevo o existente, para trabajar con Spec-Driven Development (SDD) y agentes de IA, sin romper lo que ya hay.

Audita el repo, pregunta con qué IA vas a trabajar, muestra los cambios y espera tu aprobación antes de escribir.

## Qué instala

- **Núcleo común:** `AGENTS.md`, `docs/` (constitución, memoria y backlog) y `.agents/` (procedimientos `/sdd-*`, roles y método).
- **Un módulo por IA, solo los que elijas:**

| Herramienta | Estado |
|---|---|
| OpenCode 2.x | Carga de agentes, permisos y comandos probada en 2.6.7 |
| Claude Code | Formato validado, sin prueba en vivo |
| Gemini CLI, GitHub Copilot | Formato validado, sin prueba en vivo |
| Otra IA | Modo universal: se piden los procedimientos en el chat |

## Instalación

```bash
npx skills add JuancaSterba/agent-harness
```

También podés copiar `skills/agent-harness/` a la carpeta de skills de tu herramienta (por ejemplo, `~/.claude/skills/` en Claude Code).

## Uso

En el repositorio que quieras preparar, pedile a la IA:

> Inicializá este proyecto con SDD

Después, el ciclo de trabajo es:

`/sdd-spec` → `/sdd-clarify` → `/sdd-plan` → `/sdd-tasks` → `/sdd-implement` → `/sdd-validate` → `/sdd-retro` → PR

Antes de empezar, cada pedido se clasifica. Los ajustes simples, que no cambian el comportamiento esperado, van por un ciclo corto sin spec: `/sdd-fix`.

La spec, el plan y las tareas necesitan aprobación humana. Validar no autoriza merge ni deploy.

## Estructura

```
skills/agent-harness/
├── SKILL.md       # Flujo de la inicialización
├── references/    # Guía de cada herramienta
└── assets/
    ├── nucleo/    # Plantillas comunes
    └── ...        # Una carpeta por herramienta
```

Para sumar una herramienta: creá su carpeta en `assets/`, documentala en `references/` y agregala a la tabla del paso 2 de `SKILL.md`.

## Licencia

MIT — ver [LICENSE](LICENSE).

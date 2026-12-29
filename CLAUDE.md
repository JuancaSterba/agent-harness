# CLAUDE.md

@AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`agent-harness` is a single Claude Code **skill** (`skills/agent-harness/`), distributed via `npx skills add JuancaSterba/agent-harness`. It does not contain an application — there is no build, lint, or test command, and no package manifest. The skill's job is to initialize *other* repositories for Spec-Driven Development (SDD) with AI agents, adapted to whichever AI tool(s) the target repo's user picks (Claude Code, OpenCode, Gemini CLI, Copilot, or a tool-agnostic "universal mode").

All skill content (instructions, templates, docs) is written in **Spanish** — keep edits in Spanish to match the existing voice, including README.md.

Because this is a skill-authoring repo, "testing" a change means re-reading `SKILL.md` end to end for internal consistency and checking the templates it references actually exist at the paths it names — there is no automated test suite.

## Architecture

### Two layers, by design

- **Núcleo (core)** — `assets/nucleo/`: tool-agnostic. `AGENTS.md`, `docs/{constitution,memory,todo}.md`, `.agents/commands/sdd-*.md`, `.agents/roles/{coordinator,planner,implementer,reviewer}.md`, `.agents/skills/sdd/SKILL.md`. Any AI that can read `AGENTS.md` can run the whole SDD flow from this layer alone.
- **Módulos (one per tool)** — `assets/{claude-code,opencode,gemini-cli,copilot}/`: thin adapters that wire a specific tool into the core without duplicating any rule. This is why rules "only live once": adding or changing a tool should never require editing the núcleo templates.

When editing, keep that separation intentional: a rule about *what* the SDD flow does belongs in `assets/nucleo/`; a rule about *how a specific tool* invokes it belongs in that tool's module and its `references/<tool>.md`.

### The SKILL.md control flow

`skills/agent-harness/SKILL.md` is the entry point and the actual source of truth for how this skill behaves — read it before changing any asset. It defines a strict 6-step procedure the invoking AI must follow in the *target* repo:

1. **Audit, read-only** — detect existing `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`, existing `.agents/`/`.claude/`/`.opencode/` harness, real test/build/lint commands (never invented), git status/branches, integration branch.
2. **Choose tools** — ask the user which AI(s) they use; load only the matching `references/*.md`.
3. **Propose and wait for approval** — show a file-by-file plan (create/merge/move/no-change) and **stop** until the user approves. This gate is load-bearing: nothing is written before approval.
4. **Apply** — copy templates from `assets/`, replace `{{MARCADORES}}` placeholders, merge with what already exists per the merge rules in `SKILL.md` (preserve existing principles/numbering, `git mv` for case-only renames on Windows/macOS, never overwrite a same-named existing command, no sample specs or empty folders).
5. **Verify** — no leftover `{{[A-Z_]+}}` placeholders, no reference to a nonexistent integration branch, `git diff --check` passes, YAML/JSON/TOML in written files parses, `git status` shows only config/doc files plus the user's untouched prior changes.
6. **Deliver** — report what was created/merged/moved and what couldn't be verified; propose (never auto-run) a `chore/setup-sdd` branch and commit with files named individually, not `git add -A`.

### Placeholder contract

Templates under `assets/` use `{{PLACEHOLDER}}` tokens filled in at apply-time: `{{PROYECTO}}`, `{{DESCRIPCION}}`, `{{STACK}}`, `{{ESTRUCTURA}}`, `{{CMD_TESTS}}`, `{{CMD_BUILD}}`, `{{RAMA_INTEGRACION}}`, `{{RAMA_PRINCIPAL}}`, `{{FECHA}}`, `{{MODELO_COORDINATOR}}`, `{{MODELO_PLANNER}}`, `{{MODELO_IMPLEMENTER}}`, `{{MODELO_REVIEWER}}`, plus per-command `{{COMANDO}}` / `{{DESCRIPCION_COMANDO}}` when generating one adapter file per entry in `.agents/commands/`. If you add a new template, follow this same token convention so step 5's placeholder sweep catches mistakes.

### The SDD flow the núcleo installs

The flow the target repo ends up running is `/sdd-spec` → `/sdd-clarify` → (approval) → `/sdd-plan` → `/sdd-tasks` → (approval) → `/sdd-implement` → `/sdd-validate` → `/sdd-retro` → PR, with specs living in `specs/NNN-nombre/{spec,plan,tasks}.md` and requirements written in EARS notation (defined in `assets/nucleo/sdd-skill.template.md`). Every change request is classified first: simple adjustments, which don't change expected behavior, take a short path through `/sdd-fix`, with no `specs/` folder. Four roles divide the work — `coordinator` (talks to the user, delegates, never writes code/docs, never authorizes merge/deploy), `planner` (writes spec/plan/tasks only), `implementer` (one task at a time, strict TDD, all git operations), `reviewer` (read-only audit, ends with `VEREDICTO: APROBADO` or `VEREDICTO: CAMBIOS NECESARIOS`). Each role's full behavior contract is in `assets/nucleo/roles/*.md` — when editing a role, edit it there, not in a tool-specific agent file, since every per-tool agent file (e.g. `assets/claude-code/agents/*.md`) is just a pointer into `.agents/roles/*.md`.

### Per-tool quirks worth knowing before editing a module

- **Claude Code** (`references/claude-code.md`): the main session acts as coordinator — there's no separate coordinator agent file. `AGENTS.md` is auto-read only when no `CLAUDE.md` exists; when both exist the `CLAUDE.md` needs an explicit `@AGENTS.md` import line. Command args use `$ARGUMENTS`/`$0`-based positionals. Subagents can't prompt the user.
- **OpenCode** (`references/opencode.md`): templates target the **V2** permission syntax (`permissions` as a list of `action`/`resource`/`effect` rules). V1 silently ignores `permissions`, which would leave reviewer/coordinator able to edit — check `opencode --version` before applying and warn if it's 1.x. Last matching rule wins; `*` matches `/` too.
- **Gemini CLI / Copilot / universal** (`references/otras-herramientas.md`): documented from the tools' docs, **not** live-verified — say so when applying them, and double check current syntax before writing files.

### Root-directory hygiene rule

The skill enforces a "clean root" convention on *target* repos: stray control Markdown (`MEMORY.md`, `TODO.md`, `NOTES.md`) gets moved into `docs/`, but `README.md`, `LICENSE`, `CHANGELOG.md`, manifests, and configs are left alone. `CLAUDE.md`/`GEMINI.md` are the sole exception allowed at the root alongside `AGENTS.md`, and only to hold an import line — never a duplicate copy of the rules.

## Working in this repo

- To add a new AI tool module: create `assets/<tool>/`, document it in a new `references/<tool>.md`, and add a row to the table in `SKILL.md` step 2 — mirror the structure of an existing module (template placeholders, merge caveats, a verification section) rather than inventing a new shape.
- To change core SDD behavior (roles, commands, templates), edit only `assets/nucleo/`; every per-tool module should keep working unmodified since it only points at the núcleo files.
- Never add sample specs, placeholder code folders, or anything that would populate a *target* repo beyond what `SKILL.md` explicitly lists — the skill's own stated priority is "no destruir nada" (don't break what's already there) in repos it's applied to.

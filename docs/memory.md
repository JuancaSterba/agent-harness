# Memoria de trabajo

Máximo unas 50 líneas. Resumí lo viejo en lugar de acumular.

## Estado actual
- Flujo SDD configurado. Última spec completada y validada: `specs/007-clasificar-pedidos/` (cada pedido se clasifica como ajuste simple, con `/sdd-fix`, o SDD completo), VEREDICTO: APROBADO sin bloqueantes. Repo remoto `JuancaSterba/agent-harness` operativo.

## Decisiones técnicas clave
- [2026-12-26] Adopción de SDD, contexto en `docs/` y PR obligatorio hacia `develop`.
- [2026-12-26] Spec 001: se discontinuó el módulo de Cursor en la fuente de la skill y en los artefactos de este repo. No se desinstala Cursor en repos de terceros instalado por una versión anterior.
- [2026-12-26] Spec 002: se instalaron las 6 correcciones de proceso del coordinador (RF-1 a RF-6) tanto en `assets/nucleo/` como en las copias ya aplicadas de este repo (`.agents/`, `AGENTS.md`, `docs/constitution.md`).
- [2026-12-26] Spec 003: el chequeo de Git inicializado se agregó solo en `skills/groundwork/SKILL.md` (Paso 1), sin copia aplicada paralela en este repo porque ya tiene Git inicializado desde antes.
- [2026-12-26] Spec 004: repo y skill renombrados a "agent-harness" (`skills/groundwork` → `skills/agent-harness` con `git mv`, frontmatter, `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/constitution.md`, `.gitignore` y junction local). Menciones históricas en `docs/memory.md` y specs 001-003 quedan intactas a propósito.
- [2026-12-26] Spec 005: se desactivó por defecto la atribución automática de commits y PRs en Claude Code con `"attribution": { "commit": "", "pr": "" }` en `skills/agent-harness/assets/claude-code/settings.json` y `.claude/settings.json`, y se documentaron reglas de fusión no destructivas en `skills/agent-harness/references/claude-code.md`.
- [2026-12-28] Spec 006: la retro se hace en `feat/NNN-nombre`, después de la validación aprobada y antes del PR, con un solo PR por spec. El push y el PR pasan a la etapa de retro, con confirmación del usuario. Si la revisión del PR cambia la implementación, se revalida; `reviewer` no audita la retro. Se cambiaron el núcleo y sus copias aplicadas, sin tocar adaptadores.
- [2026-12-28] Spec 007: cada pedido se clasifica como ajuste simple (`/sdd-fix`) o SDD completo, con confirmación del usuario. La regla vive en `AGENTS.md`, porque se lee siempre, y el procedimiento en el comando. Cambiaron los principios 1, 4, 5 y 6 de la constitución. Los PR se integran con merge commit, no squash, para conservar los commits por tarea y por requisito. Un commit que solo toque `docs/todo.md` puede ir directo a `develop` a pedido explícito. En un ajuste simple, `reviewer` audita solo si se toca código, incluidas las instrucciones para IA.

## Aprendizajes y errores a evitar
- [2026-12-26] Spec 001: los encargos de `/sdd-implement` por tarea no pidieron explícitamente el commit `feat: cumple RF-x`. Se resolvió dejando que el commit de squash del PR llevara ese prefijo.
- [2026-12-26] Spec 002: el mecanismo de detección automática de cierre de RF (RF-5) funcionó en la práctica — los commits `feat: cumple RF-x` se hicieron solos en las tareas que cerraban requisitos.
- [2026-12-26] Spec 003: primera de las tres specs con VEREDICTO: APROBADO sin ningún hallazgo, ni de contenido ni de proceso — tanto el cierre automático de RF como el commit en rama corta de retro ya venían rodados de las specs anteriores.
- [2026-12-26] Spec 004: al llegar a `/sdd-validate` se descubrió que este repo no tenía remoto de GitHub configurado ni existía `groundwork`/`agent-harness` en la cuenta `JuancaSterba` — RF-9b había asumido un remoto ya existente para renombrar. Se resolvió integrando feature + retro a `develop` por squash local (sin PR de GitHub, justificado por la falta de remoto) y publicando el repo directo con el nombre final `agent-harness`, sin necesidad de renombrarlo después.
- [2026-12-26] Spec 004: tras el rename manual de la carpeta raíz local (RF-9a), la junction `.claude/skills/agent-harness` quedó rota porque su `-Target` absoluto seguía apuntando a la ruta vieja (`C:\dev\personal\groundwork\...`); no estaba contemplada explícitamente en el texto de RF-9a. Se detectó verificando que la junction resuelve contenido real, no solo que `Test-Path` da `True`, y se recreó con el mismo patrón de RF-8.
- [2026-12-26] Spec 005: en un repo sin runtime, anclar los RF de fusión directamente a lo que deben indicar las instrucciones Markdown evita RF duplicados o no ejecutables (detectado en `/sdd-clarify`). En Windows PowerShell 5.1, leer con `Get-Content -Encoding UTF8` y evitar `Set-Content -Encoding UTF8` previene falsos fallos con tildes e inyección de BOM (`EF BB BF`).
- [2026-12-28] Spec 006: la memoria no debe guardar estado que Git ya tiene. La auditoría de `/sdd-clarify` detectó que registrar "pendiente de merge" quedaría falso apenas se mergea y obligaría a otro PR para corregirlo.
- [2026-12-28] Spec 006: un script único de verificación en el plan, corrido en rojo antes de implementar y con el conteo de fallos esperado por tarea (46 → 30 → 14 → 8 → 0), hizo comprobable cada tarea sin suite automatizada.
- [2026-12-28] Spec 007: un script de expresiones regulares prueba que el texto está, no que el procedimiento funcione. Seguir `/sdd-fix` de punta a punta con casos de borde encontró huecos que `/sdd-clarify` y el script no vieron, y obligó a una enmienda. Conviene hacer ese recorrido sobre el texto del plan, antes de implementar.
- [2026-12-28] Spec 007: `AGENTS.md` y su plantilla quedaron en 39 líneas, el límite: la próxima regla obliga a compactar.

## Próximos pasos
- Usar `/sdd-fix` en un ajuste real: todavía no se probó en vivo en ninguna herramienta.
- La próxima spec la define el usuario.

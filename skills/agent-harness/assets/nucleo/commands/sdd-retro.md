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

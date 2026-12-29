# /sdd-validate

Audita la implementación contra la spec y prepara el PR.

Funcionalidad: `specs/NNN-nombre/`

1. Corré la suite completa: `No hay suite automatizada; verificar a mano con el Paso 5 de SKILL.md (marcadores, sintaxis y rama de integración)`.
2. Revisá `git diff develop...HEAD` contra la spec y la constitución. Si la retro ya está commiteada, sus commits quedan fuera de la auditoría.
3. Mostrá una tabla RF → test → cumple o no. Señalá cambios fuera de alcance.
4. Terminá con `VEREDICTO: APROBADO` o `VEREDICTO: CAMBIOS NECESARIOS` y los hallazgos concretos. No corrijas nada vos.
5. Si hay cambios necesarios, no avances a la retro ni a la apertura del PR.
6. Si está aprobado y el PR no está abierto, redactá su título y descripción con base `develop`, sin abrirlo, e indicá `/sdd-retro` como paso siguiente.
7. Si la revisión del PR obliga a cambiar la implementación, repetí `/sdd-validate`; el PR no se mergea hasta un nuevo `VEREDICTO: APROBADO`. Con ese veredicto, continuá en el mismo PR; `docs/memory.md` se actualiza solo si cambió lo registrado.

Validar no autoriza merge ni deploy.

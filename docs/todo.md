# Parking lot

Ideas y deuda técnica. No implementar nada de acá de forma espontánea: cada ítem se clasifica y pasa por `/sdd-spec` o `/sdd-fix`. Lo que se resuelve o pasa a spec se elimina.

## Futuras funcionalidades
- Agregar un comando `/sdd-resume` para retomar el trabajo ("¿dónde quedamos?"), de solo lectura: no modifica archivos ni cambia de rama. Reconstruye el estado desde Git y los archivos del flujo, sin crear un registro de sesiones (rama actual, últimos commits, cambios sin commitear, línea `Estado:` de `spec.md` y `plan.md`, y tareas pendientes de `tasks.md`), y responde en pocas líneas: spec y fase actual, último avance, próxima tarea y qué aprobación falta, si falta alguna. Motivo: Git guarda qué se hizo, pero no qué falta ni con qué se trabó la sesión; es lo que resolvía bitácora con `LOGBOOK.md`. Para definir en la spec: dónde anotar un bloqueo que queda abierto al cerrar la sesión (propuesta: una línea en `tasks.md`, debajo de la tarea).
- Detectar y migrar repos que usan bitácora. En el Paso 1 (auditar), reconocer `docs/dev/` con `LOGBOOK.md`, `IDEAS_BACKLOG.md`, `FEATURE_PLAN_*.md` y `TASKS_*.md`, y las reglas de bitácora en `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.windsurfrules`, `.cursor/rules/` y `.github/copilot-instructions.md`. En el Paso 3 (proponer), ofrecer la migración y esperar aprobación: ideas abiertas a `docs/todo.md`; decisiones y aprendizajes vigentes del logbook, resumidos, a `docs/memory.md`; planes y tareas abiertos, como borrador en `specs/NNN-nombre/`, nunca como aprobados. Avisar que las dos no deben quedar activas juntas: duplican memoria y tareas, y bitácora hace commits en la rama actual, algo que agent-harness prohíbe en las ramas de integración y principal. No borrar `docs/dev/` ni las reglas de bitácora sin un OK explícito. Motivo: agent-harness es la evolución de bitácora, y hoy la auditoría no contempla esa carpeta.

## Deuda técnica
- Fijar en el paso 5 de `sdd-retro` el mensaje de commit `docs: retro NNN-nombre`, para que al revalidar `reviewer` pueda identificar y excluir los commits de la retro (sugerencia de la validación de la 006).
- Casos de borde de `/sdd-fix` sin definir (validación de la 007); resolver si aparecen al usarlo: bug que no toca código (¿test previo o alcanza con la verificación final?); usuario que no da el OK para guardar o quitar lo hecho; sobrante ya commiteado; prefijo de la rama si cambia el alcance; sin Git, qué hacer con los archivos modificados al pasar a spec; rama conservada con PR abierto; hacer el commit de avance antes de redactar la spec. Del primer uso real: sin suite, dónde se guarda la comprobación y cómo la recibe `reviewer`; quitar de `docs/memory.md` un próximo paso ya cumplido; anotar deuda nueva en `docs/todo.md`.
- Al aplicar la skill en un repo sin Git, también hablan de ramas, commits o PR la constitución (principios 5 y 6), `docs/memory.md`, los roles `coordinator` e `implementer` y los comandos `sdd-plan`, `sdd-implement`, `sdd-validate` y `sdd-retro` generados. Lo más serio: `/sdd-implement` frena si la rama no es `feat/NNN-nombre`, así que sin Git el flujo SDD completo se traba.

## Bugs menores

## Investigación

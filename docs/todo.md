# Parking lot

Ideas y deuda técnica. No implementar nada de acá de forma espontánea: toda funcionalidad pasa por `/sdd-spec`. Lo que se resuelve o pasa a spec se elimina.

## Futuras funcionalidades
- Agregar un comando `/sdd-resume` para retomar el trabajo ("¿dónde quedamos?"), de solo lectura: no modifica archivos ni cambia de rama. Reconstruye el estado desde Git y los archivos del flujo, sin crear un registro de sesiones (rama actual, últimos commits, cambios sin commitear, línea `Estado:` de `spec.md` y `plan.md`, y tareas pendientes de `tasks.md`), y responde en pocas líneas: spec y fase actual, último avance, próxima tarea y qué aprobación falta, si falta alguna. Motivo: Git guarda qué se hizo, pero no qué falta ni con qué se trabó la sesión; es lo que resolvía bitácora con `LOGBOOK.md`. Para definir en la spec: dónde anotar un bloqueo que queda abierto al cerrar la sesión (propuesta: una línea en `tasks.md`, debajo de la tarea).

## Deuda técnica
- Fijar en el paso 5 de `sdd-retro` el mensaje de commit `docs: retro NNN-nombre`, para que al revalidar `reviewer` pueda identificar y excluir los commits de la retro (sugerencia de la validación de la 006).

## Bugs menores

## Investigación

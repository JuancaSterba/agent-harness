# /sdd-implement

Implementa una sola tarea con TDD.

Funcionalidad: `specs/NNN-nombre/`. Tarea: la indicada como segundo argumento o, si falta, la primera pendiente.

1. Leé `AGENTS.md`, `docs/constitution.md`, la spec, el plan y las tareas. Si la spec, el plan o las tareas no están aprobados, o la rama no es `feat/NNN-nombre`, frená.
2. Escribí el test y comprobá que falla por el motivo esperado.
3. Escribí el código mínimo para que pase y corré la suite completa: `No hay suite automatizada; verificar a mano con el Paso 5 de SKILL.md (marcadores, sintaxis y rama de integración)`.
4. Antes de borrarla, revisá si es la última tarea de `tasks.md` que menciona ese RF entre paréntesis para decidir si el requisito queda cumplido; si la tarea no declara ningún RF, frená y señalá la inconsistencia en vez de decidir el commit. Borrá la tarea de `tasks.md` y hacé el micro-commit `task: Tn resumen`. Si con eso se completa un requisito, usá `feat: cumple RF-x`.
5. Lo que quede fuera de alcance va a `docs/todo.md`. No cambies `spec.md` ni `plan.md`: si están mal, frená y avisá.
6. Pausa obligatoria: informá el resultado y esperá antes de la siguiente tarea.

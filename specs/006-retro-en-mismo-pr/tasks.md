# Tareas 006
Estado: aprobadas

El texto final de cada archivo está en la sección del plan que indica la tarea. "Script" es el bloque de "Estrategia de tests" de `plan.md`: se corre antes de editar (los requisitos de la tarea deben fallar) y después (ya no deben aparecer, y tampoco ningún RNF). Hasta T4 termina con error por las tareas pendientes; es lo esperado. Plantilla y copia se editan siempre en la misma tarea.

- [ ] T1 (RF-6, RF-7, RF-8, RF-9, RF-17, CE-2, CE-3, RNF-1, RNF-3, RNF-4, RNF-5): reescribir `sdd-retro.md`, plantilla y copia, según "`commands/sdd-retro.md`" del plan. Verificación: el script pasa de 46 a 30 fallos y desaparecen RF-6 (incluido "sin chore"), RF-7, RF-8, RF-9, RF-17, CE-2 y CE-3.
- [ ] T2 (RF-4, RF-5, RF-12, RF-13, RF-14, RF-15, RF-16, CE-1, RNF-1, RNF-2, RNF-5): reescribir `sdd-validate.md`, plantilla con marcadores y copia con los valores de este repositorio, según "`commands/sdd-validate.md`" del plan. Verificación: el script pasa de 30 a 14 fallos y desaparecen RF-4, RF-5, RF-12 a RF-16 y CE-1.
- [ ] T3 (RF-10, RF-11, RNF-1): editar la viñeta y las dos filas de la tabla en `coordinator.md`, plantilla y copia, según "`roles/coordinator.md`" del plan. Verificación: el script pasa de 14 a 8 fallos y desaparecen RF-10 (incluida "fila validate") y RF-11.
- [ ] T4 (RF-1, RF-2, RF-3, RNF-1, RNF-2, RNF-6, RNF-7): editar `AGENTS.template.md`, `AGENTS.md`, `README.md` y `CLAUDE.md` según sus dos secciones del plan. Verificación:
  - El script pasa de 8 fallos a `006 OK`.
  - Releer el diff completo de la rama para RNF-7: español y estilo conciso, salvo la prosa en inglés de `CLAUDE.md`.
  - Paso 5 de `SKILL.md`: ningún marcador `{{...}}` en `.agents/` ni en `AGENTS.md`, y `git diff --check` sin salida.
  - Después del commit, repetir el script (por RNF-6) y `git diff --check develop...HEAD`, porque solo ven lo commiteado.

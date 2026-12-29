# Tareas 007
Estado: aprobadas

El texto final de cada archivo está en la sección del plan que indica la tarea. "Script" es el bloque de "Estrategia de tests" de `plan.md`: se corre antes de editar (los requisitos de la tarea deben fallar) y después (ya no deben aparecer, y tampoco ningún RNF). Plantilla y copia se editan siempre en la misma tarea. "Cierra" lista los RF que quedan cumplidos con esa tarea. T1 a T5 ya están hechas; T6 aplica la enmienda.

- [ ] T6 (RF-5, RF-15, RF-28, RF-38 a RF-44, CE-12 a CE-15): llevar a los textos finales del plan `commands/sdd-fix.md`, `AGENTS.template.md`, `AGENTS.md`, `docs/constitution.md` y `roles/implementer.md` (plantilla y copia), y la regla "Sin Git" de `skills/agent-harness/SKILL.md`; la lista de cambios está en "Enmienda tras la T5". Cierra: RF-5, RF-15, RF-28 y RF-38 a RF-44. Verificación: script, 29 → 0 fallos (`007 OK`); `AGENTS.template.md` y `AGENTS.md` siguen en 39 líneas; releer `sdd-fix.md` de punta a punta con un ajuste que crece antes de la rama, con cambios sin commitear y con alcance menor; después del commit, repetir el script y `git diff --check develop...HEAD` sin salida.

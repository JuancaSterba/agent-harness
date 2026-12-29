# Tareas 007
Estado: aprobadas

El texto final de cada archivo está en la sección del plan que indica la tarea. "Script" es el bloque de "Estrategia de tests" de `plan.md`: se corre antes de editar (los requisitos de la tarea deben fallar) y después (ya no deben aparecer, y tampoco ningún RNF). Hasta T3 termina con error por las tareas pendientes; es lo esperado. Plantilla y copia se editan siempre en la misma tarea. "Cierra" lista los RF que quedan cumplidos con esa tarea.

- [ ] T5 (RF-9, RNF-1 a RNF-6): hacer los pasos manuales de "Estrategia de tests": contrastar y parsear los tres adaptadores, releer el diff completo y seguir `sdd-fix.md` de punta a punta con un bug, un estilo y un texto. Si algo no cumple, frenar e informarlo. Cierra: RF-9. Verificación: resultado de cada paso manual informado; después del commit, el script imprime `007 OK` y `git diff --check develop...HEAD` no tiene salida.

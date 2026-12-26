# Constitución — agent-harness

Toda spec, plan y línea de código debe acatar estos principios:

1. **La spec manda:** no hay código sin spec aprobada. Ante dudas o contradicciones, la IA frena y pregunta.
2. **Simplicidad radical:** la menor cantidad posible de dependencias; sin sobreingeniería.
3. **Separación de responsabilidades:** lógica de negocio en funciones puras, desacoplada de interfaz y persistencia.
4. **TDD estricto:** primero un test que falla, después el código mínimo. No se aceptan tests rotos.
5. **Ramas protegidas:** nada entra directo a `main` ni a `develop`; todo pasa por PR validado.
6. **Commits en 2 niveles:** `task:` por tarea y `feat: cumple RF-x` por requisito. El propio `/sdd-implement` determina el cierre automáticamente a partir de la asociación tarea-RF en `tasks.md`, y hace el commit `feat: cumple RF-x` en la rama de feature sin depender de que quien encarga la tarea lo mencione. Quien encarga puede igual indicarlo como refuerzo, pero ya no es obligatorio para que el commit se haga.
7. **Contexto limpio:** lo terminado se borra de `tasks.md` y `docs/todo.md`; el historial vive en Git.

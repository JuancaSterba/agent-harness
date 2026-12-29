# Constitución — {{PROYECTO}}

Toda spec, plan y línea de código debe acatar estos principios:

1. **La spec manda:** no hay código sin spec aprobada; la única excepción es un ajuste simple con propuesta aprobada. Ante dudas o contradicciones, la IA frena y pregunta.
2. **Simplicidad radical:** la menor cantidad posible de dependencias; sin sobreingeniería.
3. **Separación de responsabilidades:** lógica de negocio en funciones puras, desacoplada de interfaz y persistencia.
4. **TDD estricto:** para comportamiento nuevo y bugs, primero un test que falla, después el código mínimo. Si se toca código sin cambiar el comportamiento, alcanzan los tests existentes en verde antes y después; si no se toca código, alcanza con la verificación final. No se aceptan tests rotos, salvo en una rama que se conserva sin integrar.
5. **Ramas protegidas:** nada entra directo a `{{RAMA_PRINCIPAL}}` ni a `{{RAMA_INTEGRACION}}`; todo pasa por un PR aprobado por el usuario. Única excepción: un commit que solo toque `docs/todo.md` va directo a `{{RAMA_INTEGRACION}}`, con el commit y el push hechos cada uno a pedido explícito del usuario.
6. **Commits en 2 niveles:** en SDD completo, `task:` por tarea y `feat: cumple RF-x` por requisito. El ajuste simple usa el prefijo de su rama, `fix: ...` o `chore: ...`, sin `task:` ni `feat: cumple RF-x`.
7. **Contexto limpio:** lo terminado se borra de `tasks.md` y `docs/todo.md`; el historial vive en Git.

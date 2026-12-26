# /sdd-plan

Diseña el plan técnico de una spec aprobada.

Spec: `specs/NNN-nombre/spec.md`

1. Si no está `Estado: aprobada`, frená.
2. Comprobá que la rama actual sea `feat/NNN-nombre`. Si no existe, pedí crearla desde `develop` actualizada.
3. Escribí `specs/NNN-nombre/plan.md` con la plantilla del método: arquitectura, archivos afectados y un test por cada RF.
4. Indicá que la base del PR es `develop`; la promoción a `main` va en un PR separado.
5. No escribas código productivo. Frená y pedí aprobación.

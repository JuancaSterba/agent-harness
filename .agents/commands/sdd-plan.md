# /sdd-plan

Diseña el plan técnico de una spec aprobada.

Spec: `specs/NNN-nombre/spec.md`

1. Si no está `Estado: aprobada`, frená.
2. Antes de ramificar, verificá que `develop` está al día: con `git branch` listá las ramas locales (por ejemplo `chore/*`) y confirmá con `git log develop..<rama>` que ninguna tiene commits sin mergear, salvo las que el usuario decidió conservar sin integrar; si hay remoto configurado, corré `git fetch` y compará `develop` contra `origin/develop`. Si no podés confirmarlo, avisá qué falta mergear o sincronizar y frená en vez de ramificar.
3. Comprobá que la rama actual sea `feat/NNN-nombre`. Si no existe, pedí crearla desde `develop` actualizada.
4. Escribí `specs/NNN-nombre/plan.md` con la plantilla del método: arquitectura, archivos afectados y un test por cada RF.
5. Indicá que la base del PR es `develop`; la promoción a `main` va en un PR separado.
6. No escribas código productivo. Frená y pedí aprobación.

# /sdd-validate

Audita la implementación contra la spec y prepara el PR.

Funcionalidad: `specs/NNN-nombre/`

1. Corré la suite completa: `{{CMD_TESTS}}`.
2. Revisá `git diff {{RAMA_INTEGRACION}}...HEAD` contra la spec y la constitución.
3. Mostrá una tabla RF → test → cumple o no. Señalá cambios fuera de alcance.
4. Terminá con `VEREDICTO: APROBADO` o `VEREDICTO: CAMBIOS NECESARIOS` y los hallazgos concretos. No corrijas nada vos.
5. Si está aprobado, redactá título y descripción del PR con base `{{RAMA_INTEGRACION}}`. El PR se abre cuando el usuario lo confirme.

Validar no autoriza merge ni deploy.

# Plan 002
Estado: aprobada
Rama: feat/002-mejoras-proceso-coordinador. Base del PR: develop

## Arquitectura y archivos afectados

Es un cambio de contenido (Markdown), sin código ni runtime: se editan líneas puntuales y se agrega, como mucho, un paso nuevo por archivo al numerado o al listado de bullets ya existente. No se tocan la notación EARS ni las plantillas de `spec.md`/`plan.md`/`tasks.md` (fuera de alcance de la spec). Cada corrección, salvo RF-1, se aplica dos veces y con el mismo sentido: una vez en la fuente de la skill (`skills/groundwork/assets/nucleo/...`) y una vez en la copia ya aplicada en este repo (`.agents/...` o `AGENTS.md`), tal como exige RNF-2. Donde la fuente usa un marcador `{{...}}` (por ejemplo `{{RAMA_INTEGRACION}}`) y la copia ya tiene ese marcador resuelto (`develop`), el texto nuevo es el mismo salvo esa sustitución ya existente en el archivo; no se introduce ningún marcador nuevo.

Nota de idioma (aclara RNF-1): todo el texto nuevo se escribe en español, igual que el resto de cada archivo tocado.

### RF-1: `skills/groundwork/SKILL.md`, Paso 4 (solo fuente, sin copia por RNF-2)

Insertar un párrafo de una sola oración, inmediatamente antes de la línea que empieza con "Otros marcadores: `{{PROYECTO}}`...", después del párrafo que termina en "...con `{{COMANDO}}` (su nombre sin extensión) y `{{DESCRIPCION_COMANDO}}` (su primera frase)." Texto exacto a insertar (párrafo propio, con línea en blanco antes y después):

```
Antes de definir el valor de cada marcador, revisá cómo la plantilla ya lo usa en su contexto inmediato (por ejemplo, si ya está entre comillas invertidas o seguido de una frase fija que la plantilla agrega después), para que el valor elegido no anide comillas invertidas rotas ni repita esa frase.
```

No tocar la tabla de plantillas, las "Reglas de fusión" ni ningún otro paso.

### RF-2: `skills/groundwork/assets/nucleo/commands/sdd-plan.md` y `.agents/commands/sdd-plan.md`

Insertar un paso nuevo como paso 2 (un solo paso, sin sub-lista), empujando los pasos actuales 2 a 5 a 3 a 6. El paso nuevo es una verificación antes de ramificar, con un mecanismo concreto y ejecutable sin herramientas externas: listar ramas locales, comparar commits contra la rama de integración con `git log`, y si hay remoto, hacer `git fetch` y comparar. Si no se puede confirmar que está al día, avisar la causa y frenar (en línea con el caso de error de la spec y con el principio 1 de la constitución).

Archivo aplicado `.agents/commands/sdd-plan.md`, contenido final completo:

```markdown
# /sdd-plan

Diseña el plan técnico de una spec aprobada.

Spec: `specs/NNN-nombre/spec.md`

1. Si no está `Estado: aprobada`, frená.
2. Antes de ramificar, verificá que `develop` está al día: con `git branch` listá las ramas locales (por ejemplo `chore/*`) y confirmá con `git log develop..<rama>` que ninguna tiene commits sin mergear; si hay remoto configurado, corré `git fetch` y compará `develop` contra `origin/develop`. Si no podés confirmarlo, avisá qué falta mergear o sincronizar y frená en vez de ramificar.
3. Comprobá que la rama actual sea `feat/NNN-nombre`. Si no existe, pedí crearla desde `develop` actualizada.
4. Escribí `specs/NNN-nombre/plan.md` con la plantilla del método: arquitectura, archivos afectados y un test por cada RF.
5. Indicá que la base del PR es `develop`; la promoción a `main` va en un PR separado.
6. No escribas código productivo. Frená y pedí aprobación.
```

Archivo fuente `skills/groundwork/assets/nucleo/commands/sdd-plan.md`, contenido final completo (mismo texto, con los marcadores ya existentes en el archivo):

```markdown
# /sdd-plan

Diseña el plan técnico de una spec aprobada.

Spec: `specs/NNN-nombre/spec.md`

1. Si no está `Estado: aprobada`, frená.
2. Antes de ramificar, verificá que `{{RAMA_INTEGRACION}}` está al día: con `git branch` listá las ramas locales (por ejemplo `chore/*`) y confirmá con `git log {{RAMA_INTEGRACION}}..<rama>` que ninguna tiene commits sin mergear; si hay remoto configurado, corré `git fetch` y compará `{{RAMA_INTEGRACION}}` contra `origin/{{RAMA_INTEGRACION}}`. Si no podés confirmarlo, avisá qué falta mergear o sincronizar y frená en vez de ramificar.
3. Comprobá que la rama actual sea `feat/NNN-nombre`. Si no existe, pedí crearla desde `{{RAMA_INTEGRACION}}` actualizada.
4. Escribí `specs/NNN-nombre/plan.md` con la plantilla del método: arquitectura, archivos afectados y un test por cada RF.
5. Indicá que la base del PR es `{{RAMA_INTEGRACION}}`; la promoción a `{{RAMA_PRINCIPAL}}` va en un PR separado.
6. No escribas código productivo. Frená y pedí aprobación.
```

### RF-3 y RF-4: `.agents/roles/coordinator.md` y `skills/groundwork/assets/nucleo/roles/coordinator.md`

Hoy ambas copias son idénticas, así que el texto nuevo es el mismo en las dos. RF-3 agrega solo el bloqueo nuevo al final de la oración ya existente sobre delegar el cambio de `Estado:` (sin reescribir esa oración). RF-4 agrega un bullet nuevo e independiente, justo después, sobre commitear las ediciones de `planner` antes de avanzar de fase.

Reemplazar la línea (en ambos archivos):

```
- Frená y pedí aprobación explícita después de la spec, del plan y de las tareas. El silencio no es aprobación. Cuando apruebe, delegá en `planner` el cambio de la línea `Estado:`.
```

por estas dos líneas (la primera es la misma oración de antes más el agregado de RF-3 al final; la segunda es el bullet nuevo de RF-4):

```
- Frená y pedí aprobación explícita después de la spec, del plan y de las tareas. El silencio no es aprobación. Cuando apruebe, delegá en `planner` el cambio de la línea `Estado:`. No delegués ninguna acción de la fase siguiente (crear rama, escribir plan, escribir tareas, implementar) hasta que ese cambio de `Estado:` esté hecho.
- Antes de avanzar a la fase siguiente o de delegar una nueva tarea de implementación, asegurate de que las ediciones de `planner` en `spec.md`, `plan.md` o `tasks.md` queden commiteadas, delegando ese commit a `implementer`.
```

No tocar la tabla "Reparto por comando" ni el resto del archivo.

### RF-5: `skills/groundwork/assets/nucleo/commands/sdd-implement.md` y `.agents/commands/sdd-implement.md`

Agregar una oración al principio del paso 4, antes de las dos oraciones ya existentes (que quedan intactas, incluida la del commit `feat: cumple RF-x`). La oración nueva da el mecanismo de determinación automática a partir de la asociación tarea-RF que ya exige `tasks.md`, y cubre también el caso de error ya aprobado en la spec (tarea sin RF asociado: frenar, no inventar).

Reemplazar, en ambos archivos, la línea:

```
4. Borrá la tarea de `tasks.md` y hacé el micro-commit `task: Tn resumen`. Si con eso se completa un requisito, usá `feat: cumple RF-x`.
```

por:

```
4. Antes de borrarla, revisá si es la última tarea de `tasks.md` que menciona ese RF entre paréntesis para decidir si el requisito queda cumplido; si la tarea no declara ningún RF, frená y señalá la inconsistencia en vez de decidir el commit. Borrá la tarea de `tasks.md` y hacé el micro-commit `task: Tn resumen`. Si con eso se completa un requisito, usá `feat: cumple RF-x`.
```

El resto del archivo (pasos 1, 2, 3, 5 y 6) no cambia en ninguna de las dos copias.

### RF-6a: `skills/groundwork/assets/nucleo/commands/sdd-retro.md` y `.agents/commands/sdd-retro.md`

Insertar un paso nuevo como paso 5 (antes del actual paso 5 "No modifiques código fuente", que pasa a ser el paso 6), con la aclaración de rama corta y PR. Ambas copias son idénticas hoy, así que el contenido final completo es el mismo en las dos:

```markdown
# /sdd-retro

Cierra la funcionalidad y actualiza el contexto.

Funcionalidad: `specs/NNN-nombre/`

1. Actualizá `docs/memory.md`: estado, decisiones y aprendizajes. Mantenelo en unas 50 líneas.
2. Eliminá de `docs/todo.md` lo resuelto.
3. Si cambió el stack o un comando, actualizá `AGENTS.md`.
4. Si hace falta cambiar `docs/constitution.md`, proponé el texto y esperá aprobación.
5. Commiteá estos cambios en una rama corta `chore/...`, distinta de la rama de integración y de la principal, e integralos por PR aprobado, nunca directo en esas ramas.
6. No modifiques código fuente.
```

### RF-6b: `AGENTS.md` y `skills/groundwork/assets/nucleo/AGENTS.template.md`

Generalizar, en la sección `## Git` de ambos archivos, la línea que hoy solo menciona `feat/NNN-nombre` como rama válida, para admitir también `chore/...`. Esta línea no usa marcadores `{{...}}`, así que el texto es idéntico en los dos archivos.

Reemplazar la línea:

```
- Prohibido commit, push o merge directo a esas ramas. Se trabaja en `feat/NNN-nombre` y se integra por PR aprobado (squash).
```

por:

```
- Prohibido commit, push o merge directo a esas ramas. Se trabaja en `feat/NNN-nombre` (funcionalidades) o en una rama corta `chore/...` (cambios de documentación o de proceso, como los de `/sdd-retro`), y se integra por PR aprobado (squash).
```

No tocar ninguna otra línea de `AGENTS.md` ni de `AGENTS.template.md`.

## Datos y contratos

No aplica: no hay API, esquema de datos ni formato de intercambio involucrado. Es edición de Markdown; no se definen contratos nuevos.

## Estrategia de tests (RF → test)

No hay suite automatizada en este repo. La verificación es manual, con comandos concretos que `reviewer` puede correr tal cual en `/sdd-validate`. Todos los `grep` se corren desde la raíz del repo.

- RF-1: releer el Paso 4 de `skills/groundwork/SKILL.md` y confirmar que la oración de advertencia nueva aparece como párrafo propio, inmediatamente antes de la línea "Otros marcadores: ...", sin haberse agregado a `.agents/skills/sdd/SKILL.md` ni a ninguna otra copia (no corresponde, por la excepción de RNF-2 para RF-1). `grep -n "contexto inmediato" skills/groundwork/SKILL.md` debe encontrar esa línea.
- RF-2: `grep -n "git log" skills/groundwork/assets/nucleo/commands/sdd-plan.md .agents/commands/sdd-plan.md` debe devolver una coincidencia en cada archivo, dentro del paso 2 nuevo, antes del paso (ahora 3) que comprueba la rama `feat/NNN-nombre`. Releer ambos archivos completos y confirmar que la numeración quedó consecutiva de 1 a 6, sin saltos ni duplicados.
- RF-3: `grep -n "No delegués ninguna acción de la fase siguiente" .agents/roles/coordinator.md skills/groundwork/assets/nucleo/roles/coordinator.md` debe encontrar la frase en ambos archivos, en la misma línea que ya menciona la delegación del cambio de `Estado:`, sin que esa oración previa haya cambiado.
- RF-4: `grep -n "ediciones de \`planner\`" .agents/roles/coordinator.md skills/groundwork/assets/nucleo/roles/coordinator.md` debe encontrar el bullet nuevo en ambos archivos, como línea independiente.
- RF-5: `grep -n "última tarea de \`tasks.md\`" .agents/commands/sdd-implement.md skills/groundwork/assets/nucleo/commands/sdd-implement.md` debe encontrar la oración nueva al principio del paso 4 de ambos archivos, seguida, sin cambios, por las dos oraciones que ya existían (incluida la de `feat: cumple RF-x`).
- RF-6a: `grep -n "rama corta \`chore" .agents/commands/sdd-retro.md skills/groundwork/assets/nucleo/commands/sdd-retro.md` debe encontrar el paso nuevo en ambos archivos, como paso 5; confirmar que "No modifiques código fuente" quedó renumerado a paso 6 en los dos.
- RF-6b: `grep -n "chore/" AGENTS.md skills/groundwork/assets/nucleo/AGENTS.template.md` debe encontrar la mención nueva en la sección `## Git` de ambos archivos, junto a `feat/NNN-nombre` en la misma línea.
- RNF-1: releer cada línea agregada y confirmar que está en español.
- RNF-2: para cada RF salvo RF-1, correr el mismo `grep` contra la fuente (`skills/groundwork/assets/nucleo/...`) y la copia aplicada (`.agents/...` o `AGENTS.md`) y confirmar que ambos devuelven coincidencia, con el mismo sentido (solo puede diferir en marcadores `{{...}}` ya templados, como `{{RAMA_INTEGRACION}}` en vez de `develop`).
- RNF-3: `git diff --check` sobre todos los archivos tocados, sin salida; releer cada archivo completo para confirmar que no quedaron encabezados huérfanos ni numeración rota.
- RNF-4: releer cada paso o bullet agregado y confirmar que ninguno se convirtió en una sub-lista nueva (sin guiones ni numeración anidada dentro del punto agregado) y que cada uno cabe en, como mucho, una oración o un paso del numerado existente.

## Riesgos y dependencias nuevas

- **Over-editar (tensión con RNF-4):** RF-2 y RF-5 describen mecanismos con varias acciones lógicas (listar ramas, comparar con `git log`, hacer `git fetch`; o revisar si una tarea es la última que menciona un RF). El riesgo es que, al redactarlos, terminen en una sub-lista o en varios pasos nuevos en vez de uno. Mitigación ya aplicada en este plan: cada mecanismo quedó como una sola oración (con punto y coma donde hacía falta encadenar una condición) dentro de un único paso nuevo o agregado, sin guiones ni numeración anidada.
- **Desincronizar fuente y copia (RNF-2):** cada corrección, salvo RF-1, se aplica dos veces (en `skills/groundwork/assets/nucleo/...` y en `.agents/...` o `AGENTS.md`). El riesgo es que `implementer` edite una copia y no la otra, o las edite con texto distinto. Mitigación: este plan da el contenido final completo o el texto exacto de reemplazo para cada archivo, idéntico salvo los marcadores `{{...}}` ya existentes, y la estrategia de tests exige correr el mismo `grep` contra ambas rutas antes de dar por cerrado cada RF.
- **Alcance levemente ampliado en RF-5:** la oración nueva del paso 4 de `sdd-implement.md` incluye, además del mecanismo pedido ("es la última tarea que menciona ese RF"), la reacción al caso de error ya aprobado en la spec ("si la tarea no declara ningún RF, frená"), que la spec deja como caso de error general y no asignado a un RF puntual. Se señala acá porque excede en una cláusula el pedido literal de "solo el mecanismo de determinación automática", aunque está dentro del alcance ya aprobado de la spec 002 (sección "Casos de error") y no agrega una oración extra: va encadenada con punto y coma en la misma oración.
- **Renumeración de pasos:** RF-2 (en `sdd-plan.md`) y RF-6a (en `sdd-retro.md`) insertan un paso nuevo en medio del numerado existente, lo que corre la numeración de los pasos siguientes. El riesgo es dejar una numeración salteada o duplicada en alguna de las dos copias. Mitigación: este plan da el contenido final completo de ambos archivos para esos dos RF, no solo la línea a insertar.
- **Dependencias nuevas:** ninguna. El cambio no agrega librerías, manifiestos ni herramientas, en línea con "Simplicidad radical" (constitución, principio 2).

## Preguntas abiertas trasladadas de la spec

Ninguna: las dos preguntas abiertas de `spec.md` (mecanismo exacto de RF-2 y si en el futuro se permitirán tareas sin RF) quedan resueltas para este plan (RF-2 con el mecanismo de `git log`/`git fetch` arriba; RF-5 asume, como indica la spec, que toda tarea declara su RF, y frena si no es así) o explícitamente fuera de alcance de esta spec.

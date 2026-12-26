# Plan 003
Estado: aprobada
Rama: feat/003-verificar-git-inicializado. Base del PR: develop

## Arquitectura y archivos afectados

Cambio de contenido (Markdown), sin código ni runtime, en un solo archivo: `skills/groundwork/SKILL.md`. A diferencia de los planes 001/002, no hay copia aplicada paralela que tocar (`.agents/` o `AGENTS.md` de este propio repo ya tienen Git inicializado, y la spec lo deja fuera de alcance explícitamente). Tampoco se toca `AGENTS.template.md` ni ninguna otra plantilla de `assets/`: la nota "sin Git" que pide RF-6 se redacta en `SKILL.md` como instrucción de fusión a aplicar al generar el `AGENTS.md` del repo destino, no como contenido fijo de la plantilla.

Se tocan cuatro puntos de `SKILL.md`, todos dentro del mismo archivo:

1. **Paso 1 ("Auditar, solo lectura")** — RF-1, RF-2, RF-3a, RF-3b y los dos casos de error. Se agrega un bullet nuevo, **primero de la lista**, antes de "Contexto existente", "Arnés existente", "Stack y comandos reales", "Git" y "Rama de integración", y antes también del párrafo de "proyecto vacío" que cierra el paso. Esta posición (primero de todos, no solo antes de "Git" y "Rama de integración") es una decisión de este plan: cumple RF-1 al pie de la letra ("antes de ejecutar el resto de las comprobaciones de ese paso") sin tener que justificar un orden intermedio, y resuelve de raíz el riesgo que motivó la spec (preguntar por la rama de integración sin saber todavía si hay Git).
2. **Paso 3 ("Proponer y esperar aprobación")** — RF-4. Se ajusta el primer bullet de la tabla de propuesta para que, si el repo sigue sin Git, aclare que la propuesta no incluye rama, commit ni Pull Request.
3. **Paso 6 ("Entregar")** — RF-5. Se ajusta el bullet **Commit** para que, si el repo sigue sin Git, no proponga ninguna rama (ni `chore/setup-sdd` ni otra) ni commit.
4. **Sección "Reglas de fusión"** — RF-6. Se agrega una regla nueva, **"Sin Git"**, con el mismo patrón que la ya existente "Sin rama de integración", justo antes de ella (porque la ausencia de Git es el caso más amplio: implica también la ausencia de rama de integración).

Dentro del Paso 1, además de lo que exigen los RF literalmente, este plan ajusta mínimamente el texto de los bullets **Git** y **Rama de integración** para que sigan teniendo sentido en el caso "sin Git" (ver Riesgos). La propia spec delega esta decisión a `plan.md` ("Cuáles partes exactas de `skills/groundwork/SKILL.md` tocar, más allá de lo que ya exigen los RF de esta spec, es una decisión de `plan.md`, no de esta spec").

No se toca la tabla de plantillas del Paso 4, la sección "Raíz limpia", el Paso 5, ni ningún otro paso o regla fuera de los cuatro puntos listados arriba.

### 1. Paso 1 — contenido final completo

Reemplazar toda la sección `## Paso 1. Auditar, solo lectura` (desde el encabezado hasta el párrafo de "proyecto vacío", sin tocar el `## Paso 2` que sigue) por:

```markdown
## Paso 1. Auditar, solo lectura

Averiguá en el repo, sin preguntar lo que se puede leer:

- **Git inicializado:** confirmá esto primero, antes de cualquier otra comprobación de este paso, con `git rev-parse --is-inside-work-tree` (o un chequeo equivalente). Si no tiene Git, preguntale al usuario —con la herramienta de opciones del Paso 2 si está disponible ("Si tenés una herramienta de preguntas con opciones, usala")— si querés que la skill lo inicialice o si prefiere seguir sin Git; no asumas ninguna de las dos, y si no responde con claridad volvé a preguntar antes de seguir. Si elige inicializar, corré `git init`, confirmá con el usuario el nombre de la rama principal (proponé `main`) y creala, y si también quiere rama de integración creala desde esa rama principal con el nombre que confirme (proponé `develop`); si Git no está instalado o `git init` falla, informá el error concreto y frená ahí. Recién con esto resuelto seguís con el resto de este paso, incluido el caso de proyecto vacío de abajo.
- **Contexto existente:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, constitución, memoria y backlog (en la raíz o en `docs/`, con cualquier combinación de mayúsculas), y `specs/`.
- **Arnés existente:** `.agents/`, `.claude/`, `.opencode/`, con sus comandos y skills. También `opencode.json` u `opencode.jsonc`.
- **Stack y comandos reales** de test, build y lint, sacados de manifiestos, CI o README. No los inventes: si no hay tests, decilo.
- **Git:** si lo tiene, `git status --short`, rama actual y `git branch -a`. Anotá los cambios previos sin commitear, incluidos los borrados: son del usuario, no los reviertas ni los mezcles.
- **Rama de integración:** puede ser `dev`, `develop` u otra, o no existir (se integra directo a `main`). Se escribe en muchos archivos, así que definila antes de generar nada. Si hay dos candidatas, preguntá. No crees ramas de integración, salvo la del bullet "Git inicializado" de arriba; si ahí ya quedó definida, no vuelvas a preguntar.
- **Herramientas de IA:** qué indicios hay en el repo y qué CLIs están instaladas. Sirve para sugerir, no para decidir.

En un proyecto vacío no hay qué auditar: preguntá qué problema resuelve, para quién, el stack y la rama de integración (salvo que ya hayan quedado definidos en el bullet "Git inicializado").
```

### 2. Paso 3 — contenido final completo

Reemplazar toda la sección `## Paso 3. Proponer y esperar aprobación` por:

```markdown
## Paso 3. Proponer y esperar aprobación

Mostrá una tabla corta con cada archivo y su acción (crear, fusionar, mover, sin cambios), más:

- la rama de integración y los comandos detectados, o —si el repo sigue sin Git (Paso 1)— que la propuesta no incluye rama, commit ni Pull Request;
- los módulos elegidos y, si corresponde, el modelo de cada rol;
- cualquier contradicción entre las reglas existentes y las del estándar, para que decida el usuario.

Preguntá en el mismo mensaje lo que falte y **frená hasta que apruebe**.
```

### 3. Paso 6 — contenido final completo

Reemplazar toda la sección `## Paso 6. Entregar` por:

```markdown
## Paso 6. Entregar

Informá qué se creó, fusionó y movió, qué se verificó y qué no. Después:

- **Commit:** si el repo tiene Git, proponé una rama `chore/setup-sdd` y `chore: configura flujo SDD`, con los archivos nombrados uno por uno. No uses `git add -A`, que arrastraría los cambios previos. Commiteá solo si el usuario lo pide. Si el repo sigue sin Git (Paso 1), no propongas ninguna rama ni commit: los archivos ya quedaron escritos, y el usuario decide cómo versionarlos.
- **Protección de ramas:** avisá que las reglas en `AGENTS.md` orientan a la IA pero no bloquean nada. El bloqueo real (exigir PR, prohibir push directo) se activa en GitHub o GitLab.
- **Primer uso:** reiniciar la herramienta y empezar con `/sdd-spec 001-nombre "objetivo"`, o con el pedido equivalente del modo universal.
```

No se toca el bullet "Protección de ramas": en el caso sin Git queda sin efecto práctico (no hay reglas de rama que `AGENTS.md` pueda orientar, por la regla de fusión "Sin Git" de abajo, que ya evita generar la sección `## Git`), pero no hace falta condicionarlo explícitamente — es inocuo y tocarlo sería una edición no pedida por ningún RF (Constitución, principio 2: simplicidad radical).

### 4. Reglas de fusión — contenido final completo

Reemplazar toda la sección `### Reglas de fusión` por:

```markdown
### Reglas de fusión

- **AGENTS.md:** conservá stack, comandos y reglas propias. Agregá solo las secciones que falten. Apuntá a menos de 40 líneas, porque se carga en cada sesión, pero no borres reglas del usuario para llegar.
- **Constitución:** preservá los principios existentes y su numeración; sumá los que falten.
- **Memoria y backlog:** conservá el contenido. Si están en la raíz, movelos a `docs/` con `git mv` y actualizá las referencias.
- **Mayúsculas:** en Windows y macOS, renombrá en dos pasos (`git mv docs/MEMORY.md docs/tmp.md` y `git mv docs/tmp.md docs/memory.md`), porque el sistema de archivos no distingue el cambio.
- **Arnés existente:** los comandos, agentes y skills que ya haya en `.claude/`, `.opencode/` u otra carpeta se quedan donde están. Si alguno cumple la misma función que uno nuevo, mostralo en la propuesta.
- **Comandos ya existentes con el mismo nombre:** comparalos y proponé el cambio; no los pises.
- **Sin Git:** no generes la sección `## Git` en `AGENTS.md` ni propongas rama, commit o Pull Request en el Paso 6. Documentá la limitación con una nota breve en la sección `## Contexto` del `AGENTS.md` generado, por ejemplo: "Git: no inicializado en este repo; no hay ramas, commits ni PR hasta que se inicialice (Paso 1 de `SKILL.md`)."
- **Sin rama de integración:** quitá la promoción entre ramas y usá la principal como base de los PR.
- **Sin specs de muestra ni carpetas de código vacías.** Ensucian el repo y confunden a los agentes.
```

Esta ubicación de la nota ("## Contexto", en vez de una sección "## Git" propia o una nota al pie del archivo) resuelve la pregunta abierta de la spec sobre dónde documentar la limitación: `AGENTS.template.md` ya usa "## Contexto" para notas breves de una línea por tema (Constitución, Memoria, Parking lot, Higiene), así que una línea más ahí sigue el formato existente de la plantilla sin tener que crear una sección nueva ni tocar el archivo de la plantilla (cumple RF-6 y la restricción explícita de la spec de no tocar `AGENTS.template.md`).

## Datos y contratos

No aplica: no hay API, esquema de datos ni formato de intercambio. Es edición de Markdown; no se define ningún contrato nuevo. El único "contrato" nuevo es de convención (nombres de rama `main`/`develop` propuestos por defecto si el usuario inicializa Git sin preferencia), ya autorizado por RF-3a/RF-3b.

## Estrategia de tests (RF → test)

No hay suite automatizada en este repo. La verificación es manual, con comandos concretos que `reviewer` puede correr tal cual en `/sdd-validate`. Todos los comandos se corren desde la raíz del repo, sobre `skills/groundwork/SKILL.md`.

- **RF-1:** `grep -n "Git inicializado" skills/groundwork/SKILL.md` debe encontrar el bullet nuevo. Releer el Paso 1 completo y confirmar que ese bullet es el primero de la lista (antes de "Contexto existente", "Arnés existente", "Stack y comandos reales", "Git" y "Rama de integración") y que el párrafo de "proyecto vacío" quedó después, al final del paso.
- **RF-2:** dentro del mismo bullet, confirmar (con el `grep` de arriba más una relectura) las frases "con la herramienta de opciones del Paso 2" y "no asumas ninguna de las dos", y el caso de error "si no responde con claridad volvé a preguntar antes de seguir".
- **RF-3a:** `grep -n "git init" skills/groundwork/SKILL.md` debe encontrar la mención dentro del mismo bullet, seguida de "proponé \`main\`"; confirmar también la frase de error "si Git no está instalado o \`git init\` falla, informá el error concreto y frená".
- **RF-3b:** dentro del mismo bullet, confirmar la frase "proponé \`develop\`" para la rama de integración creada desde la principal.
- **RF-4:** `grep -n "no incluye rama, commit ni Pull Request" skills/groundwork/SKILL.md` debe encontrar la frase en el primer bullet del Paso 3.
- **RF-5:** `grep -n "no propongas ninguna rama ni commit" skills/groundwork/SKILL.md` debe encontrar la frase en el bullet **Commit** del Paso 6.
- **RF-6:** `grep -n "Sin Git" skills/groundwork/SKILL.md` debe encontrar la regla nueva en "### Reglas de fusión", antes de la regla "Sin rama de integración"; confirmar que menciona no generar `## Git` en `AGENTS.md`, no proponer rama/commit/PR en el Paso 6, y la nota breve a documentar en `## Contexto`.
- **Casos de error (RF-2 y RF-3a):** ya cubiertos arriba, dentro de los tests de RF-2 y RF-3a respectivamente.
- **RNF-1:** releer las cuatro secciones tocadas completas y confirmar que todo el texto nuevo está en español.
- **RNF-2:** confirmar que los únicos comandos nuevos mencionados son de Git (`git rev-parse --is-inside-work-tree`, `git init`), ya disponibles en cualquier entorno que ejecute la skill; no se agrega ninguna herramienta ni dependencia.
- **RNF-3:** releer el bullet "Git inicializado" y confirmar que, pese a ser más largo que el resto (ver Riesgos), sigue siendo prosa dentro de un único bullet, sin guiones ni numeración anidada ni sub-listas nuevas. Lo mismo para los ajustes de Paso 3, Paso 6 y la regla "Sin Git". `git diff --check` sobre `skills/groundwork/SKILL.md` sin salida.

## Riesgos y dependencias nuevas

- **Bullet "Git inicializado" más largo que el resto (tensión con RNF-3):** consolida RF-1, RF-2, RF-3a, RF-3b y los dos casos de error en un solo bullet de cuatro oraciones, más largo que cualquier otro bullet existente del Paso 1 (el más largo hoy, "Rama de integración", tiene tres). Alternativa descartada: repartir esto en dos o más bullets nuevos. Se prefirió un solo bullet porque todos estos RF describen una única decisión del usuario con sus consecuencias inmediatas (inicializar o no, y qué pasa en cada caso); partirlo en varios bullets separaría una decisión y sus ramas lógicas, con más riesgo de quedar inconsistentes entre sí que de violar el estilo conciso. Mitigación: cada oración mapea a un único RF o caso de error (ver Estrategia de tests), sin agregar guiones ni sub-listas.
- **Orden del Paso 1 y la lógica de "proyecto vacío":** el riesgo señalado en el encargo (que el nuevo chequeo rompa la pregunta ya existente de "proyecto vacío") se resuelve poniendo el bullet "Git inicializado" primero de todos, antes de los demás bullets y del párrafo de "proyecto vacío", y agregando en ese párrafo la salvedad "salvo que ya hayan quedado definidos" para no preguntar dos veces por la rama si el usuario ya la definió al inicializar Git. Este plan además ajusta (más allá de lo literal de los RF) los bullets **Git** y **Rama de integración** para que no fallen ni se dupliquen en el caso sin Git o recién inicializado; es la decisión de alcance que la spec delega explícitamente a `plan.md`.
- **Regla de fusión "Sin Git" y la pregunta abierta de la spec:** se resuelve ubicando la nota en la sección `## Contexto` de `AGENTS.md`, por ser donde la plantilla ya agrupa notas de una línea por tema, en vez de crear una sección nueva o tocar `AGENTS.template.md` (fuera de alcance explícito de la spec).
- **Bullet "Protección de ramas" del Paso 6 no tocado:** queda sin efecto práctico en el caso sin Git (no hay sección `## Git` que mencionar), pero no se lo condiciona explícitamente porque ningún RF lo pide y hacerlo sería una edición no solicitada (Constitución, principio 2).
- **Dependencias nuevas:** ninguna. Todo el chequeo usa comandos de Git ya exigidos por el resto de `SKILL.md` (RNF-2).

## Preguntas abiertas trasladadas de la spec

La única pregunta abierta de `spec.md` —dónde documentar la limitación "sin Git" dentro del `AGENTS.md` generado— queda resuelta en este plan: una nota de una línea en la sección `## Contexto`, como parte de la regla de fusión "Sin Git" (ver arriba). No quedan preguntas abiertas pendientes de aprobación humana para este plan.

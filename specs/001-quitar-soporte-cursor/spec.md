# Spec 001: Quitar soporte de Cursor
Estado: aprobada

## Problema y objetivo

La skill `groundwork` ofrece hoy un módulo para Cursor (plantillas de agentes y comandos, referencia de aplicación, mención en el núcleo) y además documenta ese módulo como una de las herramientas soportadas en varios archivos de superficie (`README.md`, frontmatter de `SKILL.md`). Se decidió discontinuar ese soporte: Cursor deja de ser una herramienta que `groundwork` sepa instalar o mencionar como opción.

El objetivo es que, después de este cambio, ningún repo que instale `groundwork` de cero pueda terminar con un módulo de Cursor, y que ninguna documentación de la skill (ni la de este propio repo, generada al aplicar la skill sobre sí misma) presente a Cursor como una herramienta soportada.

## Usuarios

- Quien mantiene la skill `groundwork` (edita su fuente en `skills/groundwork/`).
- Quien instala o reaplica `groundwork` en un repo propio o ajeno, incluido este mismo repo (dogfooding).

## Requisitos funcionales

- RF-1: El sistema DEBE ofrecer, en el Paso 2 de `SKILL.md` (elección de herramientas), únicamente Claude Code, OpenCode, Gemini CLI y Copilot como opciones con módulo propio, sin fila ni mención de Cursor. Cuando Cursor comparte fila con herramientas que siguen vigentes (por ejemplo, `skills/groundwork/SKILL.md:38`, con la fila "Gemini CLI, Cursor, Copilot"), la acción correcta es editar esa fila para quitar únicamente la palabra "Cursor" y el separador sobrante, preservando las demás herramientas de esa misma fila; el sistema NO DEBE eliminar la fila completa, ya que eso sacaría también a Gemini CLI y Copilot, contradiciendo "Fuera de alcance".
- RF-2: El sistema DEBE excluir `.cursor/` de la lista de arnés existente a auditar en el Paso 1 de `SKILL.md`.
- RF-3: El sistema NO DEBE ofrecer plantillas de Cursor al aplicar la skill: `skills/groundwork/assets/cursor/` (carpeta completa, con todos los archivos que contenga) DEBE dejar de existir en la fuente de la skill.
- RF-4: El sistema DEBE excluir a Cursor de la lista de herramientas soportadas en el frontmatter `description` de `skills/groundwork/SKILL.md`.
- RF-5: El sistema DEBE excluir la sección de Cursor (encabezado, bullets y enlace de documentación) de `skills/groundwork/references/otras-herramientas.md`, incluida cualquier mención de Cursor en el título o la introducción de ese archivo, de modo que el archivo resultante (título, introducción y estructura) no dé a entender que Cursor sigue siendo una de las herramientas cubiertas por ese archivo.
- RF-6: CUANDO alguien lea `README.md` en la raíz de este repo, el sistema DEBE mostrar la tabla de herramientas sin ninguna fila ni mención de Cursor. Cuando Cursor comparte fila con herramientas que siguen vigentes (por ejemplo, `README.md:16`, con la fila "Gemini CLI, Cursor, GitHub Copilot"), la acción correcta es editar esa fila para quitar únicamente la palabra "Cursor" y el separador sobrante, preservando las demás herramientas de esa misma fila; el sistema NO DEBE eliminar la fila completa, ya que eso sacaría también a Gemini CLI y Copilot, contradiciendo "Fuera de alcance".
- RF-7: CUANDO alguien lea `AGENTS.md` o `CLAUDE.md` en la raíz de este repo, el sistema DEBE describir la skill sin mencionar a Cursor entre las herramientas que adapta.

## Requisitos no funcionales

- RNF-1: Todo el contenido tocado DEBE seguir en español, igual que el resto de la skill.
- RNF-2: Ningún archivo Markdown resultante DEBE quedar con enlaces rotos, encabezados huérfanos o listas/tablas mal formadas a causa de la eliminación.
- RNF-3: El cambio DEBE dejar en consistencia interna el resto de `SKILL.md`, `AGENTS.md` y `CLAUDE.md`: ninguna otra sección DEBE seguir prometiendo un módulo de Cursor que ya no existe.

## Casos de error

- SI, tras aplicar el cambio, queda alguna mención de "Cursor" en `skills/groundwork/` (fuera de esta carpeta de specs) o en `AGENTS.md`/`CLAUDE.md`/`README.md` de la raíz, ENTONCES el sistema DEBE considerarse incompleto y no se debe dar por cerrada la funcionalidad.
- SI algún repo ya tiene instalado un módulo de Cursor por haber usado una versión anterior de `groundwork`, ENTONCES el sistema NO DEBE intentar desinstalarlo automáticamente (ver "Fuera de alcance").

## Fuera de alcance

- Desinstalar o modificar módulos de Cursor ya instalados en repos de terceros que aplicaron `groundwork` antes de este cambio (este repo no tiene `.cursor/` instalado, así que tampoco aplica aquí).
- Agregar o modificar soporte para cualquier otra herramienta (Gemini CLI, Copilot, OpenCode, Claude Code).
- Cualquier cambio de versión, changelog o anuncio de breaking change: no existe `CHANGELOG.md` en este repo ni versionado semántico declarado.
- Decidir si en el futuro se vuelve a dar soporte a Cursor.

## Preguntas abiertas

- Ninguna bloqueante para pasar a `/sdd-clarify`. A confirmar en esa fase, si hace falta: el título definitivo de `references/otras-herramientas.md` una vez que ya no mencione Cursor (por ejemplo si pasa a listar solo "Gemini CLI, Copilot y otras"), ya que es un detalle de redacción y no cambia ningún requisito de esta spec.

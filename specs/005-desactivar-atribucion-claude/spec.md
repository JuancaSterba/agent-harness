# Spec 005: Desactivar atribución automática de Claude Code
Estado: aprobada

## Problema y objetivo

Por defecto, Claude Code agrega una línea `Co-Authored-By: Claude ... <noreply@anthropic.com>` en los mensajes de commit y un pie `"Generated with Claude Code"` en las descripciones de los Pull Requests que crea. Como consecuencia, el historial de commits y los PR quedan firmados por la herramienta y GitHub pasa a listar a `@claude` como colaborador (*Contributor*) del repositorio.

Claude Code permite controlar ambos textos mediante la clave `"attribution"` en `.claude/settings.json` (configuración vigente que reemplaza al ajuste deprecado `includeCoAuthoredBy`), aceptando cadenas vacías (`"commit": ""` y `"pr": ""`) para desactivarlos por completo. Hoy ni la plantilla del módulo Claude Code de la skill (`skills/agent-harness/assets/claude-code/settings.json`) ni la configuración aplicada en este propio repositorio (`.claude/settings.json`) definen `"attribution"`, por lo que la atribución automática permanece activa tanto acá como en los repositorios que se inicializan con `agent-harness`.

El objetivo de esta spec es desactivar por defecto ambas atribuciones (`commit` y `pr`) en el módulo Claude Code de la skill y en la copia local de este repositorio, conservando intactos los permisos actuales y garantizando que, al aplicar la skill sobre un repositorio existente que ya tenga configurada su propia clave `"attribution"`, se respete y conserve el valor del usuario sin sobrescribirlo.

## Usuarios

- Quien mantiene o colabora en este repositorio (`agent-harness`) usando Claude Code, para que los nuevos commits y Pull Requests no incluyan firma ni pie automáticos de la herramienta.
- Quien inicializa o adapta otro repositorio con la skill `agent-harness` eligiendo el módulo Claude Code, para recibir la atribución desactivada por defecto sin perder una configuración `"attribution"` que ya hubiera definido previamente en su proyecto.

## Requisitos funcionales

- RF-1: El sistema DEBE definir en la plantilla del módulo Claude Code (`skills/agent-harness/assets/claude-code/settings.json`) la clave `"attribution"` con `"commit": ""` y `"pr": ""`.
- RF-2: El sistema DEBE definir en la configuración local de Claude Code de este repositorio (`.claude/settings.json`) la clave `"attribution"` con `"commit": ""` y `"pr": ""`.
- RF-3: CUANDO el módulo Claude Code se aplique en un repositorio donde `.claude/settings.json` no exista o no contenga la clave `"attribution"`, las instrucciones del módulo (`skills/agent-harness/references/claude-code.md`) DEBEN indicar que se defina en `.claude/settings.json` la clave `"attribution"` con `"commit": ""` y `"pr": ""`.
- RF-4: CUANDO el módulo Claude Code se aplique en un repositorio cuyo `.claude/settings.json` ya contenga la clave `"attribution"` (completa o parcial), las instrucciones del módulo (`skills/agent-harness/references/claude-code.md`) DEBEN indicar que se conserve sin cambios ni agregados de subclaves el bloque `"attribution"` existente del usuario.

## Requisitos no funcionales

- RNF-1: Todo el contenido documental que se agregue o modifique en la skill DEBE estar redactado en español y mantener el estilo conciso del resto del repositorio.
- RNF-2: Tanto `skills/agent-harness/assets/claude-code/settings.json` como `.claude/settings.json` DEBEN conservar intacto su bloque `"permissions"` actual (las listas `"ask"` y `"deny"` existentes, sin altas, bajas ni modificaciones).
- RNF-3: Las instrucciones de fusión de `.claude/settings.json` en `skills/agent-harness/references/claude-code.md` DEBEN indicar que se preserven las demás claves y reglas de `"permissions"` ya existentes en el archivo destino sin sobrescribirlas ni eliminarlas (sumando las reglas del módulo solo cuando falten).
- RNF-4: Los archivos `skills/agent-harness/assets/claude-code/settings.json` y `.claude/settings.json` DEBEN ser JSON sintácticamente válido (parseables sin errores).
- RNF-5: El sistema NO DEBE utilizar ni introducir la clave deprecada `"includeCoAuthoredBy"`.

## Casos de error

- SI el repositorio destino ya cuenta con un archivo `.claude/settings.json` cuyo contenido no es JSON válido (no se puede parsear), ENTONCES las instrucciones del módulo (`skills/agent-harness/references/claude-code.md`) DEBEN indicar que se informe el error concreto al usuario y se frene sin sobrescribir ni alterar ese archivo.

## Fuera de alcance

- Otros módulos de herramientas de la skill (`opencode`, `gemini-cli`, `copilot`) y el modo universal.
- El archivo de configuración global de Claude Code en la máquina del usuario (`~/.claude/settings.json`).
- Reescribir commits históricos de Git o editar descripciones de Pull Requests ya creados para eliminar atribuciones anteriores.

## Preguntas abiertas

Ninguna.

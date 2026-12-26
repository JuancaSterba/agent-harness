# OpenCode

| Plantilla | Destino |
|---|---|
| `assets/opencode/agents/*.md` | `.opencode/agents/` |
| `assets/opencode/comando.template.md` | `.opencode/commands/sdd-*.md`, uno por comando |

`AGENTS.md` se lee sin configuración.

## Versión

Las plantillas usan la sintaxis V2: `permissions` como lista de reglas `action` / `resource` / `effect`, con las acciones `shell` y `subagent`. En V1 la clave era `permission` y las acciones `bash` y `task`. **Si `opencode --version` da 1.x, no copies las plantillas tal cual:** la V1 carga los agentes pero ignora `permissions` sin mostrar ningún error, así que el reviewer y el coordinador quedarían con permiso para editar. Proponé actualizar a V2 o consultá https://opencode.ai/v1/docs/permissions/ y traducilas. Ojo al instalar: el paquete npm `opencode-ai` es la V1 y `@opencode/cli` es la V2. Ante un error de carga, mirá https://opencode.ai/docs/agents/, porque el formato cambia.

Cómo se evalúan las reglas:

- Gana la **última** que coincide: primero la general, después las excepciones.
- `*` también abarca `/`, así que `specs/*` cubre subcarpetas.
- Un patrón de shell terminado en ` *` también cubre el comando sin argumentos.
- Sin reglas propias, un agente puede hacer casi todo. Los límites hay que escribirlos.
- Cada subagente usa sus propios permisos, no los del coordinador.

Los permisos evitan desvíos, no son un aislamiento de seguridad: un comando de tests permitido puede ejecutar cualquier código del repo.

## Roles

| Agente | Modo | Puede | No puede |
|---|---|---|---|
| coordinator | primary | leer, delegar en los otros tres | editar, shell, web |
| planner | subagent | escribir en `specs/` | shell, editar lo demás |
| implementer | subagent | código, tests, shell, `docs/` | cambiar `spec.md` o `plan.md`, mergear PR |
| reviewer | subagent | leer, `git diff/status/log/show`, tests | editar |

Conviene que implementer y reviewer usen modelos distintos: quien revisa no debería compartir los puntos ciegos de quien escribió.

## Modelos

Usá solo IDs que devuelva `opencode models`. Criterio:

- **coordinator:** solo enruta; alcanza uno rápido y económico.
- **planner y reviewer:** buen razonamiento y contexto largo (por ejemplo, un Gemini Pro).
- **implementer:** fuerte en código (por ejemplo, un Claude Sonnet); el más caro, solo para refactors pesados.

Si el usuario no elige, omití la línea `model:`: el subagente hereda el modelo del padre.

## opencode.json

Agregá la clave al archivo existente sin tocar el resto. Si no existe, crealo en la raíz:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "coordinator"
}
```

## Ajustes

- Sin tests todavía: quitá la regla `{{CMD_TESTS}}` del reviewer y avisalo.
- Con varios comandos de tests: una regla `allow` por comando.
- Si el repo ya tiene agentes con esos nombres, mostrá las diferencias antes de cambiarlos.

## Verificación

Reiniciá OpenCode, porque los agentes se cargan al arrancar. Comprobá que:

1. los cuatro agentes aparecen con su modo, su modelo y **sus reglas de permisos** (`opencode debug agents` en la terminal). Que el agente aparezca en `/agents` no prueba que los permisos se hayan aplicado;
2. `coordinator` es el predeterminado (`opencode debug config` muestra `default_agent`);
3. los `/sdd-*` aparecen en la lista de comandos.

Si no podés ejecutar OpenCode en este entorno, decí que falta esta verificación y dejale los pasos al usuario.

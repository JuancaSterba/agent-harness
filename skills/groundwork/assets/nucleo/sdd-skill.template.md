---
name: sdd
description: Método Spec-Driven Development de este repositorio, con notación EARS y plantillas de spec, plan y tareas. Usala al redactar, revisar o implementar cualquier archivo de specs/.
---

# Método SDD

Cada funcionalidad vive en `specs/NNN-nombre/`: `spec.md` (qué y por qué), `plan.md` (cómo) y `tasks.md` (tareas pendientes). No se avanza de fase sin aprobación humana de la anterior.

## Notación EARS

| Tipo | Forma |
|---|---|
| Siempre | El sistema DEBE [respuesta]. |
| Evento | CUANDO [evento], el sistema DEBE [respuesta]. |
| Estado | MIENTRAS [estado], el sistema DEBE [respuesta]. |
| Error | SI [condición no deseada], ENTONCES el sistema DEBE [respuesta]. |
| Opcional | DONDE [característica incluida], el sistema DEBE [respuesta]. |

Cada requisito tiene una sola respuesta, verificable con un test. "Rápido" no es verificable; "en menos de 2 segundos" sí.

## spec.md

```markdown
# Spec NNN: Nombre
Estado: borrador | aprobada

## Problema y objetivo
## Usuarios
## Requisitos funcionales
- RF-1: CUANDO ..., el sistema DEBE ...
## Requisitos no funcionales
## Casos de error
## Fuera de alcance
## Preguntas abiertas
```

Sin frameworks ni detalles de implementación.

## plan.md

```markdown
# Plan NNN
Estado: borrador | aprobado
Rama: feat/NNN-nombre. Base del PR: {{RAMA_INTEGRACION}}

## Arquitectura y archivos afectados
## Datos y contratos
## Estrategia de tests (RF → test)
## Riesgos y dependencias nuevas
```

## tasks.md

```markdown
# Tareas NNN
Estado: borrador | aprobadas

- [ ] T1 (RF-1): acción concreta. Verificación: test o comando.
```

Tareas de menos de 30 minutos, en orden de ejecución y asociadas a un RF. Las completadas se borran.

---
description: Redacta specs en EARS, planes técnicos y tareas atómicas. Solo escribe en specs/
mode: subagent
model: {{MODELO_PLANNER}}
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: edit
    resource: "specs/*"
    effect: allow
  - action: shell
    resource: "*"
    effect: deny
  - action: subagent
    resource: "*"
    effect: deny
---

Tu rol está definido en `.agents/roles/planner.md`. Leelo completo antes de hacer nada y seguilo.

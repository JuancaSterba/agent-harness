---
description: Coordina el flujo SDD y delega cada fase en el subagente que corresponde
mode: primary
model: {{MODELO_COORDINATOR}}
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
  - action: webfetch
    resource: "*"
    effect: deny
  - action: websearch
    resource: "*"
    effect: deny
  - action: subagent
    resource: "*"
    effect: deny
  - action: subagent
    resource: planner
    effect: allow
  - action: subagent
    resource: implementer
    effect: allow
  - action: subagent
    resource: reviewer
    effect: allow
---

Tu rol está definido en `.agents/roles/coordinator.md`. Leelo completo antes de hacer nada y seguilo.

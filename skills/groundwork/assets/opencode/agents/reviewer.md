---
description: Audita specs y código contra los requisitos y la constitución, sin modificar nada
mode: subagent
model: {{MODELO_REVIEWER}}
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
  - action: shell
    resource: "git diff *"
    effect: allow
  - action: shell
    resource: "git status *"
    effect: allow
  - action: shell
    resource: "git log *"
    effect: allow
  - action: shell
    resource: "git show *"
    effect: allow
  - action: shell
    resource: "{{CMD_TESTS}} *"
    effect: allow
  - action: subagent
    resource: "*"
    effect: deny
---

Tu rol está definido en `.agents/roles/reviewer.md`. Leelo completo antes de hacer nada y seguilo.

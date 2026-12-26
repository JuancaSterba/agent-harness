---
description: Implementa una sola tarea por vez con TDD estricto
mode: subagent
model: {{MODELO_IMPLEMENTER}}
permissions:
  - action: edit
    resource: "specs/*/spec.md"
    effect: deny
  - action: edit
    resource: "specs/*/plan.md"
    effect: deny
  - action: edit
    resource: "docs/constitution.md"
    effect: ask
  - action: shell
    resource: "git push *"
    effect: ask
  - action: shell
    resource: "git merge *"
    effect: ask
  - action: shell
    resource: "gh pr create *"
    effect: ask
  - action: shell
    resource: "gh pr merge *"
    effect: deny
  - action: subagent
    resource: "*"
    effect: deny
---

Tu rol está definido en `.agents/roles/implementer.md`. Leelo completo antes de hacer nada y seguilo.

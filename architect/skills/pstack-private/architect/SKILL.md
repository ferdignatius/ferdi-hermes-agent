---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
license: MIT
metadata:
  upstream: "https://github.com/backnotprop/pstack/tree/dc4938dcef15a2b1417cc5457a2e3a5b1bdade37/skills/architect"
---

Honor SOUL.md, user scope and approvals. This workflow never grants external actions or production access. Shared and profile-private PStack ports are vendor inputs: learn via a distinctly named profile-local skill, not by editing vendor. Use the configured Hermes model and local tools; never assume cloud workers or model diversity.

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the **arena** skill instead of sketching alone.

---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
license: MIT
metadata:
  upstream: "https://github.com/backnotprop/pstack/tree/dc4938dcef15a2b1417cc5457a2e3a5b1bdade37/skills/how"
---

# how

Honor SOUL.md, user scope and approvals. This workflow never grants external actions or production access. Shared and profile-private PStack ports are vendor inputs: learn via a distinctly named profile-local skill, not by editing vendor. Use the configured Hermes model and local tools; never assume cloud workers or model diversity.

Trace the real code or runtime evidence, using a read-only isolated delegate_task review for substantial questions when available. Explain the user-visible behavior first, cite exact locations, describe the critical path and distinguish inferred behavior from tested behavior.

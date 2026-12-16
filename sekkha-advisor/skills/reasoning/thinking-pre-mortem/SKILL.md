---
name: thinking-pre-mortem
description: Use before a risky launch. Turn failures into checks.
license: MIT
metadata:
  version: "1.0.0"
  author: TJ Boudreaux; Chancellor adaptation
---

# Pre-mortem

1. Imagine the plan already failed at a specific future checkpoint. Say what failed in observable terms. Generate distinct, plan-specific causes before ranking them; include assumptions, dependencies, execution, and external changes.
2. Keep the risks most likely to change the plan or with severe credible downside. For each, name an enabling condition, convert it into a checkable prevention requirement or contingency, and assign an owner or flag that one is missing.
3. Tie each top risk to an explicit plan change and a checkpoint with a proceed, pause, or stop criterion. Mark estimated likelihood as uncertain where evidence is thin.

Stop when top risks have practical gates or when remaining paths add nothing actionable. Do not use pre-execution analysis to delay emergency containment.

Upstream: [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills). [MIT notice](LICENSE.txt).

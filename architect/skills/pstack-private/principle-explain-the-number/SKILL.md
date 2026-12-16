---
name: principle-explain-the-number
description: "Apply before you measure, and before you trust, report, or act on a number you measured: a speedup, a regression, a throughput, a latency, or an eval result. Find what limits it, and rule out that it measured something other than the work you think."
license: MIT
metadata:
  upstream: "https://github.com/backnotprop/pstack/tree/dc4938dcef15a2b1417cc5457a2e3a5b1bdade37/skills/principle-explain-the-number"
---

Honor SOUL.md, user scope and approvals. This workflow never grants external actions or production access. Shared and profile-private PStack ports are vendor inputs: learn via a distinctly named profile-local skill, not by editing vendor. Use the configured Hermes model and local tools; never assume cloud workers or model diversity.

# Explain the Number

- **Write the decision before you run.** Name the result that would change it, and the noise floor. Stop when the run-to-run spread is larger than the effect.
- **Ask "why not double?"** Name the resource or code path that bounds the result, from a profile or counters taken during a run. A guess from reading the code is not a limiter.
- **List what else the number could be measuring** (errors, skipped or cached work, code that never ran, an untuned side, noise, a piece too small to matter) and rule out each one with evidence.
- **Keep the run count, the spread, and the limiter with the number.**

For a performance number, run the [benchmark-checklist](https://github.com/backnotprop/pstack/tree/dc4938dcef15a2b1417cc5457a2e3a5b1bdade37/skills/benchmark-checklist) skill. For an eval result, ask whether every run did the task, whether the gap holds across trials and models, and whether the scenario matters.

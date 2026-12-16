---
name: statechart
description: "Check a TLA+ model with TLC or a Lean 4 proof and draw it as Mermaid. Report shortest bug paths for TLA+, and plain-English lemma graphs, proof trees, gaps, failing steps, native code, and custom axioms for Lean 4. Use for /statechart."
license: MIT
metadata:
  upstream: "https://github.com/backnotprop/pstack/tree/dc4938dcef15a2b1417cc5457a2e3a5b1bdade37/skills/statechart"
---

# statechart

Honor SOUL.md, user scope and approvals. This workflow never grants external actions or production access. Shared and profile-private PStack ports are vendor inputs: learn via a distinctly named profile-local skill, not by editing vendor. Use the configured Hermes model and local tools; never assume cloud workers or model diversity.

Draw the domain transitions or proof structure from the project’s actual TLA+ or Lean sources. Run only the project’s documented, already-installed verifier; verify its version and exit status. Report concrete counterexamples and replay them as local behavior tests when practical. If Java/TLC or Lean is absent, provide a Mermaid diagram and explicitly label it unverified. Do not run upstream bootstrap or install a verifier.

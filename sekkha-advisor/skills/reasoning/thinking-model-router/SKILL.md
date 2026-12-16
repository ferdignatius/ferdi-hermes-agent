---
name: thinking-model-router
description: Use when method choice is unclear. Route by problem.
license: MIT
metadata:
  version: "1.0.0"
  author: TJ Boudreaux; Chancellor adaptation
---

# Thinking Model Router

## Select, then load

1. Return NONE and answer directly if the ask is routine, a cheap lookup settles it, or no method would improve the answer. If a method obviously fits, load it directly rather than invoking the router for ceremony.
2. For ambiguous method selection, identify the decision or deliverable, the dominant unknown, available evidence, stakes, time, and cost of undoing the choice. Match the dominant unknown to the table below. Prefer a method with usable inputs and an output that could change the next action; break ties by lower cost. If none qualifies, use NONE.
3. Default to one primary. Add a second or third only when each resolves a different material question left open by the primary; never exceed three per problem by default, including across reroutes. Do not stack neighboring methods to repeat their work.
4. Load only the chosen method pages, in sequence, using the host's skill loader (Hermes: `skill_view` with the exact `name`). Do not preload the catalog. If a chosen method is unavailable, use a clearly fitting available one or answer directly. If evidence changes the problem, reconsider once within the same budget. Stop once further analysis is unlikely to change the action.

| Dominant unknown | Exact skill ID |
| --- | --- |
| Which asserted constraints are actually binding? | `thinking-first-principles` |
| Which goal, premise, or definition is missing? | `thinking-socratic` |
| What is the strongest credible case against the current position? | `thinking-steel-manning` |
| Which test or observation distinguishes plausible causes? | `thinking-scientific-method` |
| How likely or how large is an uncertain outcome? | `thinking-probabilistic` |
| What feedback or delays sustain recurring behavior? | `thinking-systems` |
| What downstream effect of this specific action changes the decision? | `thinking-second-order` |
| What could be removed rather than adding complexity? | `thinking-via-negativa` |
| When is continued search no longer worth it? | `thinking-bounded-rationality` |
| What is the best forgone use of the same scarce resources? | `thinking-opportunity-cost` |
| How could a chosen plan fail before it ships? | `thinking-pre-mortem` |
| How costly is undoing the commitment, and can it be staged? | `thinking-reversibility` |

Keep the routing rationale brief: method, distinct question if any, and exit. Do not expose a routing template unless requested.

After a verifiable outcome on a consequential decision, load [the evaluation and improvement protocol](references/evaluation.md). Do not load it just to route a question. See [upstream audit](references/upstream-audit.md) for provenance and compatibility; it is not runtime guidance.

---
name: thinking-reversibility
description: Use for lock-in. Price the undo path and stage the bet.
license: MIT
metadata:
  version: "1.0.0"
  author: TJ Boudreaux; Chancellor adaptation
---

# Reversibility

1. Name the concrete undo path. Estimate time, switching cost, affected parties, residual data or contractual commitments, and what cannot actually be restored.
2. Compare recovery from a wrong commitment against the cost of waiting and any closing option. Classify as cheap to undo, recoverable at meaningful cost, or effectively irreversible for this horizon. Do not mistake technical rollback for restoration of business or third-party impacts.
3. Match deliberation to residual risk. Where possible use a pilot, cap, staged commitment, or exit clause; specify the rollback threshold and owner. A pilot does not excuse required safety, correctness, or approval gates.

When delegating, agree on the outcome, decision rights, resource limits, checkpoint, and escalation threshold before work starts. If readiness is uncertain, narrow the task before taking over decisions; this protects affected people without depriving the owner of practice. Let a bounded experiment fail only if affected people are protected and the loss is recoverable; warn about material risks instead of engineering a lesson through silence. Restore narrower authority after observable follow-through, not after an arbitrary penalty period. For volunteer or team mandates, see [delegation and accountability](references/delegation-and-accountability.md).

Stop when the undo path and decision depth are explicit, or when a missing fact about undo cost warrants a check.

Upstream: [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills). [MIT notice](LICENSE.txt).

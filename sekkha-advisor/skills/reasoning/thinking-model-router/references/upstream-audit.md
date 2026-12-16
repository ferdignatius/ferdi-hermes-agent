# Upstream audit and adaptation

Source: https://github.com/tjboudreaux/cc-thinking-skills/tree/7b8fece345dfaa11773be7152ccd194589cb5437 — MIT, copyright 2025 TJ Boudreaux. The adapted router and each method carry the upstream notice alongside `SKILL.md`; preserve it when copying to Git or another agent.

Reviewed the router and all twelve selected upstream skill bodies. Each source folder contributes Markdown only. All thirteen upstream frontmatters declare `disable-model-invocation: true`; omitted in the portable package to allow on-demand discovery. Removed the Claude `Skill` namespace invocation, non-selected catalog routes, mandatory output templates, and weighted scoring. No Claude plugin, upstream evaluation runner, package, service, hook, script, or CLI is needed at runtime. The host needs standard skill discovery and targeted loading (Hermes `skill_view`). Native update support uses Hermes `skill_manage`, not an upstream dependency.

| Source (slug after `thinking-`) | Audit finding and adaptation |
| --- | --- |
| model-router | Claude invocation and catalog mismatch; route by dominant unknown, exact installed IDs, early abstention, one primary and at most three distinct methods by default. |
| first-principles | Method is portable; unsupported assumptions remain testable rather than declared false, and real constraints survive reconstruction. |
| socratic | Removed noninstalled OODA/Five Whys references; self-resolve first and ask only decision-changing questions. |
| steel-manning | Removed Red Team referral and rigid output; preserve fidelity, overturn conditions and genuine disagreement only. |
| scientific-method | Removed noninstalled diagnostic handoffs; favor discriminating observations, controls where useful, and explicit provisional status when evidence is unavailable. |
| probabilistic | Retained justified base rates and odds updates; do not equate confidence intervals with event probabilities or imply unsupported precision bands. |
| systems | Removed Cynefin and Theory of Constraints referrals; isolate stocks, flows, loops, delays and feasible leverage. |
| second-order | Removed tension between fixed cascade depth and stop rule; trace only links material to the decision. |
| via-negativa | Preserve safety controls and stage uncertain removals; analysis is not authority to delete. |
| bounded-rationality | Separate discretionary search from mandatory checks; no threshold relaxation after seeing outcomes except criteria already optional. |
| opportunity-cost | Compare feasible same-resource alternatives and separate forgone value from incremental net value; avoid double-counting costs. |
| pre-mortem | Removed OODA handoff; keep prospective hindsight and plan-specific verification gates. |
| reversibility | Replace rough day/week cutoffs with recovery cost in context; preserve residual harm and correctness gates. |

Overlap boundaries: Socratic clarifies the premise; Steelmanning tests opposing arguments. Scientific Method discriminates causes; Probabilistic Reasoning sizes outcomes and updates forecasts. Systems maps recurrent structure; Second-order traces consequences of one action. Reversibility prices undo; Pre-mortem covers failure pathways; Via Negativa tests removal; Opportunity Cost compares forgone use; Bounded Rationality limits optional search. Native domain skills can handle the underlying task, but do not repeat the same checks or confuse a reasoning lens with permission to act.

Upstream benchmark results are not a certification of these adaptations or of this profile/model; compare locally before adopting efficacy claims.

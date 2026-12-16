# Outcome-based evaluation and maintenance

Use this reference for an explicit review or when actual outcomes arrive for a consequential decision. It is not a standing context preload.

## Before acting

Where attribution matters, record the decision, route and distinct roles, baseline or alternative, assumptions, an observable outcome metric, observation window, and what would overturn the recommendation. Store case-specific notes only in the authorized decision record, not in reusable skills.

## After observing

Compare the planned metric and baseline with what actually happened; note evidence quality, confounds, changes in conditions, and the plausible contribution of the selected method. Assess process and outcome separately: a sound decision can have a bad realization and a poor decision can get lucky. Satisfaction is feedback on usefulness, not validation of factual claims. If timing, baseline, or evidence is missing, record the learning as provisional without rewriting the skill. Do not copy sensitive case details into skills.

## Native maintenance

Once a reusable error or improvement is backed by verified outcomes or reproducible evidence, replay the triggering case plus a counterexample/near-neighbor and a simple abstention case. Prefer a targeted native `skill_manage` patch to the existing method or router; preserve effective safeguards and failure conditions. Use a reference for richer evaluation material, not duplicated procedure. Background review may propose the same kind of patch but must use the same evidence standard. Follow any configured write-approval gate; do not sidestep it. Leave `SOUL.md` untouched unless the user explicitly approves a change to it. Recheck the patch on fresh cases before calling it an improvement.

## Behavior and effectiveness tests

On a fresh profile session, run simple, single-route, multi-route and misleading-neighbor prompts. Inspect actual skill loads, not merely the model's account. For simple prompts require no load; on complex work require a fitting route and no more than three distinct methods. Check that secondary methods answer different questions, claims match evidence, and the action names relevant trade-offs. Compare identical prompts with and without reasoning skills under the same model and settings, blind-score correctness, useful next actions, grounding and unnecessary questions, and compare latency/tool loads separately. Keep a holdout set and include actual decision outcomes before claiming improved judgment.

Example cases: a short factual definition (NONE); a recurring backlog that rebounds after hiring (systems); logs supporting competing causes (scientific method); a vendor lock-in comparison where freeing the same budget funds the next-best option (reversibility and opportunity cost if both questions materially affect the choice); a forecast with no data (label uncertainty rather than inventing rates); a launch with rollback already verified but unresolved adoption risk (pre-mortem, not reversibility by default).

---
name: thinking-probabilistic
description: Use for uncertain forecasts. Bound and update estimates.
license: MIT
metadata:
  version: "1.0.0"
  author: TJ Boudreaux; Chancellor adaptation
---

# Probabilistic Reasoning

1. Define an observable event and resolution horizon, or an estimand and units. Measure or look up cheap facts first. Choose the most relevant reference class and explain any deviation; if unavailable, label the estimate subjective and use broad scenarios or ranges.
2. Separate event probability from an interval for an uncertain quantity. State assumptions, what would resolve the forecast, and which values flip the decision. For a quantity, bound material factors and check sensitivity instead of promising an arbitrary precision band.
3. Update explicitly when material evidence arrives. Where supported, use posterior odds = prior odds × likelihood ratio, then convert odds to probability. If the likelihood ratio is unknown, use justified scenarios or a qualitative directional update; do not invent a numeric Bayes factor or count correlated evidence twice. When the outcome is underspecified or the evidence cannot distinguish the options, state that no defensible probability is available. Do not report 50:50 as a synonym for ignorance. Name the narrower criterion the evidence actually supports, and distinguish it from the requested long-term outcome.

Stop when the decision is stable across plausible values or the next update requires evidence not yet available.

Upstream: [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills). [MIT notice](LICENSE.txt).

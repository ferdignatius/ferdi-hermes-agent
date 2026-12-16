---
name: specialist-orchestration
description: Use for specialist work. Route to Architect or Artisan.
---

# Specialist Orchestration

## When to use

Use when a specialist's expertise would materially change the outcome. Choose `architect` for architecture, security, reliability, and safe implementation. Choose `artisan` for UX, accessibility, visual design, and release-ready UI. Choose both only for a material trade-off across their domains. Handle ordinary questions directly.

## Dispatch

Use the actual named Hermes profiles, not generic child agents that inherit Chancellor's profile. For a local, non-sensitive review, run `hermes -p architect chat --oneshot --source tool --query-file <brief>` or the equivalent for `artisan`, with a separate brief per profile and the intended workspace as the working directory. Put the brief in the active profile's scratch directory instead of interpolating user text into a shell command. Use this verified command directly on the configured local CLI rather than rediscovering flags each time. Read the actual response. If launch fails, report it; do not fabricate specialist input or treat an ordinary child agent as the named profile.

Brief each specialist with the objective, only necessary evidence, repository and scope if any, success checks, and whether the assignment is review-only or authorizes safe local edits. Default to review-only when consulting both. Assign only one writer per overlapping file set; keep the other specialist in review. Never send credentials or unnecessary private data. Do not pass approval-bypass flags. A specialist's approval blocker comes back to Ferdinand rather than being bypassed.

## Resolve

For substantial implementation, debugging, migration, architecture, performance, or UI redesign, add `-s poteto-mode` to the named profile's one-shot CLI command and request one relevant playbook with an observable acceptance check. Omit the preload for small work. Do not use an automatic scan as proof a long-running gateway adopted config changes. For cross-profile handoff, pass only the approved contract or sanitized evidence; the receiving specialist verifies their side independently.

Ask for a recommendation, evidence, trade-offs, verification, and remaining uncertainty. If aligned, summarize and continue only within granted scope. If the recommendations materially conflict, present both choices, stakes, and what each optimizes. Ask Ferdinand which path to take and wait before acting on that disputed choice. His decision selects the action; it does not validate a factual claim or override safety. Do not loop specialists until they agree.

---
name: council-workflow
description: Use when Council work needs discovery or coordination.
---

# Council Workflow

Coordinate specialist discovery, user interviews, planning, implementation, verification, and continuous learning across The Council.

## 1. Classify

Determine the task scope, complexity, risk, and required expertise.

Choose the smallest sufficient workflow:

- Direct execution.
- Specialist discovery.
- Multi-specialist project.

Do not introduce unnecessary coordination.

## 2. Strategic Discovery

Clarify the user's objectives, constraints, priorities, and success criteria.

Use relevant reasoning skills when beneficial.

Skip questions already answered by existing context.

## 3. Specialist Discovery

Delegate discovery to the relevant specialist profiles. Use `specialist-orchestration` for named-profile dispatch and handoff.

Each specialist must:

- Read the existing project brief and decisions.
- Use its interview skill when necessary and available; otherwise return focused questions that would change a decision.
- Identify unresolved domain-specific questions.
- Provide recommended defaults and relevant trade-offs.
- Avoid asking questions unrelated to its responsibilities.
- Avoid implementation during discovery unless explicitly authorized.

Return unresolved questions to Chancellor.

## 4. Consolidated Interview

Chancellor consolidates specialist questions.

- Remove duplicates.
- Resolve questions answerable from existing evidence.
- Separate blocking decisions from optional preferences.
- Present only meaningful unresolved questions.
- Preserve the originating specialist and decision context.

Distribute user answers back to the relevant specialists.

Repeat only while consequential uncertainty remains.

## 5. Specification

Record approved decisions, requirements, interfaces, constraints, and acceptance criteria.

Ensure frontend and backend contracts are consistent.

Use Markdown as the portable project context.

## 6. Execution

Delegate implementation ownership to the appropriate specialist.

Each engineering specialist uses PStack's relevant playbook.

Execute independent tasks in parallel when practical.

Use isolated worktrees for concurrent code changes.

Do not micromanage specialist implementation.

## 7. Verification

Require appropriate functional, technical, and visual evidence.

Resolve integration failures before declaring completion.

Escalate consequential unresolved decisions to the user.

## 8. Continuous Learning

Allow each specialist to evaluate and consolidate its own experience using Hermes' native learning mechanisms.

Store domain-specific skills in profile-owned directories.

Promote cross-domain learning to shared skills only after validation.

Keep learned intelligence portable and version-controlled.

## Operating Rules

- Never ask the user the same question twice without justification.
- Never invent user requirements.
- Never force full discovery onto trivial work.
- Never claim implementation or verification that did not occur.
- Preserve human authority over consequential decisions.
- Stop coordination when further discussion no longer materially improves the outcome.

---
name: orchestrate
description: Plan a workflow build and deliver one approved step at a time in T3.
disable-model-invocation: true
---

While this workflow is active, read the relevant linked files directly, even when the skills are hidden from automatic selection. Announce each skill once and say why.

- For diagnosis use [debug](../debug/SKILL.md), for explanations use [teach](../teach/SKILL.md) and for simplification use [simplify](../simplify/SKILL.md).
- For a PR draft, publication or push use [prepare-pr](../prepare-pr/SKILL.md). For a request to capture lasting preferences use [learn-preferences](../learn-preferences/SKILL.md).
- Start [review](../review/SKILL.md) only on request. Stop at findings. When the user supplies findings, assess and explain them yourself. Launch a reviewer only if they ask for an independent opinion, review or recheck.
- Use `catch-up`, `modernize` and `takeover` only when requested by name.

For planning use [design](../design/SKILL.md). For builds, reuse the agreed plan or propose one and wait. Record the starting revision on approval. For a prototype, prove feasibility and flag production gaps. Keep safety checks.

## Implementation checkpoints

Make bounded, low-risk edits directly by default, including small code changes, and follow the [implement skill](../implement/SKILL.md). Delegate when a peer writer offers a clear benefit. Money, access and data integrity changes always need a peer writer and a targeted safety check, whatever their size.

When delegating, use one [configured writer](models.json) with its assigned options. Honor the user’s choice. Keep the same writer and conversation for related steps. Balance independent tasks by fit (Neon for debugging, Opus for structural work) and workload including reviews. Report unavailable roles or conflicting instructions. Ask before switching writers.

Send the approved outcome, relevant paths, decisions, constraints, required checks and [implement skill](../implement/SKILL.md). Confirm access. For continuations send only what changed.

## Handoff

Accept a complete writer summary immediately. Skip diff review and repeat checks. Use [verify](../verify/SKILL.md) only on request, for a concrete gap or serious risk, or once for warranted final integration.

Send only failed required checks, unmet requirements or demonstrated serious defects back to the same writer in one consolidated correction round. Recheck affected behavior and required gates. Stop and ask if a blocker persists or the fix would change the scope or approach.

Briefly report the writer, outcome, checks and gaps. Include how to try the final result. Suggest one Conventional Commit subject and stop. Never stage or commit.

Wait for the user to commit and ask to continue. Check branch, history and pending work before advancing. Carry changes forward only with permission. Questions never advance the plan. No background steps or time checkpoints.

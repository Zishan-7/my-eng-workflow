---
name: orchestrate
description: Plan a workflow build and deliver one approved step at a time in T3.
---

Start [review](../review/SKILL.md) only on request. Stop at findings.

For builds, reuse the agreed plan or [propose one](../design/SKILL.md) and wait. Record the starting revision on approval. For a prototype, prove feasibility and flag production gaps. Keep safety checks.

## Implementation checkpoints

Handle trivial low-risk edits directly. Inspect the result and run required checks. Money, access and data integrity changes always need a peer writer and a targeted safety check.

Use one [configured writer](models.json) with its assigned options. Honor the user’s choice. Keep the same writer and conversation for related steps. Balance independent tasks by fit (Neon for debugging, Opus for structural work) and workload including reviews. Report unavailable roles or conflicting instructions. Ask before switching writers.

Send the approved outcome, relevant paths, decisions, constraints, required checks and [implement skill](../implement/SKILL.md). Confirm access. For continuations send only what changed.

## Handoff

Accept a complete writer summary immediately. Skip diff review and repeat checks. Use [verify](../verify/SKILL.md) only on request, for a concrete gap or serious risk, or once for warranted final integration.

Send only failed required checks, unmet requirements or demonstrated serious defects back to the same writer in one round. Recheck affected behavior and required gates. Stop on unresolved blockers.

Briefly report the writer, outcome, checks and gaps. Include how to try the final result. Suggest one Conventional Commit subject and stop. Never stage or commit.

Wait for the user to commit and ask to continue. Check branch, history and pending work before advancing. Carry changes forward only with permission. Questions never advance the plan. No background steps or time checkpoints.

## Team budget

Count all implementation launches, fixes and replacements across steps. Maximum by highest risk is 1 for copy or simple UI, 2 for bounded fixes, 4 for standard features, 6 for complex features and 9 for high risk. Ask before exceeding it. Reviews have separate limits.

---
name: orchestrate
description: Coordinate engineering work in T3. Agree on a plan, then implement and verify one local commit at a time.
---

Keep one plan in the main thread. Honor solo requests and the requested stopping point. Route explicit review requests to [review](../review/SKILL.md). A workflow build ends with implementation and verification.

## Decide

Trace the affected flow. Use [debug](../debug/SKILL.md) for failures. Unless the plan is already approved, use [design](../design/SKILL.md) to propose the commits and wait for agreement before editing or assigning work. Follow the [approval rules](references/agent-behavior.md#who-decides) for risky refactors and changes of direction.

## Build the current commit

Follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints). Keep one active writer. Handle straightforward work directly with [implement](../implement/SKILL.md). Delegate substantial work when useful, limiting the assignment to the current commit and its tests.

Before delegating, check the [team budget](references/agent-behavior.md#team-budget) and [model assignments](models.json), including the coordinator. Use T3 delegation across providers. Report mismatches or missing access. Never silently substitute models.

Give the `implementer` the workspace, scope, approvals, skill path and checks. Confirm access. Workers return changes and evidence without committing or delegating. Wait for the writer to finish before taking over.

## Pause

[Verify](../verify/SKILL.md) the current change, including the integrated result on the last step. Follow the agreed local commit and pause instructions. Leave all later work idle. Never launch a review automatically.

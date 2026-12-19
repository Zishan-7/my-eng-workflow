---
name: orchestrate
description: Plan, implement and verify one step at a time in T3. Leave each commit to the user.
---

For a review or recheck request, use [review](../review/SKILL.md) and stop at findings. For builds, keep one plan in the main thread. Honor solo requests and the requested stopping point.

## Decide

Trace the affected flow. Use [debug](../debug/SKILL.md) for failures. Check [model assignments](models.json), including the coordinator. Unless already approved, use [design](../design/SKILL.md) to propose the steps and their writers. Wait for agreement before editing or assigning work. Follow the [approval rules](references/agent-behavior.md#who-decides) for risky refactors and changes of direction.

## Build the current step

Follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints) and the approved writer for each step. Keep one writer active. Use [implement](../implement/SKILL.md) for both direct and delegated work.

Before delegating, check the [team budget](references/agent-behavior.md#team-budget). Use T3 delegation across providers. Report mismatches or missing access. Never silently substitute models.

Give the writer the workspace, current step, approvals, skill path and checks. Confirm access. Workers return unstaged changes and evidence without committing or delegating. Wait for the writer to finish before taking over.

## Pause

[Verify](../verify/SKILL.md) the current change and, on the last step, the integrated result. Suggest a commit message and stop. Leave staging and committing to the user. Never launch a review automatically.

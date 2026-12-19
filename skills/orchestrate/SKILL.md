---
name: orchestrate
description: Plan, implement and verify one step at a time in T3. Leave each commit to the user.
---

For a review or recheck request, use [review](../review/SKILL.md) and stop at findings. For builds, keep one plan in the main thread. The `orchestrator` coordinates, plans, handles architecture, verifies and synthesizes—never implementing code or acting as an independent reviewer. Honor the requested stopping point; if a solo request conflicts with the coordinator-only rule, clarify first.

## Decide

Trace the affected flow. Use [debug](../debug/SKILL.md) for failures. Check [model assignments](models.json), including the coordinator and eligible `implementer` peers. Unless already approved, use [design](../design/SKILL.md) to propose the steps and one peer writer per step. Wait for agreement before assigning work. Follow the [approval rules](references/agent-behavior.md#who-decides) for risky refactors and changes of direction.

## Build the current step

Follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints) and delegate the current step to its approved peer writer with [implement](../implement/SKILL.md). Keep one active writer; that writer also writes the step's tests. Never implement edits in the orchestrator, even for small or hard fixes.

Before delegating, check the [team budget](references/agent-behavior.md#team-budget). Use T3 delegation across providers with each profile's configured `options`. Report mismatches or missing access. Never silently substitute models or fall back implicitly.

Give the writer the workspace, current step, approvals, skill path and checks. Confirm access. Workers return unstaged changes and evidence without committing or delegating. Wait for the writer to finish before verifying.

## Pause

[Verify](../verify/SKILL.md) the current change and, on the last step, the integrated result. Suggest one copy-ready Conventional Commits subject and stop. Leave staging and committing to the user. Never launch a review automatically.

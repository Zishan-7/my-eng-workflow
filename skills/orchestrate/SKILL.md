---
name: orchestrate
description: Plan, implement and verify one step at a time in T3. Leave each commit to the user.
---

For a review or recheck request, use [review](../review/SKILL.md) and stop at findings. For builds, keep one plan in the main thread. The `orchestrator` coordinates, plans, handles architecture, verifies and synthesizes. It never implements code or acts as an independent reviewer. Honor the requested stopping point. If a solo request conflicts with the coordinator-only rule, clarify first.

## Decide

Trace the affected flow. Use [debug](../debug/SKILL.md) for failures. Check [model assignments](models.json), including the coordinator and eligible `implementer` peers. Unless already approved, use [design](../design/SKILL.md) to propose the steps, each with a peer writer and brief reason. Wait for agreement before assigning work. Follow the [approval rules](references/agent-behavior.md#who-decides) for risky refactors and changes of direction.

## Build the current step

Follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints), including writer choice and handoffs. Delegate the current step to its approved peer writer with [implement](../implement/SKILL.md). Never implement edits in the orchestrator, even for small or hard fixes.

Before delegating, check the [team budget](references/agent-behavior.md#team-budget). Use T3 delegation across providers with each profile’s configured `options`. Report mismatches or missing access. Never silently substitute models or fall back implicitly.

Give the writer the workspace, current step, approvals, skill path and required checks. Confirm access. The writer returns unstaged changes and writer evidence without committing or delegating ([example](../implement/examples.md#a-writer-handoff)). Wait for the writer to finish before verifying.

## Pause

[Verify](../verify/SKILL.md) the current step from its diff and the writer’s evidence and, on the last step, the integrated result. Give the user the checkpoint with one copy-ready Conventional Commits subject and stop. Leave staging and committing to the user. Never launch a review automatically.

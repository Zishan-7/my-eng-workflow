---
name: orchestrate
description: Plan a workflow build and deliver one approved step at a time in T3.
---

For a requested [review](../review/SKILL.md), stop at findings. For a build, keep one plan here. Reuse the agreed scope and what you already know. If a plan is needed, use [design](../design/SKILL.md) and wait for agreement.

## Deliver one step

Follow the [checkpoints](references/agent-behavior.md#implementation-checkpoints). Handle approved trivial, low-risk edits directly. Inspect the result, satisfy project requirements and stop with one suggested Conventional Commit.

For substantive steps, send one approved [writer](models.json) the outcome, relevant paths, constraints, prior discoveries, approvals, [implement skill](../implement/SKILL.md) and required checks. Confirm access. Reuse the writer’s thread for related steps when practical. Respect the [team budget](references/agent-behavior.md#team-budget), configured options and approvals. Report unavailable roles without silent substitution.

## Accept the result

Match the [writer’s evidence](../implement/examples.md#a-writer-handoff) to the agreed outcome. If it covers the current change, hand it back. Skip parallel investigation, a second diff review and repeat checks.

Use [verify](../verify/SKILL.md) on request, for warranted final integration or to resolve a specific evidence gap or serious risk. Check only what remains open. Follow the checkpoint rule for blockers. Stop for the user to commit. Never start review automatically.

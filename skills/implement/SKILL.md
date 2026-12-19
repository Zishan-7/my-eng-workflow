---
name: implement
description: Implement the agreed change or current workflow step with focused tests.
---

Work only on the agreed change or current step. Leave staging and committing to the user. For a workflow build, follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints).

Trace a similar flow and check who depends on the code you’ll touch. Confirm the intended outcome and what must stay unchanged.

Before a substantial feature, architecture change or risky decision, read [approval rules](references/agent-behavior.md#who-decides). Get explicit approval for any refactor of a money path or large, widely used or high-risk service. If the plan already covers that exact refactor, proceed.

## Make the change

- When choosing between local code and shared logic, read [engineering principles](references/engineering.md#choosing-the-shape-of-a-change). If the boundary is unclear, compare the [local and shared examples](examples.md#one-decision-in-one-place).
- If evidence favors a better approach, explain why. Use low-risk improvements within the agreed plan. Get approval before changing direction, expanding scope or taking a risk covered by the approval rules.
- Use the [testing guidance](references/testing.md) to decide what to keep. Find existing coverage first. For bugs and complex rules, start with a failing case. Try extending the existing flow before copying its setup. If folding a test in is a close call, see the [fold example](examples.md#fold-a-test-into-an-existing-flow).
- Change the rule where it belongs. Update affected callers and remove obsolete paths when safe. Leave unrelated cleanup alone.

## Hand off

Inspect the full diff. For each added test, identify the failure it uniquely catches or the project requirement it serves. Consolidate overlapping additions, simplify mock setup and leave scratch checks out. Preserve coverage for unchanged behavior.

Run the checks in [testing evidence](references/testing.md#evidence). Report exact results, trade-offs and gaps.

- **Delegated writer.** Return the writer evidence described in the [checkpoints](references/agent-behavior.md#implementation-checkpoints) to the coordinator and stop. Leave the commit subject to the coordinator.
- **Direct handoff.** Suggest one copy-ready Conventional Commits subject to the user and stop.

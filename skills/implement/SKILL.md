---
name: implement
description: Implement the agreed change or current workflow step with focused tests.
---

Follow the [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints) for workflow builds. Work only on the current step. Leave staging and committing to the user. Delegated writers return changes and evidence to the coordinator and stop.

Trace a similar flow and check who depends on the code you’ll touch. Confirm the intended outcome and what must stay unchanged.

Before a substantial feature, architecture change or risky decision, read [approval rules](references/agent-behavior.md#who-decides). Get explicit approval for any refactor of a money path or large, widely used or high-risk service. If the plan already covers that exact refactor, proceed.

## Make the change

- When choosing between local code and shared logic, read [engineering principles](references/engineering.md#choosing-the-shape-of-a-change). If the boundary is unclear, compare the [local and shared examples](examples.md#one-decision-in-one-place).
- If evidence favors a better approach, explain why. Use low-risk improvements within the agreed plan. Get approval before changing direction, expanding scope or taking a risk covered by the approval rules.
- Use the [testing guidance](references/testing.md) to decide what to keep. Find existing coverage first. For bugs and complex rules, start with a failing case. Try extending the existing flow before copying its setup.
- Change the rule where it belongs. Update affected callers and remove obsolete paths when safe. Leave unrelated cleanup alone.

Before handoff, inspect the full diff. For each added test, identify the failure it uniquely catches or the project requirement it serves. Consolidate overlapping additions, simplify mock setup and leave scratch checks out. Preserve coverage for unchanged behavior.

For important changes, confirm the retained test catches the intended fault when safe. Run the relevant checks and report the outcome, trade-offs and gaps. For a direct handoff, suggest one copy-ready Conventional Commits subject (type, optional scope, short description) and stop.

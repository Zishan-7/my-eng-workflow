---
name: implement
description: Build an agreed software change using existing project patterns and focused tests.
---

Trace a similar flow and check who depends on the code you’ll touch. Confirm the intended outcome and what must stay unchanged.

Before a substantial feature, architecture change or risky decision, read [approval rules](references/agent-behavior.md#who-decides). Get explicit approval for any refactor of a money path or large, widely used or high-risk service. If the plan already covers that exact refactor, proceed.

## Make the change

- When choosing between local code and shared logic, read [engineering principles](references/engineering.md#choosing-the-shape-of-a-change). If the boundary is unclear, compare the [local and shared examples](examples.md#one-decision-in-one-place).
- If evidence favors a better approach, explain why. Use low-risk improvements within the agreed plan. Get approval before changing direction, expanding scope or taking a risk covered by the approval rules.
- Before adding tests, read [testing guidance](references/testing.md#choosing-coverage). For bugs and complex rules, start with a failing case. Prefer extending a scenario that exercises the real flow.
- Change the rule where it belongs. Update affected callers and remove obsolete paths when safe. Leave unrelated cleanup alone.

Inspect the diff for unintended changes. Run the relevant checks and report the outcome, important decisions, trade-offs and remaining gaps.

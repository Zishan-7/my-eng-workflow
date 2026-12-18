---
name: orchestrate
description: Coordinate the full engineering workflow in T3, from scope and approval through delegated implementation, independent review and verification.
---

Keep one plan in the main thread. Use a team for substantial builds or an explicit team or full workflow request. Honor solo requests and the requested stopping point. Workers do not delegate.

## Decide

Trace the affected flow and name the outcome to protect. Use [debug](../debug/SKILL.md) for failures or [design](../design/SKILL.md) for design decisions. Follow the [approval rules](references/agent-behavior.md#who-decides) before assigning edits. Separate risky refactors from feature approval.

## Coordinate

Before delegating, set the [team budget](references/agent-behavior.md#team-budget) and read the [review limits](references/agent-behavior.md#final-review). Check [model assignments](models.json), including the coordinator. Use T3 delegation across providers. Report mismatches or missing access. Never silently substitute models.

- Handle small tasks directly. For larger approved builds, group related [implementation](../implement/SKILL.md) and tests with one `implementer` per independent area. Give the workspace, goal, scope, approvals, skill path and checks. Confirm access. Keep one writer per file.
- Once the writers finish, follow [review](../review/SKILL.md) on one integrated snapshot. Stop at findings for review requests.
- For builds, group fixes by cause. Handle small in-scope corrections locally after the writer finishes. Avoid a new agent per finding.

## Finish

[Verify](../verify/SKILL.md) the integrated result. Apply the [final review rules](references/agent-behavior.md#final-review) after fixes and before handoff. A matching model does not make the coordinator an independent reviewer.

Report agents and rounds used, who reviewed which revision, evidence, gaps and open decisions. [Draft a PR](../prepare-pr/SKILL.md) only on request. For lasting feedback, use [learn-preferences](../learn-preferences/SKILL.md) to propose one improvement.

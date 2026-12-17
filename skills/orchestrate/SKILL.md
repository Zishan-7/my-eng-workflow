---
name: orchestrate
description: Coordinate the full engineering workflow in T3, from scope and approval through delegated implementation, independent review and verification.
---

Keep one plan in the main thread. Use a team for substantial builds or an explicit team or full workflow request. Honor solo requests and the requested stopping point. Workers do not delegate.

## Decide

Trace the affected flow and name the outcome to protect. Use [debug](../debug/SKILL.md) for failures or [design](../design/SKILL.md) for design decisions. Follow the [approval rules](references/agent-behavior.md#who-decides) before assigning edits. Separate risky refactors from feature approval.

## Coordinate

Only for team work, read [role assignments](models.json). Check the current coordinator against `orchestrator`. Resolve each role to its provider, model and options. Use T3 delegation for cross-provider work. Report mismatches or missing access before relying on a handoff. Never silently substitute models.

- For an approved team build, delegate [implementation](../implement/SKILL.md) and focused tests to the `implementer`. Give the exact workspace, outcome, constraints, approvals, excluded work, relevant skill path and checks. Confirm access. Keep one writer per file.
- Inspect the result. Give reviewers the same stable diff and requirements without the writer’s conclusions. For team builds and reviews, delegate a fresh read-only [correctness review](../review-correctness/SKILL.md) to the `correctness-reviewer`. Add independent test or maintainability reviewers when coverage or ownership warrants it. Follow [review](../review/SKILL.md) to resolve findings against the code.
- For builds only, return confirmed in-scope defects to the writer. Recheck affected paths on the revised diff. Stop on unresolved risk or missing approval.

## Finish

Handle final review yourself when assigned, otherwise consult the configured `final-reviewer`. [Verify](../verify/SKILL.md) the integrated result. Report who did what, evidence, gaps and open decisions. [Draft a PR](../prepare-pr/SKILL.md) only on request. If feedback could change future work, use [learn-preferences](../learn-preferences/SKILL.md) to propose one improvement.

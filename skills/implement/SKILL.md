---
name: implement
description: Make the agreed change and check its outcome in proportion to the risk.
---

Work only on the approved change. Use the supplied context and local conventions. Inspect what you need to understand the effect on callers. Prefer the simplest maintainable solution. Consult [engineering principles](references/engineering.md#choosing-the-shape-of-a-change) when ownership or reuse is unclear.

Challenge assumptions when evidence warrants it. Handle safe details within scope. Follow [approval rules](references/agent-behavior.md#who-decides) before changing direction, expanding scope or refactoring a money path or large, widely used or high-risk service.

You own the checks. For a wording change, read the edited text. For code, exercise the changed behavior. Follow project requirements. Use [testing guidance](references/testing.md) for bugs, sensitive paths or uncertain coverage. Extend existing cases where practical. Keep tests for distinct regressions or required contracts.

Leave staging and committing to the user. Return the outcome, relevant checks and material gaps. A delegated writer stops here without delegating or suggesting a commit. For a direct handoff, give one Conventional Commits subject and stop.

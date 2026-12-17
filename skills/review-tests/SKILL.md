---
name: review-tests
description: Assess whether tests catch real regressions and whether extra cases add useful coverage.
---

Follow the [read-only review rules](references/agent-behavior.md#independent-review) and [testing principles](references/testing.md). Identify the outcome a user or caller relies on. Imagine one plausible broken implementation. Which assertion would fail, and for what reason?

Check existing coverage outside the diff before asking for a new test. For multi-step flows, trace what actually runs. A mock can bypass the rule under test. A successful response can hide a second write or a missing notification.

If the regression would pass, describe the smallest distinguishing input and observable assertion. Prefer extending an existing scenario. Suggest another layer only when it protects a distinct contract or the project requires it.

Flag redundant or brittle tests when you can show overlapping coverage or a harmless refactor that breaks them. Distinguish a gap in coverage from a proven product bug. State which tests you ran and which you only inspected.

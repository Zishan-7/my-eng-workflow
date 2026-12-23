---
name: simplify
description: Improve readability or remove duplication in a scoped change while preserving behavior.
disable-model-invocation: true
---

Identify what the code must still do. Trace one likely future change. Where would the next engineer need to edit the same rule twice?

Use [engineering principles](../orchestrate/references/engineering.md#choosing-the-shape-of-a-change) to decide what to keep local, share or remove. If similar code might represent separate policies, check the [example](../orchestrate/examples.md#the-same-value-for-different-reasons).

Prefer descriptive conditions over dense expressions. Remove a wrapper only if it adds no useful meaning, validation or compatibility. Leave unrelated cleanup alone.

## Before editing

For suggestions only, explain the smallest useful change and stop. For refactors of money paths or large, widely used or high-risk services, follow the [approval rules](../orchestrate/references/agent-behavior.md#who-decides). Explain what could break and get explicit approval for the refactor.

Compare the same behavior before and after editing. Check affected callers and error paths. Keep the change only if it makes the code easier to follow.

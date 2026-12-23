---
name: review-maintainability
description: Assess whether a diff makes future changes harder through duplication, coupling or unclear ownership.
disable-model-invocation: true
---

Follow the [read-only review rules](../orchestrate/references/agent-behavior.md#independent-review). Use the [engineering principles](../orchestrate/references/engineering.md#choosing-the-shape-of-a-change) to evaluate the design.

Pick one likely follow-up change. Trace where the next engineer would edit the rule and which callers could silently disagree. Check whether a new abstraction removes decisions from callers or makes them coordinate flags and exceptions.

For rules split across clients, server and database filters, compare decisions on the same boundary input. If they agree today, describe any drift risk separately. Consider a shared example when a shared implementation would move unnecessary work across layers.

When code looks duplicated, ask whether both cases should always change together. Consult the [policy example](../orchestrate/examples.md#the-same-value-for-different-reasons) if that distinction is unclear. Check for an existing implementation before proposing another helper.

For a readability concern, show which decision is hard to follow and why. Prefer local names when a condition appears once. Skip line-count targets and naming preferences.

For a proposed deletion or reuse, name what can go, what takes over its job and which caller-specific safeguards must remain. Drop the suggestion if the replacement moves the same complexity elsewhere or couples independent policies. Keep optional cleanup separate from defects. A clean result is fine.

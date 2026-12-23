---
name: implement
description: Build the agreed change and check its outcome.
disable-model-invocation: true
---

Use the plan and prior findings. Trace only what you still need. Flag conflicts with the plan. Get approval before changing direction, widening scope or refactoring a money path or large, widely used or high-risk service.

Before editing code, apply the [engineering principles](../orchestrate/references/engineering.md). Start where the behavior is owned. Can you [reuse an existing operation](../orchestrate/examples.md#reuse-the-operation)? Change the smallest part that covers the affected callers.

Run required checks. Inspect wording directly. For code, use the [testing guidance](../orchestrate/references/testing.md) before writing tests. Start with the closest existing scenario. Decide what needs lasting coverage and what you can verify temporarily. Check the specific harm for money, access or data integrity.

Inspect your diff before handoff. What would slip through without each added scenario? Could a missing guard or unintended write still pass? Choose inputs that expose it. Remove repeated setup, overlapping checks, unnecessary abstractions and unrelated edits you made. Keep safeguards and their tests. Rerun affected checks after edits.

Stop when the outcome is demonstrated. Leave optional polish and code review for a separate request. Summarize the change, checks and material gaps. For substantial or sensitive delegated work, point to the decision and the check that demonstrated its effect. Never stage or commit. Only a direct writer suggests a Conventional Commit. A delegated writer reports back without delegating.

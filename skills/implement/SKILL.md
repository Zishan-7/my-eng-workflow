---
name: implement
description: Build the agreed change and check its outcome.
disable-model-invocation: true
---

Use the plan and prior findings. Trace only what you still need. Flag conflicts with the plan. Get approval before changing direction, widening scope or refactoring a money path or large, widely used or high-risk service.

Before editing code, apply the [engineering principles](../orchestrate/references/engineering.md). Start where the behavior is owned. Can you [reuse an existing operation](../orchestrate/examples.md#reuse-the-operation)? Change the smallest part that covers the affected callers.

Run required checks. Inspect wording directly. For code, use the [testing guidance](../orchestrate/references/testing.md) to exercise the changed behavior. Look for an existing scenario that would catch a plausible broken implementation with one different input or assertion. Check the specific harm for money, access or data integrity.

Before handing off, inspect your own diff. Remove unnecessary abstractions, duplication, redundant tests and unrelated edits you made. Keep safeguards and the tests that protect them. Rerun affected checks if this changes anything they cover. This is part of the build, not a separate review.

Stop when the outcome is demonstrated. Leave optional polish and code review for a separate request. Summarize the change, checks and material gaps. For substantial or sensitive delegated work, point to the decision and the check that demonstrated its effect. Never stage or commit. Only a direct writer suggests a Conventional Commit. A delegated writer reports back without delegating.

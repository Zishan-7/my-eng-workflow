---
name: review-correctness
description: Check a code change for regressions, missed callers and incorrect state transitions.
disable-model-invocation: true
---

Follow the [read-only review rules](../orchestrate/references/agent-behavior.md#independent-review). Start with a concrete input and the behavior the caller expects. Compare the old and new paths. Find the first decision that changes the result.

For a changed gate, compare a successful allow, a successful denial and a failed check. Try resuming halfway through. Trace which actions remain reachable on each client, including cancellation and recovery.

Trace the outcome beyond the diff. Check other entry points that share the rule, including jobs or older clients when relevant. Look for a guard, transaction or downstream check that would prevent the suspected failure.

For writes, walk through the likeliest failure sequence. What persists if execution stops halfway? What can a retry, concurrent request or reversal observe? Check whether a side effect can happen twice or disappear. Include rollout order when old and new versions may coexist.

Use a safe reproduction or show the reachable sequence in code. If the outcome depends on an unknown external guarantee, name that assumption and the evidence needed to settle it.

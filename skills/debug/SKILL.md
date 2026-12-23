---
name: debug
description: Reproduce a bug, isolate its cause and verify a fix when requested.
disable-model-invocation: true
---

Start with the reported input, expected outcome and actual result. Reproduce the failure safely. Trace the first step where the result diverges. Try a nearby case that should still work to narrow the cause.

If reproduction fails, separate observations from hypotheses and identify the next check that would distinguish them. For diagnosis only, explain the likely cause, evidence and smallest proposed fix. Stop before editing.

## When a fix is authorized

If the fix requires a risky decision or refactoring a money path or large or widely used service, read the [approval rules](../orchestrate/references/agent-behavior.md#who-decides) and get approval for that work first.

Use the trace to [fix the cause where the rule lives](../orchestrate/references/engineering.md). Check which other callers should change with it.

Follow the [testing guidance](../orchestrate/references/testing.md). Where practical, turn the reproduction into a focused regression check that fails for the original reason. Rerun it and the nearby case, and run required checks. Inspect your diff for unrelated edits and redundant setup. Report any behavior you could only simulate.

---
name: debug
description: Reproduce a bug, isolate its cause and verify a fix when requested.
disable-model-invocation: true
---

Start with the reported input, expected outcome and actual result. Reproduce the failure safely. Trace the first step where the result diverges. Try a nearby case that should still work to narrow the cause.

If reproduction fails, separate observations from hypotheses and identify the next check that would distinguish them. For diagnosis only, explain the likely cause, evidence and smallest proposed fix. Stop before editing.

## When a fix is authorized

If the fix requires a risky decision or refactoring a money path or large or widely used service, read the [approval rules](../orchestrate/references/agent-behavior.md#who-decides) and get approval for that work first.

Use [testing guidance](../orchestrate/references/testing.md) to turn the reproduction into a focused regression test where practical. Confirm it fails for the original reason. Fix the cause and rerun both cases. Report any behavior you could only simulate.

---
name: verify
description: Check a change against its intended behavior and identify gaps in the evidence.
---

Start from the requirement and the diff. Name a plausible regression. Which check would fail if that regression were present?

Use [testing guidance](references/testing.md) to choose the smallest safe check that exercises the risk. Run it alongside required project checks. Reuse existing coverage when it already answers the question.

For a multi-step flow, exercise the entry point and inspect the final state. Check both the expected side effect and any action that must be prevented. For a retry, count how many times the effect occurred.

## Report the evidence

State what passed, what failed and what you couldn’t check. Explain what mocks or environment limits leave unproven. For example, a mocked stale read can test the rejection path but cannot establish database locking behavior.

For verification alone, report findings without editing. If a fix is also authorized, repeat the failing check after the change.

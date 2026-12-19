---
name: verify
description: Check a change against its intended behavior and identify gaps in the evidence.
---

Start from the requirement, the diff and any check evidence already returned. Name a plausible regression and confirm which check would catch it.

Reuse reliable, fresh results that ran on the same relevant inputs instead of repeating them. Rerun affected checks when inputs changed or evidence is stale, incomplete or uncertain. Check any unresolved material risk yourself. Follow [testing evidence](references/testing.md#evidence) for broader suites and fault injection, and the [testing guidance](references/testing.md) to judge coverage. If verification is impractical, explain the gap.

For a multi-step flow, exercise the entry point and inspect the final state. Check both the expected side effect and any action that must be prevented. For a retry, count how many times the effect occurred.

## Report the evidence

State what passed, what failed, what you reused and what you couldn’t check. Explain what mocks or environment limits leave unproven.

For verification alone, leave the checkout untouched and report findings. If a fix is also authorized, repeat the failing check after the change.

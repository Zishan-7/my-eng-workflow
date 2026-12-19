---
name: design
description: Plan a software feature or architectural change and explain the trade-offs before coding.
---

Trace one concrete request from entry point to outcome. Find the existing rule, its callers and the behavior that must stay unchanged.

## Choose the design

Read [engineering principles](references/engineering.md) when deciding where a rule belongs. Find a simple design that covers every affected caller. If two rules look alike, use the [policy example](examples.md#the-same-value-for-different-reasons) to decide whether they should change together.

Question the proposed approach and local patterns. Where would they fail the user’s goal?

For writes, walk through a retry or partial failure. Describe the state left behind and how you would check it.

## Present the decision

Recommend one approach. If there’s a materially better alternative to the original plan, explain the evidence and trade-offs. Explain what could break and which outcomes would demonstrate success.

For a workflow build, propose numbered [implementation steps](references/agent-behavior.md#implementation-checkpoints). Assign each step one peer writer from [models.json](../orchestrate/models.json) (never the `orchestrator`), and show its outcome, tests and how to try it. Group dependent edits so the user can commit each step independently. One step is enough for a small change.

Aim for checkpoints around 1–2 minutes for small steps and 6–7 minutes for larger ones. If a step takes longer, report progress. Keep the change coherent and finish the checks.

Stop after planning. Wait for agreement before editing. Follow the [approval rules](references/agent-behavior.md#who-decides) and separate any high-risk refactor from approval of the feature.

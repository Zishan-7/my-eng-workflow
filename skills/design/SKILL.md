---
name: design
description: Plan a software feature or architectural change and explain the trade-offs before coding.
disable-model-invocation: true
---

For a straightforward low-risk edit, state the outcome and a simple check, then stop for agreement. For larger changes, trace one concrete request from entry point to outcome. Find the existing rule, its callers and the behavior that must stay unchanged.

## Choose the design

Read [engineering principles](../orchestrate/references/engineering.md) when deciding where a rule belongs. Find a simple design that covers every affected caller. If two rules look alike, use the [policy example](../orchestrate/examples.md#the-same-value-for-different-reasons) to decide whether they should change together.

Question the proposed approach and local patterns. Where would they fail the user’s goal?

For writes, walk through a retry or partial failure. Describe the state left behind and how you would check it.

## Present the decision

Recommend one approach. If there’s a materially better alternative to the original plan, explain the evidence and trade-offs. Explain what could break and which outcomes would demonstrate success.

For workflow builds, group dependent edits into [commit-sized steps](../orchestrate/SKILL.md#implementation-checkpoints). Name the writer, why it fits, the relevant check and how to try the result. Pass on the paths and decisions the writer will need. One step is enough for a small change.

Stop after planning. Wait for agreement before editing. Follow the [approval rules](../orchestrate/references/agent-behavior.md#who-decides) and separate any high-risk refactor from approval of the feature.

---
name: learn-preferences
description: Turn explicit or recurring engineering feedback into proposed changes to personal guidance.
disable-model-invocation: true
---

Use the conversation or history the user asked about. Give the user’s own decisions more weight than generated code, reviewer opinions or a merged PR.

## Decide what should carry forward

Distinguish an explicit standing preference from a one-off request, a project convention or a business rule. For inferred preferences, look for repeated independent corrections and counterexamples. Narrow the rule when context matters. A bug may call for a regression test instead.

Compare only the relevant existing guidance on [engineering](../orchestrate/references/engineering.md), [testing](../orchestrate/references/testing.md) or [agent behavior](../orchestrate/references/agent-behavior.md). For a workflow preference, check the affected skill too. Skip duplicates. If nothing new is supported, say so.

## Propose before saving

Show the evidence briefly, the proposed wording, when it applies and the single best place to put it. Keep private details out of examples. Flag conflicts with existing preferences.

Stop at the proposal unless the user explicitly approved that change. Leave agent memory and provider settings alone.

After approval, edit the original source. Check affected references. Replay the example that prompted the correction and a nearby case where the rule should stay silent. Report what changed and any untested behavior. If the rule overreaches, flag it before broadening the wording.

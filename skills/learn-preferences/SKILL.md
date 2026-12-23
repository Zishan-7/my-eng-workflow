---
name: learn-preferences
description: Turn explicit or recurring engineering feedback into proposed changes to personal guidance.
disable-model-invocation: true
---

Use the conversation or history the user asked about. Give the user’s own decisions more weight than generated code, reviewer opinions or a merged PR.

## Decide what should carry forward

Compare what the agent did with what the user kept or requested. What decision should change next time? An explicit standing preference can stand on its own. For an inference, look for repeated independent corrections and a counterexample. Keep one-off requests local, project conventions in the project and business rules in the product. A missed defect may need a regression case. A slow run alone says little about model fit.

Compare only the relevant existing guidance on [engineering](../orchestrate/references/engineering.md), [testing](../orchestrate/references/testing.md) or [agent behavior](../orchestrate/references/agent-behavior.md). For a workflow preference, check the affected skill too. Skip duplicates. If nothing new is supported, say so.

## Propose before saving

Propose the smallest change in one place. Show the evidence, proposed wording and a nearby case where it should stay silent. If the principle already exists but was misapplied, prefer a short, anonymized [example](../orchestrate/examples.md) over another rule. Flag conflicts with existing preferences.

Stop at the proposal unless the user explicitly approved that change. Leave agent memory and provider settings alone.

After approval, edit the original source. Check affected references. Replay the example that prompted the correction and a nearby case where the rule should stay silent. Report what changed and any untested behavior. If the rule overreaches, flag it before broadening the wording.

---
name: teach
description: Walk through code, a PR or an engineering concept using a concrete example.
---

Start with the answer in plain language. Match the [depth of the explanation](references/agent-behavior.md#communication) to the question. If the user asks about one decision, focus there.

## Follow one example

For code, inspect the relevant implementation and callers. For a PR, compare the behavior before and after the change. Pick a realistic input and follow it from the entry point to the visible outcome. Show how the value or state changes at the decisive step. Link the few lines that explain why.

Introduce unfamiliar terms where they first matter. If a failure or retry would clarify the design, replay the same example with one detail changed. For a standalone concept, use a small illustrative example and label assumptions.

Explain the trade-off. Distinguish what the code guarantees from inferred intent. When useful, point out where a future change would belong and how to check it. Leave the code untouched for explanation requests.

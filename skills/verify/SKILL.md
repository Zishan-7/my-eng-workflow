---
name: verify
description: Verify behavior on request or resolve a specific evidence gap, material risk or final integration question.
disable-model-invocation: true
---

Identify what still needs proving. Reuse reliable results for the same relevant inputs. If they settle the question, report that and stop.

Choose the smallest check that distinguishes success from failure. For a flow, observe the final state and relevant side effects. For a retry, count the effect. Follow project requirements. For uncertain coverage or integration, consult [testing guidance](../orchestrate/references/testing.md#evidence).

Report the result and any material uncertainty. Leave the checkout untouched for verification alone. If a fix is authorized, recheck the failed behavior after the fix. Never launch a review.

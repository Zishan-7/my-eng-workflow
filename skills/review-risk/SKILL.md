---
name: review-risk
description: Review changes to funds, irreversible actions, access decisions or concurrent writes for concrete failure paths.
disable-model-invocation: true
---

Follow the [read-only review rules](../orchestrate/references/agent-behavior.md#independent-review). State what the system owes the user before tracing the implementation. Apply only the relevant checks.

- **Money or irreversible steps.** Trace the first commitment through completion, cancellation and reversal. After each interruption, who holds the funds? Can the user still recover them without gaining permission for a new action? Check every client and the server.
- **Eligibility or authorization.** Compare allowed, explicitly denied, unknown and stale decisions. Trace a change of permission during an existing operation. Check what a missing value permits downstream.
- **Conditional writes.** For a rejected update, distinguish a changed business fact from an unrelated row edit. Replay both. What if the reread fails? Check whether retrying could overwrite a newer decision.
- **Locks.** List resources in acquisition order. Search outside the diff for other transactions touching those rows. Show the overlapping inputs and interleaving before claiming a deadlock. Check retries and side effects.

Challenge your strongest finding with a counterexample or guard. Distinguish a possible interleaving, a reproduced failure and actual user impact.

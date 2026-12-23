---
name: implement
description: Build the agreed change and check its outcome.
disable-model-invocation: true
---

Use the plan and prior findings. Trace only what you still need. If the code contradicts the plan, flag it. Get approval before changing direction, widening scope or refactoring a money path or large, widely used or high-risk service.

Run required checks. Inspect wording directly. For code, exercise the changed behavior. For bugs, a check that failed for the intended reason before the fix and passes after it is enough. For money, access or data integrity, check the specific harm to prevent. Beyond required checks, only inject faults if a specific critical risk remains unproven and no simpler check answers it.

Keep exploratory checks temporary. Keep lasting tests for distinct regressions or required contracts. Extend existing flows first. Reuse fixtures and small assertion helpers when they make repetition easier to follow. Assert outcomes and side effects. Check intermediate states only when they catch a failure the final result would miss.

Before handing off, inspect your own diff. Remove unnecessary abstractions, duplication, redundant tests and unrelated edits you made. Keep safeguards and the tests that protect them. Rerun affected checks if this changes anything they cover. This is part of the build, not a separate review.

Stop when the outcome is demonstrated. Leave optional polish and code review for a separate request. Return a short summary of the change, checks and material gaps. Never stage or commit. Only a direct writer suggests a Conventional Commit. A delegated writer reports back without delegating.

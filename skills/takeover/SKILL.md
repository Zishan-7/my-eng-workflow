---
name: takeover
description: Reconcile an existing branch, PR or thread and plan how to continue it safely. Explicit invocation only.
disable-model-invocation: true
---

Reconcile before acting and never trust prior summaries without checking the code. Invoking this skill authorizes inspection and planning only — no automatic edits, commits, comments, publishing or review, and no changes to external resources. Follow the [approval rules](../orchestrate/references/agent-behavior.md#who-decides).

## Reconcile against actual code

- **Intent and corrections.** Reconcile the original goal, previously explicitly approved scope and the user’s latest corrections. Latest user directions take precedence over stale plans or descriptions.
- **Current state.** Inspect the actual source, base branch, HEAD, commit history, staged/unstaged/untracked edits, live PR state, CI checks and review feedback.
- **Independent checks.** Verify prior claims about implemented behavior, resolved review findings or passing checks directly against the code and observable evidence. Mark unverified claims as gaps.
- **Work and attribution.** Record existing local edits, staging and original commit authors or co-authors so valid work and credit are preserved rather than overwritten or squashed away unasked.

## Present the continuation plan

Summarize what is verified done, what conflicts or remains open, what work and attribution must stay intact and any material surprises outside scope.

Give a continuation plan that respects the previously explicitly approved scope and workflow, and list every remaining approval needed — including any change of direction, risky refactor, history rewrite, PR comment, push or publication. Stop at the plan for any missing approval, scope change or ambiguous state; proceed into implementation only when the user explicitly authorizes continuing within an already approved scope.

## When authorized to continue

Use [orchestrate](../orchestrate/SKILL.md) for workflow builds or [implement](../implement/SKILL.md) for a bounded edit. Preserve existing work and credit. Leave staging and commits to the user. Review or publish only on request under the [publication rules](../orchestrate/references/agent-behavior.md#publication).

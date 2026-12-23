---
name: orchestrate
description: Plan a workflow build and deliver one approved step at a time in T3.
disable-model-invocation: true
---

While this workflow is active, read the relevant linked files directly, even when the skills are hidden from automatic selection. Announce each skill once and say why.

- For diagnosis use [debug](../debug/SKILL.md), for explanations use [teach](../teach/SKILL.md) and for simplification use [simplify](../simplify/SKILL.md).
- For a PR draft, publication or push use [prepare-pr](../prepare-pr/SKILL.md). For a request to capture lasting preferences use [learn-preferences](../learn-preferences/SKILL.md).
- Start [review](../review/SKILL.md) only on request. Stop at findings. When the user supplies findings, assess and explain them yourself. Launch a reviewer only if they ask for an independent opinion, review or recheck.
- Use `catch-up`, `modernize` and `takeover` only when requested by name.

## Plan once

Reuse an approved plan. Otherwise, for a clear, bounded, low-risk edit, inspect the relevant code and propose the outcome, direct writer and check in one sentence. Wait for approval. Use [design](../design/SKILL.md) for substantial changes, uncertain trade-offs, sensitive work or an explicit design request.

Run checks during planning only when required or when the result could change the plan. On approval, note the starting revision and any pending changes, including untracked files. For a prototype, prove feasibility and flag production gaps.

## Implementation checkpoints

Own bounded, low-risk work directly. Delegate when a peer can resolve a specific uncertainty or own a coherent change more effectively. Money, access and data integrity changes always need a peer writer and a targeted safety check, whatever their size.

Use one writer for the step and its tests. In [model settings](models.json), prefer the first `implementer` for structural or sensitive changes and the first `researcher` for investigation. Parallelize only independent questions that can change the decision. Give each a distinct scope and reuse the answers.

Honor the user's choice. Keep the writer and conversation for related steps. Where peers fit equally, consider current workload including reviews. Report unavailable roles and ask before switching writers.

Use `routineOptions` when available for a bounded, low-risk delegation. Use `options` otherwise, including all sensitive work and reviews. Direct work keeps the active thread's settings.

The writer follows [implement](../implement/SKILL.md). For a peer, pass its path and confirm access. Send the approved outcome, relevant code and findings, what must stay unchanged, the main failure to prevent and mandatory checks. Leave test selection to the writer unless the user or project specifies coverage. Send only changes on continuation.

## Handoff

Direct work ends with the writer's own inspection. Accept a complete, consistent handoff for routine delegated work immediately.

For a substantial or sensitive delegated step, compare the changed paths, including new files, with the starting state and approved scope. Trace the highest-risk requirement through the change and its test. Could the test pass if that behavior broke? Check both scope and behavior even if one already fails. Preserve unrelated work and clarify uncertain ownership.

Reuse current results. Use [verify](../verify/SKILL.md) only on request, for a specific gap or serious risk, or once for warranted integration. This acceptance check never starts or counts as an independent review.

Send failed required checks, unmet requirements, confirmed scope violations and demonstrated serious defects to the same writer in one correction round. Give the trigger, expected outcome and evidence. Leave optional polish out. Recheck affected behavior and required gates. Stop and ask if a blocker persists or a fix needs a different scope or approach.

Briefly report the writer, outcome, checks and gaps. Include how to try the final result. Suggest one Conventional Commit subject and stop. Never stage or commit.

Wait for the user to commit and ask to continue. Check branch, history and pending work before advancing. Carry changes forward only with permission. Questions never advance the plan. No background steps or time checkpoints.

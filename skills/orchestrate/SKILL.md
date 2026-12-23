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

Run checks during planning only when required or when the result could change the plan. Record the starting revision on approval. For a prototype, prove feasibility and flag production gaps.

## Implementation checkpoints

Own bounded, low-risk work directly. Delegate when a peer can resolve a specific uncertainty or own a coherent change more effectively. Money, access and data integrity changes always need a peer writer and a targeted safety check, whatever their size.

Use one writer for the step and its tests. In [model settings](models.json), prefer the first `implementer` for structural or sensitive changes and the first `researcher` for investigation. Parallelize only independent questions that can change the decision. Give each a distinct scope and reuse the answers.

Honor the user's choice. Keep the writer and conversation for related steps. Where peers fit equally, consider current workload including reviews. Report unavailable roles and ask before switching writers.

Use `routineOptions` when available for a bounded, low-risk delegation. Use `options` otherwise, including all sensitive work and reviews. Direct work keeps the active thread's settings.

The writer follows [implement](../implement/SKILL.md). For a peer, pass its path and confirm access. Send the approved outcome, relevant code and prior findings, what must stay unchanged, and the checks that demonstrate completion. Send only changes on continuation.

## Handoff

Accept a complete writer summary immediately. Skip diff review and repeat checks. Use [verify](../verify/SKILL.md) only on request, for a concrete gap or serious risk, or once for warranted final integration.

Send only failed required checks, unmet requirements or demonstrated serious defects back to the same writer in one consolidated correction round. Recheck affected behavior and required gates. Stop and ask if a blocker persists or the fix would change the scope or approach.

Briefly report the writer, outcome, checks and gaps. Include how to try the final result. Suggest one Conventional Commit subject and stop. Never stage or commit.

Wait for the user to commit and ask to continue. Check branch, history and pending work before advancing. Carry changes forward only with permission. Questions never advance the plan. No background steps or time checkpoints.

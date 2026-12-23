---
name: review
description: Review a requested diff or PR once, or recheck specific fixes. Return evidence and stop.
disable-model-invocation: true
---

Follow the [read-only rules](../orchestrate/references/agent-behavior.md#independent-review). Establish the intended outcome and choose the scope first.

- **Review.** Pin the PR base and head and compare from their merge base. For local work, use the recorded starting revision or establish the intended baseline. Include every in-scope commit, staged and unstaged changes and relevant untracked files. Record a digest for dirty work.
- **Recheck.** Use one focused reviewer for the actual fixes. Replay the named failures against the fix, affected callers and adjacent regressions. Report what was fixed, remains open or could not be verified. Stay on those paths unless asked for a full review.
- **Deep review.** Also investigate less obvious dependencies, failure sequences and competing explanations in the same pass.

## Focus the investigation

Honor narrower requests; if a solo request conflicts with the coordinator-only rule, clarify first. The `orchestrator` coordinates and synthesizes findings without serving as an independent reviewer in the workflow. Staff full reviews from the [review team table](../orchestrate/references/agent-behavior.md#review-team). Resolve each role using the configured [models](../orchestrate/models.json) and profile `options`. Report unavailable roles without implicit fallback. Give each reviewer the same frozen change, requirements, project rules and relevant skill path. Confirm access. Use fresh contexts even when the same model wrote the code. Keep conclusions separate until everyone finishes. Reviewers never delegate.

Point each assignment to its [generalist](../orchestrate/references/agent-behavior.md#generalist-review), [correctness](../review-correctness/SKILL.md) or [risk](../review-risk/SKILL.md) guidance. Give every generalist no suggested findings or checklist; each challenges the whole change. Apply [test](../review-tests/SKILL.md) and [maintainability](../review-maintainability/SKILL.md) checks where relevant within those assignments. Single or solo reviewers cover applicable checks directly.

## Return one assessment

Check the evidence for each distinct claim, even if only one reviewer raised it. Reuse a conclusive trace or reproduction from the same revision. For gaps or disagreements, try to disprove the failure against the actual guards and callers. Merge shared causes and preserve each affected outcome.

For optional simplifications, show what can go and how the remaining code or tests preserve the behavior. Omit speculative improvements. Apply the nitpick limit once across the whole review.

Report scope, revision, checks and material gaps. If the snapshot moved, mark stale conclusions. Stop at findings.

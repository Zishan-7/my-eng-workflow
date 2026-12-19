---
name: review
description: Review a requested diff or PR once, or recheck specific fixes. Return evidence and stop.
---

Follow the [read-only rules](../orchestrate/references/agent-behavior.md#independent-review). Establish the intended outcome and choose the scope first.

- **Review.** Pin the PR base and head and compare from their merge base. For local work, use the recorded starting revision or establish the intended baseline. Include every in-scope commit, staged and unstaged changes and relevant untracked files. Record a digest for dirty work.
- **Recheck.** Use one focused reviewer by default. Replay the named failures against the fix, affected callers and adjacent regressions. Report what was fixed, remains open or could not be verified. Stay on those paths unless asked for a full review.
- **Deep review.** Also investigate less obvious dependencies, failure sequences and competing explanations in the same pass.

## Focus the investigation

Honor narrower requests; if a solo request conflicts with the coordinator-only rule, clarify first. The `orchestrator` coordinates and synthesizes findings without serving as an independent reviewer in the workflow. Follow the [review team limits](../orchestrate/references/agent-behavior.md#review-team). Resolve each role using the configured [models](../orchestrate/models.json) and profile `options`. Report unavailable roles without implicit fallback. Give each reviewer the same frozen change, requirements, project rules and relevant skill path. Confirm access. Use fresh contexts even when the same model wrote the code. Keep conclusions separate until everyone finishes. Reviewers never delegate.

- For a small, bounded change, launch one fresh [generalist](../orchestrate/references/agent-behavior.md#generalist-review), preferably the peer opposite the writer (otherwise `final-reviewer`).
- For a standard or larger review, assign the [generalist](../orchestrate/references/agent-behavior.md#generalist-review) to `final-reviewer` and [correctness](../review-correctness/SKILL.md) to `correctness-reviewer` unless a risk reviewer covers this role.
- Assign [risk](../review-risk/SKILL.md) to `risk-reviewer`. For funds exposure, launch `final-reviewer` alongside independent `risk-reviewer` and `second-risk-reviewer`, with `second-risk-reviewer` also covering correctness.

Give every generalist no suggested findings or checklist; each challenges the whole change. Apply [test](../review-tests/SKILL.md) and [maintainability](../review-maintainability/SKILL.md) checks where relevant within those assignments. Single or solo reviewers cover applicable checks directly.

## Return one assessment

Verify each distinct claim, even if only one reviewer raised it. Show the smallest reachable failure and its consequence. Try to disprove it with a guard, caller or focused reproduction. Merge related findings and apply the nitpick limit once across the whole review.

Report scope, revision, checks and material gaps. If the snapshot moved, mark stale conclusions. Stop at findings.

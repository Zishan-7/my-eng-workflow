---
name: review
description: Review a requested diff or PR once, or recheck specific fixes. Return evidence and stop.
---

Follow the [read-only rules](references/agent-behavior.md#independent-review). Establish the intended outcome and choose the scope first.

- **Review.** Pin the PR base and head and compare from their merge base. For local work, use the recorded starting revision or establish the intended baseline. Include every in-scope commit, staged and unstaged changes and relevant untracked files. Record a digest for dirty work.
- **Recheck.** Use one focused reviewer by default. Replay the named failures against the fix, affected callers and adjacent regressions. Report what was fixed, remains open or could not be verified. Stay on those paths unless asked for a full review.
- **Deep review.** Also investigate less obvious dependencies, failure sequences and competing explanations in the same pass.

## Focus the investigation

Honor solo and narrower requests. Follow the [review team limits](references/agent-behavior.md#review-team). Resolve each role using the configured [models](models.json) and [options](references/agent-behavior.md#team-budget). Report unavailable roles. Give each reviewer the same frozen change, requirements, project rules and relevant skill path. Confirm access. Use fresh contexts even when the same model wrote the code. Keep conclusions separate until everyone finishes. Reviewers never delegate.

- The [generalist](references/agent-behavior.md#generalist-review) (`final-reviewer`) gets no suggested findings or checklist. Challenge the whole change.
- The [correctness reviewer](../review-correctness/SKILL.md) traces the most consequential changed flows through real callers and side effects. Use `correctness-reviewer` unless a risk reviewer covers this role.
- Assign [risk](../review-risk/SKILL.md) to `risk-reviewer`. For funds exposure, `second-risk-reviewer` independently checks the risk and covers correctness.

Apply [test](../review-tests/SKILL.md) and [maintainability](../review-maintainability/SKILL.md) checks where relevant within those assignments. Solo reviewers cover applicable checks directly.

## Return one assessment

Verify each distinct claim, even if only one reviewer raised it. Show the smallest reachable failure and its consequence. Try to disprove it with a guard, caller or focused reproduction. Merge related findings and apply the nitpick limit once across the whole review.

Report scope, revision, checks and material gaps. If the snapshot moved, mark stale conclusions. Stop at findings.

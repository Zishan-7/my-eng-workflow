---
name: review
description: Review a code change or PR and consolidate evidence from relevant reviewers.
---

Follow the [read-only review rules](references/agent-behavior.md#independent-review). Establish the requested outcome and what users must still be able to do. For a PR, pin base and head and compare from their merge base. For local work, identify the baseline and include staged, unstaged and relevant untracked files unless scoped otherwise.

## Start with the whole change

In team reviews, `final-reviewer` is the independent [generalist](references/agent-behavior.md#generalist-review). Use a fresh reviewer after material fixes. Give them the original goal and project constraints without suggested findings or a checklist. A solo reviewer starts with the same questions before choosing checks. Respect narrower requests.

## Choose the checks

- [Correctness](../review-correctness/SKILL.md) for behavior and affected callers.
- [Risk](../review-risk/SKILL.md) for money, irreversible actions, eligibility, permissions or concurrent writes.
- [Maintainability](../review-maintainability/SKILL.md) for shared rules or changing ownership.
- [Tests](../review-tests/SKILL.md) whenever tests change or behavior needs protection. In team reviews, assign the `test-reviewer` to check for gaps and redundant additions.

For authorized team reviews, use the [model assignments](models.json). Give each reviewer a fresh context, skill path, requirements and the same snapshot. Confirm access. Use `risk-reviewer` for risk checks. When funds could be lost, trapped or misdirected, add `second-risk-reviewer` independently. Keep conclusions separate until everyone finishes. Solo reviewers apply the relevant checks themselves.

## Return one assessment

Check each distinct claim against the code, even if only one reviewer raised it. Merge duplicate causes and related coverage gaps. Keep material observations and open questions separate from defects. Omit disproved claims unless asked.

Report the reviewed revision, checks, material gaps and unavailable reviewers. Recheck the snapshot before reporting. On changes, identify stale conclusions, revisit earlier triggers and challenge the fixes themselves.

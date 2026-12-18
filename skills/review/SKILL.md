---
name: review
description: Review a code change or PR and consolidate evidence from relevant reviewers.
---

Follow the [read-only review rules](references/agent-behavior.md#independent-review). Establish the requested outcome and what users must still be able to do. For a PR, pin base and head and compare from their merge base. For local work, identify the baseline and include staged, unstaged and relevant untracked files unless scoped otherwise.

## Start with the whole change

Apply the [round limits](references/agent-behavior.md#final-review). In team reviews, reserve an independent [generalist](references/agent-behavior.md#generalist-review) (`final-reviewer`). Give them the goal and project constraints without suggested findings or a checklist. A solo reviewer starts with the same questions. Respect narrower requests.

## Choose the checks

- [Correctness](../review-correctness/SKILL.md) for behavior and affected callers.
- [Risk](../review-risk/SKILL.md) for money, irreversible actions, eligibility, permissions or concurrent writes.
- [Maintainability](../review-maintainability/SKILL.md) for shared rules or changing ownership.
- [Tests](../review-tests/SKILL.md) for coverage gaps and redundant additions when tests change or behavior needs protection.

Solo reviewers apply relevant checks themselves. For the first team round, follow the [team budget](references/agent-behavior.md#team-budget) and [models](models.json). Add a distinct `correctness-reviewer` for complex or high-risk changes. Use `risk-reviewer` for risk checks and an independent `second-risk-reviewer` when funds could be lost, trapped or misdirected. Cover other checks locally or combine compatible specialties. Give each reviewer a fresh context, skill path, requirements and the same snapshot. Confirm access and keep conclusions separate.

## Return one assessment

Check each distinct claim against the code, even if only one reviewer raised it. Merge duplicate causes and related coverage gaps. Apply the [nitpick limit](references/agent-behavior.md#independent-review) once across all reviewers. Separate material observations and open questions from defects. Omit disproved claims unless asked.

Report the reviewed revision, checks, material gaps and unavailable reviewers. Recheck the snapshot before reporting. On changes, identify stale conclusions, revisit earlier triggers and challenge the fixes themselves.

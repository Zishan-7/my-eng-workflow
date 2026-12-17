---
name: review
description: Review a code change or PR and consolidate evidence from relevant reviewers.
---

Follow the [read-only review rules](references/agent-behavior.md#independent-review). Establish the requested behavior, scope and baseline. For a PR, use its actual base and head. For local changes, include staged, unstaged and relevant untracked files unless scoped otherwise.

## Choose the checks

- [Correctness](../review-correctness/SKILL.md) for changed behavior and affected callers.
- [Maintainability](../review-maintainability/SKILL.md) for shared rules, new abstractions or unclear ownership.
- [Tests](../review-tests/SKILL.md) for changed tests or behavior worth protecting.

For authorized independent reviews, consult the [model assignments](models.json) for the selected roles. Give each reviewer a fresh context, its skill path and the same snapshot. Confirm access, especially for local edits. Keep their conclusions separate until they finish.

Without delegation, run the relevant checks yourself and describe them as one review. Disclose unavailable reviewers or missing context.

## Return one assessment

Verify proposed findings against the code. Check contrary evidence even when reviewers agree. Merge reports about the same cause, including any missing regression case. Omit discarded claims and reviewer-by-reviewer summaries unless requested. Distinguish concrete defects from optional improvements and unverified risks.

On a recheck, compare revisions, revisit earlier triggers and inspect adjacent behavior affected by the fix. If the change moved during review, identify which version you checked.

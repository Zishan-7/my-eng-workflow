---
name: catch-up
description: Re-orient on a thread, branch or PR without making changes. Explicit invocation only.
disable-model-invocation: true
---

Stay in the coordinator and do not delegate. Keep this pass strictly read-only, even when the work looks stale or obsolete. Follow the [approval rules](references/agent-behavior.md#who-decides) and [communication guidance](references/agent-behavior.md#communication).

## Inspect current state

- **Thread and goal.** Read the conversation history and prioritize the user’s latest corrections over earlier plans, summaries or agent claims.
- **Local Git.** Check the current branch, HEAD, actual base branch (including a stacked parent when applicable), divergence and any staged, unstaged or untracked changes.
- **Live PR and CI.** When a PR or remote exists, inspect its live base, commits, CI checks and review feedback using read-only queries.
- **Upstream overlap.** When applicable, check whether upstream changes or another branch or PR already solved, changed or superseded the work.

Never edit files, stage or commit, run cleanup, run a `git fetch` or other command that writes to the repo, change external resources, post comments, resume implementation or start a review.

## Return a brief status

Report only what you verified:

1. **Purpose and status.** The current goal after the latest user corrections and where the work actually stands.
2. **What changed.** Concrete local, remote, PR, CI or upstream changes since the last active point.
3. **Blockers and remaining work.** Failing checks, unresolved feedback, conflicts, unapproved decisions or open items.
4. **Gaps.** Anything you could not inspect (offline remote, missing PR access, unrun checks) and why it matters.
5. **Recommended next action.** One concrete next step — such as continuing, running [modernize](../modernize/SKILL.md) or [takeover](../takeover/SKILL.md), requesting [review](../review/SKILL.md), using [prepare-pr](../prepare-pr/SKILL.md) or dropping the work when evidence proves it obsolete.

Stop after the summary and wait for direction.

---
name: modernize
description: Assess drift on a stale branch or PR and recommend updating, reworking or retiring it. Explicit invocation only.
disable-model-invocation: true
---

Assess first and recommend only by default. Invoking this skill never authorizes edits, rebases, merges, pushes, force-pushes, PR updates or closure, and never changes external resources. Follow the [approval rules](references/agent-behavior.md#who-decides).

## Inspect the real drift

- **Real base.** Identify the actual target branch — including the parent branch of a stacked PR — and the real divergence point (merge base), not just the branch name or an old PR summary.
- **Drift since divergence.** Compare both sides since divergence, including local uncommitted changes, live PR commits and upstream changes on the base.
- **Conceptual conflicts.** Look beyond textual mergeability. Even when Git would merge or rebase cleanly, check whether upstream moved ownership, changed APIs or invariants, renamed callers, altered tests or already landed an overlapping or incompatible fix.

Keep this inspection read-only; do not mutate local refs, working tree or external resources. Report any remote, PR or check gaps you could not verify.

## Recommend one path

Distinguish three outcomes with concrete file and commit evidence:

- **Update.** The design still fits the current base; bring it up to date with targeted adjustments and re-verify.
- **Rework.** Base changes invalidated key assumptions or architecture; re-plan or rebuild on the current base instead of forcing a noisy rebase.
- **Retire.** Upstream already solved the problem or made the change unnecessary; drop the branch or close the PR.

State the recommendation, evidence, key risks, needed checks and gaps. Stop and wait for explicit approval.

## If updates are authorized

Require separate authorization before changing local code or history, and separate explicit authorization before any push, force-push, PR update or closure — local update approval never implies remote or destructive actions.

Never bypass manual staging and committing, [implementation checkpoints](references/agent-behavior.md#implementation-checkpoints) or [publication rules](references/agent-behavior.md#publication). Route authorized workflow work through [orchestrate](../orchestrate/SKILL.md), [design](../design/SKILL.md), [implement](../implement/SKILL.md) and [verify](../verify/SKILL.md), and remote publishing through [prepare-pr](../prepare-pr/SKILL.md). Never start an automatic review.

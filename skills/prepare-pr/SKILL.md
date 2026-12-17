---
name: prepare-pr
description: Draft a concise pull request title and description from the actual change and verification evidence.
---

Before an authorized push or PR publication, apply the [final review rules](references/agent-behavior.md#final-review) to the outgoing revision. For a push alone, skip drafting. Verify the requested action.

Check the project’s PR template and conventions. Confirm the target branch and reviewed revision. Inspect the complete diff against the intended base, including changes merged into this branch. For stacked PRs, compare against the parent. Keep uncommitted changes separate unless the user asks to include them.

## Write for the reviewer

Lead with a title that names the behavior change. In plain language, explain the problem, what changes for the user or system and what deserves scrutiny. Include rollout steps, migrations or remaining risks only when relevant. When revising a PR, quietly replace stale claims and preserve useful context.

Follow the [evidence guidance](references/testing.md#evidence). Distinguish checks that passed on this revision from failures, pending checks and suggested manual verification. Never infer a passing result from a test file.

Return a paste-ready title and body. Keep drafting notes and local paths out of both. Use repository-relative paths or links reviewers can open.

Drafting alone authorizes no push, publication, remote edit or review reply.

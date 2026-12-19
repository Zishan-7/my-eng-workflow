# Engineering workflow

My working agreement for AI-assisted engineering. A good change leaves the next engineer able to find the rule, explain the behavior and change it safely.

## Start here

Start a T3 chat with the coordinator in [model settings](config/models.json). Describe the outcome in your own words.

> Use my engineering workflow. Fix duplicate notifications on invite retries, then show an already accepted invite as accepted when I reopen it.

[Orchestrate](skills/orchestrate/SKILL.md) proposes outcome-based steps with a writer and brief reason for each and waits. Here the first step could protect retries and the second could update the screen. Each includes its relevant tests. You stage and commit the changes yourself.

| What you say | Where the agent stops |
| --- | --- |
| “Looks good, implement.” | After the first step, with unstaged changes, check results and one suggested Conventional Commit subject. |
| “I committed it. Continue.” | After preparing the next step for you to commit. |
| “Let me test this.” | Immediately, with later steps idle. |
| “Review this change.” | After reporting findings. |

At each [checkpoint](skills/orchestrate/SKILL.md#implementation-checkpoints), you can ask questions or change the plan. “Continue” advances one step after your commit. If the previous changes are still pending, the agent pauses unless you explicitly want to carry them forward.

For a low-risk typo or documentation change the coordinator edits directly and checks the result. For substantive changes, one [peer writer](skills/orchestrate/SKILL.md#implementation-checkpoints) owns the step and its checks. Keep the same writer and conversation for related steps. Balance independent tasks across Neon and Opus on high. The [agent limits](skills/orchestrate/SKILL.md#team-budget) are ceilings.

The writer sends a short summary of the outcome, checks and gaps. The coordinator accepts it without repeating the investigation or reviewing the diff. Use [verify](skills/verify/SKILL.md) for explicit requests, integration when warranted or a specific unresolved question. A failed requirement or concrete serious defect gets one consolidated correction round. Unresolved blockers come back to you. Required project checks and specific approval for risky refactors still apply.

The final handoff explains how to try the change locally. Ask separately for code review or publication. For a proof of concept, describe the decision you want to make so the agent can distinguish feasibility from remaining production work.

## What loads

1. [Personal instructions](config/personal.md) give every engineering session the same defaults, including when to ask before editing.
2. Describe the task normally. The agent should open the matching skill and say which one it’s using and why. Name a skill explicitly when you want a particular one.
3. The skill tells the agent when to read a guide or example. Skip guidance already in context.

Try “Why does retrying send a second receipt?” in a fresh session. Look for [debug](skills/debug/SKILL.md) in the reply and a read of its `SKILL.md` in T3 activity. The diagnosis should explain the cause, show evidence and suggest a fix without editing. Once the fix is authorized, the agent consults the testing guide. If the fix would refactor the payment service, it checks the approval rules first.

## Skills and references

| Skill | Use it for | Read when relevant |
| --- | --- | --- |
| [design](skills/design/SKILL.md) | Compare options and plan coherent commits | Engineering, approvals, checkpoints, examples |
| [implement](skills/implement/SKILL.md) | Build and check the agreed change | Self-contained |
| [simplify](skills/simplify/SKILL.md) | Remove complexity without changing behavior | Engineering, approvals, examples |
| [debug](skills/debug/SKILL.md) | Isolate a failure and verify an authorized fix | Approvals, testing |
| [verify](skills/verify/SKILL.md) | Establish what the evidence proves | Testing |

## Code review

Start [review](skills/review/SKILL.md) when you're ready. Each request gets one read-only pass and one combined assessment. The agent stops at findings.

| Request | Scope |
| --- | --- |
| “Review this change.” | The complete change across all implementation commits and relevant local edits. |
| “Fix findings 1 and 3.” | Implement and verify only those fixes. No automatic review. |
| “Recheck the fixes.” | The original failures, changed paths and affected callers. |
| “Do a deep review.” | Look further into dependencies and failure cases within the same pass. |

The [review team](principles/agent-behavior.md#review-team) uses one fresh reviewer for a small change (preferably the peer opposite the writer), two for a standard feature (`opus` generalist and `neon` correctness) and at most three for complex or high-risk work. The coordinator synthesizes findings and never serves as an independent reviewer in the workflow; if a “review solo” request conflicts with that rule, the agent clarifies first.

A [generalist](principles/agent-behavior.md#generalist-review) starts with the original goal and tries to break the solution. A second reviewer traces behavior through real callers. For changes that could lose, trap or misdirect funds, independent `neon` and `opus` risk reviewers work alongside the generalist, with `neon` also covering correctness.

Any agent can challenge the plan or follow a lead outside their specialty. One reviewer with a convincing example is enough. The combined review reports every confirmed defect and at most five optional nitpicks. Material observations outside the change stay separate and never expand permission to edit.

| Skill | Question |
| --- | --- |
| [review-correctness](skills/review-correctness/SKILL.md) | Could a retry apply the same change twice? |
| [review-risk](skills/review-risk/SKILL.md) | Can users recover funds after access changes? Can two transactions block each other? |
| [review-maintainability](skills/review-maintainability/SKILL.md) | If this rule changes, could two callers silently disagree? |
| [review-tests](skills/review-tests/SKILL.md) | Would the tests catch a duplicate write even if both requests succeed? |

Use a specialist directly for a narrow question. In a full review, the same reviewers handle relevant test and maintainability checks.

### Before publishing

Drafting a PR or asking to push reports [review status](principles/agent-behavior.md#publication) without starting a review. A missing required review or unresolved blocker stops publication. The agent explains what remains. These instructions do not install Git hooks or enforce provider quotas.

## Learning and PRs

| Skill | Example request |
| --- | --- |
| [teach](skills/teach/SKILL.md) | Walk me through a retry. Why does the second request succeed without sending another receipt? |
| [learn-preferences](skills/learn-preferences/SKILL.md) | Look at my corrections in this session. Which ones should apply to future work? |
| [prepare-pr](skills/prepare-pr/SKILL.md) | Draft a title and description from the full diff against the parent branch. Tell reviewers what I still need to test. |

Use `teach` for a walkthrough tied to the code. `learn-preferences` proposes edits for approval. It does not monitor sessions in the background. `prepare-pr` returns text unless you ask it to publish or update a PR.

## Explicit-only skills

These skills stay out of automatic routing (`disable-model-invocation: true` in `SKILL.md` for Claude and Antigravity, plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml` for Codex). Invoke them by name when you want them.

| Skill | Sample request | Boundaries |
| --- | --- | --- |
| [catch-up](skills/catch-up/SKILL.md) | Use `catch-up` to summarize this thread, branch and PR state and tell me the next step. | Coordinator only, no delegation, strictly read-only even on obsolete work; no edits, cleanup, writing fetch, posts, resume or review. |
| [modernize](skills/modernize/SKILL.md) | Use `modernize` on this PR against its real base and tell me whether to update, rework or retire it. | Checks stacked bases and conceptual drift; recommends only by default. Local updates, pushes, force-pushes and PR closure each need separate authorization and follow normal workflow and manual-commit rules. |
| [takeover](skills/takeover/SKILL.md) | Use `takeover` to verify what this branch actually implements, reconcile my latest notes and plan how to finish it. | Independently verifies claims against code and preserves existing work and credit; stops at a continuation plan with remaining approvals and never writes, posts, publishes or reviews automatically. |

Invoking any of these skills never changes external resources on its own.

## Improve the workflow

When you correct an agent, say whether it applies once, to the project or to future work. Ask “What should we keep from my feedback?” to get a proposal. Approve the wording you want saved. The agent edits the original guidance and [replays the relevant cases](evaluations/README.md). No background monitoring is required.

## Shared guidance

Edit the originals here. The [orchestrate folder](skills/orchestrate) exposes one shared link each for principles (`references`), worked examples and model assignments. This keeps sibling links usable through each provider’s skill directory. Open only the linked material you need. Reading a guide does not invoke orchestration.

- [Engineering](principles/engineering.md) covers readability, reuse and module boundaries.
- [Working with agents](principles/agent-behavior.md) covers approval, independent review and communication.
- [Testing](principles/testing.md) covers choosing useful checks and reporting gaps.
- [Worked examples](examples/decisions.md) show how the principles apply to concrete decisions.

## Shared setup

Edit personal skills in this checkout. Codex reads them through links in `~/.agents/skills`, alongside third-party skills. Claude Code links to the same files. Antigravity registers both folders directly in `skills.json` and excludes personal links from the second folder to avoid duplicates. Provider plugins and built-ins stay with their provider.

`~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` point to the same [personal instructions](config/personal.md). Antigravity uses `AGENTS.md` and `skills.json` in both `~/.gemini/config` and `~/.t3/userdata/providers/antigravity/<profile>/config`.

Run these from the checkout after adding a personal skill or setting up a new profile.

```sh
scripts/check-skills          # Inspect links, rules and registrations without writing
scripts/check-skills --apply  # Add missing links and registrations
```

The check uses Python 3 and looks for Codex, existing Claude and Antigravity homes, and T3 Antigravity profiles. It stops on conflicts. Review any existing files before replacing them. It checks local setup only. Start a fresh session to test selection. Providers hide explicit-only skills (`disable-model-invocation: true` and Codex `agents/openai.yaml` `allow_implicit_invocation: false`) from automatic selection.

### Third-party skills

Use the Vercel Skills CLI for shared installs. On a new machine, install the CLI and set the link defaults once.

```sh
npm install -g skills@1.11.0
skills config set -g mode symlink
skills config set -g agents.default codex claude-code
```

List installed skills with `skills list -g`. Inspect a source with `skills add <owner/repo> --list`, then install a selected skill with `skills add <owner/repo> -s <name> -g`. Check the name against existing skills first. Update a tracked skill with `skills update <name> -g`. Run `scripts/check-skills` afterwards.

Antigravity reads the shared folder directly. Targeting it again through the CLI can create duplicate links that T3 cannot open. Leave skills outside Vercel’s lock file with their original installer.

To disconnect a provider, remove only the links and manifest entries pointing to this setup. Preserve unrelated skills and settings.

## Changing models

The [model configuration](config/models.json) centralizes the `orchestrator`, `neon` and `opus` profiles and maps roles to single profiles or eligible peer lists (`implementer`). Change a profile to replace a model across roles, or change one role’s mapping. Use each provider’s own option names in `options`; all profiles run with their configured `options` without a separate routine tier.

Planning, orchestration, implementation and review use these assignments. The coordinator can handle trivial edits directly. The `implementer` list selects delegated writers only. Independent reviews use fresh peer contexts. The active thread keeps its current model. The file cannot change T3’s app default, enforce provider quotas or silently fall back when a provider is unavailable. After changing a profile or role, run `scripts/check-skills` to validate references and writer assignments, then try a fresh session to check access.

Keep project rules in the project. Keep customer data, credentials and private conversations out of examples.

# Engineering workflow

My working agreement for AI-assisted engineering. A good change leaves the next engineer able to find the rule, explain the behavior and change it safely.

## Start here

Personal skills are off by default. To opt in, start a T3 chat with the coordinator in [model settings](config/models.json) and ask for the workflow.

> Use my engineering workflow. Fix duplicate notifications on invite retries, then show an already accepted invite as accepted when I reopen it.

[Orchestrate](skills/orchestrate/SKILL.md) proposes the outcome, writer and check in one sentence for a bounded, low-risk edit. Larger or sensitive changes use [design](skills/design/SKILL.md) to plan coherent steps. Here the first step could protect retries and the second could update the screen. Both paths wait for your approval. You stage and commit the changes yourself.

| What you say | Where the agent stops |
| --- | --- |
| “Looks good, implement.” | After the first step, with unstaged changes, check results and one suggested Conventional Commit subject. |
| “I committed it. Continue.” | After preparing the next step for you to commit. |
| “Let me test this.” | Immediately, with later steps idle. |
| “Review this change.” | After reporting findings. |

At each [checkpoint](skills/orchestrate/SKILL.md#implementation-checkpoints), you can ask questions or change the plan. “Continue” advances one step after your commit. If the previous changes are still pending, the agent pauses unless you explicitly want to carry them forward.

The coordinator makes bounded, low-risk edits directly. When delegation helps, or a change affects money, access or data integrity, one [peer writer](skills/orchestrate/SKILL.md#implementation-checkpoints) owns the step and its checks. Prefer Opus for structural or sensitive changes and Neon for focused investigation. Keep related work with the same writer. Independent questions can run in parallel.

The writer inspects and simplifies their own work. A complete routine handoff is enough. For substantial or sensitive delegated work, the coordinator [checks the scope and traces the highest-risk requirement](skills/orchestrate/SKILL.md#handoff) through the change and its test. Independent review stays opt-in.

Reuse current results. Use [verify](skills/verify/SKILL.md) for a specific gap, serious risk, warranted integration or explicit request. Send confirmed blockers back together once. Persistent blockers and changes to scope or approach come back to you. Required project checks and specific approval for risky refactors still apply.

The final handoff explains how to try the change locally. Ask separately for code review or publication. For a proof of concept, describe the decision you want to make so the agent can distinguish feasibility from remaining production work.

## What loads

The [personal instructions](config/personal.md) always apply, including approval and manual commit preferences. Third-party skills keep their own settings.

| Request in a fresh session | Personal skills loaded |
| --- | --- |
| “Why does retrying send a second receipt?” | None. Task type, complexity and team requests never opt you in. |
| “Use my engineering workflow. Why does retrying send a second receipt?” | The agent reads [orchestrate](skills/orchestrate/SKILL.md) directly, then follows its link to [debug](skills/debug/SKILL.md). |
| “Use the debug skill to investigate duplicate receipts.” | Just [debug](skills/debug/SKILL.md) and any guidance it needs for this request. |

Workflow activation covers follow-ups on the same task until completion or cancellation. A new task needs another opt-in. The examples below assume an active workflow or an explicit request for the relevant skill.

## Skills and references

| Skill | Use it for | Read when relevant |
| --- | --- | --- |
| [design](skills/design/SKILL.md) | Compare options and plan coherent commits | Engineering, approvals, checkpoints, examples |
| [implement](skills/implement/SKILL.md) | Build and check the agreed change | Engineering, testing, examples |
| [simplify](skills/simplify/SKILL.md) | Remove complexity without changing behavior | Engineering, approvals, examples |
| [debug](skills/debug/SKILL.md) | Isolate a failure and verify an authorized fix | Approvals, engineering, testing |
| [verify](skills/verify/SKILL.md) | Establish what the evidence proves | Testing |

## Code review

Start [review](skills/review/SKILL.md) when you're ready. Each request gets one read-only pass and one combined assessment. The agent stops at findings.

| Request | Scope |
| --- | --- |
| “Review this change.” | The complete change across all implementation commits and relevant local edits. |
| “Fix findings 1 and 3.” | Implement and verify only those fixes. No automatic review. |
| “Are these findings right?” | The coordinator assesses and explains them directly. No reviewer unless you ask for one. |
| “Recheck the fixes.” | One focused reviewer checks the original failures, changed paths and affected callers. |
| “Do a deep review.” | Look further into dependencies and failure cases within the same pass. |

The [review team](principles/agent-behavior.md#review-team) starts with one generalist and grows only with distinct risk, complexity or exposure. The coordinator synthesizes findings and never serves as an independent reviewer in the workflow; if a “review solo” request conflicts with that rule, the agent clarifies first.

A [generalist](principles/agent-behavior.md#generalist-review) starts with the original goal and tries to break the solution. Added reviewers cover correctness or a specific risk.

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

Use `teach` for a walkthrough tied to the code. On request, `learn-preferences` turns corrections into a proposed rule or example with a case where it should stay silent. It saves only approved changes and never monitors sessions in the background. `prepare-pr` returns text unless you ask it to publish or update a PR.

## Skills that always require a name

Even during a workflow, request these skills by name.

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

The Python 3 check looks for Codex, existing Claude and Antigravity homes, and T3 Antigravity profiles. It stops on conflicts. Every personal skill must set `disable-model-invocation: true` in `SKILL.md` for Claude and Antigravity and `policy.allow_implicit_invocation: false` in `agents/openai.yaml` for Codex. Start a fresh session to [test selection](evaluations/README.md#check-explicit-only-skills) after updating the linked checkout.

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

The [model configuration](config/models.json) maps roles to profiles. Order the `implementer` list by preference for structural and sensitive changes and the `researcher` list by preference for investigations. Workload breaks ties between equally suitable peers.

For a new Codex thread, choose medium for clear low-risk work and high for complex or sensitive work. During delegation, use a profile's optional `routineOptions` for bounded low-risk tasks. Supply the same option names as in `options`. Sensitive work, reviews and profiles without a routine setting use `options`.

Planning, orchestration, implementation and review use these assignments. The coordinator makes bounded, low-risk edits directly. The `implementer` list selects delegated writers only. Independent reviews use fresh peer contexts. The active thread keeps its current model. The file cannot change T3’s app default, enforce provider quotas or silently fall back when a provider is unavailable. After changing a profile or role, run `scripts/check-skills` to validate references and writer assignments, then try a fresh session to check access.

Keep project rules in the project. Keep customer data, credentials and private conversations out of examples.

# Engineering workflow

My working agreement for AI-assisted engineering. A good change leaves the next engineer able to find the rule, explain the behavior and change it safely.

## What loads

1. [Personal instructions](config/personal.md) give every engineering session the same defaults, including when to ask before editing.
2. Ask for a skill by name or let the agent select one. There’s no required sequence.
3. The skill tells the agent when to read a guide or example. Skip guidance already in context.

For example, if a retry sends a second receipt, start with [debug](skills/debug/SKILL.md). A diagnosis ends with evidence and a proposed fix. Once the fix is authorized, the agent consults the testing guide. If the fix would refactor the payment service, it checks the approval rules first.

## Skills and references

| Skill | Use it for | Read when relevant |
| --- | --- | --- |
| [design](skills/design/SKILL.md) | Plan a change and compare options | Engineering, approvals, examples |
| [implement](skills/implement/SKILL.md) | Build an agreed change | Engineering, approvals, testing, examples |
| [simplify](skills/simplify/SKILL.md) | Remove complexity without changing behavior | Engineering, approvals, examples |
| [debug](skills/debug/SKILL.md) | Isolate a failure and verify an authorized fix | Approvals, testing |
| [verify](skills/verify/SKILL.md) | Establish what the evidence proves | Testing |

## Code review

Ask for [review](skills/review/SKILL.md) to get one assessment of a change. For a narrower question, use a specialist directly.

| Skill | Question |
| --- | --- |
| [review-correctness](skills/review-correctness/SKILL.md) | Could a retry apply the same change twice? |
| [review-maintainability](skills/review-maintainability/SKILL.md) | If this rule changes, could two callers silently disagree? |
| [review-tests](skills/review-tests/SKILL.md) | Would the tests catch a duplicate write even if both requests succeed? |

For a larger change, try this request.

> Use the review skill on this PR against its target branch. Run independent correctness, maintainability and test reviews in parallel. Verify each claim and give me one list of findings. Leave the code and PR untouched.

For a small change, one reviewer can cover the relevant questions. Reviews follow the [same evidence and severity rules](principles/agent-behavior.md#independent-review). An uncovered regression belongs alongside the defect it would catch. A gap alone doesn't prove the product is broken.

## Learning and PRs

| Skill | Example request |
| --- | --- |
| [teach](skills/teach/SKILL.md) | Walk me through a retry. Why does the second request succeed without sending another receipt? |
| [learn-preferences](skills/learn-preferences/SKILL.md) | Look at my corrections in this session. Which ones should apply to future work? |
| [prepare-pr](skills/prepare-pr/SKILL.md) | Draft a title and description from the full diff against the parent branch. Tell reviewers what I still need to test. |

Use `teach` for a walkthrough tied to the code. `learn-preferences` proposes edits for approval. It does not monitor sessions in the background. `prepare-pr` returns text unless you ask it to publish or update a PR.

## Shared guidance

Edit the originals here. Each skill’s `references` link points to the same principles folder. Skills that use examples link to the same file.

- [Engineering](principles/engineering.md) covers readability, reuse and module boundaries.
- [Working with agents](principles/agent-behavior.md) covers approval, independent review and communication.
- [Testing](principles/testing.md) covers choosing useful checks and reporting gaps.
- [Worked examples](examples/decisions.md) show how the principles apply to concrete decisions.

## Local setup

Keep the checkout intact so the relative links inside skills resolve. Codex uses links for each skill. Antigravity registers the skills folder directly.

| Location | Setup |
| --- | --- |
| Codex home `AGENTS.md` | `config/personal.md` |
| `~/.agents/skills/<name>` | `skills/<name>` |
| Antigravity config `AGENTS.md` | `config/personal.md` |
| Antigravity config `skills.json` | Register the absolute path to `skills/` in `entries` |

On this machine Codex uses `~/.codex`. Antigravity has both `~/.gemini/config` and a separate T3 provider config under `~/.t3/userdata/providers/antigravity/<profile>/config`.

For a new skill, link its directory under `~/.agents/skills/`. Antigravity scans the registered directory. After moving the checkout, update the links and manifest paths. Start a fresh session to check discovery.

To disable this setup, remove only the links and manifest entries pointing here. Preserve unrelated skills and settings.

## Changing models

The [model configuration](config/models.json) maps roles to profiles. Change a profile to replace a model across roles, or change one role’s mapping. The review skill consults these preferences when delegation is authorized. The file itself does not change T3 defaults, start agents or grant permission to delegate.

Keep project rules in the project. Keep customer data, credentials and private conversations out of examples.

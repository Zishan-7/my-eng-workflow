# Engineering workflow

My working agreement for AI-assisted engineering. A good change leaves the next engineer able to find the rule, explain the behavior and change it safely.

## Start here

| Decision | Guide |
| --- | --- |
| When to proceed, ask for approval or stop at analysis | [Working with agents](principles/agent-behavior.md) |
| When to name a condition, reuse code or split a module | [Engineering principles](principles/engineering.md) |
| Which behavior needs a test and what that test proves | [Testing](principles/testing.md) |
| How these choices look in practice | [Worked examples](examples/decisions.md) |

## Skills

Pick the skill that matches the request. Each file stands alone. There’s no need to load every guide or run all five in sequence.

| Skill | Example request |
| --- | --- |
| [design](skills/design/SKILL.md) | Where should we enforce this limit? Show me the plan first. |
| [implement](skills/implement/SKILL.md) | Apply the agreed limit to both entry points. |
| [simplify](skills/simplify/SKILL.md) | Remove the duplication in this diff without changing behavior. |
| [debug](skills/debug/SKILL.md) | Why does a retry send a second receipt? Investigate only. |
| [verify](skills/verify/SKILL.md) | Check that a retry leaves one receipt and one balance update. |

These files are local. Until your provider can discover them, point the agent directly at the relevant file.

## Changing models

[Model assignments](config/models.json) maps responsibilities to named profiles. Change a profile to replace a model for every role using it. Change one role's mapping to move only that responsibility. The same model can serve as implementer and reviewer in separate contexts.

This is a local preference file. It does not change T3 defaults or start agents. When assigning work, check that the selected provider has the required tools and can read the relevant guidance. If a selected model is unavailable, surface that before substituting another.

## Scope

Keep model names in the configuration, project rules in the project and personal preferences here. Keep real customer data, credentials and private conversation transcripts out of examples.

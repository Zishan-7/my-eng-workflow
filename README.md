# Engineering workflow

My working agreement for AI-assisted engineering. A good change leaves the next engineer able to find the rule, explain the behavior and change it safely.

## Start here

| Decision | Guide |
| --- | --- |
| When to proceed, ask for approval or stop at analysis | [Working with agents](principles/agent-behavior.md) |
| When to name a condition, reuse code or split a module | [Engineering principles](principles/engineering.md) |
| Which behavior needs a test and what that test proves | [Testing](principles/testing.md) |
| How these choices look in practice | [Worked examples](examples/decisions.md) |

For a task today, point the agent at this file and the relevant guide. Include the project's own instructions, the desired outcome and any behavior that must stay unchanged. A useful starting request is

> Read my engineering guidelines and the project instructions. Trace the existing flow first. Show me where the behavior belongs and how you'll verify it. For a substantial change, stop at the plan so I can approve it.

## Changing models

[Model assignments](config/models.json) maps responsibilities to named profiles. Change a profile to replace a model for every role using it. Change one role's mapping to move only that responsibility. The same model can serve as implementer and reviewer in separate contexts.

This is a local preference file. It does not change T3 defaults or start agents. When assigning work, check that the selected provider has the required tools and can read the relevant guidance. If a selected model is unavailable, surface that before substituting another.

## Scope

This repository currently holds the foundation. Reusable skills will live under `skills/<name>/SKILL.md` as they are developed. Keep model names in the configuration, project rules in the project and personal preferences here. Keep real customer data, credentials and private conversation transcripts out of examples.

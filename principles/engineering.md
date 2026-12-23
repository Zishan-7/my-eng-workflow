# Engineering principles

Optimize for the next engineer who has to change the behavior. Prefer less code when it leaves the intent at least as clear.

## Before adding code

Follow the request to its observable outcome, using any trace already available. Find the closest working example. Can the new behavior use the same operation with different inputs? Check what its other callers rely on, including retries, incomplete operations and reversals where relevant.

If one answer combines several reads, could a concurrent write make it describe a state that never existed? Read related values together when they must agree.

Imagine the next change to this rule. Which callers should change together? Keep that decision in one place and leave caller-specific checks at the boundary. See [shared and separate decisions](../examples/decisions.md#the-same-decision-in-several-places).

## Choosing the shape of a change

- **One use.** Give meaningful parts of a compound condition descriptive local names. Keep the decision near its use. Avoid aliases that repeat a name without clarifying it.
- **Several uses of the same rule.** Reuse the existing implementation or extract a function named for the decision. Move the relevant callers together so they agree.
- **Similar code with different owners.** Let independent policies evolve separately, even when their [current values match](../examples/decisions.md#the-same-value-for-different-reasons).
- **A new module.** Be able to explain which responsibility it owns and what its callers no longer need to understand. Avoid wrappers that forward arguments without adding meaning.

Follow existing project conventions when they fit. If they caused the defect, explain why a different approach would address the cause. Use comments to preserve a reason or constraint that a reader couldn't infer from the code.

## Scope and review

Fix the underlying cause. Clean up relevant low-risk code when that makes the change easier to understand. Remove obsolete paths once callers have migrated and compatibility permits. Leave unrelated debt alone and mention it separately when material. Apply the [approval rules](agent-behavior.md) before any risky refactor.

When inspecting the diff, check whether any caller could silently disagree after that next change. Remove indirection if callers still have to make the same decision themselves.

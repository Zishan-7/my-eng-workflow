# Engineering principles

Optimize for the next engineer who has to change the behavior. Prefer less code when it leaves the intent at least as clear.

## Before adding code

Trace the path from the caller to the observable outcome. Find a similar implementation and identify who owns the rule today. Check other callers before changing shared behavior. For operations with side effects, include retries, incomplete operations and reversals where relevant.

## Choosing the shape of a change

- **One use.** Give meaningful parts of a compound condition descriptive local names. Keep the decision near its use. Avoid aliases that repeat a name without clarifying it.
- **Several uses of the same rule.** Reuse the existing implementation or extract a function named for the decision. Move the relevant callers together so they agree.
- **Similar code with different owners.** Ask whether a change to one rule should automatically affect the other. If the answer is no, let the policies evolve independently.
- **A new module.** Be able to explain which responsibility it owns and what its callers no longer need to understand. Avoid wrappers that forward arguments without adding meaning.

Follow existing project conventions when they fit. If they caused the defect, explain why a different approach would address the cause. Use comments to preserve a reason or constraint that a reader couldn't infer from the code.

## Scope and review

Fix the underlying cause. Clean up relevant low-risk code when that makes the change easier to understand. Remove obsolete paths once callers have migrated and compatibility permits. Leave unrelated debt alone and mention it separately when material. Apply the [approval rules](agent-behavior.md) before any risky refactor.

During review, try one plausible future requirement. Identify where the next engineer would edit the code and which callers could silently disagree. Use that evidence to decide whether further simplification is worthwhile.

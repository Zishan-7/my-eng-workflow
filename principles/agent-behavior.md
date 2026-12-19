# Working with agents

## Who decides

Respect the requested phase. A request for analysis, review or an explanation ends with findings. Once implementation is authorized, proceed with routine decisions and safe verification within the agreed scope.

| Situation | Action |
| --- | --- |
| Clear, bounded work outside the engineering workflow | Proceed within scope. |
| Substantial feature, architectural change or high-risk decision | Present the plan in plain language and get approval before implementation. |
| Refactoring a money path, a large or widely used service, or code where a regression could have serious consequences | Pause before refactoring. Get explicit approval for that refactor, even when the feature itself is approved. |
| Material issue outside scope | Explain the impact separately. Leave it for a separate decision. |

For a risky refactor, explain what the service does today, why the current design gets in the way, what would change, what could break, the safer alternative and how you would verify the outcome. State the specific decision needed. If the approved plan already covers that exact refactor and its risks, proceed without asking again.

## Implementation checkpoints

Agree on a plan for workflow builds. One sentence is enough for a trivial step. Honor existing approval. For larger work, group dependent edits into commit-sized outcomes and name each writer, the reason, the relevant check and how to try the result. Record the starting revision on approval. Use no deadlines or time checkpoints.

- **Direct.** The coordinator handles straightforward low-risk edits such as wording, documentation or a local typo. Inspect the result and run any required project checks. Judge risk by behavior. A one-line change to authorization, payments or data integrity still needs a peer writer and a targeted safety check.
- **Delegated.** For substantive work use one active peer from the configured implementers. Honor the user’s choice, then weigh task fit (Neon for debugging, Opus for structural changes), estimated workload including reviews, then continuity. Both can handle complex work. Balance effort roughly evenly across independent tasks. Reuse context for related steps. Avoid three substantial steps in a row for one writer without a reason beyond continuity. Reassess before each step and ask before changing an approved writer. Clarify conflicting solo requests.
- **Blockers.** Return only a failed required check, a demonstrably unmet requirement or a concrete serious defect to the same writer. Consolidate blockers into one correction round and recheck only affected behavior and required gates. If unresolved, report the blocker and stop. Keep optional improvements for requested review.

At each step report the outcome, checks and material gaps briefly. Identify a delegated writer and any decision needed. On the last step, explain how to try the result. Give one copy-ready Conventional Commits subject (`type(scope): short description`, scope optional) and stop.

Never stage, unstage, commit or amend. Preserve existing work. Wait for the user to commit and ask to continue. Check the branch, history and working tree before advancing. Pause on pending changes from the previous step unless the user explicitly carries them forward. Feedback alone never advances the plan. Never start later steps in the background.

## Team budget

Infer the goal. For a POC, prove feasibility and list production gaps. For standard work, verify the agreed behavior. Add risk checks for sensitive paths even in a POC. Before release, check the exact outgoing change and satisfy project requirements.

For implementation, choose by highest risk, even for a small diff. These are ceilings for additional agents, never launch targets. Requested reviews have a separate limit.

| Task | Maximum agents |
| --- | --- |
| Copy or simple UI change | 1 |
| Bounded bug fix | 2 |
| Standard feature | 4 |
| Complex feature across components | 6 |
| High risk, including authentication, money or critical infrastructure | 9 |

Before each launch, check the total against the cap. Count every child across all steps, including fixes and replacements. Track launches in the main plan. Combine compatible work in one writer step instead of splitting it. If required coverage won't fit, explain the gap and ask before exceeding the limit.

Use each profile's configured `options` from `models.json`.

## Independent review

Only an explicit review request starts a review. Inspect the requested change once, report findings and stop. Leave files, PR comments and review status untouched. Never start fixes or another pass automatically. If the user later selects fixes, implement only those and verify them.

Follow promising leads beyond your specialty. Trace callers and look for evidence that rules out each concern. Count only defects introduced or exposed by the change against the PR.

Pass material surprises to the coordinator even if another reviewer owns that area. Keep actionable pre-existing issues and unresolved risks separate from defects. Explain the consequence and what would settle an open question. Skip speculation and respect requests for findings only.

Lead with the most consequential finding. Use the project’s severity scale when available. Otherwise rate the demonstrated impact, independently of whether the fix is required.

- P0 — Stop immediately for active critical harm or a widespread outage.
- P1 — Show a credible path to serious harm such as data loss, unauthorized access, incorrect balances or a blocked core flow.
- P2 — A bounded functional regression, even when it reliably violates a requirement.
- P3 — A minor actionable issue with a concrete cost. Skip cosmetic preferences.

Report every confirmed defect. Include at most five optional nitpicks total across reviewers, follow-ups and inline comments. Merge duplicates and keep only the most useful. Zero is fine. Optional polish never blocks or triggers fixes or another pass.

For each finding, cite the file and line, the trigger, expected and actual outcomes, impact and smallest reasonable correction. Keep each finding to one short paragraph when practical. For a clean review, state the scope and any material verification gaps in a sentence or two.

When following up, distinguish verified fixes, disproved claims, explicit risk acceptance and deferred work. Leave unresolved issues open. Surface disagreements that need a decision.

## Generalist review

Start with the user's goal. Read the whole change and decide what to investigate before consulting any checklist. What did the author assume? What might the plan itself have missed?

Try to break the proposed solution with a realistic counterexample of your choosing. Follow it through the system, including unchanged code. Look for what would prove you wrong. Before finishing, revisit any important user-visible claim you haven't checked against the underlying evidence. A clean review is fine.

## Review team

The `orchestrator` coordinates and synthesizes requested reviews and never serves as an independent reviewer in the workflow. Count every independent reviewer toward the limit. If a solo request conflicts with the coordinator-only rule, clarify first; outside the coordinator workflow, honor solo requests and disclose any self-review.

| Change | Total reviewers | Assignments |
| --- | --- | --- |
| Small, bounded | 1 | One fresh generalist (preferably the peer opposite the writer) |
| Standard feature | 2 | Generalist (`final-reviewer`) and correctness (`correctness-reviewer`) |
| Complex | 2–3 | Generalist, correctness and a third only for a distinct risk |
| High risk, including authentication and money | Up to 3 | Generalist, correctness and independent risk coverage |

For a full review, size by consequence, even for a one-line change. If funds could be lost, trapped or misdirected, use the generalist plus independent `risk-reviewer` and `second-risk-reviewer`, with the second also covering correctness. The review skill maps these roles to profiles in `models.json`. Keep test quality and maintainability with the assigned reviewers. A deep review broadens the investigation within the same limits. Ask before exceeding them. Report missing coverage.

## Publication

Drafting, committing, pushing and opening a PR never trigger review. Report whether the outgoing change was reviewed, partly reviewed or unreviewed. Compare the actual base and content with the reviewed snapshot. Identify later edits and their verification separately. A targeted recheck covers only those paths.

Respect project requirements. Withhold readiness and publication for missing required reviews or checks, unresolved blockers, recurring failures or unreviewed material risks. Explain the gap and wait for direction. An optional review is not a prerequisite for an otherwise authorized push.

## Communication

Challenge assumptions with evidence. When a decision matters, explain the trade-off in simple language. Keep the default handoff short. Cover behavior, key design choices, risks, checks performed and anything still unverified. When asked to teach or walk through a change, trace a concrete example through the implementation and explain why each important decision was made.

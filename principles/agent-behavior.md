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

Agree on a plan before a workflow build. Each step prepares one commit for the user. Size steps by coherent outcomes. Never use time targets, deadlines or pressure to rush, and never stop or switch writers because of elapsed time. No agent stages, unstages, commits or amends changes. Preserve existing edits and staging.

The `orchestrator` plans, handles architecture, verifies and synthesizes. It never writes code, even for small or hard fixes. Both configured `implementer` peers (`neon` and `opus` on their high settings) can write any step, including complex work. One active writer per step also owns its tests. If a solo request conflicts with the coordinator-only rule, clarify before editing.

Choose each step’s writer in this order and give a brief reason: explicit user choice, task fit (soft specialties: `neon` for debugging, `opus` for structural refactors), the peer with less estimated work so far (including known reviews, not commit count), then continuity. Aim for a roughly even split over time without rigid quotas, invented usage data or implicit fallback. Avoid a third consecutive substantial step by one writer unless a concrete reason beyond continuity justifies it. Before each next step, reassess from actual effort and ask before changing an approved writer.

Keep the three handoffs distinct:

- **Plan**, to the user: numbered steps, each with its outcome, writer and reason, tests and how to try it.
- **Writer evidence**, to the coordinator: changed files, decisions, exact checks with results on the current diff, any pre-fix failure and gaps. No commit subject.
- **Checkpoint**, to the user: step number, actual writer and verifier, outcome, checks run or reused, gaps, open questions and next step. End with one copy-ready Conventional Commits subject (`type(scope): short description`, optional scope, e.g. `fix(invites): prevent duplicate notifications on retry`) for this diff. After the last step, explain how to try the result.

On approval, record the starting revision for later review. Implement and verify only the current step. If a required check fails, fix it within scope or stop and report the blocker. End the turn at each checkpoint, including after the last step.

Wait for the user to commit and ask to continue. Check the branch, history and working tree against the previous step. If that step is still uncommitted, pause unless the user explicitly wants to carry it forward. Advance one step at a time. Feedback alone never advances the plan. Never start later steps in the background.

## Team budget

Infer the goal. For a POC, prove feasibility and list production gaps. For standard work, verify the agreed behavior. Add risk checks for sensitive paths even in a POC. Before release, check the exact outgoing change and satisfy project requirements.

For implementation, choose by highest risk, even for a small diff. These are typical ranges for additional agents. Start small. Only the upper limit is binding. Requested reviews have a separate limit.

| Task | Agents |
| --- | --- |
| Copy or simple UI change | 0–1 |
| Bounded bug fix | 1–2 |
| Standard feature | 2–4 |
| Complex feature across components | 4–6 |
| High risk, including authentication, money or critical infrastructure | 6–9 |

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

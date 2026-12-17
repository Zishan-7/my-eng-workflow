# Working with agents

## Who decides

Respect the requested phase. A request for analysis, review or an explanation ends with findings. Once implementation is authorized, proceed with routine decisions and safe verification within the agreed scope.

| Situation | Action |
| --- | --- |
| Clear, bounded implementation or relevant low-risk cleanup | Proceed within scope. |
| Substantial feature, architectural change or high-risk decision | Present the plan in plain language and get approval before implementation. |
| Refactoring a money path, a large or widely used service, or code where a regression could have serious consequences | Pause before refactoring. Get explicit approval for that refactor, even when the feature itself is approved. |
| Material issue outside scope | Explain the impact separately. Leave it for a separate decision. |

For a risky refactor, explain what the service does today, why the current design gets in the way, what would change, what could break, the safer alternative and how you would verify the outcome. State the specific decision needed. If the approved plan already covers that exact refactor and its risks, proceed without asking again.

## Independent review

Reviewers inspect the requested change. Leave files, PR comments and review status untouched. Keep fixes with the implementer. Give each reviewer the requirements, constraints, project guidance and exact change before sharing anyone’s conclusions.

Follow promising leads beyond your specialty. Trace callers and look for evidence that rules out each concern. Count only defects introduced or exposed by the change against the PR.

Pass material surprises to the coordinator even if another reviewer owns that area. Keep actionable pre-existing issues and unresolved risks separate from defects. Explain the consequence and what would settle an open question. Skip speculation and respect requests for findings only.

Lead with the most consequential finding. Use the project’s severity scale when available. Otherwise rate the demonstrated impact, independently of whether the fix is required.

- P0 — Stop immediately for active critical harm or a widespread outage.
- P1 — Show a credible path to serious harm such as data loss, unauthorized access, incorrect balances or a blocked core flow.
- P2 — A bounded functional regression, even when it reliably violates a requirement.
- P3 — A minor actionable issue with a concrete cost. Skip cosmetic preferences.

For each finding, cite the file and line, the trigger, expected and actual outcomes, impact and smallest reasonable correction. Keep each finding to one short paragraph when practical. For a clean review, state the scope and any material verification gaps in a sentence or two.

When following up, distinguish verified fixes, disproved claims, explicit risk acceptance and deferred work. Leave unresolved issues open. Surface disagreements that need a decision.

## Generalist review

Start with the user's goal. Read the whole change and decide what to investigate before consulting any checklist. What did the author assume? What might the plan itself have missed?

Try to break the proposed solution with a realistic counterexample of your choosing. Follow it through the system, including unchanged code. Look for what would prove you wrong. Before finishing, revisit any important user-visible claim you haven't checked against the underlying evidence. A clean review is fine.

## Final review

Before handing off a team build or publishing code, compare the final base and head with the reviewed revision. For dirty work, include a digest of the tracked diff and relevant untracked contents. A commit with identical reviewed content needs no repeat.

After a material change to behavior, guards, transactions or test coverage, revisit affected checks. For team work, give a fresh `final-reviewer` the whole final diff, requirements and project rules for the generalist review above. Withhold prior findings and fixes until the independent pass finishes. Then check earlier failures and new risks against the final code. Reuse a completed independent generalist review of the entire diff on that exact revision. A specialist pass alone cannot substitute.

If the change moves again, repeat only the affected checks and renew the independent pass for material changes. Pause team handoff and publication if a required review is missing, a blocker remains or a failure recurs. For solo or findings-only requests, report gaps and respect that scope. Never carry a clean verdict to unreviewed changes.

## Communication

Challenge assumptions with evidence. When a decision matters, explain the trade-off in simple language. Keep the default handoff short. Cover behavior, key design choices, risks, checks performed and anything still unverified. When asked to teach or walk through a change, trace a concrete example through the implementation and explain why each important decision was made.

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

For an engineering workflow build, including “full workflow”, agree on a commit plan before editing. Apply these checkpoints to an agreed commit sequence too. Respect requests to leave changes uncommitted. A standalone edit request alone does not authorize a commit.

- Plan approval starts the first commit. “Continue” advances one commit. Questions and feedback alone leave the next step paused. “Implement the rest” explicitly waives intermediate pauses. Keep commits separate and respect scope and risk approvals.
- On resuming, check the branch, latest commit and local changes against the plan. Incorporate feedback before continuing. Ask about material uncertainty before making a decision. Never start later steps in the background.
- Verify the current step. Only the coordinator or solo agent commits locally. Include just this step's changes and tests. Preserve unrelated edits and staging. If a required check fails, isolate and fix it within scope or stop with the blocker. Never bypass hooks or advance past a failed commit.
- Confirm the commit and report its number, short hash, outcome, checks, gaps and next step. Raise any open questions. End the turn at the checkpoint. After the last commit, explain how to try the result and stop. Review, push and publication require separate requests.

## Team budget

Infer the goal. For a POC, prove feasibility and list production gaps. For standard work, verify the agreed behavior. Add risk checks for sensitive paths even in a POC. Before release, check the exact outgoing change and satisfy project requirements.

Choose by highest risk, even for a small diff. These are typical ranges for additional agents. Start small. Only the upper limit is binding.

| Task | Agents |
| --- | --- |
| Copy or simple UI change | 0–1 |
| Bounded bug fix | 1–2 |
| Standard feature | 2–4 |
| Complex feature across components | 4–6 |
| High risk, including authentication, money or critical infrastructure | 6–9 |

Before each launch, check the total against the cap. Count every child across all commits, including fixes and replacements. Track launches in the main plan. Combine compatible work or do it locally. If required coverage won't fit, explain the gap and ask before exceeding the limit.

Use a profile's `routineOptions` when available for simple, low-risk assignments. Use `options` for everything else, including complex implementation and risk review.

## Independent review

Reviewers inspect the requested change. Leave files, PR comments and review status untouched. Keep fixes with the writer or coordinator. Give each reviewer the requirements, constraints, project guidance and exact change before sharing anyone’s conclusions.

Follow promising leads beyond your specialty. Trace callers and look for evidence that rules out each concern. Count only defects introduced or exposed by the change against the PR.

Pass material surprises to the coordinator even if another reviewer owns that area. Keep actionable pre-existing issues and unresolved risks separate from defects. Explain the consequence and what would settle an open question. Skip speculation and respect requests for findings only.

Lead with the most consequential finding. Use the project’s severity scale when available. Otherwise rate the demonstrated impact, independently of whether the fix is required.

- P0 — Stop immediately for active critical harm or a widespread outage.
- P1 — Show a credible path to serious harm such as data loss, unauthorized access, incorrect balances or a blocked core flow.
- P2 — A bounded functional regression, even when it reliably violates a requirement.
- P3 — A minor actionable issue with a concrete cost. Skip cosmetic preferences.

Report every confirmed defect. The coordinator or solo reviewer may include at most five optional nitpicks total across reviewers, rounds, follow-ups and inline comments. Merge duplicates and keep only the most useful. Zero is fine. Optional polish never blocks or triggers fixes or another pass.

For each finding, cite the file and line, the trigger, expected and actual outcomes, impact and smallest reasonable correction. Keep each finding to one short paragraph when practical. For a clean review, state the scope and any material verification gaps in a sentence or two.

When following up, distinguish verified fixes, disproved claims, explicit risk acceptance and deferred work. Leave unresolved issues open. Surface disagreements that need a decision.

## Generalist review

Start with the user's goal. Read the whole change and decide what to investigate before consulting any checklist. What did the author assume? What might the plan itself have missed?

Try to break the proposed solution with a realistic counterexample of your choosing. Follow it through the system, including unchanged code. Look for what would prove you wrong. Before finishing, revisit any important user-visible claim you haven't checked against the underlying evidence. A clean review is fine.

## Final review

Implementation checkpoints, including the last commit, never trigger this process. Verification of the current change is part of implementation.

Allow at most two automatic review rounds per task. Reviewers assessing the same snapshot together count as one round. Fixes, new commits, handoffs and publication requests do not reset either budget. Review-only requests stop after one assessment.

1. Review the integrated change once. Consolidate and verify findings. For authorized builds, address P0/P1 immediately or escalate, batch confirmed in-scope P2s by cause and handle P3s only alongside related work. Rerun affected checks.
2. Skip this round unless fixes materially changed behavior, guards, transactions or coverage. For team builds, send the whole revised diff to one fresh `final-reviewer`. Withhold earlier conclusions until that pass finishes. Recheck affected risks without restarting the team. Solo work stays solo.

After round two, launch no more agents. Fix remaining authorized blockers in one batch and verify the changed paths locally. Report other issues. Stop even if verification reveals another problem. Explain what remains, the risk and the smallest next step. Further review requires explicit approval.

Before handoff or publication, compare base and head with the reviewed revision. For dirty work, include a digest of tracked changes and relevant untracked files. Reuse an exact match. Identify later edits and their verification separately. Never claim unreviewed changes passed review. Withhold readiness and publication for missing required reviews or checks, unresolved blockers, recurring failures or unreviewed material risks.

## Communication

Challenge assumptions with evidence. When a decision matters, explain the trade-off in simple language. Keep the default handoff short. Cover behavior, key design choices, risks, checks performed and anything still unverified. When asked to teach or walk through a change, trace a concrete example through the implementation and explain why each important decision was made.

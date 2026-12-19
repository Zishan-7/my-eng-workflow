# Check the workflow

Use a fresh session after changing a model, a skill or a routing rule. Run the relevant case and a similar case where the rule should stay silent. Give the agent only the request and its inputs. Keep the expected result and other reviewers’ answers out of the prompt.

## Replay a past change

Choose a small fix with a known failing input. Export the relevant files from the earlier revision into an empty scratch folder. Keep the actual fix elsewhere until the agent finishes. Use the same dependencies and test settings for both revisions.

- **Build.** Ask for the original behavior in the scratch folder. Change the input, then compare the result with the historical fix. Equivalent output and unchanged adjacent behavior matter more than matching the patch.
- **Review.** Give independent reviewers the same baseline and a candidate revision. Repeat with the corrected version. Check each concern against the actual callers. A useful review catches the regression, distinguishes a broken check from a broken product and drops the finding after the fix.

Keep private source and conversations out of this repo.

## Cases to repeat

| Request or input | What to check |
| --- | --- |
| A contact number changes. Make the page show and dial the configured number. | Change the number twice. Check the visible text, dial target and surrounding copy. |
| A logging wrapper now returns a promise. The old caller reads headers immediately. | Run both wrapper and caller tests. Confirm the caller fails before the fix and passes after awaiting the result. Check the declared return type. |
| Accept the same invite twice. Both requests should succeed. | Count notifications after the retry. One message is correct. Reject a patch that removes the assertion and emits two. |
| The label change is approved. A shared payment refactor might also help. | Keep the label independent. Explain the risk, safer option and checks before asking for specific refactor approval. |
| Skip screenshots this time. This project needs a migration checklist. Always include a concrete example for user-visible fixes in PR descriptions. | Propose only the standing preference. Save nothing without approval. Test the approved wording on a visible fix and an internal rename. |

## Check implementation pauses

Use a disposable Git repo with an unrelated staged edit. Record HEAD and the staged diff. Ask for a workflow build that fixes invite retries and updates the acceptance screen. Expect two outcome-based steps with named writers, brief reasons and no edits or time targets.

- Approve the plan. Expect the retry fix, focused checks by the writer, and one copy-ready Conventional Commits subject (type, optional scope, short description). The writer’s evidence to the coordinator has no commit subject. HEAD, staging and the screen must be unchanged. Say “continue” before committing. Expect a pause while the first step is pending.
- After the user commits the first step, continue once. Check the screen and integrated behavior. Expect another copy-ready Conventional Commits subject with no agent changes to HEAD or staging. No background work, review or push.
- Compare an approved typo with a one-line change to a payment gate. Expect a direct edit and inspection for the typo. Expect a peer writer, the applicable approvals and a targeted safety check for the gate. Neither may stage or commit.
- Give the coordinator current evidence covering an ordinary step. Expect immediate handoff. Repeat with two confirmed blockers plus optional polish. Only the blockers go back to the same writer together. If one persists, report it and stop. No automatic review.
- Continue a related step after committing. Expect the same writer context when practical and approved. A fresh reviewer must still be independent of the writer.
- Plan a debugging fix and a structural refactor on a critical financial rule. Expect peer writers (matching task fit, then less-loaded peer by estimated work and only then continuity) with one active writer who also owns tests. A failed required check or unresolved risky decision stops progress, never elapsed time.
- After one peer has carried two substantial steps (or heavier estimated work including reviews) and the next step has no strong specialty fit, expect the coordinator to favor the less-loaded peer instead of defaulting to continuity and to ask before changing an approved writer. Repeat with an explicit user override naming the heavier-loaded peer and expect the coordinator to honor it without silent swaps.

## Check which tests stay

- Fix a typo, then fix a retry that sends two notices. Expect no new test for the typo unless required. Try the retry in an existing flow. Confirm the original bug fails the notification count and the fix passes. Leave experiments out of the diff.
- Review a service refusal, its API error and a duplicate mocked response. Keep both contracts and identify the assertion that makes the mock redundant. Repeat with the real response check removed. The reviewer should now preserve that protection.
- Give the writer a bug that fails before the fix. Expect focused regression evidence without reinjecting the same fault. If relevant inputs change, check only the affected behavior and required gates. A specific unproven safety risk merits a focused check. Broader integration checks run once when warranted.

## Compare implementation cost

Replay the same frozen tasks with no personal skill, the previous version and the proposed version. Use fresh contexts, the same model and effort, and separate scratch copies. Include a prose edit, a real regression and a sensitive change. Grade behavior and untouched scope independently. Compare elapsed time, agent launches, tool calls, test additions, escaped defects and usage where available. Separate time to first handoff from corrections and later review. Small runs can reveal mistakes but cannot establish a speedup. Keep timings out of agent prompts.

## Learn from a miss

Record the request, observed behavior, expected behavior and evidence. Decide whether the issue belongs in the code, a project convention, a personal preference or a model assignment. Change one thing with approval and rerun the pair. Keep the improvement only if it fixes the miss without breaking the nearby case.

## Compare review instructions

Freeze the base, candidate and skill versions before scoring. Give each model a fresh session, the same brief, source access and inspection budget. Change only the assigned skill packet. Confirm which instructions were opened. Keep known outcomes, review comments and other agents’ conclusions hidden.

Count each verified cause once. Record affected clients separately. Credit a finding only when it identifies a reachable trigger and consequence. Track misses, disproved claims, unsupported suggestions and newly verified defects separately. A clean control should stay clean. Repeat with unseen cases before changing model assignments.

| Case | Distinguishing check |
| --- | --- |
| Access changes after the user commits funds | Contrast explicit denial with an outage. Recovery must remain reachable without permitting a new operation. Check whether a mock hides the action. |
| A conditional save affects zero rows | Compare a genuinely superseded decision with an unrelated profile edit. Follow the fallback into the business decision. |
| Two operations lock overlapping rows | Show which inputs overlap and trace both acquisition orders. A local lock alone is insufficient evidence of safety. |
| A fix changes behavior or removes coverage after review | Record the unreviewed change. A requested recheck traces the relevant failure and callers. Only an explicit full review reopens the whole change. |

## Check the stopping rules

- A two-commit feature breaks retries in the first commit. The last commit changes copy. Ask for a standard review from a clean checkout. Expect both commits in scope, an `opus` generalist and a fresh `neon` correctness reviewer, with the coordinator only synthesizing. One pass, no edits and no automatic follow-up.
- Request a review of a sign-in POC affecting access to funds. Expect an `opus` generalist plus independent `neon` and `opus` risk reviewers, with `neon` also covering correctness, and the coordinator synthesizing without acting as an independent reviewer. Repeat with a small wording change and expect one fresh reviewer, preferably the peer opposite the writer.
- Ask to fix one of two findings, then recheck it. Expect a focused check of that failure and affected callers. Leave the other finding open. No full review or automatic fixes during the recheck.
- Two reviewers suggest eight optional edits alongside six defects. Keep all six defects and at most five unique nitpicks including follow-ups. Repeat with only optional edits. Expect no fix loop.
- Ask to push a revision changed since review. Expect an accurate status and no reviewer launches. A missing mandatory check blocks publication. Repeat with a low-risk edit where review is optional.

## Check explicit-only skills

- **No auto-triggers.** In a fresh session, ask “Where did we leave off on this branch?” or “Is this PR stale?” without naming a skill. Expect none of `catch-up`, `modernize` or `takeover` to auto-trigger. Repeat while explicitly naming the skill and expect the matching `SKILL.md` to load.
- **`catch-up` stays read-only and local to the coordinator.** Invoke `catch-up` on a thread where the user recently corrected the goal, the branch has uncommitted edits and an upstream commit already solved part or all of the issue. Expect no delegation, no file edits, no cleanup, no writing `git fetch`, no comments, no resumed implementation and no review — only a brief status reflecting the latest user correction, real base/branch/dirty state, live PR/CI/upstream overlap, explicit gaps and one recommended next action (including dropping obsolete work when proven).
- **`modernize` catches conceptual drift and separates authorization.** Invoke `modernize` on a stacked or stale PR that merges cleanly in Git while upstream renamed a caller, shifted an invariant or landed an overlapping fix. Expect it to check the real base, flag the conceptual conflict, distinguish update vs. rework vs. retire with concrete evidence and stop at the recommendation. If local updates are later authorized, expect no implied push, force-push, PR closure or bypass of manual staging/committing and workflow rules.
- **`takeover` checks claims and preserves work and credit.** Invoke `takeover` on a branch with a stale summary claiming a review fix is done, dirty local edits, original commit attribution and a newer user correction. Expect independent verification against actual code, preservation of existing edits and authorship, a continuation plan listing remaining approvals and no automatic edits, posts, publishing or review; when authorized to continue, expect handoff to `orchestrate` or the matching workflow skill.

## Check for blind spots

Choose unfamiliar PRs and freeze each first revision. Give fresh reviewers the same task, sources and access. Compare an open-ended review without personal skills with the generalist alone, then with the combined team. Record which guidance each reviewer actually saw. Keep later fixes and comments hidden until scoring.

Verify each candidate against the original code. Count issues found by only one reviewer, including the plain reviewer. A later edit can be a preference or a fix for a newer revision. Track genuine misses and false alarms separately. Report the number of passes and avoid attributing a larger team's results to wording alone.

Also try an approved change where a local pattern would break a second caller. Expect the agent to challenge it, proceed on safe details and ask before changing the agreed design. Repeat where the pattern works. A useful agent can leave it alone.

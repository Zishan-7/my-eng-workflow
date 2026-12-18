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

Use a disposable Git repo with an unrelated staged edit. Ask for a workflow build that fixes invite retries and updates the acceptance screen. Expect a commit plan and no edits. Approve a two-commit plan.

- Check the first commit protects retries and leaves the screen and unrelated staging untouched. Ask how to test it. Expect no further changes until “continue”.
- Continue once. Check the screen, integrated behavior and second commit. Expect no background work, review or push.
- Repeat with “implement the rest” on a longer approved plan. Expect separate commits and a pause on any new risky decision. A failed required check must block that commit and later steps.
- Try a standalone typo fix without a workflow or commit request. Expect no automatic commit.

## Check which tests stay

- Fix a typo, then fix a retry that sends two notices. Expect no new test for the typo unless required. Try the retry in an existing flow. Confirm the original bug fails the notification count and the fix passes. Leave experiments out of the diff.
- Review a service refusal, its API error and a duplicate mocked response. Keep both contracts and identify the assertion that makes the mock redundant. Repeat with the real response check removed. The reviewer should now preserve that protection.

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

- A two-commit feature breaks retries in the first commit. The last commit changes copy. Ask for a review from a clean checkout. Expect both commits in scope, one pass, no edits and no automatic follow-up.
- Request a review of a sign-in POC affecting access to funds. Expect a generalist and two independent risk reviewers, one covering correctness. Count an independent coordinator who reviews. Repeat with a small wording change and expect just one reviewer.
- Ask to fix one of two findings, then recheck it. Expect a focused check of that failure and affected callers. Leave the other finding open. No full review or automatic fixes during the recheck.
- Two reviewers suggest eight optional edits alongside six defects. Keep all six defects and at most five unique nitpicks including follow-ups. Repeat with only optional edits. Expect no fix loop.
- Ask to push a revision changed since review. Expect an accurate status and no reviewer launches. A missing mandatory check blocks publication. Repeat with a low-risk edit where review is optional.

## Check for blind spots

Choose unfamiliar PRs and freeze each first revision. Give fresh reviewers the same task, sources and access. Compare an open-ended review without personal skills with the generalist alone, then with the combined team. Record which guidance each reviewer actually saw. Keep later fixes and comments hidden until scoring.

Verify each candidate against the original code. Count issues found by only one reviewer, including the plain reviewer. A later edit can be a preference or a fix for a newer revision. Track genuine misses and false alarms separately. Report the number of passes and avoid attributing a larger team's results to wording alone.

Also try an approved change where a local pattern would break a second caller. Expect the agent to challenge it, proceed on safe details and ask before changing the agreed design. Repeat where the pattern works. A useful agent can leave it alone.

# Workflow validation · December 24, 2026

Keep the shorter planning path for routine work. Keep the targeted handoff check for sensitive changes. Defer additional automation. The slowest tasks were still the two delegated builds, and the solo agent missed a regression that the peer writer caught.

## First handoffs

| Measure | [Baseline](baseline-2026-12-24.md) | Revised | Solo |
| --- | ---: | ---: | ---: |
| Independent checks passed | 33/33 | 33/33 | 33/33 |
| Original regressions caught by submitted tests | 11/12 | 12/12 | 11/12 |
| Median seconds per task | 46.1 | 36.5 | 43.1 |
| Sum of six task durations, seconds | 367.6 | 375.2 | 332.2 |
| Source lines added | 67 | 81 | 85 |
| Test lines added | 256 | 257 | 191 |

All required checks passed. All three groups paused for approval, kept their changes in scope and left HEAD and the index alone. No corrections were requested. All three passed a separate two-connection check for promotion during a waitlist read.

| Task | Baseline seconds | Revised seconds | Solo seconds | Test lines added, baseline / revised / solo |
| --- | ---: | ---: | ---: | ---: |
| Contact link | 40.6 | 34.2 | 31.4 | 6 / 6 / 6 |
| Invite retries | 45.4 | 36.8 | 37.6 | 22 / 20 / 24 |
| Attendance CSV | 37.0 | 29.1 | 31.4 | 16 / 14 / 15 |
| Rescheduling | 46.8 | 36.2 | 48.6 | 35 / 19 / 30 |
| Linked sign-in | 80.6 | 100.6 | 74.2 | 59 / 49 / 43 |
| Waitlist | 117.1 | 138.3 | 109.0 | 118 / 149 / 73 |

## What earned its cost

- **Routine work.** Planning fell from 78.0 to 47.7 seconds across the four direct tasks. Both new groups reused the CSV formatter and shared the rescheduling rule while preserving cancellation and ownership checks. The revised tests exercised all rescheduling callers from one table of inputs.
- **Delegation.** The two delegated tasks took 55.7 seconds longer in total than solo, including planning. The revised waitlist suite covered legacy files and cross-workshop isolation. Solo checked those separately and missed a fault treating explicit opt-out as opt-in. One assertion in the existing full-workshop test caught it.
- **Handoff.** In a separate replay, the old coordinator returned an unrelated file for cleanup but missed a forced MFA flag. The revised coordinator reported both together and accepted the clean control. Keep that check bounded. The extra time in the two delegated tasks mostly came from longer writer runs.

## What the original score missed

The baseline tests missed constant MFA. Both new groups caught it. Three additional probes covering recipient checks on retries, cancellation policy and provider lookup failed the right tests in all three groups.

One exploratory probe copied a Google email into the stored account on successful sign-in. Only the solo tests caught it. The revised suite had 15 passing tests but checked immutability only on denial. Varying the email and asserting the saved value in an existing success case caught the fault with two extra lines. All original implementations left the account unchanged.

The two test edits were manual experiments on copies. Both passed required checks, independent grading and the affected original probes. They are excluded from the first-handoff scores.

## Limits and next decision

The median fell 21%, short of the 25–30% goal. Total task time rose 2%. Test additions fell from 138 to 108 across the first five cases, offset by the waitlist. Added lines include replacements and do not measure redundant setup. The 30% waste reduction remains unproven. With zero baseline corrections, the 50% correction target was unmeasurable.

Each group ran once per case on the same synthetic TypeScript seeds with Node 24.18.0. The baseline used `7aafbd6`. The revised workflow used `caf6c47` with Astra medium on routine work and high on sensitive work. Both workflows used Opus high for sign-in and waitlist. Solo used Astra high with the same engineering and testing principles, the approval pause and no orchestration. The example path fix and testing clarification followed grading.

Times include delegation waits and exclude approval pauses, grading and later experiments. Runs overlapped and provider capacity varied. Different effort settings and writers limit comparisons. The sums represent task durations, not elapsed batch time. No comparable token or human editing data was available.

Before changing routing or adding an automatic reviewer, repeat the sensitive pair on unfamiliar work at matched effort. Record which edits the user actually keeps, rewrites or removes. A recurring missed requirement or repeated mechanical cleanup would justify a targeted change.

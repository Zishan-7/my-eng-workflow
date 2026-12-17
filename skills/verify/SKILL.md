---
name: verify
description: Check whether a change works and report gaps.
---

Name the regression that matters. Run the narrowest safe check that would catch it, plus required project checks.

For a flow, exercise the entry point and inspect the final state. Check side effects that must happen or must be prevented. Flag any critical behavior hidden by mocks.

Report what passed, what failed and what remains unverified. Leave fixes for a separate request unless already authorized.

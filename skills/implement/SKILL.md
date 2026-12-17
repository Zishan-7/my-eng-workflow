---
name: implement
description: Build a scoped change using existing project patterns.
---

Trace a similar flow. Check affected callers and reuse what fits.

Get approval before substantial features, architecture changes or high-risk decisions. Explain risks and alternatives before refactoring money paths or large services. Get explicit approval for the refactor.

For bugs and complex rules, write a failing test first. Extend existing scenarios. Skip tests that duplicate coverage.

Name each meaningful part of a compound condition locally. Extract a shared rule when multiple callers need it. Verify the outcome and side effects.

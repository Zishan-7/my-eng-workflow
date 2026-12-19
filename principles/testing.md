# Testing

Keep project-required coverage. Before adding a test, ask what realistic regression would otherwise slip through. Search existing tests first. If a scenario already sets up the same flow, try adding the missing action, assertion or data row there. Split cases when combining them would obscure a failure.

## Choosing coverage

- **Bugs.** Reproduce the failure. Use a focused check that fails for the original reason and passes after the fix.
- **Complex rules.** Start with a distinguishing input and expected outcome. Use focused unit cases for calculations, rounding and boundaries.
- **Multi-step flows.** Exercise the real entry point. Check the final state, required or forbidden side effects and actions that must stay available. Cover retries, concurrency or partial failure when they change the outcome.
- **Simple changes.** Existing checks or direct inspection may suffice. Skip trivial assertions already covered by a caller.

Choose the smallest test that observes the outcome. Keep separate layers for distinct contracts or project requirements. A service refusing a write and an API returning the right error protect different behavior.

If setup dominates, look for an existing fixture or a simpler entry point. Substitute external dependencies at the boundary. Keep the action under test real. A screen title cannot prove a user can cancel.

## Evidence

The writer runs project-required checks and the smallest additional check needed to demonstrate the outcome. Inspect prose directly. For code, focus tests, lint and typechecks on affected behavior when relevant. For money, access or data integrity, check the specific harmful outcome the change must prevent. Use a safe environment.

Reuse results until relevant inputs change. Run broader checks once at final integration when warranted, or earlier if risk or project rules require them. A test that failed for the intended reason before the fix already demonstrates sensitivity. Only inject faults if a specific critical risk remains unproven and no simpler check answers it.

Report what was checked and material limits. A mocked stale read can test rejection but cannot establish database locking behavior.

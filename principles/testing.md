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

Use a safe test environment. Explore freely with temporary checks outside the deliverable. Apply the same coverage criteria before keeping any of them.

For important changes, show that the retained test catches a plausible fault. A pre-fix failure of the same assertion counts. Otherwise, when safe, reproduce the fault in a disposable copy and check that the intended assertion fails. Rerun on the final code. Leave the working files untouched during the experiment.

Report results and gaps, including failures you could not reproduce. A simulated stale read cannot establish database locking behavior.

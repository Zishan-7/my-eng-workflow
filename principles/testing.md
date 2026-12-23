# Testing

Keep project-required coverage. Before adding a test, name the realistic mistake it would catch. Search existing tests first. Try adding the missing action, assertion or input to the [closest flow](../examples/decisions.md#fold-a-test-into-an-existing-flow). Keep exploratory checks temporary. Split scenarios when they protect different outcomes or combining them would obscure a failure.

## Choosing coverage

- **Bugs.** Reproduce the failure. Use a focused check that fails for the original reason and passes after the fix.
- **Values carried through a flow.** Could a constant, default or wrong field pass? [Vary an existing successful input](../examples/decisions.md#catch-a-hardcoded-default) so the expected result distinguishes the two. A rejected request cannot prove what a successful response contains.
- **Complex rules.** Start with a distinguishing input and expected outcome. Use focused unit cases for calculations, rounding and boundaries.
- **Multi-step flows.** Exercise the real entry point. Check the final state, required or forbidden side effects and actions that must stay available. Cover retries, concurrency or partial failure when they change the outcome.
- **Simple changes.** Existing checks or direct inspection may suffice. Skip trivial assertions already covered by a caller.

Choose the smallest test that observes the outcome. Keep separate layers for distinct contracts or project requirements. A service refusing a write and an API returning the right error protect different behavior.

Reuse the nearest fixture. When several cases repeat the same steps, share the setup or use named rows with explicit expected outcomes. Keep the action and failure easy to locate. Avoid rebuilding the production rule in a test helper. Substitute external dependencies at the boundary. A screen title cannot prove a user can cancel.

Keep an intermediate assertion when the final result could hide a failure, such as a duplicate notification after a successful retry. Before removing a test, identify the remaining check that would fail for the same reason.

## Evidence

The writer runs project-required checks and the smallest additional check needed to demonstrate the outcome. Inspect prose directly. For code, focus tests, lint and typechecks on affected behavior when relevant. For money, access or data integrity, check the specific harmful outcome the change must prevent. Use a safe environment.

Reuse results until relevant inputs change. Run broader checks once at final integration when warranted, or earlier if risk or project rules require them. A test that failed for the intended reason before the fix already demonstrates sensitivity. Only inject faults if a specific critical risk remains unproven and no simpler check answers it.

Report what was checked and material limits. A mocked stale read can test rejection but cannot establish database locking behavior.

# Testing

Verify the requested behavior. Keep project-required coverage. Before writing tests, choose the smallest way to catch each realistic regression.

- **Existing coverage.** Reuse a passing check. If it almost catches the mistake, vary an input or add an assertion to the [closest flow](../examples/decisions.md#fold-a-test-into-an-existing-flow).
- **Lasting coverage.** Keep a distinguishing case for each independent rule that could regress. Split scenarios when setup differs materially or combining them would hide the cause of failure.
- **Exploration.** Keep diagnostic experiments and broad input sweeps temporary. A one-off check cannot replace lasting protection for safety, side effects or required compatibility.

## Choosing coverage

- **Bugs.** Reproduce the failure. Use a focused check that fails for the original reason and passes after the fix.
- **Values carried through a flow.** Could a constant or wrong field pass on the changed path? [Vary the value on that path](../examples/decisions.md#catch-a-hardcoded-default) with other inputs fixed. If a request must leave a stored field alone, give it a different value and check the stored field after success.
- **Decisions.** Vary one condition at a time so it alone decides the result. For adjacent policies, keep their [different cutoffs](../examples/decisions.md#the-same-value-for-different-reasons) visible. A few named inputs can cover the boundaries without every combination.
- **Multi-step flows.** Exercise the real entry point. Check the final state, required or forbidden side effects and actions that must stay available. Cover retries, concurrency or partial failure when they change the outcome.
- **Simple changes.** Existing checks or direct inspection may suffice. Skip trivial assertions already covered by a caller.

Choose the smallest test that observes the outcome. Keep separate layers for distinct contracts or project requirements. A service refusing a write and an API returning the right error protect different behavior.

Reuse the nearest fixture. For a [shared rule](../examples/decisions.md#test-a-shared-rule), cover its boundaries once and check what each caller adds. Keep setup small enough to see the action and failure. Avoid rebuilding the production rule in a helper. Substitute external dependencies at the boundary.

Keep an intermediate assertion when the final result could hide a failure, such as a duplicate notification after a successful retry. Before removing a test, identify the remaining check that would fail for the same reason.

## Evidence

The writer runs project-required checks and the smallest additional check needed to demonstrate the outcome. Inspect prose directly. For code, focus tests, lint and typechecks on affected behavior when relevant. For money, access or data integrity, check the specific harmful outcome the change must prevent. Use a safe environment.

Reuse results until relevant inputs change. Run broader checks once at final integration when warranted, or earlier if risk or project rules require them. A test that failed for the intended reason before the fix already demonstrates sensitivity. Only inject faults if a specific critical risk remains unproven and no simpler check answers it.

Report what was checked and material limits. A mocked stale read can test rejection but cannot establish database locking behavior.

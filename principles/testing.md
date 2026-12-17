# Testing

Before adding a test, name the realistic regression it would catch and check whether existing coverage would already catch it. Extend an existing scenario when possible.

## Choosing coverage

- **Bugs.** Reproduce the failure first. Prefer a focused regression test that fails for the original reason and passes after the fix. If reproduction is impractical, explain the limitation and the evidence used instead.
- **Complex business behavior.** Start with concrete inputs and expected outcomes. Write the distinguishing tests before implementation. Use focused unit cases for calculations, rounding and boundaries.
- **Multi-step flows.** Exercise the real entry point through the affected layers where practical. Check the final state and any side effect that must happen or must be prevented. Cover retries, concurrency or partial failure when they can change the outcome.
- **Simple changes.** Existing checks or direct visual verification may be enough. Avoid adding tests for a property assignment, a pass-through wrapper or each branch of a trivial predicate already exercised by its caller.

Choose the narrowest test that exercises the actual risk. Add coverage at another layer when it protects a distinct contract or the project requires it. A service rejecting an operation and a route mapping that rejection correctly are separate contracts.

## Evidence

Use a safe test environment. Keep the behavior under test real where possible and substitute external dependencies at the boundary. A mocked database response can demonstrate how a service handles stale data. It cannot establish that the database actually serializes concurrent writes.

Report what ran, what passed or failed, and what remains unverified. Distinguish simulated scenarios from checks against a running system.

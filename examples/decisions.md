# Worked examples

These examples illustrate personal preferences. Product rules here are hypothetical.

## One decision in one place

A compact expression makes the reader decode several conditions at once.

```ts
const canRepay = loan.status === 'ACTIVE' && loan.outstandingPrincipal > 0 && loan.pendingPaymentId === null
```

For a single use, name the conditions so the decision reads in domain terms.

```ts
const isActive = loan.status === 'ACTIVE'
const hasBalance = loan.outstandingPrincipal > 0
const hasPendingPayment = loan.pendingPaymentId !== null

const canRepay = isActive && hasBalance && !hasPendingPayment
```

## The same decision in several places

When a quote and a submission both need that exact rule, extract the decision once. Keep the named conditions inside it. Both callers can then use

```ts
const canRepay = isEligibleForRepayment(loan)
```

If submission also requires fresh authorization, keep that check at submission. Avoid a growing list of flags on the shared predicate.

## Reuse the operation

A receipt already formats amounts with the account currency and locale. A new history row needs the same display. Instead of copying the formatter's rounding rules into a new component, pass the row's amount to the existing formatter.

```ts
// Before
const label = '$' + (entry.cents / 100).toFixed(2)

// After
const label = formatMoney(entry.cents, account.currency, locale)
```

An export that promises raw cents should still write the integer. Formatting it would change the file contract.

## The same value for different reasons

Suppose two policies both use seven days. One controls withdrawals and the other controls credit availability. Ask whether changing withdrawals to five days should also release credit sooner. If each policy has its own owner, give each its own named value.

## A test worth keeping

While a price request is in flight, a borrower increases the amount of a saved draft. Complete the request with the old price. Verify that funding rejects the stale operation, leaves the newer draft intact and moves no collateral. An isolated test that checks whether an error object stores its message would miss this failure.

## Fold a test into an existing flow

A retry sends a second invite notice. The existing test already accepts an invite and checks for one notice. Retry in that test, then check that the retry succeeds and the notice count stays at one. Keep the expired-invite case separate because it checks whether the API refuses an invalid invite.

## Catch a hardcoded default

Two existing profile tests check that the API returns a saved preference. Both use the default. A handler that always returns `true` would pass. Keep the first case and change the input and expectation in the second.

```ts
// Before
await savePreferences({ weeklyDigest: true })
assert.equal((await getProfile()).weeklyDigest, true)

// After
await savePreferences({ weeklyDigest: false })
assert.equal((await getProfile()).weeklyDigest, false)
```

Keep the real save and read. A mocked profile returning the expected value would hide a handler that ignored the preference.

## A writer handoff

> Changed `invites/accept.ts` to skip the notice when the invite is already accepted. Extended `accept.test.ts` with a retry and a count of one, which failed with two before the fix. On this diff, `pnpm test invites` passed (14 tests), and lint and typecheck passed. Not covered: two accepts racing across processes.

For a serial retry fix the coordinator can hand this back immediately. If concurrent delivery is part of the requirement, the evidence leaves that question open.

## When to ask before editing

> The payment service handles both new and retried requests. Moving the balance update into a shared helper would affect both paths. A retry could apply the payment twice. I can keep the fix local and leave retries unchanged, or refactor both paths and test duplicate delivery and rollback. I recommend the local fix for this task. Do you want to include the broader refactor?

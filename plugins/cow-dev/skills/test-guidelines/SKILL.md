---
name: test-guidelines
description: Guidelines for writing tests. Use whenever writing or modifying tests.
---

# Test guidelines

Follow these when writing or modifying tests. Also follow any test conventions in the repo's `docs/`; where they conflict, `docs/` wins. Apply to new or modified tests only; don't convert existing ones.

## Structure: arrange, act, assert

- Mark sections with comments at the start of each block: `Arrange`, `Act`, `Assert` (in the language's comment syntax).
- Every test has an **Act** and an **Assert**. **Arrange** is optional (e.g. a simple function call needs no setup).
- At most **one** Arrange per test.
- Higher-level tests may chain Act/Assert pairs (`Act, Assert, Act, Assert`), repeating the markers. This is uncommon.
- Never condense sections: no combined markers, and no acting inside an assertion. Act stores its outcome; Assert checks it.
- Expected errors: Act captures the outcome (e.g. the error) and Assert checks it. Only if the language/framework can't capture it may Act and Assert merge.

## A test DSL

- Tests read as behavior. Arrange and Assert always go through helper functions whose names read as behavior; the mechanics stay hidden in the helpers.
- Act is usually a single call to the system under test; use an act helper only if it isn't.
- Helpers live next to the tests that use them. Move them to a shared test-support module once related test files need them.

```ts
test('withdrawing more than the balance is rejected', () => {
  // Arrange
  const account = givenAccountWithBalance(100);

  // Act
  const result = account.withdraw(150);

  // Assert
  expectRejectedForInsufficientFunds(result);
  expectBalance(account, 100);
});
```

## What to test

- Test **behavior from the client's perspective**: the client is whoever calls the system under test (a user, or another module).
- Test only the **public API** of the system under test (file, class, module, etc.). Never expose internals for tests.
- Test primarily through **inbound adapters** (the interface real clients call), with real core and fakes for the outbound ports it needs. Test core directly only for complex, pure logic that adapter-level tests would obscure. A "unit" is a unit of behavior, not of code. See the `architecture` skill.
- Assert on both **signals and state** wherever both exist, on success and failure. E.g. if a UI shows an error notification, also check the relevant state didn't change.

## Fakes, not mocks

- Tests are fast, in-process, and deterministic: no reliance on timing or nondeterminism.
- Fake only **out-of-process or nondeterministic** dependencies: filesystem, network, database, clock, randomness, environment. Core reaches these only through **outbound ports**; tests inject a **functional fake** adapter for each port.
- Never fake our own code. No mocking libraries/features, no spies on our own code. A fake may record what it received (e.g. an outbox) as queryable state.
- One fake per outbound port, next to its real adapter, used by every test that needs it. Kept faithful: fake and real adapter pass the **same contract tests**.

## Test scopes

- **Default**: fast, in-process tests. The vast majority.
- **Contract**: run against real outbound adapters and their fakes. Separate scope, run deliberately, since real systems may not tolerate frequent use.
- **End-to-end smoke**: a handful, at most.

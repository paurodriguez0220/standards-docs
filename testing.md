## Purpose

Testing philosophy and standards that apply across projects regardless of language or framework.

---

## Every Project Must Have Tests

No exceptions. A project without a test project has no regression safety net. Shipping code without tests means every future change is a gamble.

- Create a test project alongside the main project from the start — adding tests later is harder and rarely happens.
- At minimum, cover the happy path and at least one error path for every public-facing behaviour.

---

## Philosophy

- Tests are first-class code. They deserve the same care as production code.
- A test that never fails is not a test — it's a false guarantee.
- Test behaviour, not implementation. Tests should survive refactors.
- Aim for fast feedback. Slow tests don't get run.
- Coverage is a floor, not a goal. 80% with meaningful assertions beats 100% with shallow ones.

---

## Test Types

| Type | What it tests | Speed | When to use |
| --- | --- | --- | --- |
| Unit | A single function or class in isolation | Fast | Business logic, calculations, transformations |
| Integration | Multiple components working together | Medium | DB queries, external service calls, API endpoints |
| E2E | Full flows from the user's perspective | Slow | Critical user journeys against a live environment — see [Playwright](playwright.md) |

Write more unit tests than integration tests. Write more integration tests than E2E tests.

---

## Structure — Arrange, Act, Assert

Every test follows three phases, with a blank line separating each:

```ts
it('returns discounted price when coupon is valid', () => {
  // Arrange
  const cart = new Cart([{ price: 100 }]);
  const coupon = new Coupon('SAVE10', 0.1);

  // Act
  const total = cart.applyDiscount(coupon);

  // Assert
  expect(total).toBe(90);
});
```

One assertion per test where possible. Multiple assertions are fine if they all verify the same behaviour — not if they're testing different scenarios.

---

## Naming

Test names describe: **what** is being tested, **under what condition**, and **what the expected outcome is**.

```
// Good
calculateTotal_whenDiscountApplied_returnsReducedPrice
getUser_whenUserNotFound_throws404

// Bad
test1
testCalculate
itWorks
```

---

## What to Test

- Happy path — the expected use case
- Edge cases — empty input, nulls, zero, boundaries
- Error paths — what happens when things go wrong
- Regression cases — add a test every time a bug is fixed

## What Not to Test

- Framework or library code you didn't write
- Trivial getters/setters with no logic
- Private implementation details — test through the public interface
- Configuration values

---

## Test Doubles

Prefer real dependencies over mocks where practical. Mocks that don't reflect real behaviour give false confidence.

| Double | Use when |
| --- | --- |
| **Fake** (lightweight real impl) | In-memory DB, in-process queue — fast and realistic |
| **Stub** | Controlling indirect inputs (e.g. fixed return values from a date service) |
| **Mock** | Verifying interactions — use sparingly, only when the call itself is the behaviour under test |

Rules:
- Never mock what you don't own. Wrap third-party dependencies and mock the wrapper.
- If a mock setup is longer than the test itself, the test is testing the wrong thing.
- Integration tests should hit real infrastructure where feasible (real DB, real queue) — mocked infra has hidden divergence.

---

## Wire-Contract Pinning

Every mutation to an API client (a new endpoint call, a changed method, a renamed route) needs a test that asserts the **exact URL path and HTTP method** against a mocked transport — not just that "the client function resolves" or "the page renders the right data."

```ts
it('updateOrder_sends_PATCH_to_orders_id', async () => {
  // Arrange
  const transport = mockTransport();

  // Act
  await orderClient.updateOrder('123', { status: 'shipped' });

  // Assert
  expect(transport.lastRequest).toMatchObject({ method: 'PATCH', url: '/api/orders/123' });
});
```

Tests that mock the API-client *module* (e.g. `vi.mock('./order-client')`) and only assert on the data returned to the component cannot catch a wrong URL or wrong verb inside that client — the mock always returns whatever the test told it to, regardless of what the real client would have sent. A page test suite can be green at 100% while the client silently calls the wrong endpoint.

This isn't theoretical: two wrong-URL/wrong-verb bugs shipped behind 158 green tests on a real project and were only caught by a live end-to-end run against the real backend.

Rules:
- Any test touching an API client mocks the transport (fetch/HTTP layer), not the client module itself, so the client's own request-building logic runs and is verified.
- Assert method and full path, not just "was called."
- Keep at least one E2E test per critical flow that hits a real (or realistic staging) backend — mocked-everywhere test suites cannot catch contract drift.

---

## Verify the Effect, Not the Report

A tool reporting success is not evidence of success when the tool and the runtime read different sources.

[Wire-Contract Pinning](#wire-contract-pinning) is this problem inside a test suite. The same failure happens in operations, and it is harder to spot there because nothing is red:

| Reported | Reality |
| --- | --- |
| `docker compose ps` says `healthy` | Healthcheck runs *inside* the container's own namespace. Service was unreachable from the host and the LAN. |
| `hass --script check_config` prints `use_x_forwarded_for: True [source configuration.yaml:45]` | Config had migrated to a storage backend. The running server ignored the file. Four fixes were applied against that output. |
| Config check reports `valid` | A package with an invalid filename never loaded. Demoted to a warning nobody reads. |
| `Compress-Archive` exits 0 | Databases were locked by running containers, so it skipped them. 60 MB of data produced a 42 KB archive. |

Each looked like a passing check. Each was measuring the wrong thing.

Rules:

- **Assert the effect, not the acknowledgement.** "The API returned 200" is not "the record was written". "The backup command exited 0" is not "the data is in the archive".
- **Verify from the position that matters.** A healthcheck inside a container answers "is the process alive", not "can anything reach it". Check from where the real consumer sits.
- **Make the verification fail loudly.** A warning that does not stop anything is not a safeguard, it is a note excusing the bug. If a backup cannot be verified, delete it and throw -- keeping it is worse than having none, because it tells you that you are covered.
- **When something is confirmed correct but behaves as though it is not, stop re-applying it.** Go and find out what the running process actually reads. Re-applying a setting that a tool already confirmed is how hours disappear.
- **Prove recovery, not just capture.** An untested backup is a guess. Restore it somewhere disposable and start the application against it.

The cost of getting this wrong is not a bug; it is confidence in something that is not true, which is what stops you looking.

---

## Test Data

- Tests own their data. Don't rely on pre-seeded data that can change.
- Each test sets up what it needs and tears it down after.
- Use builders or factories for complex objects — avoid large literal object construction inline.
- Never use production data in tests.

---

## CI Requirements

- All tests must pass before a PR can merge. No exceptions.
- Tests must be deterministic — flaky tests are fixed or deleted immediately.
- Unit tests must run in under 30 seconds total. Slow unit tests are a design smell.
- Integration and E2E tests run in CI on every PR but may run in a separate stage.

---

## Related

- [Code Style & Conventions](code-style.md)
- [API Design](api-design.md)
- [Web Components & Storybook](web-components.md)

---
*Maintained by paurodriguez0220 · Last updated: 2026-08-28*
*Standards: https://github.com/paurodriguez0220/standards-docs*

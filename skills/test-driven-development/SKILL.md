---
name: test-driven-development
description: "Builds features and fixes bugs test-first using short red-green-refactor cycles. Use when adding new behavior, fixing a reproducible bug, or when the user asks for TDD, meaningful tests or edge case coverage. For untested existing code, start with legacy-code."
---

# Test-Driven Development

Let one small failing test at a time drive the code. Inspired by the principles in Kent Beck's "Test-Driven Development: By Example".

## Instructions

- If asked only to review tests, report the gaps and edit nothing.
- Write no production code without a failing test that asks for it.
- Run the tests at every step and read the output. Never claim a result you haven't seen.
- Use the project's existing test framework, folders and naming.
- Keep each cycle small. If you have been failing for more than a few edits, undo and take a smaller step.
- Test behavior through the public interface, not the private details.

## Workflow

1. **List the behaviors.** Write a short list: the normal case, boundaries, invalid input and failures. This is your to-do list. Add to it as you learn.
2. **Pick the next one.** Choose the simplest behavior that teaches you something.
3. **Red.** Write one test. Run it. Confirm it fails because the behavior is missing, not because of a typo or import error. If it passes straight away, the behavior already exists: break the code briefly to prove the test can fail, then keep it.
4. **Green.** Write the least code that passes. A hard-coded value is fine for a moment if the next test will force it out.
5. **Run everything.** Make sure nothing else broke.
6. **Refactor.** With all tests passing, remove duplication and improve names in both code and tests. Add no behavior.
7. **Repeat** until the list is empty.
8. **Challenge the tests.** Break an important line on purpose and check that a test fails. Then restore it.

For a bug, first write a test that reproduces it and watch it fail. Then fix it. The test stays.

## Decision rules

- **Solution is obvious:** write it directly after the failing test.
- **Solution is unclear:** hard-code the answer, then add a second example that forces the general rule.
- **Don't know the API yet:** explore with throwaway code, delete it, then start test-first.
- **Test is hard to write:** treat that as a design warning. Pass in dependencies or separate logic from input and output.
- **Mock or real object:** use real objects for your own fast logic. Use a fake for networks, clocks, randomness and payments.
- **Unit or integration:** test rules with unit tests. Test queries, routes and wiring with a few integration tests.
- **"Only once" or "never two" rules:** also test two attempts at the same time, or say clearly that this is untested.
- **When to skip TDD:** throwaway experiments, pure styling, generated code and simple configuration.

Edge cases to consider: empty, one, many, zero, negative, the exact limit and one past it, duplicates, missing values, Unicode, time zones, rounding, repeated calls and failures halfway through.

A useful test name says the situation and the result: `test_expired_coupon_is_rejected`, not `test_coupon_2`.

## Example

Task: orders of $50 or more ship free. Otherwise shipping costs $5. Amounts are in cents.

Behavior list:

- An order below the limit pays shipping
- An order exactly at the limit ships free
- A negative total is rejected

**Cycle 1, red.** This fails with `NameError`, because the function doesn't exist:

```text
def test_order_below_limit_pays_shipping():
    assert shipping_cents(4_999) == 500
```

**Cycle 1, green.** The least code that passes:

```python
def shipping_cents(order_total_cents):
    return 500


def test_order_below_limit_pays_shipping():
    assert shipping_cents(4_999) == 500


test_order_below_limit_pays_shipping()
```

**Cycle 2, red.** Add the exact limit. It fails, returning 500 instead of 0:

```text
def test_order_at_limit_ships_free():
    assert shipping_cents(5_000) == 0
```

**Cycle 2, green, then refactor.** Add the condition, then name the numbers. **Cycle 3** repeats this for the negative total:

```python
FREE_SHIPPING_MINIMUM_CENTS = 5_000
STANDARD_SHIPPING_CENTS = 500


def shipping_cents(order_total_cents):
    if order_total_cents < 0:
        raise ValueError("Order total can't be negative")
    if order_total_cents >= FREE_SHIPPING_MINIMUM_CENTS:
        return 0
    return STANDARD_SHIPPING_CENTS


def test_order_below_limit_pays_shipping():
    assert shipping_cents(4_999) == 500


def test_order_at_limit_ships_free():
    assert shipping_cents(5_000) == 0


def test_negative_total_is_rejected():
    try:
        shipping_cents(-1)
    except ValueError:
        return
    raise AssertionError("Expected ValueError")
```

Testing both 4,999 and 5,000 matters. If someone changes `>=` to `>`, a test fails. With only 1,000 and 9,000, nothing would notice.

### Weak and strong tests

Weak, because it checks how the work was done:

```text
mock_repository.save.assert_called_once()
```

Strong, because it checks the result a user cares about:

```text
register("ana@example.com")
assert find_user("ana@example.com") is not None
```

## Common mistakes

- Writing the code first, then tests that repeat whatever it does.
- Skipping the red step, so nobody knows whether the test can fail.
- Writing ten tests at once and losing the short feedback loop.
- Mocking so much that the test passes while the feature is broken.
- Changing the assertion to get a pass.
- Skipping the refactor step because the tests are already passing.
- Chasing a coverage number with tests that assert nothing useful.
- Tests that depend on order, the real clock or the network.

## Verification checklist

- [ ] Every new behavior had a test that failed first for the right reason, or was shown to fail when the code was broken.
- [ ] Boundaries, invalid input and failures are covered, not only the normal case.
- [ ] The full test suite passes and you have seen the output.
- [ ] Breaking an important line makes a test fail.
- [ ] Tests are fast, independent and give the same result every time.
- [ ] Test names describe behavior.
- [ ] No test was weakened, skipped or deleted to get a pass.

## Output

Report the behavior list with each item's status, the failure seen at each red step, the final test results, and any behavior you left untested with the reason.

## Example invocation

`/test-driven-development add coupon codes that expire and can only be used once per customer`

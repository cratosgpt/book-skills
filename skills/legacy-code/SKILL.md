---
name: legacy-code
description: "Changes untested or poorly understood code safely using characterization tests, seams and small isolated edits. Use when modifying an old, fragile or undocumented codebase, when code is hard to test because of hidden dependencies, or when nobody knows exactly what existing code does."
---

# Legacy Code

Learn what the code really does, protect that behavior with tests, then make the smallest safe change. Inspired by the principles in Michael Feathers's "Working Effectively with Legacy Code".

## Instructions

- If asked only to review or plan, report your findings and edit nothing.
- Assume odd behavior matters to someone until you have evidence that it doesn't.
- Before tests exist, make only the tiny edits needed to add them.
- Never run unknown code against production data, real payments or real email. Check configuration and environment variables first.
- Keep the change narrow. A cleanup of the whole file is a separate task.
- Don't upgrade frameworks or reformat files as part of a behavior change.

## Workflow

1. **Define the change.** State what must change and what must stay the same.
2. **Find the change points.** Trace the callers and the effects: return values, database writes, files, network calls and global state. Use `git log` and `git blame` to learn why strange lines exist.
3. **Choose where to test.** Pick the nearest place where you can call the code and see the effects.
4. **Find a seam.** A seam is a place where you can swap a dependency without editing the logic around it. Look for a parameter, constructor, overridable method, module import or configuration value.
5. **Break the blocking dependency.** Use the smallest, most mechanical edit. Keep existing callers working.
6. **Write characterization tests.** Record what the code does now, right or wrong. Run it, observe the result, and assert that result.
7. **Check the safety net.** Break the relevant line on purpose. If no test fails, add one. Restore the line.
8. **Make the change.** Write a failing test for the new behavior, then implement it. Update only the characterization tests that the requested change is meant to affect, and say which ones.
9. **Tidy up nearby.** With tests passing, improve only the code you had to touch.

## Decision rules

| Obstacle | Smallest safe move |
| --- | --- |
| Uses the current time or random values | Pass them in, with a default that keeps current behavior |
| Creates its own database or API client | Accept it as an optional argument |
| Huge function, small addition | Sprout: write the new logic as a new tested function and call it from one line |
| Need something before or after existing behavior | Wrap: rename the old function, and call it from a new one with the old name |
| Global state | Save and restore it in tests, then pass it in over time |
| Output too large to assert by hand | Compare it with a saved, reviewed copy |
| Can't run the code locally | Extract the pure logic and test that part |

Further rules:

- If a characterization test reveals a bug, keep the test, label the behavior as suspicious and report it. Fix it separately, once approved.
- If the change is urgent and tests aren't possible yet, make the smallest edit, state the risk and write down how to check it by hand.
- Rewrite only when the behavior is well covered, the scope is small, and old and new can run side by side.
- If code looks dead, search for dynamic use, scheduled jobs and outside callers before removing it.

## Examples

### Add a seam and record current behavior

Before, the result depends on the real date:

```python
from datetime import date


def late_fee(invoice):
    days = (date.today() - invoice["due"]).days
    if days > 30:
        return invoice["amount"] * 0.1
    if days > 0:
        return 5
    return 0
```

After one small edit, existing callers still work and tests control the date:

```python
from datetime import date


def late_fee(invoice, today=None):
    today = today or date.today()
    days = (today - invoice["due"]).days
    if days > 30:
        return invoice["amount"] * 0.1
    if days > 0:
        return 5
    return 0


DUE = {"due": date(2026, 1, 1), "amount": 20}


def test_no_fee_on_the_due_date():
    assert late_fee(DUE, today=date(2026, 1, 1)) == 0


def test_flat_fee_through_day_30():
    assert late_fee(DUE, today=date(2026, 1, 31)) == 5


def test_percentage_fee_after_day_30():
    # Suspicious: a small invoice's fee drops from 5 to 2 on day 31.
    # Recorded as current behavior. Ask before changing it.
    assert late_fee(DUE, today=date(2026, 2, 1)) == 2
```

The last test found something worth asking about. It does not fix it silently.

### Sprout new logic

You need to skip duplicate rows inside a 400-line import function. Write and test the new part alone:

```python
def unique_by_email(rows):
    seen = set()
    unique = []
    for row in rows:
        key = row["email"].strip().lower()
        if key not in seen:
            seen.add(key)
            unique.append(row)
    return unique
```

Then add a single line to the old function: `rows = unique_by_email(rows)`. The new logic is fully tested even though the rest isn't.

### Wrap existing behavior

```python
AUDIT_LOG = []


def pay_employee(employee_id, amount):
    AUDIT_LOG.append((employee_id, amount))
    return _send_payment(employee_id, amount)


def _send_payment(employee_id, amount):
    return f"paid {amount} to {employee_id}"
```

`_send_payment` is the original function, renamed but otherwise untouched. Callers of `pay_employee` don't change.

## Common mistakes

- Writing tests for what the code should do, instead of what it does.
- Fixing odd behavior quietly while adding tests.
- Starting with a large refactoring to make the code testable.
- Mocking everything, so the tests describe the mocks and not the code.
- Trusting comments and documentation over observed behavior.
- Leaving out error paths and side effects, where most surprises are.
- Deciding on a rewrite after reading the code for ten minutes.

## Verification checklist

- [ ] The behavior you must keep is covered by tests that passed before the change.
- [ ] Breaking the relevant line makes at least one test fail.
- [ ] Edits made before tests existed were minimal and mechanical.
- [ ] Existing callers work without changes, or every one was updated.
- [ ] New behavior has its own test.
- [ ] Suspicious behavior is reported, not silently changed.
- [ ] Tests touch no production system.
- [ ] The diff contains nothing unrelated.

## Output

Report what the code does today, the seam you used, the tests added, the change itself, suspicious behavior you found, and the risks that remain untested.

## Example invocation

`/legacy-code add a grace period to the late fee in billing/invoices.py. There are no tests`

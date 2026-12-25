---
name: refactoring
description: "Restructures existing code in small, safe steps while preserving behavior. Finds code smells, extracts functions, removes duplication and simplifies conditionals. Use when asked to refactor, restructure, deduplicate or untangle working code. If the code has no tests and is risky to change, use legacy-code first."
---

# Refactoring

Improve the structure of working code through small steps that each leave it working. Inspired by the principles in Martin Fowler's "Refactoring".

## Instructions

- If asked only to review or plan, report your findings and edit nothing.
- Never change behavior and structure in the same step.
- Have a specific reason: a change that is hard to make, a repeated bug, or code that is hard to follow. "It could be nicer" is not enough.
- Work from a passing test run. If the relevant code has no tests, write some first, or stop and suggest the legacy-code skill.
- Don't commit unless asked. If asked, make one commit per refactoring.

## Workflow

1. **Set the goal.** Write one sentence: "After this, it will be easy to ___."
2. **Get a baseline.** Run the tests and record the result. Check that they cover the code you will touch.
3. **Name the smells.** List each one with its location, using the table below.
4. **Plan small steps.** Order them so every step can be tested alone. Start with renames and extractions, because they make later steps obvious.
5. **Do one step.** Make a single refactoring and update all callers.
6. **Test.** If anything fails, undo that step and try a smaller one. Don't debug forward through a broken refactoring.
7. **Repeat, then stop.** Stop when the goal in step 1 is met, even if other smells remain.

## Decision rules

| Smell | Refactoring to try | Leave it alone when |
| --- | --- | --- |
| Long function with distinct phases | Extract function | It is one simple linear job |
| Same logic in several places | Extract and share it | The copies change for different reasons |
| Condition repeated on the same type | Lookup table or polymorphism | There are only two cases in one place |
| Method mostly uses another object's data | Move it to that object | It coordinates several objects equally |
| Same values always passed together | Introduce a parameter object | They only meet once |
| One change touches many files | Gather that logic in one module | The files are generated |
| One file changes for many reasons | Split it by reason to change | It is small and stable |
| Wrapper that only forwards calls | Inline it | It protects an external boundary |

On duplication: two similar blocks are often fine. At the third, extract, provided they represent the same rule.

## Examples

### Extract a rule and simplify a condition chain

Before:

```python
def invoice_text(customer, items):
    total = 0
    lines = []
    for item in items:
        if item["kind"] == "book":
            price = item["price"] * item["qty"] * 1.0
        elif item["kind"] == "food":
            price = item["price"] * item["qty"] * 1.05
        else:
            price = item["price"] * item["qty"] * 1.2
        total += price
        lines.append(f"{item['name']}: {price:.2f}")
    return f"Invoice for {customer}\n" + "\n".join(lines) + f"\nTotal: {total:.2f}"
```

Steps, testing after each one:

1. Extract `price_with_tax` from the loop.
2. Replace the condition chain with a lookup table.

After:

```python
TAX_MULTIPLIERS = {"book": 1.0, "food": 1.05}
DEFAULT_TAX_MULTIPLIER = 1.2


def price_with_tax(item):
    multiplier = TAX_MULTIPLIERS.get(item["kind"], DEFAULT_TAX_MULTIPLIER)
    return item["price"] * item["qty"] * multiplier


def invoice_text(customer, items):
    total = 0
    lines = []
    for item in items:
        price = price_with_tax(item)
        total += price
        lines.append(f"{item['name']}: {price:.2f}")
    return f"Invoice for {customer}\n" + "\n".join(lines) + f"\nTotal: {total:.2f}"
```

A new tax category is now one line of data, and other code can reuse the pricing rule. An invoice with no items still prints a blank line, as it did before. That looks like a bug, so report it, but don't fix it inside the refactoring.

### Change a function signature safely

Don't edit thirty callers in one move. Add the new function, make the old one call it, move callers over in batches, then delete the old one.

```python
def create_user(profile):
    return {"name": profile["name"], "email": profile["email"].lower()}


def add_user(name, email):
    """Deprecated: use create_user. Remove once all callers have moved."""
    return create_user({"name": name, "email": email})
```

## Common mistakes

- Rewriting a module from scratch and calling it a refactoring.
- Fixing a bug along the way without saying so.
- Merging code that looks alike but follows different business rules.
- Editing tests to match new output. If a behavior test must change, behavior changed.
- Ignoring edge cases such as empty lists, rounding, ordering and error types.
- Changing a public API without a migration path.

## Verification checklist

- [ ] The same tests pass before and after, with expected values unedited.
- [ ] Empty, missing and boundary inputs give the same results as before.
- [ ] Public names, return shapes and error types are unchanged, or the change was approved.
- [ ] Old code paths and unused imports are gone.
- [ ] The goal from step 1 is met.
- [ ] Any bug you found is reported separately.

## Output

Report the goal, the smells found, the steps taken in order, the test results before and after, and what you chose not to change.

## Example invocation

`/refactoring remove the duplicated discount logic in src/checkout, keeping behavior the same`

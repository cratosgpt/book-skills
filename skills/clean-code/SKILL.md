---
name: clean-code
description: "Improves code readability: naming, function size, nesting, comments and error handling. Use when writing new code, or when asked to clean up, simplify or review the readability of a file, function or diff. For restructuring across several files, use refactoring instead."
---

# Clean Code

Make code easy to understand on the first read, without changing what it does. Inspired by the principles in Robert C. Martin's "Clean Code".

## Instructions

- If asked to review, report findings and edit nothing. If asked to write, clean or fix, make the edits.
- Follow the project's existing conventions and formatter, even where they differ from this skill.
- Stay inside the requested files. Mention problems elsewhere, but don't fix them.
- Keep behavior identical. If you find a bug, report it separately and ask before changing the result.

## Workflow

1. **Read for meaning.** Read the target code, its callers and its tests. State in one sentence what it does. If that takes real effort, note what got in the way: those are your first findings.
2. **Fix names.** Rename anything that needs a comment or a trip to its definition to be understood. Update every reference.
3. **Flatten the flow.** Turn nested conditions into guard clauses. Name complicated boolean expressions.
4. **Split by purpose.** Extract a function when a block does a separate job that you can name clearly.
5. **Fix error handling.** In new code, never fail silently, and make each error say what failed and with which input. In existing code, surfacing a hidden error changes behavior, so report it and ask first.
6. **Prune comments.** Delete comments that repeat the code, and commented-out code. Keep comments that explain why.
7. **Verify.** Run the tests, type checker and linter. If there are no tests, compare old and new results on sample inputs, including bad ones. Then reread the diff as a newcomer would.

## Decision rules

| Situation | Do this |
| --- | --- |
| A function is long but reads top to bottom as one job | Leave it whole |
| A function mixes levels, such as parsing bytes and applying business rules | Extract the lower-level part |
| A helper would be called once and its name only repeats its body | Keep it inline |
| A boolean argument switches between two behaviors | Split into two functions, unless outside code depends on the signature |
| A function takes four or more related values | Group them into one object |
| A number or string has business meaning | Give it a named constant |
| A name is short but its scope is two or three lines | Leave it |
| An error can be handled usefully here | Catch that specific error |
| An error can't be handled here | Let it rise, adding context if that helps |

Naming: use verbs for functions (`send_invoice`), questions for booleans (`is_expired`), and include units (`timeout_seconds`). Use one word per concept across the codebase: don't mix `fetch`, `get` and `load` for the same action.

## Examples

### Names and nesting

Before:

```python
def proc(d, f):
    r = []
    for x in d:
        if x["status"] == "active":
            if f:
                if x["total"] > 100:
                    r.append(x["total"] * 0.9)
                else:
                    r.append(x["total"])
            else:
                r.append(x["total"])
    return r
```

After:

```python
BULK_ORDER_MINIMUM = 100
BULK_ORDER_RATE = 0.9


def active_order_totals(orders):
    return [order["total"] for order in orders if order["status"] == "active"]


def discounted_order_totals(orders):
    return [apply_bulk_discount(total) for total in active_order_totals(orders)]


def apply_bulk_discount(total):
    if total <= BULK_ORDER_MINIMUM:
        return total
    return total * BULK_ORDER_RATE
```

The `f` flag became two functions, so each call site now says what it wants.

### Error handling

Before:

```python
import json


def load_settings(path):
    try:
        return json.load(open(path))
    except Exception:
        return {}
```

After:

```python
import json


class SettingsError(Exception):
    pass


def load_settings(path):
    try:
        with open(path, encoding="utf-8") as file:
            return json.load(file)
    except FileNotFoundError:
        return {}
    except json.JSONDecodeError as error:
        raise SettingsError(f"{path} is not valid JSON: {error}") from error
```

A missing file still means "use the defaults". A broken file no longer looks like an empty one. That is a behavior change, so get approval for it in existing code.

## Common mistakes

- Splitting code into many tiny functions, so the reader has to jump around to follow one idea.
- Renaming public APIs, database columns or JSON fields as if they were local variables.
- Applying line limits mechanically. Length is a hint, not a defect.
- Adding comments to explain confusing code instead of fixing the code.
- Catching every exception, logging it and carrying on with bad data.
- Mixing a formatting sweep with real edits, which makes the diff impossible to review.

## Verification checklist

- [ ] Tests, type checks and linting pass, or existing failures are listed.
- [ ] Every renamed symbol is updated everywhere, including strings, config and docs.
- [ ] No new function has a flag argument that selects between two jobs.
- [ ] No new code swallows errors silently, and existing cases are reported.
- [ ] Remaining comments explain why, not what.
- [ ] Behavior is unchanged, or each change is listed and approved.

## Output

For a review, list findings as `file:line`, the problem, why it slows a reader down, and the suggested code. Put the most confusing code first. For an edit, summarize what changed and what you deliberately left alone.

## Example invocation

`/clean-code clean up src/orders/pricing.py without changing its behavior`

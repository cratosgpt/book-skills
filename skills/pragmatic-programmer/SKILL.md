---
name: pragmatic-programmer
description: "Applies practical engineering judgment: one source of truth, loose coupling, automation, simple designs and no speculative features. Use when planning a feature, choosing between approaches, reviewing for overengineering or duplicated knowledge, or automating repeated project tasks."
---

# Pragmatic Programmer

Choose the simplest thing that works now and stays easy to change. Inspired by the principles in Andrew Hunt and David Thomas's "The Pragmatic Programmer".

## Instructions

- Judge each option by one question: does this make the next change easier or harder?
- Solve the stated problem. Offer extras in a sentence, but don't build them.
- Prefer decisions that are cheap to reverse. Spend your thinking on the ones that aren't, such as data formats, public APIs and vendor lock-in.
- If asked to review a plan, use steps 1, 2, 4, 5 and 7, and edit nothing.
- Don't assume. Check by reading the code, running it or testing it.

## Workflow

1. **Find the real need.** Restate the request and the result the user wants. If two readings lead to very different work, ask.
2. **Look for what exists.** Search the codebase, standard library and current dependencies before writing anything new.
3. **Build a thin working path.** Connect the smallest version from input to output, then fill it in. This shows integration problems early.
4. **Find duplicated knowledge.** Check whether the same rule, limit or format is written in more than one place, including docs, config and the database.
5. **Check the coupling.** Ask which other files must change if this one does. Reduce that list.
6. **Automate repetition.** If a manual step will happen again and can be done wrong, script it.
7. **Cut.** Remove options, layers and settings that nothing uses.
8. **Leave it better.** Fix small problems in the lines you touch. Report the larger ones.

## Decision rules

- **Duplication:** share code when one business decision would force both copies to change. If they only look alike today, keep them separate.
- **Configuration:** make a value configurable when it differs by environment or customer. Otherwise use a named constant.
- **Dependencies:** add one when it solves a hard problem, is maintained and saves significant work. Write it yourself when it is a few simple lines. Never write your own cryptography.
- **Generality:** build for the cases you have. Write down the future case, but don't code for it.
- **Performance:** measure before optimizing. Fix the slowest part first.
- **Failing:** stop early on impossible states. A clear crash is better than corrupted data.
- **Estimates:** give a range, list what it depends on, and update it when you learn more.
- **Prototypes:** if code is written only to learn something, say so and don't ship it.

Signs of overengineering: an interface with one implementation and no outside boundary, a setting nobody changes, a plugin system with one plugin, a queue for work that takes milliseconds, or a microservice owned by the same people who own its only caller.

## Examples

### One source of truth

Before, the limit is written three times and will drift apart:

```python
def validate_username(name):
    if len(name) > 20:
        raise ValueError("Username must be 20 characters or fewer")


USERNAME_COLUMN = "VARCHAR(20)"
```

After:

```python
USERNAME_MAX_LENGTH = 20


def validate_username(name):
    if len(name) > USERNAME_MAX_LENGTH:
        raise ValueError(
            f"Username must be {USERNAME_MAX_LENGTH} characters or fewer"
        )


USERNAME_COLUMN = f"VARCHAR({USERNAME_MAX_LENGTH})"
```

Don't do this in old database migrations. They record history and must not change when the constant does.

### Similar code that should stay separate

```python
def is_valid_age(value):
    return 0 <= value <= 150


def is_valid_discount_percent(value):
    return 0 <= value <= 100
```

A shared `is_in_range` helper is fine. Merging the two rules is not, because they change for unrelated reasons.

### Loose coupling

Before, the caller knows the whole structure:

```python
def shipping_label(order):
    return order["customer"]["profile"]["address"]["city"].upper()
```

After, it asks only for what it needs:

```python
def shipping_label(city):
    return city.upper()
```

### Automate a repeated check

One command that runs everything the team checks before release:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Running tests"
python3 -m unittest discover -s tests

echo "Checking for leftover debug code"
if grep -rn --include="*.py" "breakpoint()" src; then
  echo "Remove the debug code listed above" >&2
  exit 1
fi

echo "Ready to release"
```

Adapt the commands to the project's real tools.

## Common mistakes

- Merging code because it looks similar, then adding flags to keep the two uses apart.
- Adding layers "in case we switch databases" with no plan to switch.
- Calling something simple because it is short. Clever one-liners can be harder to change.
- Ignoring a small broken thing until people treat it as normal.
- Automating a process nobody has done by hand and understood.
- Guessing at the cause of a bug and patching around it.

## Verification checklist

- [ ] The change solves the stated problem and nothing extra.
- [ ] Each rule or limit you touched has one source of truth.
- [ ] No unused option, parameter or abstraction was added.
- [ ] Existing helpers and libraries were checked first.
- [ ] Repeated manual steps are scripted, or the reason not to is stated.
- [ ] Hard-to-reverse decisions are called out to the user.

## Output

Lead with the recommendation and the main reason. Then give the simplest version, what you left out on purpose, and what would make you reconsider.

## Example invocation

`/pragmatic-programmer review my plan for a notification system and tell me what is overengineered`

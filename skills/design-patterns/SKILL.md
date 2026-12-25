---
name: design-patterns
description: "Matches recurring design problems to the simplest suitable design pattern, or explains why none is needed. Use when choosing how to structure varying behavior, object creation, events, undo, or incompatible interfaces, or when reviewing code for missing or unnecessary patterns."
---

# Design Patterns

Start from the problem, not the pattern. Often the right answer is a function. Inspired by the principles in "Design Patterns" by Gamma, Helm, Johnson and Vlissides.

## Instructions

- Never add a pattern until you can name what varies and point to at least two real cases of it. Two cases are the minimum, not a reason by themselves: if the code is small, stable and in one place, leave it alone.
- Use the language's own features first. A function, dictionary, closure, generator or module often replaces a whole class hierarchy.
- Prefer combining small objects over deep inheritance.
- Name the pattern in your explanation so the team can discuss it. Put it in a class name only when that helps the reader.

## Workflow

1. **Describe the pain.** Write what is hard today: "Adding a payment method means editing five `if` chains."
2. **Find what varies.** Separate the part that changes from the part that stays the same. Check the code and its history for real evidence.
3. **Try the plain solution.** Sketch it with a function, a dictionary or a parameter. If that removes the pain, stop there.
4. **Shortlist patterns.** Use the table below. Consider two at most.
5. **Compare the costs.** Count new types and new files, and how many places a reader must visit to follow one call.
6. **Apply it in small steps.** Introduce the structure with current behavior, move the cases one at a time, then delete the old branches.
7. **Test the claim.** Add a new case. If that still means editing existing code in several places, the pattern isn't working.

## Decision rules

| Problem | Try first | Pattern if that isn't enough |
| --- | --- | --- |
| Several interchangeable algorithms | Pass a function | Strategy |
| Behavior depends on a changing state | Enum and a transition table | State |
| Creation logic is complex or varies by type | A plain function that returns the object | Factory Method or Abstract Factory |
| Many optional settings | Keyword arguments or an options object | Builder |
| A third-party interface doesn't fit yours | A small wrapper function | Adapter |
| A subsystem is awkward to use | One helper module | Facade |
| Add logging, caching or retries around a call | Higher-order function | Decorator |
| Several parts react to one event | Call them directly | Observer |
| Undo, queues or replay of actions | Store the action as data | Command |
| Single items and groups treated alike | A recursive function | Composite |
| Same steps with small differences | Function with callbacks | Template Method |

Extra rules:

- If there is one implementation and no planned second one, don't add the pattern. A boundary you need to replace in tests is the usual exception.
- Avoid Singleton as a way to share state. Create one instance at startup and pass it in.
- With Observer, decide up front what happens when a listener fails, and how listeners unsubscribe.
- If removing a pattern makes the code shorter and no harder to change, remove it.

## Examples

### Interchangeable behavior

Before, each new method means editing this function:

```python
def shipping_cost(method, weight_kg):
    if method == "standard":
        return 5 + weight_kg * 1
    elif method == "express":
        return 12 + weight_kg * 2
    elif method == "pickup":
        return 0
    raise ValueError(f"Unknown shipping method: {method}")
```

After, Strategy with plain functions:

```python
def standard(weight_kg):
    return 5 + weight_kg * 1


def express(weight_kg):
    return 12 + weight_kg * 2


def pickup(weight_kg):
    return 0


SHIPPING_METHODS = {"standard": standard, "express": express, "pickup": pickup}


def shipping_cost(method, weight_kg):
    try:
        calculate = SHIPPING_METHODS[method]
    except KeyError:
        raise ValueError(f"Unknown shipping method: {method}") from None
    return calculate(weight_kg)
```

Three short branches in one place were acceptable. Make this change when the branches grow, or when the same `if` chain appears elsewhere. Use classes only once a strategy needs its own configuration or several methods.

### Wrapping an outside interface

An Adapter keeps a vendor's names and units out of your code:

```python
class VendorSmsClient:
    """Stands in for a third-party SDK you can't change."""

    def dispatch(self, payload):
        return {"code": 0 if payload["to"].startswith("+") else 41}


class SmsFailed(Exception):
    pass


class SmsSender:
    def __init__(self, client):
        self.client = client

    def send(self, phone_number, message):
        result = self.client.dispatch({"to": phone_number, "body": message})
        if result["code"] != 0:
            raise SmsFailed(f"Vendor returned code {result['code']}")
```

If the vendor changes, only `SmsSender` changes.

## Common mistakes

- Choosing a pattern first and then looking for somewhere to use it.
- A factory that builds only one type, or a strategy with only one version.
- An Observer chain where nobody can tell what happens after a click.
- Copying class diagrams from Java into a language with first-class functions.
- Stacking wrappers until a stack trace can't be read.
- Hiding a missing business rule behind a generic, configurable engine.

## Verification checklist

- [ ] The problem is written down without using a pattern name.
- [ ] At least two real variations exist today, or the pattern guards an outside boundary.
- [ ] The plain solution was tried and its shortcoming is stated.
- [ ] Adding a new case touches one place.
- [ ] Existing tests pass and every variation is tested.
- [ ] A newcomer can follow one call from start to finish.

## Output

State the problem, what varies, your recommendation, the simpler option you rejected and why, and the code. "No pattern needed" is a complete answer when you explain it, and then no code is required.

## Example invocation

`/design-patterns we add a new export format every month and src/export.py keeps growing. What should we do?`

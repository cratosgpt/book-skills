---
name: clean-architecture
description: "Separates business logic from frameworks, databases and external services by controlling which way dependencies point. Use when structuring a new project, deciding where code belongs, reviewing module boundaries, or when business rules are hard to test without a database or web server."
---

# Clean Architecture

Keep business rules independent of the tools that deliver and store them. Inspired by the principles in Robert C. Martin's "Clean Architecture".

## Instructions

- One rule matters most: source code dependencies point inward, toward business rules. Business code never imports a web framework, database client or vendor SDK.
- Match the structure to the size of the problem. A small CRUD app or script does not need four layers.
- Improve an existing project one use case at a time. Never propose a full rewrite as the first step.
- Follow the framework's folder conventions where it depends on them.

The layers, from inside to outside:

| Layer | Contains | May import |
| --- | --- | --- |
| Domain | Business concepts and rules that hold with or without software | Nothing from the other layers |
| Use cases | One application action each, plus the interfaces it needs | Domain |
| Adapters | Controllers, repositories, API clients, presenters | Use cases, domain |
| Main | Startup, configuration, wiring | Everything |

## Workflow

1. **Map the current state.** List the main modules and what each imports. Trace one important request from entry point to storage.
2. **Find the business rules.** Mark the lines that would still be true if the app moved from web to mobile, or to another database.
3. **Find the violations.** Look for rules inside controllers, SQL or components, for domain code importing a framework, and for circular imports.
4. **Pick one use case.** Choose one that changes often or is hard to test.
5. **Extract the rules.** Move them into plain functions or classes that take and return plain data.
6. **Invert the outward dependencies.** Define a small interface next to the use case, described in business terms. Implement it in an adapter.
7. **Wire it at the edge.** Create the real implementations in the startup code and pass them in.
8. **Prove it.** Test the use case with no network, database or framework running.

## Decision rules

- Add an interface when it crosses a real boundary: a database, network, clock, payment provider or file system. Don't add one between two plain classes in the same layer.
- If a rule involves one concept, put it in the domain. If it coordinates several steps, put it in a use case.
- If code translates between formats, it is an adapter.
- Group folders by feature first (`orders/`, `billing/`), then by layer inside each feature once it grows.
- Pass plain data across boundaries, not ORM rows or HTTP request objects.
- If a feature only reads and displays data with no rules, let the adapter query directly.
- If the team is small and the domain is simple, two parts are enough: "logic" and "everything that touches the outside world".

## Example

Before, the business rule can't run without a web request and a database:

```text
@app.post("/orders/<id>/cancel")
def cancel(id):
    row = db.execute("SELECT status, total FROM orders WHERE id = ?", [id]).fetchone()
    if row["status"] == "shipped":
        return {"error": "Too late"}, 409
    stripe.Refund.create(amount=row["total"])
    db.execute("UPDATE orders SET status = 'cancelled' WHERE id = ?", [id])
    return {"ok": True}
```

After, the rule and the use case are plain code:

```python
from dataclasses import dataclass, replace
from typing import Protocol


# Domain
class OrderAlreadyShipped(Exception):
    pass


@dataclass(frozen=True)
class Order:
    id: str
    status: str
    total_cents: int

    def cancel(self):
        if self.status == "shipped":
            raise OrderAlreadyShipped(self.id)
        return replace(self, status="cancelled")


# Use case, with the interfaces it needs
class Orders(Protocol):
    def get(self, order_id: str) -> Order: ...
    def save(self, order: Order) -> None: ...


class Refunds(Protocol):
    def refund(self, order_id: str, amount_cents: int) -> None: ...


class CancelOrder:
    def __init__(self, orders: Orders, refunds: Refunds):
        self.orders = orders
        self.refunds = refunds

    def run(self, order_id: str) -> Order:
        order = self.orders.get(order_id)
        if order.status == "cancelled":
            return order
        cancelled = order.cancel()
        self.refunds.refund(order.id, order.total_cents)
        self.orders.save(cancelled)
        return cancelled


# Test doubles: no database or payment provider needed
class InMemoryOrders:
    def __init__(self, *orders):
        self.by_id = {order.id: order for order in orders}

    def get(self, order_id):
        return self.by_id[order_id]

    def save(self, order):
        self.by_id[order.id] = order


class RecordingRefunds:
    def __init__(self):
        self.sent = []

    def refund(self, order_id, amount_cents):
        self.sent.append((order_id, amount_cents))


def test_cancelling_refunds_the_order():
    orders, refunds = InMemoryOrders(Order("a1", "paid", 500)), RecordingRefunds()
    CancelOrder(orders, refunds).run("a1")
    assert orders.get("a1").status == "cancelled"
    assert refunds.sent == [("a1", 500)]
```

The web controller now only reads the ID, calls `CancelOrder` and turns `OrderAlreadyShipped` into a 409. A real payment adapter should also send an idempotency key, because saving can fail after the refund succeeds.

A sensible folder layout for this feature:

```text
orders/
  domain.py        Order and its rules
  cancel_order.py  Use case and its interfaces
  sql_orders.py    Database adapter
  stripe_refunds.py
  routes.py        Web adapter
main.py            Creates and connects everything
```

## Common mistakes

- Creating every layer for every feature, so adding one field means editing eight files.
- Interfaces that mirror the database (`execute_query`) instead of the need (`find_overdue_invoices`).
- Moving files into folders called `domain` while they still import the ORM.
- Domain objects with no behavior, while all the rules pile up in "service" classes.
- Forgetting transactions. Decide in the use case what must succeed or fail together.
- Hiding dependencies behind global singletons, so the wiring can't be seen or replaced.

## Verification checklist

- [ ] Domain and use case files import no framework, database or vendor package. Search the imports to confirm.
- [ ] The main business rules have tests that run without a network or database.
- [ ] There are no circular imports between layers.
- [ ] Each interface has a real boundary behind it.
- [ ] All wiring happens at startup, in one place.
- [ ] Existing endpoints and data formats still behave the same.

## Output

List bugs you notice, such as double refunds or lost updates, in a separate section and fix them apart from the restructuring. Then give the current dependency map, the violations with `file:line`, the target structure, and an ordered migration plan where every step can ship by itself.

## Example invocation

`/clean-architecture review how src/billing depends on Stripe and the database, and plan a first step`

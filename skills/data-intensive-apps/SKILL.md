---
name: data-intensive-apps
description: "Guides data modeling, indexing, caching, replication, partitioning, consistency and reliability decisions. Use when designing a schema, fixing slow queries, adding a cache, queue or replica, handling concurrent writes, or reviewing how an application stores and moves data."
---

# Data-Intensive Apps

Keep data correct first, then make it fast, then make it scale. Inspired by the principles in Martin Kleppmann's "Designing Data-Intensive Applications".

## Instructions

- Base advice on real access patterns, row counts and query plans. If you don't have them, ask or state your assumption.
- Never run migrations, deletes or backfills on a live database without explicit approval and a tested way back.
- Name the guarantee you rely on ("this needs a unique constraint"), then check that this database and its settings provide it.
- Use one well-indexed relational database until measurements show it isn't enough.

## Workflow

1. **List the access patterns.** For each important read and write, record how often it runs, how fast it must be, and how much data it touches.
2. **Set the correctness rules.** Write what must never happen: "two people book the same seat". Mark which reads may be out of date, and by how long.
3. **Model the data.** Give each fact one authoritative home. Enforce rules with types, foreign keys, and unique and check constraints.
4. **Index for the queries.** Match indexes to real filters and sort orders. Read the query plan before and after. If you can't run one, give the user the exact `EXPLAIN` command and mark the diagnosis as likely.
5. **Handle concurrency.** For every read-then-write, ask what happens when two run at once.
6. **Plan for failure.** Assume each network call can fail, time out, or succeed without telling you. Make retries safe.
7. **Scale only what is measured.** Try these in order: better queries and indexes, a bigger machine, caching, read replicas, then partitioning.
8. **Plan the change.** Order schema changes so old and new code both work during a deploy: add, backfill, switch, remove.

## Decision rules

**Storage**

- If records relate to each other and need transactions, use a relational database.
- If a document is always loaded whole and rarely joined, a document model or JSON column fits.
- If you scan large history for reports, use a columnar or analytics store, fed from the main database.

**Indexes**

- In a composite index, put columns compared with `=` first, then the range or sort column.
- Every index slows writes and takes space. Drop those that nothing uses.
- On a large live table, build indexes without blocking writes, such as `CREATE INDEX CONCURRENTLY` in PostgreSQL. Check what each schema change locks.
- Replace large `OFFSET` pagination with a cursor on a unique sort key.

**Caching**

- Cache only after the query itself is reasonable. Define the key, the expiry, what invalidates it, and what happens when the cache is down.
- If users must see their own change at once, update or delete the entry on write, or skip the cache for that read.
- Protect expensive entries from many simultaneous rebuilds.

**Replication**

- Read replicas add read capacity, not write capacity, and they lag behind.
- Send reads that must be fresh to the primary.
- A replica is not a backup. A bad delete is replicated too.

**Partitioning**

- Choose a key that spreads load evenly and appears in most queries.
- Watch for hot keys such as today's date or one very large customer.
- Avoid it until one machine can't hold the data or the writes. It makes joins, transactions and unique rules harder.

**Consistency**

- Money, stock and bookings need transactions or constraints.
- Counts, feeds and search results can usually be slightly out of date.
- Never write to two systems and hope both succeed. Write once, with an outbox table or change feed that updates the other.

## Examples

### An index that matches the query

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
    CREATE TABLE orders (
        id INTEGER PRIMARY KEY,
        customer_id INTEGER NOT NULL,
        created_at TEXT NOT NULL
    );
    -- Equality column first, then the sort columns.
    CREATE INDEX orders_by_customer ON orders (customer_id, created_at, id);
""")

plan = db.execute("""
    EXPLAIN QUERY PLAN
    SELECT id FROM orders
    WHERE customer_id = ?
    ORDER BY created_at DESC, id DESC LIMIT 20
""", [7]).fetchall()

plan_text = " ".join(row[3] for row in plan)
assert "orders_by_customer" in plan_text
assert "TEMP B-TREE" not in plan_text  # no separate sort step
```

### Prevent overselling

This is unsafe, because two requests can both read the last item:

```text
stock = SELECT stock FROM products WHERE id = 1
if stock > 0: UPDATE products SET stock = stock - 1 WHERE id = 1
```

Let the database check and change it in one statement:

```python
def reserve_one(db, product_id):
    cursor = db.execute(
        "UPDATE products SET stock = stock - 1 WHERE id = ? AND stock > 0",
        [product_id],
    )
    return cursor.rowcount == 1
```

### Make a retry safe

Store the request's unique key in the same transaction as its effect:

```python
import sqlite3


def apply_payment(db, event_id, account_id, amount_cents):
    try:
        with db:  # one transaction: both statements succeed or neither does
            db.execute("INSERT INTO processed_events (id) VALUES (?)", [event_id])
            changed = db.execute(
                "UPDATE accounts SET balance_cents = balance_cents + ? WHERE id = ?",
                [amount_cents, account_id],
            ).rowcount
            if changed != 1:
                raise LookupError(f"No account {account_id}")
    except sqlite3.IntegrityError:
        return False  # already processed; processed_events.id is the primary key
    return True
```

## Common mistakes

- Adding a cache to hide a missing index.
- Checking uniqueness in application code without a unique constraint.
- Assuming a transaction prevents every race. Default isolation levels often allow lost updates and write skew.
- Treating "exactly once" delivery as given. Expect duplicates and make handlers idempotent.
- Using timestamps from different machines to decide which write came last.
- Running one query per row in a loop.
- Having backups that nobody has ever restored.
- Partitioning a database that would fit on one ordinary server.

## Verification checklist

- [ ] Every important query has a plan that uses a suitable index.
- [ ] Rules that must never break are enforced by the database.
- [ ] Each read-then-write is safe when two run at once.
- [ ] Every retried operation can run twice without harm.
- [ ] Each cache has a key, an expiry, an invalidation rule and a fallback.
- [ ] Reads that can be out of date are identified and acceptable.
- [ ] The migration works with old and new code running together, and can be reversed.
- [ ] A backup restore has been tested, or is flagged as a risk.

## Output

If the user asked about a specific problem, answer that first. Then list the access patterns and assumptions, and the other findings ordered by risk: data loss or corruption, then outages, then slowness, then cost. For each, give the evidence, the fix and its trade-off.

## Example invocation

`/data-intensive-apps review our orders schema and queries. The order history page takes 4 seconds to load`

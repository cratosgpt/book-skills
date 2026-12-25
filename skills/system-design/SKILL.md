---
name: system-design
description: "Designs or reviews system architecture: requirements, capacity estimates, components, load balancing, caching, bottlenecks and failure handling. Use when planning a new service, preparing for growth, answering a system design interview question, or checking whether an architecture can handle a target load."
---

# System Design

Go from requirements to numbers to the simplest architecture that meets them. Inspired by the approach in Alex Xu's "System Design Interview".

## Instructions

- Never draw components before you have requirements and rough numbers.
- Show the arithmetic and label every assumption, so the user can correct it.
- Design for the expected load plus reasonable headroom, not for the scale of a tech giant.
- Every component must solve a stated problem. If you can't name it, remove the component.
- For an existing system, read the code, configuration and metrics before proposing changes.

## Workflow

1. **Agree on scope.** List three to five things the system must do and what it won't do. Ask about users, growth, latency, availability, data sensitivity, budget and team size. If you can't ask, assume and say so.
2. **Estimate the load.** Calculate average and peak requests per second, storage growth and bandwidth. Give a rough monthly cost when storage or traffic is large, and say that prices need checking.
3. **Define the interface.** Write the main API calls and the core data entities.
4. **Draw the simplest version.** Usually a client, an application server and a database. Walk each requirement through it.
5. **Find the first bottleneck.** Compare the estimate with what each part can handle. Use a benchmark or measurement where possible.
6. **Fix that bottleneck only.** Then check again. Repeat until the design meets the numbers.
7. **Break it.** For each component, ask what users see when it is slow, down or returning errors.
8. **Plan operation.** Choose the key metrics and alerts, the deploy and rollback method, and the backup plan.
9. **Give the growth path.** State which number would trigger the next change.

## Decision rules

| Pressure | Try first | Then |
| --- | --- | --- |
| App servers short of CPU | Profile and fix hot code | Stateless servers behind a load balancer |
| Repeated identical reads | Index and tune the query | Cache with a clear expiry |
| Reads exceed the primary | Cache | Read replicas, if some lag is acceptable |
| Writes exceed one machine | Batch and trim writes, larger machine | Partition by a well-spread key |
| Slow work inside a request | Make it faster | Queue and background workers |
| Sudden bursts | Rate limits | Queue, or autoscaling |
| Photos, video and large files | Object storage, uploaded directly with signed URLs | CDN in front of it |
| Static files or distant users | CDN | Additional regions |
| Search across text | Database full-text search | Dedicated search engine |

Further rules:

- Move sessions and uploads out of app servers before adding a second one.
- Use health checks, so the load balancer stops sending traffic to broken servers.
- Give every outside call a timeout. Retry only safe operations, a few times, with growing random delays.
- Start with one deployable application. Split out a service when it needs separate scaling, isolation or ownership.
- Go multi-region only if the availability target, latency or law requires it.
- When availability and consistency conflict, decide feature by feature. A payment and a like counter need different answers.

## Examples

### Capacity estimate

A link shortener with 1 million new links and 100 million redirects per day:

```python
SECONDS_PER_DAY = 86_400
PEAK_FACTOR = 5  # assumption: traffic is uneven

writes_per_day = 1_000_000
reads_per_day = 100_000_000
bytes_per_link = 500
years = 5

average_writes = writes_per_day / SECONDS_PER_DAY
average_reads = reads_per_day / SECONDS_PER_DAY
peak_reads = average_reads * PEAK_FACTOR
storage_gb = writes_per_day * 365 * years * bytes_per_link / 1e9

print(f"Writes: {average_writes:.0f}/s average")
print(f"Reads: {average_reads:.0f}/s average, {peak_reads:.0f}/s peak")
print(f"Storage after {years} years: {storage_gb:.0f} GB before indexes and copies")
```

Result: about 12 writes per second, 1,157 reads per second on average, 5,787 at peak, and 912 GB.

What the numbers say:

- Writes are light, so one primary database is enough.
- Reads repeat heavily and links rarely change, so a cache should absorb most of them.
- The app servers hold no state, so run at least two behind a load balancer for availability.
- Partitioning isn't needed on day one. Revisit it as storage nears what one machine can manage.

```text
Browser -> Load balancer -> App servers (2+) -> Cache -> Database primary
                                                              |
                                                       Standby + backups
```

If the cache fails, all redirects hit the database. Check that it survives peak load, or limit traffic while the cache refills.

### Rate limiter

A token bucket allows short bursts and limits the long-run rate:

```python
import time


class TokenBucket:
    def __init__(self, capacity, refill_per_second, clock=time.monotonic):
        self.capacity = capacity
        self.refill_per_second = refill_per_second
        self.clock = clock
        self.tokens = capacity
        self.updated_at = clock()

    def allow(self):
        now = self.clock()
        earned = (now - self.updated_at) * self.refill_per_second
        self.tokens = min(self.capacity, self.tokens + earned)
        self.updated_at = now
        if self.tokens < 1:
            return False
        self.tokens -= 1
        return True
```

This works inside one single-threaded process. Add a lock for threads. With several servers, keep the bucket in a shared store and update it atomically.

## Common mistakes

- Starting with microservices, a message broker and Kubernetes for a product with no users.
- Planning for average load and forgetting the peak.
- Mixing up bits and bytes, or requests per day and per second.
- Drawing one box labeled "database" with no thought about its access patterns.
- Leaving a single point of failure unmentioned.
- Retrying without limits, which turns a slow service into a dead one.
- Presenting one design as perfect. Every choice has a cost, so state it.

## Verification checklist

- [ ] Every requirement can be traced through the design.
- [ ] Average load, peak load, storage and bandwidth are estimated, with assumptions listed.
- [ ] Each component maps to a requirement or a number.
- [ ] Single points of failure are removed or knowingly accepted.
- [ ] Failure behavior is described for every dependency.
- [ ] Monitoring, rollback and backups are covered.
- [ ] The main alternatives and trade-offs are explained.
- [ ] The next scaling step has a clear trigger.

## Output

Give the requirements and assumptions, estimates, a text diagram, the data model and API, the main request flows, bottlenecks and failures, operations (monitoring, rollback and backups), trade-offs, and the growth path. Keep each section to a few lines unless the user wants more detail.

## Example invocation

`/system-design design a photo sharing backend for 50,000 daily users with a team of two`

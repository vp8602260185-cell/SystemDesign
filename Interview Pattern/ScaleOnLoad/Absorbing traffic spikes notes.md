# Absorbing Traffic Spikes: Revision Notes

> **Note:** These notes are written from general system design knowledge, **not** from the AlgoMaster page (that lesson is behind a paywall). Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. The problem

- Normal traffic fits capacity, then a spike (ticket sale, flash sale, breaking news, viral post, product launch, marketing email, retry storm) multiplies load many times within seconds.
- Failure mode if unprepared: queues build, latency rises, timeouts trigger **retries**, retries add more load, and the system collapses (**cascading failure** / **retry storm**).
- Goal: stay up and protect the core, even if some users get slower or degraded service.

## 2. Types of spikes (ask which one)

| Type | Example | Predictable? |
|---|---|---|
| Scheduled | Ticket sale at 10:00, Black Friday | Yes, can pre-scale |
| Unscheduled | Viral post, breaking news | No, must react fast |
| Self-inflicted | Cache expiry stampede, retry storm, cron jobs all firing at :00 | Preventable |
| Read spike | Everyone loading the same page | Cache/CDN friendly |
| Write spike | Everyone buying/booking at once | Harder, needs queues and limits |

## 3. Big picture: the toolbox

1. **Reduce** load reaching the origin (CDN, caching, static pages).
2. **Smooth** load over time (queues, buffering).
3. **Limit** load (rate limiting, waiting rooms).
4. **Shed** load when overloaded (drop low-priority work).
5. **Add capacity** (autoscaling, pre-scaling).
6. **Degrade gracefully** (turn off non-essential features).
7. **Isolate failures** (timeouts, circuit breakers, bulkheads).

## 4. Reduce load at the edge

- **CDN:** serve static and public content near users; origin never sees most requests.
- **Caching:** cache-aside, short TTLs, request coalescing for hot items (see read traffic notes).
- **Static fallback pages:** pre-render the event page as static HTML so the spike hits the CDN, not the app servers.
- **Request coalescing:** many identical in-flight requests share one backend call.
- Best first answer for read-heavy spikes.

## 5. Queue-based load leveling (smooth writes)

- Put a **queue** (Kafka, SQS) between the app and the database.
- App enqueues and replies fast; **consumers** drain at a steady rate the DB can handle.
- Queue grows during the spike, drains afterward. Acts as a **shock absorber**.
- Trade-offs:
  - Delayed visibility (async result, so use "order received" then notify or poll).
  - **At-least-once** delivery means duplicates, so make consumers **idempotent**.
  - Backlog can grow forever if consumers are slower for too long. Monitor **consumer lag**.
  - Need **backpressure** and a bounded queue (reject or slow producers when full).
- Use **dead-letter queues** for messages that repeatedly fail.

## 6. Rate limiting and throttling

- Cap requests per user, IP, API key, or globally.
- Protects the system from abuse, buggy clients, and noisy neighbours.
- Return **HTTP 429 Too Many Requests** with a `Retry-After` header.
- Common algorithms:

| Algorithm | Idea | Notes |
|---|---|---|
| Token bucket | Tokens refill at a steady rate; each request spends one | Allows short bursts, most common |
| Leaky bucket | Requests drain at a fixed rate | Smooths output, no bursts |
| Fixed window counter | Count per time window | Simple, but allows 2x burst at window edges |
| Sliding window | Rolling count | More accurate, more memory |

- Distributed rate limiting needs shared state (e.g. Redis) or approximate local limits.
- Clients should use **exponential backoff with jitter** on 429s and 5xx (prevents synchronized retries).

## 7. Virtual waiting room (admission control)

- Used for ticketing and flash sales: users get a queue position and are let in at a controlled rate.
- Keeps the **checkout path** within capacity while users wait on a cheap static page.
- Fairness and abuse concerns: bots, multiple tabs, queue-jumping. Use tokens/signed admission cookies.
- Trade-off: better stability, worse perceived experience for those waiting.

## 8. Load shedding

- When overloaded, **reject some requests early and cheaply** rather than failing all of them slowly.
- Shed by priority:
  - Keep: checkout, payments, login.
  - Drop first: recommendations, analytics, thumbnails, background syncs.
- Reject at the edge (load balancer / API gateway) before expensive work is done.
- Fast failure beats timeouts: a quick 503 frees resources, a hanging request holds them.

## 9. Autoscaling (and its limits)

- Add instances based on CPU, request rate, queue depth, or latency.
- Limits for spikes:
  - **Startup delay:** new instances take seconds to minutes to boot and warm up (JIT, caches, connections).
  - Spikes can arrive faster than scaling reacts.
  - The **database often cannot scale as fast** as stateless app servers.
  - Scaling can be capped by quotas or downstream limits.
- Mitigations:
  - **Pre-scale** (scheduled scaling) for known events.
  - Keep **headroom** (over-provision some buffer).
  - Warm pools of pre-initialized instances.
  - Scale on **leading indicators** (queue depth, request rate), not just CPU.
  - Stateless services scale easily; stateful ones need sharding/replicas.
- Serverless can absorb bursts but has concurrency limits and cold starts.

## 10. Graceful degradation

- Under stress, **turn off non-essential features** to protect the core flow:
  - Serve cached or stale data.
  - Disable personalization, search suggestions, live counters.
  - Show approximate counts instead of exact.
  - Switch to read-only mode for parts of the system.
- Use **feature flags** to toggle quickly without deploys.

## 11. Protecting dependencies and isolating failures

- **Timeouts** on every remote call (no unbounded waits).
- **Circuit breaker:** after repeated failures, stop calling the failing dependency for a while (closed, open, half-open), failing fast instead of piling up.
- **Bulkheads:** separate thread/connection pools per dependency so one slow service does not exhaust everything.
- **Connection pooling** and limits on DB connections (too many app instances can overwhelm the DB).
- **Retry budgets:** limit retries so they do not multiply load.

## 12. Spike-specific pitfalls

| Pitfall | Fix |
|---|---|
| **Cache stampede** when a hot key expires | Lock/single-flight rebuild, TTL jitter, background refresh |
| **Retry storm** | Exponential backoff + jitter, retry budgets, circuit breakers |
| **Thundering herd** on recovery (everyone reconnects at once) | Jittered reconnects, gradual ramp-up |
| **Hot key / hot shard** | Key copies, split counters, local caches |
| **DB connection exhaustion** | Connection pooling, limits, queue in front |
| **Synchronized cron jobs** at :00 | Add random offsets |
| **Overselling inventory** under concurrency | Atomic decrement, reservation with expiry, serialized processing per item |

## 13. Example: flash sale / ticket on-sale

1. **CDN + static page** serves the event info; countdown runs client-side.
2. **Virtual waiting room** admits users at a controlled rate.
3. **Rate limiting** per user/IP at the API gateway; bots filtered.
4. **Inventory in Redis** with atomic decrement to reserve stock quickly.
5. **Queue** takes confirmed orders; consumers write to the DB at a steady pace (idempotent via order ID).
6. **Reservation with expiry** (e.g. hold a seat for a few minutes).
7. **Autoscaling pre-warmed** before the start time; load tested in advance.
8. **Load shedding / degradation:** disable recommendations and non-essential features during the peak.
9. **Async confirmation** (email/notification) instead of blocking the request.

## 14. Capacity thinking (interview math)

- Estimate **peak vs average**: peak is often 3-10x average, flash events can be 100x+.
- Example: 1M users hit at once, 10% try checkout in the first minute = 100k requests / 60 sec = about 1,700 requests/sec to checkout. If the DB handles about 2k writes/sec, it is borderline, so add a queue and rate limit.
- Decide whether to **provision for peak** (costly, safe) or **absorb with queues/limits** (cheaper, adds delay).

## 15. Interview approach (step by step)

1. **Clarify:** expected peak, how fast it ramps, is it scheduled, read or write heavy, what is critical to protect, can users wait or be rejected?
2. **Estimate** peak load vs normal capacity.
3. **Cut load at the edge:** CDN, caching, static pages.
4. **Smooth with queues** for writes; make consumers idempotent.
5. **Control admission:** rate limiting, waiting room.
6. **Protect the core:** load shedding, graceful degradation, circuit breakers, timeouts.
7. **Scale:** pre-scale for known events, autoscale on leading indicators, note DB limits.
8. **Cover failure and edge cases:** retry storms, stampedes, hot keys, overselling.
9. **State trade-offs:** latency vs availability vs consistency vs cost.

---

## Quick-recall cheat sheet

- Spike handling = **reduce, smooth, limit, shed, scale, degrade, isolate**.
- Reads: **CDN + cache**. Writes: **queue + rate limit + idempotency**.
- Autoscaling is **too slow alone**: pre-scale and keep headroom. The DB scales slowest.
- **Token bucket** is the go-to rate limiter; return **429 + Retry-After**.
- Clients: **exponential backoff + jitter**, or retries become a storm.
- **Shed low-priority work early**; fail fast instead of timing out slowly.
- **Circuit breakers, timeouts, bulkheads** stop one slow dependency from taking everything down.
- Waiting rooms trade experience for stability.
- Watch for **stampedes, thundering herds, hot keys, connection exhaustion, overselling**.
- Always state what you protect (checkout, payments) and what you sacrifice (recommendations, exactness, speed).

---

## My Notes / Questions

-
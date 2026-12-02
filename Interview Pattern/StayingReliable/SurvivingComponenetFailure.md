# Surviving Component Failures: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall (only the intro was visible), so these notes are written mainly from **general system design knowledge**. From the page itself I could confirm only the framing: servers crash, databases become unavailable, networks drop requests, and downstream services go down; a well-designed system expects this and keeps working or degrades gracefully; the lesson covers techniques to contain failures and stop one broken service from taking down everything else; and in interviews you will usually be asked what happens when a part of your design goes down. Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. The mindset

- **Failure is normal, not exceptional.** At scale something is always broken (disks, nodes, networks, deployments, dependencies).
- Goals: **avoid single points of failure**, **detect failures fast**, **contain the blast radius**, **recover automatically**, and **degrade gracefully** instead of failing completely.
- Interview habit: for every box in your diagram, ask "**what if this dies?**"

## 2. Types of failures

| Failure | Example |
|---|---|
| **Crash** (fail-stop) | Process or server dies |
| **Hardware** | Disk, NIC, power, rack, whole data center |
| **Network** | Packet loss, partition, high latency, DNS failure |
| **Slow / degraded** ("gray failure") | Node responds, but very slowly. Often **worse than a crash** |
| **Overload** | Too much traffic, resource exhaustion (threads, memory, connections) |
| **Software bug / bad deploy** | Memory leak, bad config, poisoned message |
| **Dependency failure** | Third-party API or downstream service down |
| **Data corruption / human error** | Bad migration, accidental deletion |
| **Correlated failure** | Same bug or same zone takes down many nodes at once |

> Slow is often worse than dead: a dead node is detected and skipped, a slow node holds connections and threads and drags everything down.

## 3. Key vocabulary

- **Availability** = uptime fraction. 99.9% ("three nines") = about 8.8 hours of downtime/year; 99.99% = about 52 minutes/year; 99.999% = about 5 minutes/year.
- **SPOF** (single point of failure): one component whose failure takes down the system.
- **Redundancy:** multiple copies of components or data.
- **Failover:** switching to a standby when the active one fails.
- **Blast radius:** how much is affected by one failure.
- **Graceful degradation:** reduced functionality instead of total outage.
- **RTO** (recovery time objective): how long recovery may take. **RPO** (recovery point objective): how much data loss is acceptable.
- **Fail fast** vs **fail safe** (fail open vs fail closed).

## 4. Eliminate single points of failure

| Component | Redundancy approach |
|---|---|
| **App servers** | Multiple instances behind a **load balancer** (stateless) |
| **Load balancer** | Multiple LBs (active-active or active-passive), DNS or anycast in front |
| **Database** | **Primary + replicas** with automatic failover; or multi-leader / leaderless |
| **Cache** | Cluster with replicas; app must work (slower) if cache is down |
| **Message queue** | Replicated brokers (e.g. Kafka replication factor 3) |
| **Storage** | Replicated or erasure-coded across disks, racks, zones |
| **Infrastructure** | Spread across **availability zones** (and regions for DR) |

- Even the "reliable" extras can be SPOFs: DNS, config service, auth service, the load balancer, the failover mechanism itself.
- Redundancy only helps if failures are **independent**: spread copies across racks, zones, and regions.

## 5. Making servers resilient

- **Stateless services:** any instance can handle any request; losing one is harmless. Keep state in DBs, caches, or sessions stores.
- **Health checks:** LB probes instances and removes unhealthy ones from rotation.
  - **Liveness** (is the process alive?) vs **readiness** (can it serve traffic now?).
  - **Deep checks** (verify dependencies) can cause cascading removals if they are too strict; keep them careful.
- **Auto-healing:** orchestrators (Kubernetes, autoscaling groups) restart or replace failed instances.
- **Graceful shutdown / connection draining** during deploys.
- **Rolling, canary, blue-green deployments**, plus **fast rollback**, since bad deploys are a leading cause of outages.

## 6. Databases and failover

- **Replication:** primary handles writes, replicas copy data. If the primary dies, **promote a replica**.
- **Failure detection:** heartbeats, timeouts, a **consensus/coordination service** (ZooKeeper, etcd, Raft) to elect a new leader.
- **Sync vs async replication:**
  - **Async:** fast writes, but a failover can **lose recent writes** (replication lag) and has risk of split-brain.
  - **Sync (or quorum):** no committed data lost, but slower writes and lower availability if replicas are unreachable.
- **Split brain:** two nodes both believe they are primary. Prevent with **quorum/majority**, **leases**, and **fencing tokens**.
- **Quorum systems** (Cassandra, Dynamo-style): with N replicas, W write acks, R read acks, `R + W > N` gives strong overlap and survives some node failures.
- **Multi-AZ** deployments with automatic failover; **backups + point-in-time recovery** for corruption or human error (replication copies mistakes too).

## 7. Timeouts

- Every network call needs a **timeout**; otherwise a hung dependency holds threads forever.
- Choose timeouts from observed latency (e.g. a bit above p99), not guesses.
- Use **deadline propagation**: pass the remaining time budget down the call chain so downstream services stop wasted work.
- Total timeout budget across retries must fit the user-facing limit.

## 8. Retries (done carefully)

- Retry **transient** failures (timeouts, 503, connection reset), not permanent ones (400, 404).
- Use **exponential backoff + jitter** (randomness) so clients do not retry in sync.
- Cap the **number of retries** and use a **retry budget** (e.g. retries limited to about 10% of traffic).
- **Retry at one layer only.** Retrying at every layer multiplies load (3 layers x 3 tries = 27 calls).
- Only retry **idempotent** operations, or use **idempotency keys** so duplicates are safe (see deduplication notes).
- **Retry storms** can turn a small blip into an outage.

## 9. Circuit breaker

- Wraps calls to a dependency and tracks failures.

| State | Behavior |
|---|---|
| **Closed** | Calls pass through normally; failures are counted |
| **Open** | Failure rate too high: calls **fail immediately** (no waiting) for a cool-down period |
| **Half-open** | Allow a few trial calls; success closes it, failure re-opens it |

- Benefits: stops wasting resources on a dead dependency, gives it room to recover, and **fails fast**.
- Pair with a **fallback** (cached data, default value, degraded feature).
- Tune thresholds (error %, minimum request volume, cool-down) to avoid tripping on noise.

## 10. Bulkheads (isolation)

- Named after ship compartments: **a failure in one part should not sink the whole system**.
- Techniques:
  - Separate **thread pools / connection pools / semaphores** per dependency so one slow service cannot use up all threads.
  - Separate **instance pools** or **queues** per customer tier or feature (critical vs non-critical).
  - **Cell-based architecture:** split users into independent cells (each a full copy of the stack); a failure affects one cell only.
  - **Shuffle sharding:** each customer gets a random subset of servers, so a "poison" customer impacts few others.
- Isolate by **tenant**, **feature**, **region**, and **priority**.

## 11. Load shedding, rate limiting, backpressure

- When overloaded, **reject excess or low-priority work early** instead of failing everything slowly.
- **Rate limiting** and **admission control** at the edge.
- **Backpressure:** propagate "slow down" upstream (bounded queues, reject when full), not unbounded buffering.
- **Priority queues:** protect critical traffic (payments) over optional (analytics, recommendations).
- Overload often causes **cascading failure**: one service slows, callers pile up, they slow, and so on. Timeouts, circuit breakers, and shedding break the chain.

## 12. Graceful degradation and fallbacks

- Keep the **core function** working while turning off extras:
  - Serve **stale cached data** if the DB or service is down.
  - Show **default or generic** content (e.g. popular items) when personalization fails.
  - **Read-only mode** when writes are unavailable.
  - Skip non-essential calls (recommendations, ads, analytics).
- Use **feature flags** to disable features quickly.
- **Fail open vs fail closed:**
  - Fail open (allow): rate limiter or feature flag service down, so keep serving.
  - Fail closed (deny): auth or payment verification down, so do not risk it.
- Decide per component and say it explicitly in interviews.

## 13. Asynchronous decoupling

- Use **queues** between services so a downstream outage does not fail the user request. The queue buffers work until the consumer recovers.
- **Durable queues** with replication; **dead-letter queues** for poison messages; **idempotent consumers** (at-least-once delivery means duplicates).
- Use the **outbox pattern** to avoid losing events when the DB write succeeds but the publish fails.
- Trade-off: eventual consistency and delayed results.

## 14. Multi-AZ and multi-region

- **Multi-AZ:** survive a data center failure; low latency between zones; standard baseline.
- **Multi-region:** survive a whole region outage; higher cost, cross-region latency, data replication challenges (conflicts, consistency).
- Modes:
  - **Active-passive** (hot, warm, or cold standby): simpler, slower failover, wasted capacity.
  - **Active-active:** better utilization and faster failover, harder data consistency.
- DNS failover or global load balancing needs **health checks** and sensible TTLs.
- Test failover regularly; an untested failover often does not work.

## 15. Detect, observe, recover

- **Monitoring:** the "golden signals" (latency, traffic, errors, saturation); SLIs/SLOs; alerts on symptoms users feel.
- **Distributed tracing and structured logs** to find which component is failing.
- **Chaos engineering** (Chaos Monkey): deliberately kill instances or inject latency to prove resilience.
- **Runbooks, on-call, post-mortems** (blameless).
- **Backups** with tested restores (a backup you never restored is a guess); **disaster recovery** plans with defined RTO/RPO.

## 16. Common failure patterns

| Pattern | Why it hurts | Defense |
|---|---|---|
| **Cascading failure** | One failure overloads the next component | Timeouts, circuit breakers, load shedding, bulkheads |
| **Retry storm** | Retries multiply load | Backoff + jitter, retry budgets, one retry layer |
| **Thundering herd** on recovery | Everyone reconnects or refills the cache at once | Jitter, gradual ramp-up, request coalescing |
| **Slow dependency** | Threads and connections pile up | Timeouts, bulkheads, circuit breakers |
| **Split brain** | Two leaders accept writes | Quorum, leases, fencing tokens |
| **Poison message** | One bad message blocks or crashes consumers | DLQ, retry limits |
| **Bad deploy / config** | Correlated failure across the fleet | Canary, staged rollout, fast rollback |
| **Metastable failure** | System stays broken even after the trigger is gone (e.g. retries keep it overloaded) | Shed load, reset, cap retries |
| **Cache outage** | DB overwhelmed by sudden misses | Cache replicas, request coalescing, rate limits, warm cache |

## 17. Example: e-commerce checkout

| If this fails | Response |
|---|---|
| App server | LB health check removes it; other instances serve; autoscaler replaces it |
| Primary DB | Replica promoted (multi-AZ); app retries with backoff; brief write unavailability |
| Cache | Fall back to DB with rate limiting and request coalescing; accept higher latency |
| Recommendation service | Circuit breaker opens; show popular or default items; checkout unaffected |
| Payment provider | Timeout + circuit breaker; retry with **idempotency key**; fallback to a secondary provider or queue order as "pending payment" |
| Message queue consumer | Messages remain in the durable queue; consumers resume; idempotent processing prevents duplicates |
| Whole AZ | Traffic shifts to other AZs; capacity pre-provisioned for N-1 zones |
| Whole region | DNS/global LB fails over to the standby region (RTO/RPO accepted) |

## 18. Interview approach (step by step)

1. **List components** in your design and **find SPOFs**.
2. **Add redundancy:** multiple instances, replicated DB, multi-AZ, replicated queue.
3. For each critical component, state **what happens when it fails** and how fast you recover.
4. **Contain failures:** timeouts, retries with backoff, circuit breakers, bulkheads.
5. **Handle overload:** rate limiting, load shedding, backpressure.
6. **Degrade gracefully:** fallbacks, cached/stale data, disabling non-critical features.
7. **Protect data:** replication choices (sync vs async, RPO), backups, idempotency.
8. **Cover disasters:** multi-AZ/region, RTO/RPO, tested failover.
9. **Detect and learn:** monitoring, alerts, chaos testing, post-mortems.
10. **State trade-offs:** cost, complexity, consistency vs availability.

---

## Quick-recall cheat sheet

- **Assume everything fails.** For each box: "what if this dies?"
- **No SPOFs:** redundancy across **independent** failure domains (rack, AZ, region).
- **Stateless servers + LB health checks + auto-healing.**
- **Timeouts everywhere**; **retries with exponential backoff + jitter**, capped, at **one layer**, only **idempotent** ops.
- **Circuit breaker:** closed, open, half-open; fail fast with a fallback.
- **Bulkheads:** separate pools, cells, shuffle sharding, so one failure does not sink everything.
- **Load shedding + backpressure + rate limiting** to stop cascading overload.
- **Graceful degradation:** stale cache, defaults, read-only, disable non-critical features. Decide **fail open vs fail closed**.
- **DB failover:** replicas, leader election, beware **async replication loss** and **split brain** (quorum, fencing).
- **Queues decouple** services; use DLQs, idempotent consumers, outbox.
- **Multi-AZ baseline; multi-region** for DR (active-passive vs active-active).
- **Slow is worse than dead.** Watch **retry storms** and **metastable failures**.
- Know **RTO/RPO**; **test failover and restores**; use **chaos engineering**.
- Safe deploys: **canary, staged rollout, quick rollback**.

---

## My Notes / Questions

-
# Keeping Data in Sync: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall, and the text you pasted contains only the intro, so these notes are written mainly from **general system design knowledge**. From the intro itself I can confirm only the framing: most systems store the same data in several places, such as a database, a cache, and a search index, and all those copies must stay in sync when data changes; the lesson covers why data lives in several systems, why syncing is harder than it looks, and the main techniques, like change data capture and reconciliation; and it comes up in interviews because most real designs store the same data in more than one place. Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. The problem

- One piece of data (a product, a user profile, an order) often lives in **several stores**:

| Store | Why it holds a copy |
|---|---|
| **Primary database** | Source of truth, transactions |
| **Cache** (Redis, Memcached) | Fast reads |
| **Search index** (Elasticsearch) | Full-text search, filtering, ranking |
| **Data warehouse / lake** | Analytics, reporting |
| **Other services' databases** | Each microservice keeps what it needs locally |
| **CDN / edge** | Serve content near users |
| **Read replicas / other regions** | Scale and availability |
| **Materialized views / denormalized tables** | Precomputed query results |
| **Recommendation / ML feature stores** | Model inputs |

- When the source changes, every copy must eventually reflect it. If they drift, users see **stale, missing, or contradictory data**.

## 2. Why it is hard

- **Dual writes** (write to DB and to the other store from app code) are not atomic: one can succeed while the other fails.
- **Partial failures:** a crash between two writes leaves copies disagreeing.
- **Ordering:** updates can arrive **out of order**, so an old value overwrites a newer one.
- **Duplicates and retries** (at-least-once delivery).
- **Race conditions:** concurrent updates and cache fills can leave stale data.
- **Lag:** async propagation means copies are **temporarily inconsistent**.
- **Schema differences:** each store has a different shape, so data must be transformed.
- **Deletes** are easy to miss.
- **Bugs, outages, and backfills** cause drift over time that nobody notices.

> Core idea: pick **one source of truth**, treat everything else as a **derived copy**, and make propagation **reliable, ordered, and repairable**.

## 3. The dual-write problem

```
app -> write DB   (succeeds)
app -> write cache / search / queue   (fails or app crashes)
```

- Result: DB and the copy disagree, **permanently** unless something repairs it.
- Reversing the order has the same problem.
- Wrapping both in one transaction is not possible across different systems.
- Fix: **write once to the source of truth, then propagate changes from it** (outbox, CDC). Do not rely on application-level dual writes.

## 4. Techniques overview

| Technique | Idea | Consistency | Complexity |
|---|---|---|---|
| **TTL / expiry** | Copies expire and are reloaded | Stale up to TTL | Very low |
| **Cache invalidation on write** | Delete/update the cache entry after a DB write | Short staleness | Low |
| **Periodic batch sync / ETL** | Scheduled jobs copy changes | Minutes to hours stale | Low-medium |
| **Polling by timestamp** | Query `WHERE updated_at > last_sync` | Seconds to minutes | Low-medium; misses deletes, clock issues |
| **Transactional outbox** | Event row written in the same DB transaction, relayed to a broker | Seconds, reliable | Medium |
| **Change Data Capture (CDC)** | Read the DB's transaction log and stream changes | Near real time, reliable | Medium-high |
| **Event-driven / pub-sub** | Services publish domain events; others update their copies | Near real time | Medium |
| **Event sourcing** | The event log is the source of truth; state is derived | Strong audit, replayable | High |
| **Reconciliation** | Compare copies periodically and fix differences | Catches everything missed | Medium |

Real systems combine several: **CDC or outbox for the main flow + reconciliation as a safety net**.

## 5. Cache synchronization

- **Cache-aside:** read cache, on miss read DB and fill; on write **update DB then delete the cache key**.
- Why **delete** instead of update: updating the cache can race with another writer and leave an older value; deleting is safer (the next read reloads).
- Race to know: a reader gets the old value from the DB, a writer updates the DB and deletes the key, then the reader **fills the cache with the stale value**. Mitigations: short **TTL**, versioned values, **delayed double delete**, leases/CAS, or invalidation driven by **CDC** events.
- **Write-through:** write to cache and DB together; **write-behind:** write cache, flush later (risk of loss).
- Always use a **TTL** as a safety net, so a missed invalidation heals itself.

## 6. Transactional outbox pattern

1. In **one DB transaction**, update the business table **and** insert an event into an `outbox` table.
2. A **relay/publisher** (poller or CDC on the outbox) reads new rows and publishes to a **message broker** (Kafka).
3. Consumers (search indexer, cache invalidator, other services) apply the change.
4. Mark outbox rows as sent (or delete them).

- Solves the dual-write problem: the event exists **if and only if** the data change committed.
- Delivery is **at-least-once**, so consumers must be **idempotent**.
- Trade-off: extra table and relay, slight delay.

## 7. Change Data Capture (CDC)

- Reads the database's **write-ahead log / binlog / oplog** and turns each insert, update, and delete into an **event stream**, without changing application code.
- Tools: **Debezium** (with Kafka Connect), AWS DMS, Maxwell, native logical replication (Postgres), DynamoDB Streams, MongoDB change streams.
- Flow: `DB -> transaction log -> CDC connector -> Kafka -> consumers (search index, cache, warehouse, other services)`.

**Pros**
- Captures **every committed change**, including deletes, in **commit order** per row/partition.
- **No dual writes**; the app writes only to the DB.
- Low latency (near real time), low load on the source (reads the log, not the tables).
- Works for legacy apps and for **initial snapshot + ongoing changes** (backfill).

**Cons**
- Operational complexity (connectors, Kafka, schema changes).
- Events are **row-level** and tied to the DB schema (leaks internal structure; consider an outbox for clean domain events).
- Needs care with **schema evolution**, large transactions, and log retention.
- Ordering is guaranteed only **per key/partition**.

**Outbox vs CDC:** CDC on the **outbox table** gives clean domain events with reliability; CDC on business tables is simpler but exposes the raw schema.

## 8. Event-driven synchronization (between services)

- The owning service publishes events (`ProductUpdated`, `OrderPlaced`); other services subscribe and update their **local read models/replicas**.
- Benefits: decoupled, scalable, each service reads locally with no cross-service calls at request time.
- Needs: **idempotent consumers**, **ordering** (key by entity ID), **versioning**, **schema management** (Avro/Protobuf + schema registry), **replay** ability.
- Include in each event a **version/sequence number or timestamp** so consumers can ignore stale updates.

## 9. Ordering and idempotency

- **Per-key ordering:** partition the stream by entity ID (e.g. `product_id`) so all changes for one entity go to the same partition in order.
- **Version checks:** apply an update only if `event.version > stored.version`. Handles duplicates and out-of-order delivery.
- **Idempotent writes:** upserts, `PUT` semantics, "set to this value" rather than "increment by".
- **Deletes:** use **tombstones/soft deletes** so a late-arriving old update does not resurrect a deleted record.
- **Deduplicate** by event ID (see the duplicate processing notes).

## 10. Search index synchronization (common interview case)

- DB is the source of truth; Elasticsearch holds a **derived, denormalized** copy.
- Flow: DB change -> CDC/outbox -> Kafka -> **indexer** -> Elasticsearch.
- Use **external versioning** (`version = row version or timestamp`) so older updates cannot overwrite newer ones.
- **Reindexing / backfill:** build a **new index** from a DB snapshot while consuming live changes, then switch an **alias** to the new index (zero-downtime).
- Expect **seconds of lag** (and ES refresh interval); design the UX for it (show results from the DB for "my own recent changes" if needed).
- Handle **deletes** and **partial updates** explicitly.

## 11. Reconciliation (the safety net)

- Even with good pipelines, copies **drift** (bugs, missed events, outages, manual fixes). Detect and repair by **comparing source and copy**.

| Method | How |
|---|---|
| **Full comparison** | Scan both sides and diff; simple, expensive; fine for small data or off-peak |
| **Incremental / windowed** | Compare only records changed in the last N hours/days |
| **Checksums / hashes** | Compare hashes per range/partition/bucket; drill down only where hashes differ |
| **Merkle trees** | Hierarchical hashes to find differences efficiently (Cassandra/Dynamo anti-entropy) |
| **Counts and sampling** | Cheap sanity checks (row counts, random sample comparison) |
| **Anti-entropy repair** | Background process that syncs replicas |

- Repair actions: **re-publish** the event, **re-index**, **overwrite the copy from the source of truth** (the source wins), flag for review.
- Run on a **schedule**, alert on drift thresholds, and track a **sync lag / drift metric**.
- Tip: reconcile with **lag tolerance** (ignore recent changes still in flight).

## 12. Handling failures and replays

- **Consumer down:** broker retains events; consumer **resumes from its offset** (Kafka).
- **Poison messages:** retries with backoff, then a **dead-letter queue**; alert and fix.
- **Bug in a consumer:** fix, then **replay** events from the log or **rebuild the copy** from the source.
- **Initial load / new consumer:** take a **snapshot** and then switch to the change stream (CDC connectors do this: snapshot + streaming without gaps).
- **Schema changes:** backward-compatible changes, schema registry, versioned events, dual-read/write during migrations.
- **Idempotent rebuild:** derived stores should be **rebuildable at any time** from the source of truth. If not, they are not safe.

## 13. Consistency models and what to tell users

- Derived copies are usually **eventually consistent**; make that explicit.
- **Read-your-writes** needs care: after a user changes something, show it from the source/primary, or update local state optimistically, or wait for a version to propagate.
- Different data has different tolerance:

| Data | Tolerable staleness |
|---|---|
| Product price at checkout, inventory, balances | Little to none; read from the source of truth |
| Search results, recommendations, analytics | Seconds to minutes (or hours) |
| Cached profile info | Short TTL (seconds to minutes) |
| Reports/dashboards | Minutes to a day |

- Critical decisions (charging the price, checking stock) should **read the authoritative store**, not the derived copy.

## 14. Common pitfalls

| Pitfall | Why it hurts | Fix |
|---|---|---|
| **Dual writes** in app code | Silent divergence | Outbox / CDC |
| Treating the cache/index as a source of truth | Data loss if it is evicted or rebuilt | One source of truth, others are derived |
| **Out-of-order updates** overwrite new data | Stale values win | Versions, per-key ordering |
| **Missed deletes** | Ghost records in search/cache | Capture deletes (CDC), tombstones |
| Polling `updated_at` with clock skew or missed rows | Lost updates | Use CDC, or overlap windows + idempotency |
| No reconciliation | Drift accumulates unnoticed | Scheduled checks and repair |
| Non-idempotent consumers | Duplicates corrupt data | Upserts, dedup |
| Large backfills overloading the source | Production impact | Throttle, read replicas, snapshots |
| Tight coupling to DB schema via CDC | Breaking changes ripple | Outbox with domain events, schema registry |
| Unbounded lag | Users see old data too long | Monitor lag, autoscale consumers |

## 15. Example: product catalog

1. **Product service** owns the `products` table in PostgreSQL (source of truth); writes go only here.
2. A **transactional outbox** (or Debezium CDC) captures every committed change.
3. Changes flow to **Kafka**, partitioned by `product_id`.
4. Consumers:
   - **Search indexer:** upserts into Elasticsearch (external version = row version; deletes handled).
   - **Cache invalidator:** deletes the product's cache keys.
   - **Recommendation/analytics pipeline:** loads into the warehouse.
   - **Other services:** update their local read models.
5. Consumers are **idempotent**, ignore older versions, and use a **DLQ** for failures.
6. A **nightly reconciliation job** compares DB hashes and index counts per partition, repairs differences, and alerts on drift.
7. **TTL** on cache entries heals any missed invalidation.
8. **Reindexing** uses a new index + alias swap.
9. **Checkout** reads price and stock from the source DB, not from the cache or search index.

## 16. Trade-offs to state

| Decision | Benefit | Cost |
|---|---|---|
| Synchronous update of all copies | Always consistent | Slow, fragile, tightly coupled |
| Async (outbox/CDC) | Fast writes, decoupled, reliable | Eventual consistency, lag |
| CDC on tables | No app changes, complete capture | Schema coupling, ops overhead |
| Outbox | Clean domain events, atomic with the write | Extra table and relay, app changes |
| Polling | Simple | Latency, misses deletes, load |
| TTL only | Trivial | Stale up to TTL, thundering herds on expiry |
| Reconciliation | Fixes drift of any cause | Extra load, delayed detection |
| Event sourcing | Auditable, replayable | High complexity |

## 17. Interview approach (step by step)

1. **Identify the copies:** which stores hold the same data and why (cache, search, warehouse, other services).
2. **Name the source of truth** and treat the rest as derived.
3. **Call out the dual-write problem** and avoid it.
4. **Choose the propagation mechanism:** cache invalidation + TTL for caches; **outbox or CDC to a broker** for search, warehouse, and other services.
5. **Guarantee correctness of delivery:** at-least-once, **idempotent consumers**, **per-key ordering**, version checks, tombstones for deletes.
6. **Handle failures:** retries, DLQ, replay from the log, rebuild from the source.
7. **Add reconciliation** (hash/count comparisons, repair, alerts) as a safety net.
8. **State the consistency level** per data type and which reads must hit the source.
9. **Mention operational concerns:** lag monitoring, schema evolution, backfills (new index + alias swap).
10. **Summarize trade-offs** (freshness vs complexity vs cost).

---

## Quick-recall cheat sheet

- Same data in many places (DB, cache, search, warehouse, other services): **one source of truth, others derived**.
- **Never rely on dual writes.** Use **transactional outbox** or **CDC** to propagate from the source.
- **CDC** = stream the DB's transaction log (Debezium + Kafka); captures all changes incl. deletes, in order, with low load.
- **Outbox** = event row in the same transaction as the data change; relay publishes it; at-least-once.
- Caches: **update DB then delete the key**, plus a **TTL** safety net; beware the stale-fill race.
- Consumers: **idempotent**, **per-key ordered** (partition by entity ID), **version checks**, **tombstones** for deletes, **DLQ** for poison messages.
- Search index: external versioning, **reindex into a new index and swap an alias**.
- **Reconciliation** (hashes, counts, Merkle trees, anti-entropy) is the safety net; the source wins; alert on drift.
- Derived stores must be **rebuildable** from the source (snapshot + change stream).
- Everything async is **eventually consistent**; critical reads (price, stock, balance) go to the **source of truth**.
- Monitor **lag** and **drift**.

---

## My Notes / Questions

-
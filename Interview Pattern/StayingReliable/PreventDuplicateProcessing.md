# Preventing Duplicate Processing: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall (only the intro was visible), so these notes are written mainly from **general system design knowledge**. From the page itself I could confirm only the framing: networks fail, responses get lost, clients retry, and queues may deliver a message more than once, so the same request can reach a system multiple times; processing every retry as new could charge a payment twice or create an order twice; and the lesson covers why duplicates are common, how to make operations safe to repeat, and techniques to detect and remove duplicates. Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. The problem

- In distributed systems the **same request or message can arrive more than once**.
- If each copy is treated as new: **double charge, duplicate order, double email, wrong counts**.
- Where it matters most: payments, orders, inventory, notifications, counters, ledgers, anything with side effects.

## 2. Why duplicates happen

| Source | What happens |
|---|---|
| **Client retries** | Request times out or the response is lost; client or user (double-click, refresh) retries, but the server may have already processed it |
| **Load balancer / gateway / SDK retries** | Infrastructure retries automatically on failure |
| **At-least-once delivery** | Queues (SQS standard, Kafka consumers, RabbitMQ) redeliver if the ack is missing |
| **Consumer crash** | Worker processes the message, crashes **before acking**, so the message is redelivered |
| **Visibility timeout expiry** | Processing is slow, the message becomes visible again and a second worker picks it up |
| **Producer retries** | Producer does not get the ack and resends |
| **Rebalances / failover** | Consumer group rebalance or leader change replays messages |
| **Webhooks** | Providers (Stripe, etc.) resend events until they get a 2xx |
| **Reprocessing / replays** | Backfills, reruns of batch jobs, restoring from backups |
| **Same data from multiple sources** | Crawlers, ingestion pipelines, user re-uploads |

> The root cause: the **sender cannot tell whether a failed call actually succeeded** (the "two generals" uncertainty). Safe design assumes duplicates **will** happen.

## 3. Delivery semantics

| Semantics | Meaning | Risk |
|---|---|---|
| **At-most-once** | Send once, never retry | Messages can be **lost** |
| **At-least-once** | Retry until acked | **Duplicates** possible |
| **Exactly-once** (effect) | Each message affects state once | Hard; achieved in practice by **at-least-once + idempotent processing / deduplication** |

- True exactly-once delivery over an unreliable network is not possible; what systems offer is **effectively-once processing**.
- Most real systems choose **at-least-once + idempotency**.

## 4. Idempotency

- An operation is **idempotent** if doing it many times has the same effect as doing it once.
- Naturally idempotent: `SET balance = 100`, `DELETE item 42`, PUT replacing a resource, "mark order as shipped".
- **Not** idempotent: `balance = balance + 10`, `INSERT` without a unique constraint, "send email", `POST /orders`.
- Strategy: **make non-idempotent operations idempotent** with an idempotency key or a deduplication check.

## 5. Idempotency keys (the standard API pattern)

1. Client generates a **unique key** (UUID) per logical operation and sends it (e.g. `Idempotency-Key` header). Retries reuse the **same key**.
2. Server checks a store for the key:
   - **Not seen:** record the key (status `in_progress`), process, store the **result** with the key.
   - **Seen and completed:** **return the stored response** without reprocessing.
   - **Seen and in progress:** return 409 or wait (a concurrent duplicate).
3. Keys expire after a retention window (e.g. 24 hours to 7 days).

Important details:
- Store the key **atomically with the operation** (same DB transaction) or use an **atomic insert/claim**, so two concurrent requests cannot both pass.
- Also **store a hash of the request body**; the same key with a different payload should be rejected (client bug).
- Use a **unique constraint** on the key column so the database enforces uniqueness.
- Client-generated keys (not server-generated), because the point is to handle retries when the first response was lost.
- Stripe-style APIs work exactly like this.

Example (payment):
- `POST /payments` with `Idempotency-Key: abc123`. Network drops after charging. Client retries with the same key. Server finds `abc123` already completed and returns the **same charge result**, with no second charge.

## 6. Deduplication in message processing

**Idempotent consumer pattern:** each message carries a **unique message/event ID**; the consumer remembers processed IDs.

Options:

| Approach | How | Notes |
|---|---|---|
| **Processed-IDs table** | Insert `message_id` into a table with a **unique constraint**, **in the same transaction** as the business change. A duplicate insert fails, so skip it | Strongest; needs a DB transaction |
| **Redis `SET NX` with TTL** | `SET msg:id 1 NX EX 86400`. If it already existed, skip | Fast; but not atomic with the business write, so a crash window exists |
| **Natural idempotency** | Use upserts / `INSERT ... ON CONFLICT DO NOTHING`, state-based updates | Simplest when possible |
| **Version / sequence numbers** | Ignore updates with a version <= the current stored version | Handles duplicates **and** out-of-order delivery |
| **Broker features** | SQS FIFO dedup ID (5-minute window), Kafka idempotent producer, Kafka transactions | Limited scope; does not cover all duplicates |

Key rule: **the dedup check and the side effect must succeed or fail together.**
- Bad: do the work, then record the ID. A crash in between means the work happens twice on retry.
- Bad: record the ID, then do the work. A crash in between means the work never happens (lost).
- Good: **one transaction**, or make the side effect itself idempotent.

## 7. Ack/commit ordering

- **Ack after processing** (at-least-once): crash before ack means redelivery, so need idempotent processing.
- **Ack before processing** (at-most-once): crash after ack means message lost.
- Kafka: commit the offset **after** processing; or write offsets and results **atomically** (transactions or storing offsets in the same DB as the results).

## 8. Producer-side duplicates

- **Kafka idempotent producer:** broker deduplicates retries per producer using producer ID + sequence number (within a partition/session).
- **Kafka transactions:** atomic writes across partitions and offset commits (read-process-write exactly-once inside Kafka; external side effects still need idempotency).
- **Outbox pattern:** write the event to an `outbox` table in the **same transaction** as the business change; a relay publishes it. May publish twice, so consumers must still dedupe, but nothing is lost.
- **Inbox pattern:** consumer stores received message IDs in an `inbox` table in the same transaction as handling.

## 9. Database-level techniques

- **Unique constraints / unique indexes** on natural keys (order ID, external transaction ID, `(user_id, request_id)`).
- **Upsert:** `INSERT ... ON CONFLICT DO NOTHING/UPDATE` (Postgres), `INSERT IGNORE` / `ON DUPLICATE KEY UPDATE` (MySQL), conditional writes in DynamoDB (`attribute_not_exists`).
- **Conditional / compare-and-set updates:** `UPDATE ... WHERE status = 'pending'` so only one attempt wins.
- **Optimistic locking** with a version column.
- **State machines:** only allow valid transitions (`pending -> paid`), so a repeated "pay" has no effect once `paid`.

## 10. Concurrency: duplicates arriving at the same time

- Two identical requests may hit **different servers simultaneously**; a simple "check then insert" has a **race condition**.
- Fix with an **atomic operation**: unique-constraint insert, `SET NX`, conditional write, or a **distributed lock** (keyed by the idempotency key).
- Locks need **TTLs** and **fencing** to handle crashed holders; prefer database constraints over locks where possible.
- Handle the **in-progress** state: second request waits, retries later, or returns "processing" (HTTP 409/202).

## 11. Data deduplication (storage, pipelines, content)

Different flavor of the problem: **removing duplicate records or content**.

| Use case | Technique |
|---|---|
| **Exact duplicates** | Hash the content (SHA-256) and compare; store a hash index |
| **File/block dedup** (Dropbox, backup systems) | **Content-addressable storage**; chunk files, hash chunks, store each unique chunk once |
| **Near-duplicates** (web pages, documents) | **SimHash, MinHash + LSH**, shingling |
| **Stream dedup** (events, logs, clicks) | Windowed dedup by event ID in the stream processor (Flink/Spark state, with TTL) |
| **Huge scale, memory limited** | **Bloom filter** ("definitely new" vs "maybe seen"); cuckoo filters; HyperLogLog for counting uniques (not dedup itself) |
| **Web crawler URLs** | Normalize URLs, hash them, check against a seen-set or Bloom filter |
| **Record linkage / entity resolution** | Normalize fields, blocking keys, fuzzy matching |
| **Batch/warehouse** | `SELECT DISTINCT`, window `ROW_NUMBER()` to keep the latest, `MERGE` upserts |

- **Bloom filter trade-off:** no false negatives, **some false positives**. A "maybe seen" answer must be double-checked in the authoritative store, or you risk dropping legitimate items.
- **Window size:** dedup state cannot grow forever. Choose a time window (e.g. 24 h) and accept that duplicates arriving after it are not caught.

## 12. Choosing the dedup key

- **Client-generated unique ID** (UUID, request ID): best for API retries.
- **Business key** (order ID, transaction ID, `(user, item, date)`): when a natural identity exists.
- **Content hash:** when identical content should count as the same.
- **Pitfalls:**
  - Using **timestamps** or auto-increment IDs (differ across retries).
  - Using **too coarse** a key and dropping legitimate distinct events.
  - Using **too fine** a key (includes volatile fields) so duplicates slip through.
  - A key that is not **stable across retries**.

## 13. Retention and storage of dedup state

- Keep dedup records long enough to cover the **maximum retry/replay window** (client retry limits, queue retention, webhook retry period).
- Use **TTL** to bound storage (Redis expiry, DynamoDB TTL, scheduled cleanup).
- Estimate size: 1M requests/day x 7 days x about 100 bytes = about 700 MB, which is manageable in Redis or a DB.
- Trade-off: shorter TTL means less storage but a risk of reprocessing late duplicates.

## 14. Special cases

- **Webhooks:** verify signature, store the **event ID**, return 2xx quickly, process asynchronously; handle out-of-order events (use timestamps or version numbers).
- **Notifications/emails:** dedupe on `(user_id, notification_type, event_id)`; accept that exactly-once is impossible for external effects, so aim for "at most a few" and rate limit.
- **Payments:** pass the idempotency key to the **payment provider** too; reconcile with provider records; ledger entries unique by transaction ID.
- **Counters (likes, views):** dedupe by `(user_id, item_id)` unique constraint, or a set per item; for approximate counts, accept a small error.
- **Inventory:** use idempotent reservation per `(order_id, sku)` and conditional decrements.
- **Stream processing:** state-based dedup with TTL; checkpointing with exactly-once sinks (idempotent or transactional sinks).

## 15. Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Idempotency keys + store | Safe retries; strong guarantee | Extra storage, lookup latency, TTL management |
| DB transaction for dedup + effect | Strong correctness | Couples to one DB, limits throughput |
| Redis `SET NX` | Fast, simple | Not atomic with business writes; data loss on Redis failure |
| Bloom filter | Tiny memory, fast | False positives (needs a fallback check) |
| Longer retention | Catches late duplicates | More storage |
| At-least-once + idempotency | Simple and robust | Every consumer must be idempotent |
| Kafka/SQS built-in dedup | Little code | Limited window/scope, not end-to-end |

## 16. Example: payment API

1. Client generates `Idempotency-Key` for the checkout attempt.
2. API server does an **atomic insert** of `(key, request_hash, status='in_progress')` (unique constraint).
   - Key exists and completed: return the saved response.
   - Key exists and in progress: return 409 / retry later.
3. Server calls the **payment provider with the same idempotency key**.
4. In **one DB transaction**: create the payment/ledger entry (unique on provider transaction ID) and mark the key `completed` with the stored response.
5. Publish an event via the **outbox**; downstream consumers (email, shipping) **dedupe by event ID**.
6. Keys expire after about 24 hours to 7 days.
7. A reconciliation job compares the ledger with provider records to catch gaps.

## 17. Interview approach (step by step)

1. **Identify where duplicates can arise** (client retry, queue redelivery, webhooks, producer retry).
2. **State the delivery guarantee:** at-least-once is the realistic default, so processing must be **idempotent**.
3. **Pick the dedup key:** idempotency key from the client, or event ID, or a business key.
4. **Choose the mechanism:** unique constraint / processed-IDs table, atomic `SET NX`, conditional writes, or versioning.
5. **Make check + effect atomic** (same transaction, or idempotent effect); explain the crash window.
6. **Handle concurrency:** simultaneous duplicates and the in-progress state.
7. **Define retention/TTL** and size the dedup store.
8. **Cover external side effects** (payments, emails): pass idempotency keys downstream, use the outbox, reconcile.
9. **State trade-offs:** correctness vs latency vs storage; Bloom filters vs exact stores.

---

## Quick-recall cheat sheet

- Duplicates are **normal**: retries, lost responses, at-least-once queues, consumer crashes, webhooks.
- True exactly-once delivery is not possible; use **at-least-once + idempotent processing = effectively-once**.
- **Idempotent** = repeating has the same effect. Fix non-idempotent ops with **idempotency keys** (client-generated, stable across retries).
- Server flow: **claim key atomically, process, store result; on repeat return the stored result.** Reject the same key with a different payload.
- **Dedup check and side effect must be atomic** (one transaction, or idempotent effect). Not "do then record", not "record then do".
- Tools: **unique constraints, upserts, conditional writes, version numbers, state machines, Redis `SET NX` + TTL**.
- Message consumers: **processed-IDs (inbox) table**; ack **after** processing; producers use **idempotent producer / outbox**.
- Handle **concurrent duplicates** with atomic ops, not check-then-insert; handle the **in-progress** state.
- **Retention:** keep keys longer than the max retry/replay window; bound with TTL.
- Data dedup: content **hashes**, chunk-level dedup, **SimHash/MinHash** for near-duplicates, **Bloom filters** (false positives, so verify), windowed stream dedup.
- Avoid bad keys: timestamps, auto-increment IDs, keys that change between retries.
- Pass idempotency keys to **downstream providers** (payments); **reconcile** afterward.

---

## My Notes / Questions

-
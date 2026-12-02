# Fanning Out Updates: Revision Notes

> **Note:** These notes are written from general system design knowledge, **not** from the AlgoMaster page (that lesson is behind a paywall). Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. What is fanout?

- **Fanout** = one event (a post, a message, a price change) that must be delivered to **many recipients**.
- One write can create work for thousands or millions of users.
- Core question: **do the work when the content is created (write time), or when someone views it (read time)?**

## 2. Where this pattern shows up

| System | The fanout |
|---|---|
| News feed (Facebook, Instagram, Twitter/X) | A post goes into every follower's feed |
| Notifications | One event notifies many users (push, email, in-app) |
| Group chat / channels | A message goes to every member |
| Live events | A score update goes to millions of viewers |
| Pub/sub systems | A published event goes to all subscribers |
| Email newsletters, alerts | One send goes to a large list |

## 3. The two core strategies

### Fanout on write (push model)

- When a user posts, **immediately copy the post ID into each follower's precomputed feed** (usually a list in a cache like Redis).
- Reading the feed = one fast lookup of an already-built list.
- **Pros:** very fast reads, simple read path, good for read-heavy systems.
- **Cons:**
  - Writes are expensive: a user with 1M followers causes 1M feed writes.
  - Wasted work for **inactive users** who never open the app.
  - Delay before the post reaches all followers.
  - More storage (one entry per follower per post).

### Fanout on read (pull model)

- Store each post **once** under its author. When a user opens their feed, fetch recent posts from everyone they follow and **merge them** at read time.
- **Pros:** cheap writes, no wasted work, always up to date, less storage.
- **Cons:**
  - Slow reads: follows many accounts means many lookups plus a merge and sort.
  - Heavy read load at peak times.
  - Harder to meet low latency without caching.

### Comparison

| | Fanout on write (push) | Fanout on read (pull) |
|---|---|---|
| Work done | At post time | At view time |
| Read latency | Very low | Higher |
| Write cost | High (per follower) | Low (one write) |
| Storage | High (copies per follower) | Low |
| Wasted work | Inactive users | None |
| Freshness | Slight delay for big accounts | Always fresh |
| Bad case | Celebrity with millions of followers | User following thousands of accounts |

## 4. The celebrity problem

- Pure push breaks for accounts with **tens of millions of followers**: one post triggers tens of millions of writes, delays delivery, and spikes load.
- Also a **hot key** issue: a viral account's data becomes a hotspot.

## 5. The hybrid approach (the standard answer)

- **Normal users:** fanout on write (push) into followers' feeds.
- **Celebrities / high-follower accounts:** **do not fan out**. Store their posts once.
- At read time: take the user's precomputed feed (pushed posts) and **merge in recent posts from the celebrities they follow** (pull), then rank and return.
- Threshold example: accounts above roughly 100k-1M followers are treated as celebrities (tune from data).
- Variations:
  - Push only to **active** followers (recently logged in); pull for the rest.
  - Push to a limited number first, finish the rest in the background.

## 6. Architecture for fanout on write

1. User posts, and the **post service** saves it to the posts DB.
2. An event is published to a **queue** (Kafka, SQS).
3. **Fanout workers** consume the event, look up the author's followers (from the graph/follower service), and write the post ID into each follower's feed cache (e.g. Redis list/sorted set).
4. The **feed service** reads the precomputed list on request, **hydrates** it (fetches the actual post contents, author info, like counts), and returns it.

Key points:
- Store **post IDs** in feeds, not full posts (smaller, and updates/deletes apply in one place).
- Keep only the **latest N entries** per feed (e.g. 500-1000); older ones come from the DB on demand.
- Use a **sorted set** (score = timestamp or rank) or a capped list.
- Fanout is **asynchronous**: the poster gets a response without waiting for fanout to finish.

## 7. Scaling the fanout workers

- **Queue** absorbs bursts and decouples posting from delivery.
- **Partition/shard the fanout** across many workers: split a large follower list into **batches** (e.g. 1,000 followers per task) processed in parallel.
- **Batch writes** to the cache (pipelining) instead of one write per follower.
- **Prioritize:** deliver first to active/online users and close friends; others later.
- Handle **retries** safely: make writes **idempotent** (adding the same post ID twice has no effect).
- Monitor **fanout lag** (time from post to delivery) and queue depth.

## 8. Fanout for notifications and real-time delivery

- Push notification fanout: event goes to a queue, workers look up recipients and their device tokens, then call **APNs / FCM**; email goes through a mail provider.
- **Group chat:** small groups can fan out directly to each member; large channels use **pub/sub** (one publish, each connection server delivers to its connected members).
- **Live events (millions of viewers):** publish to a topic; connection servers subscribed to it push to their users. Use **SSE/WebSockets** for live delivery with **CDN/edge** help for scale.
- Combine with a **persistent store** so offline users catch up later (see real-time updates notes).
- Respect **user preferences** (mute, quiet hours, channels) and **rate limits** to avoid notification spam.

## 9. Ordering, consistency and edge cases

| Issue | Handling |
|---|---|
| **Ordering** in feeds | Sort by timestamp or ranking score; allow slight inconsistency |
| **Deleted posts** | Feeds hold IDs; skip missing/deleted IDs at hydration (lazy cleanup) |
| **Follow / unfollow** | On follow, backfill recent posts into the feed (or pull at read time). On unfollow, filter at read time or remove lazily |
| **Edits** | Because feeds store IDs, edits show up automatically after hydration |
| **Duplicate delivery** | Idempotent writes, dedupe by post ID |
| **Cold start** (new/inactive user) | Build the feed on demand using pull, then cache it |
| **Privacy changes** | Check permissions at read time as well as write time |
| **Failures** | Retry from the queue; feed can be rebuilt from the posts DB (pull) if the cache is lost |

## 10. Choosing the strategy (quick decision guide)

- **Read-heavy, followers mostly modest:** fanout on write.
- **Write-heavy or follower counts huge or highly skewed:** fanout on read, or hybrid.
- **Mixed (most real social systems):** **hybrid**.
- Very **low-latency reads required:** lean on precomputed feeds.
- **Small or private groups:** direct fanout is fine.
- **Huge broadcast (live events, celebrities):** pub/sub + pull + CDN.

## 11. Back-of-envelope example

- 300M daily users, each follows about 200 accounts, average user posts 2 per day.
- Pure push at average 200 followers: 600M posts/day x 200 = **120B feed writes/day** (about 1.4M/sec average). That is significant but spreadable across workers.
- A single celebrity with 50M followers posting 5 times a day: **250M writes for one account**, so exclude them from push and use pull merge.
- Feed storage: 300M users x 500 IDs x 8 bytes = about **1.2 TB** of IDs (small compared to post content).

## 12. Interview approach (step by step)

1. **Clarify:** who sees what, follower distribution, read vs write ratio, freshness and latency needs, ranking or chronological.
2. **Estimate** feed reads, posts per day, and average and max followers.
3. **Explain both strategies** (push vs pull) and their trade-offs.
4. **Propose the hybrid**, with a celebrity threshold.
5. **Sketch the pipeline:** post service, queue, fanout workers, feed cache, feed service with hydration.
6. **Handle scale:** batching, parallel workers, backpressure, active-user prioritization.
7. **Cover edge cases:** follows/unfollows, deletes, cold start, retries and idempotency.
8. **State trade-offs:** latency vs write cost vs storage vs freshness.

---

## Quick-recall cheat sheet

- **Fanout** = one event delivered to many recipients.
- **Push (on write):** fast reads, expensive writes, wasted work for inactive users.
- **Pull (on read):** cheap writes, slow reads, merge at read time.
- **Celebrity problem** breaks pure push. **Hybrid** = push for normal users, pull for celebrities, merge at read.
- Feeds store **post IDs** (capped), then **hydrate** at read time.
- Use a **queue + fanout workers**; make it **async**, **batched**, **idempotent**.
- Prioritize **active users**; backfill on follow; filter on unfollow and delete.
- Monitor **fanout lag**.
- Notifications: queue, workers, APNs/FCM. Large live broadcasts: **pub/sub + SSE/WebSocket + CDN**.
- Always state the **trade-off**: read latency vs write cost vs storage vs freshness.

---

## My Notes / Questions

-
# Coordinating Transactions Across Services: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall, and the text you pasted contains only the intro, so these notes are written mainly from **general system design knowledge**. From the intro itself I can confirm only the framing: placing an order can involve creating the order, charging the customer, and reserving inventory, each in a different service with its own database; the challenge is what happens when some steps succeed and another fails, leaving the system inconsistent; the lesson covers why this is hard and the main approaches, such as two-phase commit and sagas; and it comes up in interviews involving money, orders, or bookings. Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. The problem

- One business operation must update data in **several services or databases**.
- A single-database ACID transaction can no longer span them (each service owns its own DB).
- Failure in the middle leaves **partial results**.

Example: place an order.
1. Order service creates the order.
2. Payment service charges the card.
3. Inventory service reserves stock.

| What fails | Resulting inconsistency |
|---|---|
| Payment succeeds, inventory fails | Customer charged, no stock reserved |
| Inventory reserved, payment fails | Stock locked for an unpaid order |
| Order created, both later steps fail | Orphan order |
| Step succeeds but the **response is lost** | Caller thinks it failed, retries, causes duplicates |

## 2. Why it is hard

- **Partial failures:** any call can fail independently; crashes can occur between steps.
- **Unknown outcomes:** a timeout does not tell you whether the remote operation happened.
- **No shared transaction manager** across independently owned databases and services.
- **Network delays, retries, duplicates, reordering.**
- **Concurrency:** other requests see intermediate states.
- **Different technologies** (SQL, NoSQL, third-party APIs like payment gateways that you cannot enroll in a transaction).

## 3. ACID vs BASE (context)

- **ACID** (single DB): Atomicity, Consistency, Isolation, Durability.
- Across services we usually settle for **BASE**: Basically Available, Soft state, **Eventually consistent**.
- Key decision: **strong consistency (atomic, blocking)** vs **eventual consistency (available, needs compensation)**.

## 4. First, try to avoid distributed transactions

- **Keep related data in one service/database** (redraw service boundaries). If two things always change together, they may belong together.
- **Single-DB transaction** for everything that must be atomic; use async events for the rest.
- **Redesign the workflow** so some steps are not required to be atomic (e.g. "order pending", then confirm).
- **Use idempotent, retryable steps** and accept eventual consistency where the business allows.
- In interviews, say this first: distributed transactions are costly, so minimize them.

## 5. Two-Phase Commit (2PC)

A **coordinator** drives all participants to commit or abort together.

**Phase 1: Prepare (voting)**
- Coordinator asks every participant "can you commit?"
- Each participant does the work, writes to its log, **holds locks**, and replies **yes** or **no**.

**Phase 2: Commit / Abort**
- All voted yes: coordinator logs the decision and tells everyone to **commit**.
- Any voted no (or timed out): coordinator tells everyone to **abort**.

**Pros**
- **Atomic** across participants (all or nothing).
- Strong consistency, no compensation logic.

**Cons**
- **Blocking:** if the coordinator crashes after participants voted yes, they are stuck holding **locks** until it recovers (the "in-doubt" state).
- **Locks held across network round trips** reduce throughput and increase latency.
- **Coordinator is a single point of failure** (mitigate by replicating it).
- Participants must **support the protocol** (XA, database-level 2PC); most third-party APIs and many NoSQL/queue systems do not.
- Poor availability: all participants must be up; does not scale well across services or regions.
- Usually avoided in microservices; more common **inside** one database system or tightly coupled databases.

**Three-Phase Commit (3PC):** adds a pre-commit phase to reduce blocking, but assumes bounded network delays and is rarely used in practice.

## 6. Sagas (the standard microservices answer)

- A **saga** = a sequence of **local transactions**, one per service. Each commits immediately and publishes a result.
- If a step fails, run **compensating transactions** to **undo** the earlier steps (logically, not rollback).
- Gives **eventual consistency** with no global locks.

Example (order saga):

| Step | Action | Compensation |
|---|---|---|
| 1 | Create order (PENDING) | Cancel order |
| 2 | Reserve inventory | Release inventory |
| 3 | Charge payment | Refund payment |
| 4 | Confirm order (COMPLETED) | n/a |

- If step 3 (payment) fails: run compensations for steps 2 and 1 (release stock, cancel order).
- Compensations run in **reverse order**.

### Properties and requirements

- Compensations must be **idempotent** (may be retried) and must **eventually succeed** (retry until done).
- Steps should also be **idempotent** (safe to retry).
- Some actions are **not reversible** (email sent, item shipped, money paid out). Use **semantic compensation** (send a correction, issue a refund) or order the saga so risky/irreversible steps come **last**.
- Each step records its state, so the saga can **resume after a crash**.

### Saga ordering tip

- Put steps that **can fail or are hard to undo last** (e.g. charge payment late, after cheap reversible reservations). Use a **pivot transaction** (the go/no-go step; after it, remaining steps must succeed via retries).

## 7. Saga styles

### Choreography (event-driven, no central coordinator)

- Each service listens to events and emits its own.
- Flow: `OrderCreated` -> Inventory reserves, emits `InventoryReserved` -> Payment charges, emits `PaymentCompleted` -> Order completes. On failure, services emit `PaymentFailed`, so Inventory releases, Order cancels.

| Pros | Cons |
|---|---|
| Loose coupling, no central point | Hard to see the overall flow |
| Simple for few steps | Cyclic dependencies and "event spaghetti" as it grows |
| Naturally async | Hard to debug and monitor, hard to change |

### Orchestration (central coordinator)

- A **saga orchestrator** (or workflow engine) tells each service what to do and tracks state. It handles success, failure, retries, and compensation.

| Pros | Cons |
|---|---|
| Flow in one place, easy to understand, monitor, change | Orchestrator is an extra component (must be highly available) |
| Clear failure/compensation logic | Risk of centralizing too much logic; some coupling |
| Easier timeouts and retries | |

- Tools: **Temporal, Cadence, AWS Step Functions, Camunda, Netflix Conductor**.
- Rule of thumb: **choreography** for simple, few-step flows; **orchestration** for complex flows with branching, many steps, or strict monitoring needs.

## 8. 2PC vs Saga

| | 2PC | Saga |
|---|---|---|
| Consistency | Strong (atomic) | Eventual |
| Isolation | Locks held during the transaction | **None** (intermediate states visible) |
| Availability | Lower (blocking, all must be up) | Higher |
| Latency/throughput | Worse (locks, round trips) | Better |
| Failure handling | Abort/rollback | **Compensating actions** |
| Complexity | In protocol/infra | In app logic (compensations) |
| Third-party APIs | Usually impossible | Works |
| Typical use | Within a DB system, tightly coupled DBs, small scope | Microservices, long-running business flows |

## 9. The isolation problem in sagas

- Sagas lack the **I** in ACID: other transactions can see or act on **intermediate states** and may read data that is later compensated.
- Anomalies: **lost updates**, **dirty reads**, **non-repeatable reads**.
- Countermeasures:
  - **Semantic locks:** mark records with a status like `PENDING` so others know it is in flux.
  - **Commutative updates** (order does not matter, e.g. increments).
  - **Pessimistic ordering:** do risky steps last.
  - **Reread values** before updating; version checks (**optimistic locking**).
  - **Reservation pattern:** reserve (hold with expiry) instead of immediately deducting.

## 10. Supporting patterns (often needed alongside)

### Transactional outbox

- Problem: updating the DB **and** publishing an event are two operations; a crash between them loses the event or publishes a phantom event (**dual-write problem**).
- Fix: in **one local transaction**, write the business change **and** an event row in an `outbox` table. A relay/CDC process (Debezium) reads the outbox and publishes to Kafka.
- Gives **at-least-once** publication, so consumers must dedupe.

### Idempotency and deduplication

- Retries and redeliveries are certain, so every step needs **idempotency keys** or a processed-IDs table (see the duplicate processing notes).

### Inbox / idempotent consumer

- Consumer stores processed message IDs in the **same transaction** as its work.

### Retries, timeouts, dead-letter queues

- Retry transient failures with **backoff + jitter**; send poison messages to a **DLQ**; alert and allow manual repair.

### Timeouts and saga deadlines

- If a step never responds, a timeout triggers compensation (e.g. unpaid order canceled after 15 minutes; reservations expire via **TTL**).

### Saga state / log

- Persist saga state (current step, status) in a durable store so recovery after a crash can **resume or compensate**.

## 11. Other approaches

| Approach | Idea | Notes |
|---|---|---|
| **TCC (Try-Confirm/Cancel)** | **Try** (reserve resources), then **Confirm** (finalize) or **Cancel** (release) | Like 2PC at the application level; each service exposes three operations; reservations with expiry |
| **Reservation + confirmation** | Hold inventory/seats with a TTL, confirm after payment | Common in bookings (tickets, hotels) |
| **Event sourcing** | Store events as the source of truth; rebuild state; sagas react to events | Strong audit trail; more complexity |
| **Eventual consistency + reconciliation** | Let services drift; periodic jobs **compare and fix** (e.g. ledger vs payment provider) | Safety net for any approach |
| **Distributed database transactions** (Spanner, CockroachDB, Calvin/FaunaDB) | DB provides cross-shard ACID using consensus and clocks | Simple for the developer; higher latency and cost |
| **Single owner / "just use one DB"** | Co-locate data | Often the best answer if scale allows |

## 12. Failure scenarios to reason about

| Scenario | Handling |
|---|---|
| **Step fails cleanly** | Run compensations in reverse order |
| **Timeout (unknown outcome)** | Query the status or retry with the **same idempotency key**; do not assume failure |
| **Compensation fails** | Retry with backoff until it succeeds; alert; manual intervention path |
| **Orchestrator crashes mid-saga** | Persisted saga state lets a new instance resume |
| **Service crashes after commit but before publishing** | **Outbox** ensures the event is eventually sent |
| **Duplicate message** | Idempotent handlers / inbox table |
| **Out-of-order events** | Version/sequence numbers; state machine rejects invalid transitions |
| **Payment charged, but order record lost** | **Reconciliation** against the payment provider; refund or recreate |
| **Irreversible step already done** | Semantic compensation (refund, correction notice) |

## 13. Example: order placement with an orchestrated saga

1. Client calls `POST /orders` with an **idempotency key**.
2. Order service creates the order as `PENDING` and writes an outbox event in the **same transaction**.
3. **Orchestrator** starts the saga (persisted state).
4. **Reserve inventory** (with TTL hold). Success: continue. Failure: mark the order `REJECTED`, end.
5. **Charge payment** (pass the idempotency key to the payment provider).
   - Success: continue.
   - Failure: **compensate**: release inventory, mark the order `CANCELLED`, notify the user.
6. **Confirm order** (`CONFIRMED`), emit `OrderConfirmed`; shipping and notification services react.
7. Timeouts at each step; a periodic **reconciliation** job verifies orders vs payments vs inventory.

## 14. Choosing an approach (quick guide)

- Can the data live in **one DB**? Use a **local ACID transaction**.
- Need strict atomicity across a **few tightly coupled databases** and can accept blocking? **2PC / XA** or a distributed SQL database.
- Microservices, long-running business flows, third-party APIs? **Saga** (orchestration for complex flows, choreography for simple).
- Resource holds (seats, stock)? **Reservation / TCC** with expiry.
- Always add **idempotency, outbox, retries, and reconciliation**.

## 15. Trade-offs to state

| Decision | Benefit | Cost |
|---|---|---|
| 2PC | Atomic, strong consistency | Blocking, low availability/throughput, limited support |
| Saga | Available, scalable, works with any service | Eventual consistency, compensation logic, no isolation |
| Orchestration | Visible, controllable flow | Extra component, central logic |
| Choreography | Decoupled, simple at small scale | Hard to follow and debug as it grows |
| Reservations with TTL | Avoid overselling, auto cleanup | Held resources, tuning expiry |
| Reconciliation | Catches anything missed | Delay, extra jobs |

## 16. Interview approach (step by step)

1. **Clarify the operation** and which parts truly need atomicity. Can any services be merged?
2. **List the steps and failure points** (what if step N fails? what if the response is lost?).
3. **Decide the consistency need:** strong vs eventual; money and inventory are the usual strict ones.
4. **Propose the approach:** local transaction if possible; **saga** for microservices; mention 2PC and why you avoid it (blocking, availability).
5. **Define compensations** for each step and the **ordering** (risky or irreversible step last, pivot step).
6. **Orchestration vs choreography:** justify it.
7. **Make it reliable:** outbox, idempotency keys, retries with backoff, DLQ, persisted saga state, timeouts.
8. **Handle isolation:** pending states, reservations with TTL, semantic locks.
9. **Add reconciliation** as a safety net, plus monitoring and alerts for stuck sagas.
10. **State trade-offs** (consistency vs availability vs complexity).

---

## Quick-recall cheat sheet

- **Problem:** one operation across services with separate DBs; partial failure causes inconsistency.
- **First choice:** avoid it (keep data together, single-DB transaction).
- **2PC:** prepare then commit; atomic but **blocking**, locks held, coordinator SPOF, poor availability; rare in microservices.
- **Saga:** local transactions + **compensating actions** (reverse order); eventual consistency; no global locks.
- **Choreography** (events, decoupled, hard to trace) vs **Orchestration** (central coordinator, visible; Temporal, Step Functions).
- Sagas lack **isolation**; use **PENDING states**, reservations with TTL, semantic locks, versioning.
- Make everything **idempotent**; compensations must be retryable and eventually succeed.
- Put **irreversible or likely-to-fail steps last**; know the **pivot** step.
- **Outbox pattern** solves the dual-write problem; **inbox / dedupe** on the consumer side.
- **Timeout is not failure:** check status or retry with the same key.
- **Reconciliation** jobs catch what everything else misses.
- **TCC** = Try/Confirm/Cancel with reservations; **distributed SQL** (Spanner/CockroachDB) offers cross-shard ACID at a latency cost.

---

## My Notes / Questions

-
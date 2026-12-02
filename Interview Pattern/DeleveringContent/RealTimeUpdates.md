# Pushing Real-time Updates: Revision Notes

Source: AlgoMaster.io, System Design Interviews course (Interview Patterns > Delivering Content). Notes are condensed and in my own words.

---

## 1. Where this pattern shows up

| Category | Examples | What must be live |
|---|---|---|
| Messaging | WhatsApp, Slack | Messages, typing indicators, read receipts, online status |
| Location tracking | Uber, food delivery | Driver position on the map |
| Live feeds / notifications | Live comments, scores, notification counts | New items without refresh |
| Collaborative editing | Google Docs, Figma | Edits and cursors of other users |
| Fast-changing data, many viewers | Auction bids, stock prices, seat availability, leaderboards | Latest value |
| AI chat | ChatGPT-style apps | Response streamed word by word |

## 2. Why it is hard

- HTTP is **request-response**: the server cannot send anything unless the client asked.
- Every technique below is a different workaround for this.

## 3. Two parts of the problem

1. **Client <-> server communication:** polling vs SSE vs WebSockets.
2. **Backend routing:** getting an update to the specific server holding the recipient's connection (easy with one server, harder with hundreds).

Questions to ask in an interview:

| Question | Why it matters |
|---|---|
| Which direction does data flow? | One-way fits SSE; frequent two-way fits WebSockets |
| How fast must updates arrive? | A few seconds of delay makes polling acceptable |
| How many users connected at once? | Sizes the connection server fleet |
| Can an update be lost? | Chat messages no; typing indicator or old price yes |

## 4. Short polling

- Client asks on a fixed interval (e.g. `GET /messages?after=500` every 2 s).
- Pros: simplest, plain HTTP, no special infrastructure.
- Cons: wasteful (most responses empty), adds delay, drains phone battery.

| Poll interval | Worst-case delay | Requests/sec for 1M users |
|---|---|---|
| 1 s | 1 s | 1,000,000 |
| 2 s | 2 s | 500,000 |
| 30 s | 30 s | about 33,000 |

- Polling faster cuts delay but raises load. Polling slower cuts load but raises delay.
- Good for rare updates where a few seconds is fine (e.g. "is my file export done?").

## 5. Long polling

- Client sends a request, the server **holds it open** until data arrives or a timeout (about 30 s), then the client immediately sends the next request.
- Near-instant updates, far fewer empty responses, plain HTTP so it works through firewalls and proxies.
- Downsides:
  - Every update still costs a full HTTP request/response with headers.
  - **Gap risk:** a message arriving between the response and the next request could be missed. Fix: client sends the **last ID it received** (`after=501`) so the server returns everything newer.
- Server side: do not use one thread per waiting request (100k idle threads). Use **async / event-driven** servers where a waiting request is just a callback, triggered by a pub/sub message.

## 6. Server-Sent Events (SSE)

- Client opens **one HTTP connection**; the server keeps it open and streams events (`text/event-stream`).
- **One direction only** (server to client). Client-to-server actions use normal HTTP requests.
- **Automatic reconnection:** the browser's `EventSource` reconnects and sends `Last-Event-ID`. The server must **store recent events** to replay what was missed.
- Good for: live feeds, notifications, stock prices, dashboards, streamed AI responses.
- Limitations:
  - Text only (binary needs encoding such as Base64).
  - On HTTP/1.1 browsers allow only about 6 connections per domain (many tabs can hit this). Mostly solved by HTTP/2.
  - `EventSource` cannot set custom headers, so auth uses cookies or a short-lived token in the URL.

## 7. WebSockets

- Starts as an HTTP request with an `Upgrade` header; server replies **101 Switching Protocols**; the same TCP connection then carries **two-way** messages.
- Tiny per-message overhead (a few bytes).
- Best for: chat, multiplayer games, collaborative editing, trading, anything where the client sends as often as it receives.
- Downsides (connections are **stateful**):
  - Load balancer must support long-lived connections, pass the `Upgrade` header, and not kill idle connections early.
  - **Deploys disconnect users**; close a server's connections gradually, not all at once.
  - Client must write its own reconnect logic (the browser WebSocket API does not do it).

## 8. Comparison

| | Short polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Direction | Client asks | Client asks, server waits | Server to client | Both ways |
| Delay | Up to poll interval | Near instant | Near instant | Near instant |
| Overhead per update | Full HTTP request | Full HTTP request | Small text event | A few bytes |
| Reconnection | Next poll | Next request | Automatic in browser | You build it |
| Server state | None | Open requests | Open connections | Open connections |

## 9. Choosing the right approach

- Rare updates, delay OK: **short polling**.
- Mostly server-to-client: **SSE** (simpler to run than WebSockets).
- Frequent two-way traffic: **WebSockets**.
- Infrastructure that dislikes long-lived connections: **long polling** as a fallback.

| Use case | Approach | Why |
|---|---|---|
| File export status | Short polling | Rare, delay fine |
| Notifications, live scores, dashboards | SSE | One-way, auto reconnect |
| AI response streaming | SSE | One-way stream |
| Chat with typing indicators | WebSocket | Both sides send often |
| Games, collaborative editing | WebSocket | Frequent two-way |
| Restrictive corporate networks | Long polling | Plain HTTP passes proxies |

- Always justify the choice, e.g. "SSE because notifications only go server to client and the browser reconnects automatically", not just "WebSockets because it is real-time".

## 10. Connection servers (gateway)

- With SSE/WebSockets, only the server holding a user's connection can push to them.
- Use a **separate tier of connection servers** whose only job is holding connections and pushing updates. Business logic (saving messages, scores) lives in separate application services, so each tier scales independently.
- One server holds tens of thousands of connections (hundreds of thousands with tuning). 10M online users means a few hundred servers.
- The limit is **memory and open file handles**, not CPU (each connection holds a socket and buffers; raise the OS open-file limit). Size by **number of connections**, not requests/sec.

## 11. Routing an update to the right server

User A (server 1) messages user B (server 7). How does it reach server 7?

**Connection registry**
- On connect, store "user B is on server 7" in Redis. To send, look it up and forward to server 7.
- Entries need a **TTL** that the server keeps refreshing, so a crashed server's entries expire.
- Precise and controlled, but you must keep the mapping up to date.

**Pub/Sub**
- When B connects, server 7 **subscribes to B's channel**. Sender just publishes to that channel; the sender does not need to know which server.
- Works well for groups: every server with a user in the room subscribes to the room channel, one publish reaches all.

| | Registry | Pub/Sub |
|---|---|---|
| Sender must know the server | Yes (lookup) | No |
| Groups/rooms | One lookup per member | One publish per room |
| What you maintain | The mapping | Subscriptions per server |
| Good fit | Very large systems wanting more control | Most interview answers |

## 12. Disconnects and missed updates

- Connections drop constantly (Wi-Fi to mobile data, sleeping laptops, deploys).
- **Redis Pub/Sub does not store messages**; if nobody is subscribed, the message is lost.
- Fix: **save first, then send.**
  1. Store the update in the DB with an increasing **sequence number**.
  2. Publish it for live delivery.
  3. On reconnect, the client sends its **last seen sequence number**; the server returns everything after it from the DB.
- Details that make it reliable:
  - Client **ignores sequence numbers it already displayed** (a message can arrive both live and via catch-up).
  - **Heartbeats** (about every 30 s): an idle connection looks like a broken one, so if heartbeats stop, treat it as closed and reconnect.
- **Mobile background apps:** the OS closes connections to save battery. Use **APNs (Apple) / FCM (Firebase)** push notifications, then the app fetches missed messages from the DB when opened.

## 13. Reconnection storms

- A server with 50,000 users crashes, so all 50,000 reconnect at once, hitting other servers and the DB (catch-up queries). That can overload another server and cause a **chain reaction**.
- Fix: clients reconnect with **exponential backoff + random jitter** (e.g. random wait 0-1 s, then 0-2 s, then 0-4 s...).
- Planned restarts and deploys: **close connections gradually**.

## 14. Interview approach (step by step)

1. **Clarify:** data direction, concurrent users, latency needed.
2. **Pick the client-server mechanism** and justify it.
3. **Route updates** to the right connection server (pub/sub or registry).
4. **Avoid losing updates:** save first, send second, catch up using sequence numbers.
5. **Scale:** connection server fleet, and handle mass reconnects.

---

## Quick-recall cheat sheet

- Plain HTTP cannot push, so every approach is a workaround.
- **Short polling** = simple but wasteful. **Long polling** = hold request open. **SSE** = one-way stream, auto-reconnect. **WebSocket** = two-way, stateful.
- Choose by **direction** and **latency**. Justify the choice.
- Connection servers are sized by **open connections** (memory, file handles), not request rate.
- Routing: **pub/sub** (simpler, great for rooms) or **connection registry** (more control, needs TTLs).
- **Save to DB first, then publish.** Sequence numbers + catch-up on reconnect. Client dedupes.
- **Heartbeats** detect dead connections. **Push services (APNs/FCM)** reach backgrounded mobile apps.
- **Exponential backoff + jitter** prevents reconnection storms. Drain connections gradually on deploy.
- SSE replay needs the server to **store recent events**.

---

## My Notes / Questions

-
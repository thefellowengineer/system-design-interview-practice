# Concepts and named problems to build up

Each small question is built around one of these. The learner should come away able to recognize the problem, name it and explain it clearly.

**This is a starting set, not a limit.** Add other important problems that fit the learner's target role or come up in their answers, and invent more variants in different kinds of systems.

The variants matter: changing one fact often changes the right fix. Use them to check that the learner is reasoning and not repeating the last answer.

## Core problems

Introduce each of these with a small question. As soon as two are mastered, combine them while you keep introducing the others (see "Start small and build up" in `scenarios.md`). They fall into six groups. The order is a guide, so move between groups early instead of finishing one at a time.

| Problem | Group | What goes wrong | Fixes to reason about | Small variants |
| --- | --- | --- | --- | --- |
| **Cache stampede (thundering herd)** | Caching | A popular entry is missing and many requests go to the database at once. | One request refreshes while others get the old copy; refresh before expiry; random expiry times when many entries expire together. | One popular entry expires; thousands of entries loaded together expire together; the cache restarts empty. |
| **Hot key** | Caching | One key gets so much traffic that the cache node holding it is overloaded while the others are idle. | Copies of the key on several nodes; a short-lived local cache in the app servers. | A celebrity profile; a flash-sale product; one counter everyone writes to, where read copies don't help. |
| **Stale cache after a write** | Caching | The database changes but the cache keeps serving the old value. | Delete or update the entry on write; short expiry; versioned keys. | A price change; a removed permission, where stale is unsafe; a slow reader that puts an old value back after the delete. |
| **Lost update** | Contention | Two writers read the same value, both change it, and the second overwrites the first. | Atomic update; version check on write; row lock. | Two editors on one document; two servers adding to a counter; a form that saves the whole record. |
| **Check-then-act race (double booking)** | Contention | Two requests both pass a check before either one acts, so a limit is broken. | Conditional write; unique constraint; lock; reservation. | Last seat sold twice; the same username taken twice; two withdrawals that each pass the balance check. |
| **Starvation** | Contention | Some work never gets its turn, because other work keeps taking the shared workers. | Separate pools or reserved workers; per-customer limits; fair scheduling; raising the priority of work as it waits; time limits. | Hour-long exports fill every worker and quick jobs wait; one customer's 100,000 jobs block everyone else; low-priority work is never picked because urgent work keeps arriving. |
| **Pool exhaustion** | Contention | Every connection or thread in a fixed pool is taken, so requests wait or fail even though the database is healthy. | Hold connections briefly; no outside calls inside a transaction; right-sized pools or a shared pooler; a limit on waiting. | A transaction stays open during a payment call; scaling to 100 app servers exceeds the database's connection limit; a leak that never returns connections. |
| **Duplicate processing** | Queues and events | A retry or redelivery runs the same action twice. | Idempotency key; recording processed IDs together with the effect; naturally repeatable operations. | A payment retried after a timeout; a worker that crashes before acknowledging; a client that taps twice. |
| **Dual write** | Queues and events | Two systems must both be updated, and a crash between the two leaves them disagreeing. | Outbox in the same transaction; change data capture; reconciliation. | Order saved but its event never published; event published but the save fails; database and search index drift apart. |
| **No backpressure** | Queues and events | Work arrives faster than it's done, so the backlog, memory or delay grows without limit. | Bounded queue; rate limits; shedding low-value work; more workers, if the next system can take it. | A daily spike that drains too late; a queue that hides a permanent shortfall; more workers that overload the database. |
| **Retry storm** | Networking and security | Clients retry a struggling service and the extra load keeps it down. | Exponential backoff with random delay; retry limits or budgets; circuit breaker. | Everyone retries after exactly one second; three layers that each retry three times; a service that can't recover after a short outage. |
| **Cascading failure** | Networking and security | One slow dependency ties up threads or connections, and healthy features fail too. | Timeouts; separate pools; circuit breaker; a degraded response. | A slow recommendations service takes down checkout; a missing timeout; a health check that fails because of an optional dependency. |
| **Wrong delivery channel for updates** | Networking and security | Updates arrive too late, or the system pays for connections or polling it doesn't need. | Polling, server-sent events or two-way connections, based on who sends and how fast it must arrive. | Polling every second for something that changes hourly; two-way connections for one-way score updates; chat built on slow polling. |
| **Trusting the caller** | Networking and security | The API acts on a user or account ID from the request without checking it. | Identity from authentication; an ownership check on every access. | Changing the ID in a URL shows someone else's order; a price sent by the client; an internal endpoint reachable from outside. |
| **Index doesn't match the query** | Data | The database reads far more rows than it returns. | A composite index in the right column order; a covering index; a precomputed view. | Filter on one column and sort by another; an index on a yes/no column; so many indexes that writes slow down. |
| **Replication lag (reading your own writes)** | Data | A read from a replica misses a write that just happened. | Read from the primary after own writes; wait for a known position; accept and show staleness. | A saved profile shows the old value; a decision made on a lagging balance; two reads that go backwards in time. |
| **Consistent or available during a network split** | Data | Two sites can't talk, and the design hasn't decided whether to refuse requests or risk disagreement. | Decide per feature from what users need: refuse, serve stale, or accept and reconcile. | Booking a seat; showing a like count; a shopping cart that accepts changes in both regions. |
| **Hot partition** | Data | The partition key sends too much load to one partition, and adding partitions doesn't help. | A key with better spread; splitting only the heavy keys; checking what ordering or locality is lost. | Keyed by tenant with one huge tenant; keyed by date, so all writes hit today; keyed by country. |
| **Painful resharding** | Data | Adding a node with simple modulo hashing moves almost all the data or empties most of the cache. | Consistent hashing with virtual nodes; many fixed slots; gradual migration with checks. | Going from 4 to 5 cache nodes; a node that dies and dumps its load on one neighbor; moving live data while writes continue. |
| **Slow work inside the request** | Larger flows | The user waits on work that takes seconds or minutes, and timeouts lose it. | Accept after a durable save, run in the background, and expose status. | A report that times out; a video conversion; a confirmation returned before the job is safely stored. |
| **Half-finished workflow** | Larger flows | A multi-step action stops partway, leaving some steps done. | Saved state per step; repeatable steps; compensation. | Payment taken but no booking made; a refund step that also fails; a step that waits days for a person. |
| **Fan-out explosion** | Larger flows | One write must be copied to a huge number of readers. | Fan-out on read for the largest accounts; a mix of both; accepting delay. | A post from an account with millions of followers; a live-stream comment; a feed built entirely on read that becomes too slow. |
| **Single point of failure** | Larger flows | One component has no replacement, or its failover has never been tested. | Redundancy across failure domains; tested failover; a clear limit on data loss. | One database in one zone; two servers behind one load balancer; a standby that shares the same power or network. |
| **Large files through the app servers** | Larger flows | Uploads tie up app servers and restart from zero when they fail. | Direct upload to object storage with short-lived permission; resumable parts; edge delivery for downloads. | A 5 GB upload that drops near the end; a download-heavy file in one region; files stored inside database rows. |

## Further problems

Mix these in as small questions at any time, especially when they fit the learner's target role, and combine them like the core ones once mastered. Nobody has to finish this list.

| Problem | Area | What goes wrong | Fixes to reason about |
| --- | --- | --- | --- |
| **Deep pagination** | Interfaces | Page 10,000 makes the database skip everything before it, or items shift between pages. | Cursor-based pagination on a stable, unique order. |
| **N+1 requests** | Interfaces | A page makes one call for a list, then one more for every item. | Batching; a combined query; a response shaped for the screen. |
| **Missing or leaky rate limit** | Interfaces | One client overwhelms the service, or slips past the limit at the edge of a window or across servers. | Limits per identity; sliding window or token bucket; shared counters, and a choice for when they're unavailable. |
| **Breaking change** | Interfaces | A new response format breaks clients that can't update yet. | Additive changes; versioning; a period where both work. |
| **Reconnect storm** | Networking | A connection server restarts and all its clients reconnect at the same moment. | Random reconnect delay; gradual draining; resuming from the last event seen. |
| **Uneven load balancing** | Networking | Long-lived connections or uneven requests pile up on a few servers. | Balancing by active connections or load; rebalancing; avoiding needless stickiness. |
| **Distance to users** | Networking | Every request crosses the world, and faster servers don't help. | Edge delivery; regional copies; keeping data near its users; fewer round trips. |
| **Duplicated data drifts apart** | Data modeling | A value copied into many places is updated in only some of them. | One source of truth; updates driven by events; copying only what the reads need. |
| **Storage doesn't fit the access pattern** | Data modeling | The database is chosen by reputation, and the main query or write pattern fights it. | Start from access patterns, consistency and volume; compare log-structured and B-tree write and read costs. |
| **Text search by scanning** | Search | A wildcard search reads every row. | An inverted index, kept in sync and allowed to lag slightly. |
| **Cache outage** | Caching | The cache goes down and the database can't take the full load. | Load limits; gradual warm-up; a local fallback; knowing what the database can survive. |
| **Lost buffered writes** | Caching | Writes are confirmed from memory and vanish when the node dies. | Write through to durable storage first; accept the loss only for data that can bear it. |
| **Cache that rarely helps** | Caching | Low hit rate, because the wrong things are cached or the useful set doesn't fit. | Measure hit rate; change keys, size or eviction; remove the cache. |
| **Failover loses recent writes** | Consistency | A replica that was behind becomes the new primary. | Synchronous copies for critical data; a stated loss limit; reconciliation. |
| **Split brain** | Consistency | Two nodes both believe they're the leader and accept writes. | Majority agreement; leases with fencing; shutting out the old leader. |
| **Conflicting writes across regions** | Consistency | Two regions change the same record at once. | One home region per record; merge rules; keeping both versions for a decision. |
| **Deadlock** | Contention | Two transactions each hold what the other needs. | A consistent lock order; short transactions; timeout and retry. |
| **Stale lock holder** | Contention | A paused worker loses its lease, wakes up and writes anyway. | Fencing tokens checked by the storage; conditional writes. |
| **Contended row** | Contention | Correct locking, but everyone queues for the same row. | Splitting the balance or stock; batching; a queue per item. |
| **Abandoned reservation** | Contention | A held item is never released when the buyer leaves. | Expiring holds; a check at payment time; safe cleanup. |
| **Cross-partition query** | Partitioning | A common query asks every partition and waits for the slowest. | A second copy keyed for that query; a different key; a global index. |
| **Cross-partition transaction** | Partitioning | One action must change data on two partitions together. | Keep related data together; saga with compensation; two-phase commit and its blocking cost. |
| **Scaling before it's needed** | Capacity | Sharding, queues or many services for a load one machine handles. | Rough numbers first; bigger machine, index, replica or cache before partitioning. |
| **Slow tail** | Capacity | One request calls many services, so the slowest decides the response time. | Fewer calls; timeouts with partial results; a second request to another copy. |
| **Noisy neighbor** | Capacity | One tenant uses the shared capacity and others miss their targets. | Per-tenant limits; fair scheduling; isolation for the largest. |
| **Out-of-order events** | Queues and events | An older update arrives last and overwrites a newer one. | Version numbers; per-key ordering; ignoring older versions. |
| **Poison message** | Queues and events | One bad message fails again and again, wasting workers or blocking what's behind it. | Retry limit; dead-letter queue with a way to recover; not blocking unrelated work. |
| **More consumers don't help** | Queues and events | There are more consumers than partitions, or one slow partition sets the pace. | More partitions, with the ordering cost; faster handling; a better key. |
| **Late events in a time window** | Queues and events | Totals are closed before slow events arrive. | Event time over arrival time; an allowed delay; correcting published results. |
| **Worker dies mid-job** | Long-running work | The job is lost, or runs twice because its lease is shorter than the work. | Leases renewed by heartbeat; repeatable jobs; saved checkpoints. |
| **Head-of-line blocking** | Queues and events | One slow item at the front holds up everything behind it in the same queue or partition. | More independent lanes; moving slow items aside; splitting large jobs; ordering only where it's needed. |
| **Priority inversion** | Contention | Urgent work waits on a lock held by low-priority work that isn't getting a turn. | Short lock times; lending the holder the higher priority; not sharing locks across priorities. |
| **Changing a workflow in flight** | Workflows | New code can't continue workflows that began on the old version. | Versioned steps; finishing old runs on old code; planned migration. |
| **Finding the right connection server** | Real-time | A message arrives at a server that doesn't hold the recipient's connection. | Pub/sub or a connection directory; storing missed messages for later. |
| **Failure nobody notices** | Reliability | The system drops or delays work, and users find out first. | Measure the promise itself, such as delay and success rate; alerts; reconciliation checks. |
| **File and record disagree** | Large files | The upload succeeds but its database record doesn't, or the reverse. | Upload states; storage events; checksums; cleanup of leftovers. |
| **Edge of the search area** | Location | A location search misses nearby places just across a cell boundary. | Search neighboring cells, then filter by true distance. |
| **Uneven density** | Location | One fixed cell size is too crowded in cities and too empty elsewhere. | Adaptive cells; a wider search when results are few; a limit on results. |
| **Exact answers cost too much** | Large-scale counting | Exact unique counts or top lists need too much memory. | Approximate structures with a known error, such as Bloom filters, HyperLogLog and count-min sketch; exact counts where money depends on them. |
| **Metrics grow without limit** | Large-scale counting | Raw data is kept forever, or a label with millions of values creates millions of series. | Rollups and retention; time-based partitions; limits on labels. |
| **Similarity search trade-off** | Search | Approximate vector search misses results, or a filter removes most of them. | Balance recall, latency and memory; filter earlier; combine with keyword search. |

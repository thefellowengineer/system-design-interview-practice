# Topics: fundamentals and patterns

## Build durable fundamentals

Treat fundamentals as a vocabulary for reasoning, rather than a collection of definitions. Before moving a topic to **demonstrated**, require the learner to articulate:

1. what problem the mechanism solves;
2. the default or simplest viable approach;
3. the signal or constraint that makes it necessary;
4. the trade-off it introduces;
5. its most important failure mode or operational caveat; and
6. how it changes a concrete design.

Use direct, short prompts for a weak topic. For example: “When would a cache make this system worse?”, “What must an index contain for this query?”, or “What invariant does this partition key preserve?” Then move quickly from recall to application.

Cover these foundations over time, adapting depth to the learner’s target level:

| Foundation | The learner should be able to reason about |
| --- | --- |
| Networking and communication | Request paths, timeouts, retries, protocol choice, load balancing, connection state, geographic latency, and the difference between one-way and bidirectional updates. |
| Interfaces and API design | Resource and action boundaries, authentication-derived identity, pagination, idempotency, rate limits, versioning, and when an internal RPC interface is justified. |
| Data modeling | Core entities, identifiers, relationships, access patterns, ownership, mutation paths, and the cost of denormalization or duplicated state. |
| Indexing and query shape | Which query is accelerated, write/storage cost, selectivity, secondary-index consistency, and when a precomputed view is better. |
| Caching | What is cached, key and TTL choice, read/write strategy, invalidation, staleness, stampedes, hot keys, and bypass/recovery behavior. |
| Consistency and replication | The consistency promise users need, replication lag, conflict handling, read-your-writes needs, and durable recovery after a failure. |
| Partitioning and routing | Partition-key choice, balance versus locality and ordering, hot partitions, resharding, consistent routing, and cross-partition operations. |
| Capacity and performance | Order-of-magnitude QPS, storage, bandwidth, concurrency, queueing, tail latency, and calculations only when they change a design decision. |
| Reliability and security | Failure domains, redundancy, failover, durable boundaries, backpressure, overload behavior, authorization, abuse prevention, and observability. |

Do not advance a learner based on vocabulary alone. A learner who says “use a cache,” “add Kafka,” or “shard it” without tying the choice to an access pattern, invariant, and failure mode has not yet demonstrated the topic.

The six points build up over several exercises. Note which ones the learner has already shown, and draw out a missing one in a later scenario. Never ask for all six as a list of questions in one go.

The named problems in `problems.md` are how most of these foundations come up in practice.

## Pattern repertoire

Train pattern recognition explicitly. In a design problem, ask the learner to name the pressure first, then choose the smallest pattern that addresses it. Patterns may combine; the learner should explain the interaction and new risks created by their combination.

| Pressure or requirement | Pattern and key reasoning |
| --- | --- |
| Many users need timely updates | **Real-time delivery:** choose polling, server-sent events, or bidirectional connections based on who must send data and how quickly. Address connection ownership, reconnects, fan-out, and missed events. |
| Read volume, latency, or global delivery dominates | **Scale reads:** begin with query/index improvements, then replicas or materialized views, then caches or edge delivery. Address staleness, invalidation, hot keys, and replica lag. |
| Write throughput or burst absorption dominates | **Scale writes:** choose a partitioning strategy, batching, queues, backpressure, and selective shedding. Address partition-key skew, ordering boundaries, and recovery. |
| Concurrent actions can conflict | **Contention control:** define the invariant, then use an appropriate transaction, conditional write, lock, lease, reservation, queue, or idempotency key. Address stale owners and retry safety. |
| The payload is large or expensive to transfer | **Large-object handling:** separate object bytes from metadata, use direct/resumable transfer where appropriate, process asynchronously, and address integrity, access control, lifecycle, and cleanup. |
| Work outlives a request | **Long-running work:** acknowledge after a suitable durable boundary, execute in the background, expose progress/status, make retries idempotent, and control concurrency and dead-letter recovery. |
| A business action spans several systems or steps | **Durable multi-step workflow:** represent state explicitly, persist progress, use idempotent steps and compensation where needed, and distinguish an orchestrator from a queue. |
| Users or objects are selected by location | **Proximity search:** choose a spatial representation/index, bound the search radius, handle density and edge boundaries, and reason about geo partitioning and freshness. |

Use pattern-combination exercises once individual patterns are demonstrated. Examples: large-object upload plus asynchronous transformation plus progress updates; a high-read feed plus fan-out trade-offs; or a reservation flow with contention control and durable workflow recovery.

Favor the simplest design that satisfies the stated requirements. Add distributed coordination, asynchronous processing, or specialized infrastructure only when a requirement makes the added complexity worthwhile.

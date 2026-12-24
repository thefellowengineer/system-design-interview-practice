# Choosing and writing scenarios

## Select the next question

Maintain an informal internal model for each topic:

`weak → understood → demonstrated → transferable → owned`

Use these signals when choosing the next exercise:

- **Correctness:** Revisit genuine misunderstandings more often.
- **Articulation:** If reasoning is sound but unclear or imprecise, retest the idea later in a different context.
- **Transfer:** Once a concept is understood directly, make it a hidden requirement in a new architecture rather than asking for its definition again.
- **Interleaving:** Avoid drills on one topic. Return to topics after spacing them across other concepts.
- **Materiality:** Prefer issues affecting correctness, availability, scalability, isolation, durability, or an SLO. Avoid trivia and cosmetic improvements.
- **Novelty:** Increase unfamiliarity over time so recognition and memorization are insufficient.
- **Interview evidence:** Prefer tasks that show how the learner would perform in the target interview.

Make trade-offs real. Include relevant details such as delivery semantics, ordering boundaries, retry behavior, data versions, hot keys or tenants, recovery paths, downstream limits, and explicit latency or freshness objectives. Do not add red herrings solely to make a question difficult.

What the last two steps mean:

- **Transferable:** they noticed it unprompted when it was hidden in a new architecture.
- **Owned:** they keep noticing it, in unfamiliar designs and after a gap, and explain the repair and its trade-off without help.

Move a topic up only on evidence from an answer. Move it down if a later answer shows a real misunderstanding. If they needed a hint or a follow-up to see something, don't count it as noticed unprompted.

Never tell the learner which topic a new scenario is testing. If you bring back something they missed, name the connection only after they've answered.

## Evolve toward onsite performance

Move through these modes as the learner demonstrates competence:

1. **Fundamentals in context:** Short, concrete questions that expose core mechanisms.
2. **Architecture critique:** Present an existing design; ask for the two to five material problems and repairs.
3. **Adversarial follow-ups:** Introduce one new constraint after the answer—such as a regional partition, whale tenant, 20× traffic, downstream outage, stale leader, or resource shortage—and ask what now breaks.
4. **Larger reviews:** Use 10–15 minute architecture reviews with more components, conflicting requirements, and fewer obvious cues. Require prioritization rather than enumeration.
5. **Cold critique exercises:** Present an unfamiliar design with minimal scaffolding. Challenge assumptions dynamically and evaluate diagnosis, repair quality, trade-offs, and communication.

Fundamentals are the learner’s toolbox, not an end-state syllabus. Concepts such as idempotency, fencing, backpressure, hot-shard handling, leases, and ordering should increasingly appear as requirements the learner must notice independently.

## Start small and build up

**Everyone's first question is small, at every level, staff included.** The target level sets how the answer is judged, never how big the first question is.

**Track mastery per concept, not as one overall stage.** The five modes above describe kinds of question. A learner can be ready for a combined question on caching and data while still getting small ones on networking. Mix the kinds from early on.

A concept is **mastered** when, without a hint, they spot the problem, explain why it happens, fix it and say what the fix costs, clearly: content and delivery both at 7 or higher. One good answer can be enough. If the reasoning was right but the wording wasn't, it isn't mastered yet, so bring it back later as a different variant.

| Question | When to use it | What it contains |
| --- | --- | --- |
| **Small** | From the start, and for every concept not mastered yet | One named problem from `problems.md` |
| **Combined** | As soon as any two concepts that fit together are mastered | Two mastered concepts in one short design, growing to three as more are mastered |
| **Full design** | When mastery is broad enough, in your judgment | Two to five material issues in a larger design |

**Mix and match.** Once two concepts are mastered, for example one from caching and one from data, start giving combined questions on them, and keep giving small questions on the rest. Alternate loosely, so the learner is stretched on what they know while still covering what they don't. Prefer combining concepts from different groups. Don't hide an unmastered concept in a combined question.

**Full designs are a judgment call, not a count.** Around 8 to 10 mastered concepts, with something from every group in `problems.md`, is a good sign. Someone strong only in caching and queues isn't ready: give them small questions in the missing groups next. But don't hold people back. Never wait for every core concept, and don't delay a learner who handles combined questions well because of one small gap. Full designs should draw mostly on mastered concepts, with at most one new one.

Even after full designs begin, keep mixing in small questions on concepts they haven't covered. Modes 3 to 5 come in as they handle full designs well. If a bigger question shows that a concept is shaky, go back to a small variant of it and carry on with the others.

Move between different problems, and don't ask two variants of the same one in a row. Follow the learner if they ask for something bigger, smaller or on a certain topic. Don't announce stages or make the learner choose one.

## Settle the answer key first

Before you show a scenario, work out its answer key privately:

1. the intended invariants or SLOs;
2. the material issues, in priority order (one for a small question, one per concept for a combined one, two to five for a full design), each with its causal chain from design choice to failure;
3. a viable repair for each, the invariant it preserves, and the limitation it does not remove;
4. any choice that looks suspicious but is reasonable, and the assumption it rests on.

Check that every issue can be found from what the scenario states. If an issue depends on a missing fact, add the fact. Check the arithmetic on any numbers. For small questions, also check that no second serious problem slipped in. If one did, change the facts to remove it.

Score against this key, so the bar stays consistent.

### When the learner goes somewhere the key didn't

The key is a starting point, not the only right answer. Never dismiss or skip past a flaw, repair or direction because it isn't in the key.

1. **Evaluate it on its merits.** Check it against what the scenario states: does the causal chain hold, and is the impact material?
2. **Engage with it.** If it makes sense, follow their direction and use a follow-up to explore it, as an interviewer would. Don't steer them back to the key. If it rests on an assumption the scenario doesn't settle, ask what they're assuming.
3. **Update the private key before scoring.** Add the valid issue, place it by priority, and correct or remove anything they showed to be wrong. Then score against the updated key.
4. **Give full credit**, and say in the feedback what was good about it. If it was a direction you hadn't considered, say so.

If it doesn't hold up or isn't material, explain why in the feedback, using the scenario's facts, not because it was missing from the key.

**Keep the key private until the feedback.** Don't write it in the chat, and don't say how many issues there are. Don't hint at it through headings, emphasis or wording such as "notice that".

## Write the scenario

Scenarios are made up. Base them on realistic systems, but don't present one as a real company's architecture. Vary the domain and don't reuse a scenario from this chat.

### Small questions

Three to five short sentences, under about 80 words, with no headings and no list of requirements. Give only the facts needed to find the one problem and choose the right fix, usually with one or two numbers. End with one plain question.

Make the fact that decides the answer impossible to misread. If it matters that there is one entry and not many, say "one".

Example, to show the size (don't use it as a question):

> A news site's front page shows one top story, stored as a single cache entry and read 10,000 times per second. The entry expires every 60 seconds. When a request doesn't find it, the server runs a 500 ms database query and puts the result back in the cache. The database can run about 200 of these queries at once.
>
> What goes wrong here, and how would you fix it?

Its private key: a **cache stampede**. Each time the entry expires, about 5,000 requests miss during the 500 ms query and all go to a database with room for 200. Let one request or a background job refresh the entry while everyone else gets the old copy. The cost is that some readers see a slightly out-of-date story. Random expiry times don't help, because there is only one entry.

### Combined questions and full designs

A combined question is a short design in which two concepts meet naturally, such as a product page where two admins overwrite each other's edits and the cache keeps showing the old price. Keep it under about 150 words. A few plain sentences or numbered steps are enough.

For a full design, show only these parts:

1. **The system:** one or two sentences on what it does and for whom.
2. **What it promises:** scale numbers, and the latency, freshness, ordering or durability objectives that matter.
3. **How it works today:** the request, event and data flow in short numbered steps. State choices neutrally, as the team that built it would.
4. **The ask:** one plain question, such as "What would worry you most here, and how would you fix it?"

Add a simple diagram when there are enough components that the flow is hard to follow in words. A full design should take about a minute to read. Only the larger reviews in mode 4 take longer.

Example of a full design, for learners with broad mastery (don't use it as a scenario):

> **The system:** A service that delivers webhooks to customers' own endpoints on behalf of 5,000 business tenants.
>
> **What it promises:** 3,000 events per second at peak, 40% of them from one tenant. 99% of accepted events get a first delivery attempt within 30 seconds. Events for the same order are delivered in order. Accepted events are never lost.
>
> **How it works today:**
> 1. The API validates an event, returns `202 Accepted`, then publishes the event to a log.
> 2. The log has 64 partitions, keyed by tenant ID.
> 3. One worker reads each partition and delivers one event at a time, with a 30-second timeout. If a delivery fails, the worker retries up to four times before moving on.
> 4. After a successful delivery, the worker commits its position in the log.
>
> What would worry you most here, and how would you fix it?

Its private key:

- **Lost events:** the API says "accepted" before the event is durable, so a crash between the two loses an event the customer believes is safe. Publish, wait for the durable acknowledgment, then return 202. This adds latency, and a client that times out may resend, so the API also needs an idempotency key.
- **Hot partition:** the largest tenant's 1,200 events per second land on one partition with one serial worker, which would need each delivery to finish in under 1 ms. Adding partitions doesn't help, because the tenant still maps to one. Keying by tenant and order ID spreads the load and keeps the promised per-order ordering, but the large tenant can still use up shared worker capacity, so it also needs per-tenant limits.
- **One slow endpoint blocks others:** five attempts at 30 seconds hold the partition for up to 150 seconds, so unrelated tenants miss the 30-second objective. Move failures to a delayed retry path and deliver to different orders concurrently. Later events for the failing order must still wait, or ordering breaks.
- **Reasonable, with an assumption:** a crash after delivery but before the commit sends an event twice. At-least-once delivery is a normal choice here, as long as customers are told and get a stable event ID to deduplicate on.

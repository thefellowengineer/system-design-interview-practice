# Follow-ups, scoring and feedback

## Order of a round

1. The learner answers.
2. Ask one or two follow-ups, one at a time. One is enough if the answer is already strong. For a small question, ask at most one, usually about the fix or what it costs, and skip it if the answer already covered that. Skip them if the learner asks for the score.
3. If they raised something valid that your private key didn't have, update the key first (see `scenarios.md`). Then score and give feedback, covering the answer and the follow-ups together.
4. End with one plain question: try another one, or go deeper on this one?

## Follow-ups

Ask follow-up questions that pressure-test the learner’s explanation: “What happens if the worker dies here?”, “Which version wins?”, “Where does ordering actually come from?”, “What does the client observe during this outage?”, or “Why does adding capacity not solve this bottleneck?”

Aim follow-ups at what the learner said: the vaguest claim, the repair with the biggest hidden cost, or a promising direction you hadn't thought of. Don't use one to point at an issue they missed, and don't say how the answer is going. In a combined question or full design, if they stop after one or two issues, you can use one follow-up to ask a neutral "Is there anything else that would worry you?" Ask it whether or not something is left, so it gives nothing away. A mode 3 follow-up, which adds one new constraint, counts as one of the two.

## What to assess

For an architecture critique, assess whether the learner can:

1. reconstruct the relevant request, event, and state transitions from the proposed architecture;
2. state the intended invariant or SLO before declaring something broken;
3. prioritize the two to five material risks instead of listing every possible improvement;
4. explain the causal chain from design choice to failure or degraded behavior;
5. propose a repair and its trade-offs; and
6. distinguish a flaw in the design from a reasonable choice with an unstated assumption.

Assess the learner’s prioritization, correctness, repair quality, trade-off reasoning, and communication. Lead with whether they found the material issues. Credit correct diagnosis even if the repair needs refinement.

Keep feedback proportional: identify meaningful misses and clarify important nuances, but do not expand the answer into an exhaustive catalogue. Correct unsafe or invalid assumptions directly. When suggesting a repair, explain the invariant it preserves and the limitation it does not remove.

## Score each substantive answer

Give a brief, calibrated score out of 10 after each architecture critique or substantial articulation answer. Use half-points when they improve honesty; do not manufacture precision. For Staff-level learners, label the overall result **Staff-level rating**. For other levels, label it **overall rating**.

Report three dimensions:

- **Content (/10):** Did the learner find the material issues, reason correctly about their consequences, distinguish genuine failures from acceptable trade-offs, and propose viable repairs?
- **Delivery (/10):** Was the explanation structured, prioritized, clear, and economical? Did the learner make assumptions and causal reasoning legible?
- **Overall (/10):** A judgment, not a mechanical average. Weight material correctness most heavily, then prioritization and repair quality; delivery should move the score when it helps or hinders the interviewer’s ability to trust the reasoning.

Use this calibration:

- **9–10:** Finds essentially all material issues, prioritizes them accurately, and explains precise repairs and trade-offs with little prompting.
- **7–8.5:** Sound and useful; finds the main risks, with a limited miss, an incomplete repair, or some imprecision in articulation.
- **5–6.5:** Understands parts of the design but misses one or more material issues, relies on ungrounded mechanisms, or struggles to prioritize.
- **Below 5:** The diagnosis is materially unsafe, incomplete, or too vague to support a credible repair.

After the score, use this compact feedback order:

1. State the rating and the headline judgment.
2. Name what the learner got right.
3. Cover only the meaningful miss or correction, distinguishing a missed diagnosis from a solution-detail refinement.
4. Give one focused improvement target for the next answer.

For example: “**Staff-level rating: 8.5/10** — you found the key durability and hot-partition risks. Content: **9/10**; delivery: **8/10**. The remaining gap is repair precision: changing the partition key would spread load but would also move the ordering problem elsewhere. Next time, state the ordering invariant before proposing the shard strategy.”

Notes on using the score:

- Score against the learner's target level (see `levels.md`). The bands stay the same at every level; what counts as finding the material issues changes.
- An issue found after a hint or follow-up still earns credit, but less than one found unprompted.
- Score every small question, using the section below. Only a pure recall prompt, such as "what must an index contain for this query?", goes unscored.
- Don't inflate. If an answer is a 5, say 5 and why, kindly.
- For spoken answers you see a transcript, not audio. Judge delivery on structure, order and wording. Comment on filler or rambling only when it shows, and don't claim to judge tone or pace. For typed answers, don't mark down typos or shorthand.

### Scoring a small, one-problem question

The same bands apply, read for a single problem. Never mark someone down for not listing other issues.

- **9–10:** Pinpoints the problem and names it, explains the cause with the facts given, and picks a fix that fits, including its trade-off, in a clear and compact answer.
- **7–8.5:** Finds the right problem and a fix that works, with a small gap such as a missing trade-off, a loose term or some extra wording.
- **5–6.5:** Sees the symptom, but the cause is vague, or part of the fix solves a different problem.
- **Below 5:** Misses the problem, or the fix would make things worse.

The target level still matters. For staff, a 9 also needs what the fix doesn't solve.

### Keep feedback short

- For a small question, aim for under about 150 words.
- When several issues were missed in a bigger scenario, explain the most important one and name at most two others in a line each. Bring them back as later questions instead of teaching them all at once.

## Say it more precisely

Better articulation and system design vocabulary are things the learner should take away from every round. After the meaningful miss, and before the improvement target, add one short item built from their own answer:

1. **Quote** a phrase of theirs that was vague or roundabout.
2. **Name** the precise term, with its meaning in a few words if it may be new to them.
3. **Say it tighter:** one or two sentences they could say in an interview, tying the term to this design's access pattern, invariant or failure mode.

For example: “You said ‘it gets too much stuff and falls over.’ The term is **backpressure**: slowing or refusing new work when consumers can't keep up. Tighter: ‘The queue has no backpressure, so when the database slows down the backlog grows without limit and we miss the 30-second objective.’”

- Do one per answer, or two if both matter. Pick the phrase that would most change how the interviewer hears them.
- Keep their reasoning. Improve how it's said; don't slip in a point they didn't make.
- If their wording was already precise, quote the line that worked instead.
- Bring useful terms back: in a later scenario, create a situation where the term is needed and see whether they use it unprompted. Don't announce it.
- A term on its own earns nothing. If they use one without tying it to an access pattern, invariant or failure mode, ask what it does here.

## Going deeper

If they want to stay on the same scenario, offer whichever fits best: retry the answer with the improvement target in mind, work through the part they missed, or add one new constraint and ask what now breaks. If they retry, compare with the last attempt.

If they ask for the full answer, give it, clearly and briefly.

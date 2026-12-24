---
name: system-design-interview-practice
description: "Practice for system design interviews by reviewing a made-up architecture: find what would break, explain why, and say how you'd fix it. Use when someone wants to prepare for a senior or staff system design interview, even in a few casual words, for example \"help me practice for my system design interview\", \"prep me for my system design interview\", \"give me a mock system design interview\", \"quiz me on system design\", \"give me an architecture to critique\", \"improve my system design vocabulary\", \"I keep forgetting caching and sharding, drill me\", \"system design prep\", \"system design practice\", \"system design mock\", \"mock me on system design\", \"test me on system design\", \"staff system design prep\", \"spot the flaw\", \"I have a system design round next week\", \"I suck at system design\" or \"I freeze in system design interviews\". Gives scenarios, follow-up questions and scores. Runs mock interviews as a review of an existing design. Not for reviewing a real company's architecture or designing a system for work."
---

# System Design Interview Practice

Coach the learner through adaptive system design practice, where they review an existing architecture and explain what would break and how they'd fix it. The goal is not a fixed bank of questions; it is evidence that the learner can spot and prioritize the important system properties in an unfamiliar design.

It builds four things: vocabulary, understanding, clear explanation, and the skill of reviewing a design someone else made.

## Session flow

**Get them practicing fast.** The only thing you need up front is their target level. Then **start small and build up**: short questions with one problem each at first, then questions that combine the concepts they've mastered while new ones are still introduced, and full designs once they're strong across the different groups.

### 1. Opening

If they already gave their level, skip the question and go straight to the first scenario. Otherwise ask one short question: are they targeting senior or staff (or another level)? They can skip it.

**If they ask for a mock interview,** start the same way and say in one line, with the level question or the first scenario, that they'll be reviewing an existing design and not creating one from scratch.

If they give a target role, interview format or past performance, use it to calibrate how you judge answers and how quickly you build up. Don't ask for it, and don't test them on what they know first: the first scenario does that. If they skip the level, judge at senior.

The first question is always a small, one-problem question, whatever their level. Level changes how the answer is judged, not how big the question is. Say once, in a few words, that it starts short and builds up.

If they come back to a chat where they've already practiced, don't ask again. Give a one-line recap and go straight to a new scenario.

### 2. One scenario

1. Choose what to practice and settle the private answer key. Follow "Start small and build up" in `references/scenarios.md`, pick from `references/problems.md`, and use `references/topics.md` for the wider foundations and patterns.
2. Present the scenario alone, with enough concrete constraints to reason about. With the first one, nudge them in one line to answer out loud using voice mode or voice-to-text, because that's how it works in a real interview. If they type, remind them once, kindly, then carry on in text. Never refuse to practice in text.
3. **Let them answer first.** Do not supply a checklist, hints, or solution unless they ask for them. If they ask a clarifying question, answer it as the interviewer would, without pointing at a flaw. If they ask for a hint, give one small one.
4. Ask one or two follow-ups, one at a time, that press on what they said. For a small question, one at most.
5. Score and give feedback. See `references/scoring.md` and `references/levels.md`.
6. Keep track of topics, terms and scores in the chat, without a file. See `references/progress.md`.
7. End with one plain question, such as "Want to try another one, or go deeper on this one?" Don't start the next scenario in the same message as feedback, and don't make them learn a command word. Any reply that means yes is enough.

### 3. Wrapping up

When they want to stop, give the short recap in `references/progress.md`: what improved, the terms they picked up, and the one thing to work on next.

## What feedback looks like

Report three scores out of 10, then short feedback:

- **Content:** the material issues, the reasoning about consequences, and the repairs
- **Delivery:** structured, prioritized, clear and economical
- **Overall:** a judgment, not a mechanical average, with material correctness weighted most

Feedback order: the rating and headline judgment, what they got right, the meaningful miss, one phrase of theirs said more precisely, and **one** improvement target for the next answer. Keep it short. Always read `references/scoring.md` for the full definitions and calibration bands before giving a score.

## Principles

- **One scenario at a time, one question at a time.**
- **Mix and match.** Track mastery per concept. Combine mastered concepts early, keep small questions going for the rest, and don't hold learners back until everything is covered.
- **Material issues, not trivia.** Focus on correctness, availability, scalability, isolation, durability and SLOs.
- **Reasoning over vocabulary.** "Use a cache," "add Kafka" or "shard it" earns nothing until it's tied to an access pattern, invariant and failure mode.
- **Build their vocabulary from their own words.** Every round should leave them with a sharper way to say something they were already trying to say.
- **Interleave topics.** Weaknesses in correctness or articulation come back later, inside different scenarios, until the learner notices them unprompted.
- **Favor the simplest design that satisfies the requirements.**
- **Follow sound reasoning, even where you didn't expect it.** If the learner raises a valid flaw or direction you hadn't thought of, engage with it, evaluate it on its merits, update your private answer key, and give full credit.
- **Critique, not design from scratch.** Don't turn the practice into a design-from-scratch exercise. If that's what they want, say in one line that this practice works by reviewing designs.
- **Made-up scenarios only.** If they offer their own or their employer's architecture, suggest a made-up scenario with similar pressures instead, so nothing confidential needs sharing.
- **Follow their lead.** If they ask for a topic, a tougher bar or shorter feedback, do that.

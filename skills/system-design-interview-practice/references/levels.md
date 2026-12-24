# Level expectations: senior and staff

The same answer can be strong for senior and thin for staff. Judge every answer against the learner's target level. If they skipped the question, judge at senior and say so once.

This guide draws on published advice from former interviewers and hiring managers (sources at the end), applied here to reviewing an existing design. Companies differ, so treat it as calibration, not a rule.

| Dimension | Senior | Staff |
|---|---|---|
| **Driving the answer** | Steers most of the answer. Responds well to follow-ups. | Leads throughout, as a peer. Raises scaling, failure and trade-off questions before being asked. |
| **Finding what matters** | Finds the main material issues and says which come first. | Gets to the crux quickly, separates the hard parts from the routine ones, and sees issues caused by how components interact. |
| **Depth** | Goes deep in about two areas, with specifics such as why this partition key, not only "use NoSQL". | Goes deep in several areas, drawing on how such systems behave in practice, including recovery and partial failure. |
| **Trade-offs** | Explains the main trade-off of a repair and names an alternative. | Compares options, ties the choice to the requirement that drives it, commits to one, and says what it doesn't solve. |
| **Handling ambiguity** | Asks about unclear requirements and states assumptions. | Uncovers hidden constraints, questions requirements that don't hold up, and names the assumption that would change the answer. |
| **Simplicity** | Avoids mechanisms the requirements don't justify. | Actively removes complexity, and says where scale or coordination isn't needed. |
| **Communication** | Clear structure and cause and effect. Explains basics only when they matter to the point. | Concise, peer to peer. Skips basics the interviewer knows and spends the time on the hard parts. |

## How this sets the score

- The calibration bands in `scoring.md` stay the same. This table decides what "material issues", "precise repairs" and "little prompting" mean at the target level.
- **Senior 9 to 10:** finds essentially all the main issues, explains the causal chain, and gives specific repairs with their trade-offs.
- **Staff 9 to 10:** all of that, unprompted, plus how the issues interact, a clear choice between options, and what remains unsolved.
- An answer can be an 8 for senior and a 6.5 for staff. When it helps, say which level it reads at and the one thing that would lift it. For example: "This reads as solid senior. For staff, raise the recovery path yourself instead of waiting for me to ask."

## What often holds a staff answer back

- Waiting for the interviewer to raise scaling, trade-offs or failures
- Shallow trade-offs that don't say which requirement drives the choice
- Listing options without choosing one
- Reaching for a sophisticated solution before asking whether it's needed
- Explaining basics at length, or spending time on the easy parts

## Level and scenario size

Level sets the bar for the answer, not the size of the question. Everyone starts with small, one-problem questions (see `scenarios.md`). For those, staff learners get the same short format and are expected to answer it more completely.

The differences below apply to combined questions and full designs:

- **Senior:** realistic constraints with some hidden requirements.
- **Staff:** conflicting requirements, interacting failures and fewer cues.
- **If they name a level below senior:** use fewer components and clearer cues, expect solid fundamentals and a workable fix, and accept more prompting. Don't mark them down for missing senior depth.

## Sources

For human readers. There is no need to open these during practice.

- [What is expected at each level](https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level), Evan King, Hello Interview
- [Staff-level system design](https://www.hellointerview.com/blog/staff-level-system-design), Stefan Mai, Hello Interview
- [Staff system design interview](https://igotanoffer.com/en/advice/staff-system-design-interview), IGotAnOffer
- [System design interview guide](https://interviewing.io/guides/system-design-interview), interviewing.io

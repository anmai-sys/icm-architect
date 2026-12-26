# Discovery questionnaire — decide the shape, before anything is built

This runs *before* a form is chosen. It exists so the same set of answers can be re-used on a re-run, handed to a collaborator, or revisited if the first shape turns out wrong. Different job from `questionnaire.md`, which configures a shape already decided — don't merge the two.

1. **What's the repeating unit of work?** A run producing a deliverable, a record that accumulates (person/client/session), the knowledge itself, an organization, or a body of work later agents will edit? (This answer alone points at one of the five forms — see the form table in SKILL.md, Build mode step 2.)

2. **Walk me through one instance, start to finish, in the order it actually happens.** Not the ideal version — the real one, including the parts that are annoying or ad hoc today. Pauses in this account become stage boundaries or record boundaries.

3. **Where do you personally stop and check something before continuing?** Each of these becomes a check — a file the process pauses at rather than one it read straight through.

4. **What stays the same across every run/record (voice, rules, schema, brand) vs. what's new each time?** The stable half becomes the factory layer; the new-every-time half becomes the product/records.

5. **What does "done" look like — what's the artifact that actually leaves this workspace?** If there isn't a clean answer, the unit of work in question 1 may be wrong.

6. **Who else touches this, and what do they need to find without asking you?** Answers here shape what the entry file has to route to, and whether Restructure mode's classification (catalog/contract/factory/product/dead) needs a "who owns this" column.

## Fit-check — stop here if any of these are true

ICM is for sequential, checked, repeatable work. It's the wrong tool, and you should say so plainly rather than force a folder shape onto it, if the described work involves:

- **Real-time multi-agent collaboration** — agents responding to each other in tight loops, not humans reviewing between stages.
- **High concurrency** — many users hitting one pipeline at once; this needs queueing and state isolation, not a folder.
- **Automated mid-pipeline branching** — the *system*, not a person, deciding which stage runs next based on live output.

A workflow done twice isn't a candidate yet either — that's scaffolding, not architecture. Wait for a third repetition, or for the person to say they already know it'll repeat.

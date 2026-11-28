---
name: update-context
description: Persist durable knowledge from the current change - business rules, decisions, invariants, boundaries, gotchas - into the repo's existing docs. Use when the user runs /update-context after a meaningful change. Writes nothing when nothing durable changed.
argument-hint: "[base-ref]"
disable-model-invocation: true
---

# Update context

Move what this change taught us into the one doc that owns it, so the next agent doesn't have to rediscover it. Most runs should end with "nothing durable changed".

## Steps

1. **Gather the change**: the diff against the base ref the user gave, else uncommitted changes plus this branch's commits since its merge-base with the default branch. Add what was learned in this conversation (constraints found, decisions the user made). Done when you have a list of candidate findings.
2. **Keep only durable findings**: those that would change how a future agent works in this area:
   - a business rule
   - a decision, with the reason the user or code gave
   - an invariant or constraint
   - a module boundary, contract, or dependency direction
   - a non-obvious command or gotcha

   Drop implementation detail the code already shows, refactor mechanics, new tests, and anything already documented.
3. **Nothing left?** Reply "No durable context changed." and stop.
4. **Route each finding to its home** and edit the existing section there:

   | Finding | Home |
   |---|---|
   | Repo-wide rule, command, gotcha | root `AGENTS.md` |
   | Subsystem rule | nearest nested `AGENTS.md` |
   | Boundary, dependency direction, data flow | `ARCHITECTURE.md` |
   | Decision with reason and alternatives | `docs/design-docs/<topic>.md` (+ its `index.md`) |
   | Business rule | `docs/product-specs/<area>.md` |
   | Learning during in-flight work | the active exec plan's Decision log or Surprises |

   If the home doesn't exist, put a short finding in AGENTS.md or ARCHITECTURE.md rather than creating a new folder. Create a new doc only for a finding of several lines with no home.
5. **Fix contradictions in passing**: if an existing statement in the doc you edit is now wrong, update it instead of adding a second, conflicting one.
6. **Report**: one line per edit, `file: what was recorded`. Done when each durable finding lives in exactly one place.

## Rules

- Record reasons only when the user or the code states them. Never invent intent or history.
- Separate intended behaviour from observed behaviour; flag where they differ.
- Keep root AGENTS.md under ~100 lines: move detail into a doc and leave a one-line pointer.
- Write rules as short positive statements.

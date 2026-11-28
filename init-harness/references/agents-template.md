# AGENTS.md template

Fill every `<...>` with facts from the repo. Delete a section or line that would be empty. Keep the result under ~100 lines.

```markdown
# <Project name>

<One paragraph: what this project does, the stack, and what is out of scope.>

## Commands

- Setup: `<cmd>`
- Dev: `<cmd>`
- Test: `<cmd>` (single test: `<cmd>`)
- Lint / typecheck: `<cmd>`
- Build: `<cmd>`

## Conventions

<Project-specific rules and non-obvious invariants, one bullet each. Nothing generic like "write clean code".>

## Where things are

Read a doc only when the task touches its area. Don't scan the repo or the docs tree at session start.

- Module boundaries and data flow: `ARCHITECTURE.md`
- Business rules: `docs/product-specs/`
- Decisions and their reasons: `docs/design-docs/`
- Work in progress: `docs/exec-plans/active/`
- Subsystem rules: the nearest `AGENTS.md` above the file you edit

## How much process

- Small change (fix, tweak, layout, one area): do it directly. No plan, no doc reads beyond the files involved.
- Moderate change (a feature in one area): a short plan in chat, then implement.
- Large or multi-session change: use the exec-plan skill.
- Change to a contract, event, schema or shared module: run the impact-analysis skill first.

## Keeping context true

- When a change alters a business rule, boundary, contract or invariant, update the doc that states it in the same change.
- Leave trivial implementation details undocumented.
- When code and docs disagree, say so instead of silently picking one.

## Done means

Run the relevant checks above, read the final diff, and report what ran, what didn't, and open risks.
```

Notes:
- Keep only the "Where things are" lines whose target exists.
- Commands are the highest-value lines. Verify each one.

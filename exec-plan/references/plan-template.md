# Plan template

Prose stays short. Checklists only in Steps. Define any project-specific term the first time it's used.

```markdown
# <Goal as a short title>

Status: active | Started: <YYYY-MM-DD>

## Goal

<What will be true when this is done, observable by a user or a test. 2-4 sentences.>

## Context

<What a fresh agent needs to start: the files and modules involved (paths), constraints, relevant docs, decisions already made with the user. Link instead of copying.>

## Impact

<Only for changes to contracts, events, schemas or shared modules: callers, consumers, migration order, rollout and rollback. Paste the impact-analysis summary here. Delete this section otherwise.>

## Steps

- [ ] 1. <Milestone> - verify: `<command or observable check>`
- [ ] 2. <Milestone> - verify: `<command>`

## Decision log

- <YYYY-MM-DD> <Decision>. Why: <reason>. Rejected: <alternative>.

## Surprises

- <What the code or a test showed that the plan didn't expect, and what changed because of it.>

## Outcome

<Filled on done: what shipped, how it differs from the plan, follow-ups.>
```

Each step should leave the code working and be verifiable on its own.

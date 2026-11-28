---
name: exec-plan
description: Create, resume or close a persistent execution plan in docs/exec-plans/ for large or multi-session work. Use when the user runs /exec-plan, /exec-plan resume, or /exec-plan done.
argument-hint: "[<goal> | resume [name] | done [name]]"
disable-model-invocation: true
---

# Exec plan

A plan is a file a fresh session can resume from with nothing but the repo. It lives in `docs/exec-plans/active/` while work is in progress and moves to `completed/` when done.

Pick the mode from the user's argument: `resume`, `done`, otherwise treat the argument as a new goal. No argument and plans exist in `active/`: resume. No argument and none exist: ask for the goal.

## New

1. **Explore only what the plan needs**: entry points, the files that will change, their tests, and docs that AGENTS.md points to for this area.
2. **Ask** only about ambiguities that would change the plan. Keep it to a few questions.
3. **Write** `docs/exec-plans/active/<YYYY-MM-DD>-<slug>.md` from [references/plan-template.md](references/plan-template.md). Create the folders if missing.
4. **Check it's self-contained**: could an agent with only this file and the repo do step 1? If not, add the missing context.
5. **Show the plan** and wait for a go-ahead, unless the user already said to proceed.

## While implementing

Keep the plan true as you go, not at the end:
- Tick a step when its verification passes.
- Add to Decision log when a choice is made, with the reason.
- Add to Surprises when the code contradicts the plan, then edit Steps to match the new approach.

## Resume

1. List `docs/exec-plans/active/`. Use the named plan, the only plan, or ask which.
2. Read it, then reconcile with `git log` and `git status`: tick steps whose code and checks already exist, and note any drift in Surprises.
3. State the next step in one line and continue.

## Done

1. Every step is ticked or marked dropped with a reason.
2. Fill **Outcome**: what shipped, how it differs from the plan, follow-ups.
3. Move the file to `docs/exec-plans/completed/` (`git mv` if tracked).
4. If the Decision log holds decisions future work depends on, suggest the update-context skill. Add follow-ups to `docs/exec-plans/tech-debt-tracker.md` only if that file exists or the user asks.

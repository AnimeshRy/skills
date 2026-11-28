---
name: init-harness
description: Set up or extend a repository's agent context - AGENTS.md, a CLAUDE.md pointer, and only the docs the project actually needs. Use when the user runs /init-harness on a new or existing project.
argument-hint: "[minimal|standard|large|distributed]"
disable-model-invocation: true
---

# Init harness

Give the repo a short, accurate map that agents load at session start, plus only the docs that hold real content. The map must keep small tasks cheap: an agent fixing a typo reads AGENTS.md and nothing else.

## Pick a size

The user may pass `minimal`, `standard`, `large` or `distributed`. Without one, infer it from the signals below and state your pick in one line before writing anything.

| Size | Signals | Adds |
|---|---|---|
| minimal | script, prototype, single package, small API | AGENTS.md + CLAUDE.md pointer |
| standard | app or service with several modules, a database, integrations | ARCHITECTURE.md; `docs/design-docs/` and `docs/product-specs/` only if there is a decision or business rule to put in them now |
| large | monorepo, or subsystems with rules of their own | nested AGENTS.md for those subsystems; `docs/references/` for generated or vendored references |
| distributed | user names several repos or services | a shared context repo, see [references/distributed.md](references/distributed.md) |

The size is a ceiling, not a checklist. Create a file only when you have facts to put in it. `docs/exec-plans/` is created by the exec-plan skill on first use, not here.

## Steps

1. **Read what exists**: AGENTS.md, CLAUDE.md, README, CONTRIBUTING, `docs/`, nested agent files, `.cursor/rules`, `.github/copilot-instructions.md`. Done when you know which human-written content must be kept.
2. **Discover cheaply**: manifests (package.json, pyproject.toml, go.mod, Cargo.toml), Makefile/justfile, CI config, top-level directories, entry points. Open source files only to confirm a boundary or an invariant. Done when you can fill every template section with facts.
3. **Find the real commands**: setup, dev, test (and a single test), lint, typecheck, build. Take them from Makefile targets, package scripts and CI. Done when every command you list exists.
4. **Write AGENTS.md** from [references/agents-template.md](references/agents-template.md), under ~100 lines. If one exists, merge into it: keep every human-written rule, and ask before restructuring.
5. **CLAUDE.md**: if absent, create it containing only `@AGENTS.md`. If it exists with content, propose moving that content into AGENTS.md and leaving `@AGENTS.md` plus any Claude-only lines; ask before doing it.
6. **Write the extras** the size calls for. ARCHITECTURE.md from [references/architecture-template.md](references/architecture-template.md). Nested AGENTS.md files stay under ~30 lines and hold only that subsystem's rules.
7. **Report**: files created or changed, what you left out and why, anything marked unverified.

## Rules

- Never overwrite or delete existing docs. Merge, and ask before restructuring.
- Write what an agent can't learn quickly from the code: invariants, boundaries, gotchas, non-obvious commands. Skip anything `ls` or one file read reveals.
- Mark inferences you couldn't confirm with `(unverified)`. Never invent history or intent.
- Link only to files that exist.

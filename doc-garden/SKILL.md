---
name: doc-garden
description: Check repository docs against the source code, tests and recent commits, and fix only confirmed inaccuracies. Use when the user runs /doc-garden, optionally with a path, "since <ref>", or "all".
argument-hint: "[all | <path> | since <ref>]"
disable-model-invocation: true
---

# Doc garden

Find statements in the docs that the code no longer supports, and correct them with the smallest edit. This is weeding, not rewriting: no regenerating, no restyling, no new content beyond the fix.

## Scope

- No argument: docs that mention files changed in the last 20 commits.
- `since <ref>`: docs that mention files changed since that ref.
- `<path>`: that doc or directory.
- `all`: every agent-facing doc (all AGENTS.md and CLAUDE.md files, ARCHITECTURE.md, `docs/`). On a large tree, check doc groups in parallel read-only subagents if available, and apply the edits yourself.

## Steps

1. **List the docs in scope.** For commit-based scope: `git log --name-only` for the range, then grep the docs for those paths, file basenames and the exported names in them.
2. **Mechanical checks first**, they're cheap:
   - links and referenced paths exist
   - commands in AGENTS.md exist (Makefile targets, package scripts, CLI entry points)
   - named modules, functions, env vars, tables and routes still exist (grep)
3. **Claim checks**: for each statement about behaviour (a rule, a flow, a boundary), find the code or test that implements it. Put it in one bucket: confirmed, wrong (with evidence), or unverifiable.
4. **Fix the wrong ones** in place with the smallest edit. Delete statements about things that no longer exist.
5. **Don't fix intent mismatches**: when a doc states intended behaviour (a business rule, a requirement) and the code disagrees, the code may be the bug. Report it and change neither.
6. **Flag bloat**: a root AGENTS.md over ~100 lines, or the same fact stated in two docs. Suggest the move; don't do it unasked.
7. **Report**:
   - Fixed: `file:line`, old → new, evidence (`file:line` in code)
   - Needs a decision: doc says X, code does Y
   - Unverifiable: claims you couldn't trace

Done when every in-scope claim is in exactly one bucket.

---
name: impact-analysis
description: Read-only investigation of what a proposed change affects - modules, upstream callers, downstream consumers, API contracts, events, migrations and deployment risk. Use when the user runs /impact-analysis before a risky change.
argument-hint: "<change description, file or symbol>"
disable-model-invocation: true
---

# Impact analysis

Find everything a proposed change can break before anyone edits code. **Read-only: never modify files.** Use read-only search subagents for broad sweeps if available, and keep conclusions, not file dumps, in the main context.

## Steps

1. **Pin the change**: which symbol, file, route, event, table or config changes, and how (add, remove, rename, change type, change meaning). If the user's description doesn't say, ask one question.
2. **Upstream - who depends on it**: search for imports and also for the string forms: route paths, event and topic names, table and column names, env var and flag names, serialized field names. Dynamic references break silently; static imports don't.
3. **Downstream - what it depends on**: what it calls, writes or emits, and whether the change alters any of that.
4. **Contracts**: HTTP/OpenAPI, GraphQL, protobuf, event schemas, DB schema, config and env, feature flags, public package exports, CLI flags. For each one touched: backward compatible or not, and why.
5. **Outside this repo**: consumers you can't see (other services, clients, data pipelines, docs that name other repos). List each as "verify outside repo" with the exact search term. Never call them safe.
6. **Data and rollout**: migrations, backfills, required order (expand → migrate → contract), deploy order across services, feature flags, rollback path.
7. **Tests**: which tests cover the affected paths, and which paths have none.

## Output

```
Risk: low | medium | high - <one line why>

Affected
| Item | Kind | Evidence (file:line) | Compatible? |

Outside this repo - verify
- <consumer>: search `<term>`

Rollout order
1. ...

Test gaps
- ...

Open questions
- ...
```

If an active exec plan exists in `docs/exec-plans/active/`, offer to paste this into its Impact section.

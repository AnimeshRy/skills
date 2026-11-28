# ARCHITECTURE.md template

A map of the system for someone about to change it. Under ~150 lines. Describe what is stable; leave out what changes weekly.

```markdown
# Architecture

<2-3 sentences: what the system does and its main moving parts.>

## Modules

| Path | Responsibility | Depends on |
|---|---|---|
| `<path>` | <one line> | <modules or services> |

## Boundaries

<Structural constraints the code actually follows, e.g. "handlers never import the ORM directly; go through `repo/`".>

## Data and external systems

<Datastores, queues, third-party APIs: who owns each, who reads it.>

## Key flows

<Only the 1-3 flows that cross several modules, as short numbered steps naming the files involved.>
```

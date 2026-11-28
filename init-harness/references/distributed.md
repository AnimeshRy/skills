# Distributed setup

Use only when the user names several repos or services that change together.

1. Ask where the shared context lives: an existing repo, or a new `engineering-context/` repo next to the services.
2. In the shared repo, create only what has content:

```
engineering-context/
├── AGENTS.md          # map of services, where each lives, how to run cross-service checks
├── ARCHITECTURE.md    # services, who calls whom, sync vs async
├── services/<name>.md # owner, purpose, contracts it exposes and consumes
├── contracts/         # API/event schemas or links to their source of truth
├── flows/<flow>.md    # business flows that cross services, step by step
└── exec-plans/        # plans spanning repos (created on first use)
```

3. In each service repo, run the normal (non-distributed) setup, and add one line to its AGENTS.md pointing to the shared repo for cross-service work.
4. Contracts: link to the source of truth (OpenAPI file, proto, schema registry) instead of copying it.

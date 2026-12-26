# Architecture documentation

Reverse engineered from the code with the `/reverse-engineer` skill. Each document lists its sources, what was inferred, and open questions.

The documents follow a top-down flow, linked by use case IDs such as `UC-01`:

**Use cases → Architecture → High-level design → Low-level design**

| Stage | Command | Status |
|---|---|---|
| 1. Business use cases | `/reverse-engineer use-cases` | Written, awaiting review |
| 2. Architecture | `/reverse-engineer architecture` | Written, linked to use cases |
| 3. High-level design | `/reverse-engineer hld` | Written, linked to architecture and use cases |
| 4. Low-level design | `/reverse-engineer erd`, `object-model`, `sequence`, `class`, `lld` | Not yet written |

## Documents

| Document | Summary | Date |
|---|---|---|
| [Business use cases](00-business-use-cases.md) | Actors, use case diagrams and 16 use cases in six business areas | 2026-12-26 |
| [System architecture](01-architecture.md) | Containers, data stores, external systems and how they communicate | 2026-12-26 |
| [High-level design](02-high-level-design.md) | Modules, how they depend on each other, shared concerns and design trade-offs | 2026-12-26 |

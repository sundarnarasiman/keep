---
name: reverse-engineer
description: Reverse engineers this codebase into design documentation with Mermaid diagrams, saved under docs/architecture/. Covers system architecture, high-level design (HLD), low-level design (LLD), ERD and database model, object/domain model, sequence diagrams and class diagrams. Use whenever the user asks to document, diagram, map or explain the design of existing code as a deliverable, e.g. "draw the ERD", "sequence diagram for alert ingestion", "class diagram of the providers", "write the LLD for workflows", or asks to verify or update one of these documents, even if they don't say "reverse engineer".
argument-hint: "[architecture | hld | erd | object-model | sequence <flow> | class <module> | lld <module> | verify <file>]"
---

# Reverse engineer

Produce design documents that describe what the code does today. Readers will trust these instead of reading the code, so a plausible but wrong diagram is worse than a missing one. Everything below serves that.

Request: $ARGUMENTS

## Choose the deliverable

| Argument | Output file in `docs/architecture/` | Mermaid type |
|---|---|---|
| `architecture` | `01-architecture.md` | `flowchart` |
| `hld` | `02-high-level-design.md` | `flowchart` |
| `erd` | `03-database-model.md` | `erDiagram` |
| `object-model` | `04-object-model.md` | `classDiagram` |
| `sequence <flow>` | `sequence/<flow>.md` | `sequenceDiagram` |
| `class <module>` | `class/<module>.md` | `classDiagram` |
| `lld <module>` | `lld/<module>.md` | whichever fit |
| `verify <file>` | corrects the given file | n/a |

- Do one deliverable per run; depth suffers when several share a context.
- With no argument, look at what already exists in `docs/architecture/`, recommend the next one in the table's order, and ask before starting. The order matters because later documents build on earlier ones.
- If `sequence`, `class` or `lld` comes without a target, suggest three or four good candidates from the code and ask.

## Process

1. **Orient.** Read `CLAUDE.md` and any related documents already in `docs/architecture/`. Use them to find your way, but confirm in the code anything you repeat.
2. **Trace the code.** Start from the real entry point (route, table class, base class, compose file) and follow the calls. Read the function bodies: names, docstrings and comments in legacy code are often out of date. Note `path:line` as you go.
3. **Look for what is easy to miss:** behaviour switched by environment variables, dynamic loading by name, background threads and queues, swallowed exceptions, and early returns.
4. **Write the document** using the template below.
5. **Verify.** Go back to the code and check every box, arrow, field and cardinality. Fix or remove what you can't support.
6. **Update the index** at `docs/architecture/README.md`: a table of document, one-line summary and date.

If the output file already exists, read it first and update it, keeping any notes people have added.

Only write inside `docs/architecture/`. If you find a bug on the way, record it under "Open questions" and leave the source alone.

## What each deliverable contains

**architecture**: deployable units, data stores, external systems and the protocols between them. Sources: compose files, Dockerfiles, entrypoints, app startup. Separate the default setup from optional components.

**hld**: the main modules, what each is responsible for, and how they depend on each other, plus cross-cutting concerns (auth, tenancy, secrets, configuration, async processing). Include the key design decisions visible in the code and their trade-offs.

**erd**: one diagram per area (e.g. alerts, incidents, workflows, topology), plus an overview showing only how the areas connect. Sources: the table classes, checked against migrations. Show primary keys, foreign keys and important columns. Follow with a table listing every table, its purpose, unique constraints and indexes. Distinguish declared foreign keys from relationships that exist only by convention, such as matching on a fingerprint; readers will otherwise assume the database enforces them.

**object-model**: the domain concepts and their relationships, independent of storage. Explain where one concept has several representations (table class, DTO, API model) and where it is converted between them. Include the state lifecycle of key entities as a `stateDiagram-v2`.

**sequence**: one flow from trigger to final effect. State the preconditions. Use `alt`/`opt` for branches that matter, `-)` for asynchronous messages, and show where transactions, queue hand-offs and failure handling occur.

**class**: one module's classes, with inheritance, composition and the public methods that matter. For a family with many similar subclasses, show the base classes and two or three representative examples, and state the total.

**lld**: one module in enough detail for someone to change it safely: responsibilities, key classes and functions, data structures, algorithms, configuration, error handling, concurrency, extension points and existing tests. Link to related diagrams instead of redrawing them.

**verify**: check every claim in the file against the current code. Correct the file, then report each mismatch with what it said, what the code does, and the source.

## Document template

````markdown
# <Title>

> Reverse engineered from commit `<short sha>` on <YYYY-MM-DD>.

## Summary
<3-5 sentences a new team member could understand>

## Diagram
```mermaid
...
```

## Walkthrough
<explain the diagram, with sources>

## Sources
| Element | Source |
|---|---|
| <box, arrow or table> | `path/to/file.py:123` |

## Inferred
<conclusions not directly shown by the code, and why you drew them; "None" if none>

## Open questions
<things the code can't answer, for a human to resolve; "None" if none>
````

Add sections where the deliverable needs them.

## Diagram rules

- Aim for about 15 elements per diagram. Beyond that, split into an overview and details, because dense diagrams don't get read.
- Use the real names from the code so readers can search for them.
- Draw inferred relationships with dashed lines where the diagram type allows it, and list them under "Inferred".
- Mermaid syntax errors break the whole diagram, so:
  - Quote flowchart labels that contain punctuation: `api["FastAPI (keep/api)"]`.
  - Don't use `end` as a node id, or semicolons in sequence messages.
  - In `erDiagram`, write attributes as `type name PK`, with single-word types.
  - In `classDiagram`, write generics as `list~Alert~`.
- If the Mermaid CLI (`mmdc`) is available, render each diagram to check it. If it isn't, re-read the syntax and tell the user the diagrams haven't been rendered. Don't install it without asking.
- Save files as `.md`. In prose, keep `{}` and `<>` inside backticks, since the docs tooling may parse these files as MDX.

## Finish

Reply briefly with: the file path, the two or three most useful findings, anything inferred or unresolved, and the suggested next command, e.g. `/reverse-engineer erd`.

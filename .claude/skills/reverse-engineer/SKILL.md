---
name: reverse-engineer
description: Reverse engineers this codebase into design documentation with Mermaid diagrams, saved under docs/architecture/. Covers business use cases and use case diagrams, system architecture, high-level design (HLD), low-level design (LLD), ERD and database model, object/domain model, sequence diagrams and class diagrams. Use whenever the user asks to document, diagram, map or explain the design of existing code as a deliverable, e.g. "what are the business use cases", "use case diagram", "draw the ERD", "sequence diagram for alert ingestion", "class diagram of the providers", "write the LLD for workflows", or asks to verify or update one of these documents, even if they don't say "reverse engineer".
argument-hint: "[use-cases | architecture | hld | erd | object-model | sequence <flow> | class <module> | lld <module> | verify <file>]"
---

# Reverse engineer

Produce design documents that describe what the code does today. Readers will trust these instead of reading the code, so a plausible but wrong diagram is worse than a missing one. Everything below serves that.

Request: $ARGUMENTS

## Choose the deliverable

The documents follow a top-down flow, from why the system exists to how it is built:

**use-cases → architecture → hld → erd → object-model → sequence → class → lld**

The last five together form the low-level design stage.

| Stage | Argument | Output file in `docs/architecture/` | Mermaid type |
|---|---|---|---|
| 1. Use cases | `use-cases` | `00-business-use-cases.md` | `flowchart` (see "Use case diagrams") |
| 2. Architecture | `architecture` | `01-architecture.md` | `flowchart` |
| 3. High-level design | `hld` | `02-high-level-design.md` | `flowchart` |
| 4. Low-level design | `erd` | `03-database-model.md` | `erDiagram` |
| 4. Low-level design | `object-model` | `04-object-model.md` | `classDiagram` |
| 4. Low-level design | `sequence <flow or UC-ID>` | `sequence/<flow>.md` | `sequenceDiagram` |
| 4. Low-level design | `class <module>` | `class/<module>.md` | `classDiagram` |
| 4. Low-level design | `lld <module>` | `lld/<module>.md` | whichever fit |
| Any time | `verify <file>` | corrects the given file | n/a |

- Do one deliverable per run; depth suffers when several share a context.
- With no argument, look at what already exists in `docs/architecture/`, recommend the next one in the table's order, and ask before starting. The order matters because later documents build on earlier ones.
- If an earlier stage is missing, say so and continue with what was asked. Don't generate it unprompted.
- If `sequence`, `class` or `lld` comes without a target, suggest three or four good candidates from the code and ask. If the use case document exists, base the candidates on it.

## Keep the documents traceable

A reader should be able to start at a business goal and follow it down to the code, or start at a class and follow it up to the reason it exists. Two things make that possible: use case IDs (`UC-01`, `UC-02`, ...) that run through every document, and links between neighbouring documents.

### What each document hands to the next

| Document | Builds on | Elements to trace | Used next by |
|---|---|---|---|
| `use-cases` | Nothing, it starts the chain | Use case IDs | `architecture` |
| `architecture` | Use cases | Containers, processes, data stores, external systems | `hld` |
| `hld` | Containers and processes | Modules | `erd` |
| `erd` | Modules that own the data | Tables | `object-model` |
| `object-model` | Tables | Domain concepts and their states | `sequence` |
| `sequence` | Concepts, plus one or more use cases | Participants and the messages between them | `class` |
| `class` | Participants in the sequence diagrams | Classes and public methods | `lld` |
| `lld` | Classes | Functions, settings, tests | The code itself |

### Rules

- **Read upstream first.** Before writing, read the document before this one in the chain, and the use cases. Start from their elements, but confirm each link in the code: traceability shows how things really connect, so an invented link is worse than a gap.
- **Use identical names.** Use the real code name for modules, tables, classes and functions, spelled the same way in every document. The name is what readers search for.
- **Add a "Traceability" section** to every document after the use cases, using the template below. Link to the exact file and heading.
- **Link both ways.** After writing, fill in the "Continues in" column of the document before this one, and this document's column in the use case matrix. Change nothing else in those files.
- **Show gaps.** Write "Not yet written" when a document doesn't exist, "Not covered" when it exists but doesn't address the item, and "Not applicable" when a link makes no sense, such as a use case that stores no data. If the previous document is missing, link to the nearest earlier one and say so.
- **Account for everything.** List under "Open questions" any upstream element this document should cover but doesn't, and any element here that serves no use case. Shared technical parts, such as logging, can be marked "Supporting" instead.
- **IDs are permanent.** Give new use cases the next free number, and mark removed ones as "Retired" instead of reusing their number.
- **When something is renamed or removed,** search `docs/architecture/` for the old name and fix every reference to it.

## Process

1. **Orient.** Read `CLAUDE.md` and any related documents already in `docs/architecture/`. Use them to find your way, but confirm in the code anything you repeat.
2. **Trace the code.** Start from the real entry point (route, table class, base class, compose file) and follow the calls. Read the function bodies: names, docstrings and comments in legacy code are often out of date. Note `path:line` as you go.
3. **Look for what is easy to miss:** behaviour switched by environment variables, dynamic loading by name, background threads and queues, swallowed exceptions, and early returns.
4. **Write the document** using the template below.
5. **Verify.** Go back to the code and check every box, arrow, field and cardinality. Fix or remove what you can't support.
6. **Connect the chain.** Update the previous document and the use case matrix, as described in "Keep the documents traceable".
7. **Update the index** at `docs/architecture/README.md`: the document's one-line summary and date, and the status of its stage.

If the output file already exists, read it first and update it, keeping any notes people have added.

Only write inside `docs/architecture/`. If you find a bug on the way, record it under "Open questions" and leave the source alone.

## What each deliverable contains

**use-cases**: what the system lets people and other systems achieve, written for business readers.
- *Sources:* start from what can be triggered: UI pages and navigation, API routes, CLI commands, schedulers and message consumers. Use roles and permission scopes to find actors, and end-to-end tests to confirm flows. Product docs help with business wording, but a use case needs support in the code; list documented features you can't find in the code under "Open questions".
- *Actors:* people by role, plus external systems and time (scheduled work). Keep roles enforced by the code separate from job titles you inferred.
- *Level:* one use case is one goal an actor would recognise, named as verb and object, such as "Correlate alerts into incidents". Screens, endpoints and single create/edit/delete operations are steps, not use cases. Expect roughly 10 to 20, grouped by business area.
- *Contents:* an actor table; one use case diagram per business area, plus an overview of actors and areas; a catalogue table (ID, name, primary actor, area, business value); then a specification for each use case, using the template below; and the traceability matrix.
- *Business value and priority* are rarely in the code. Mark business value as inferred, and leave priority for a human instead of inventing one.
- *Keep it readable:* put code references only in the "Evidence" row and "Sources".

**architecture**: deployable units, data stores, external systems and the protocols between them. Sources: compose files, Dockerfiles, entrypoints, app startup. Separate the default setup from optional components.

**hld**: the main modules, what each is responsible for, and how they depend on each other, plus cross-cutting concerns (auth, tenancy, secrets, configuration, async processing). Include the key design decisions visible in the code and their trade-offs.

**erd**: one diagram per area (e.g. alerts, incidents, workflows, topology), plus an overview showing only how the areas connect. Sources: the table classes, checked against migrations. Show primary keys, foreign keys and important columns. Follow with a table listing every table, its purpose, unique constraints and indexes. Distinguish declared foreign keys from relationships that exist only by convention, such as matching on a fingerprint; readers will otherwise assume the database enforces them.

**object-model**: the domain concepts and their relationships, independent of storage. Explain where one concept has several representations (table class, DTO, API model) and where it is converted between them. Include the state lifecycle of key entities as a `stateDiagram-v2`.

**sequence**: one flow from trigger to final effect. State the preconditions. Use `alt`/`opt` for branches that matter, `-)` for asynchronous messages, and show where transactions, queue hand-offs and failure handling occur.

**class**: one module's classes, with inheritance, composition and the public methods that matter. For a family with many similar subclasses, show the base classes and two or three representative examples, and state the total.

**lld**: one module in enough detail for someone to change it safely: responsibilities, key classes and functions, data structures, algorithms, configuration, error handling, concurrency, extension points and existing tests. Link to related diagrams instead of redrawing them.

**verify**: check every claim in the file against the current code. Correct the file, then report each mismatch with what it said, what the code does, and the source. Check traceability too: links open the right heading, names match the neighbouring documents and the code, and each link has its counterpart in the other document. When the file is `00-business-use-cases.md`, check the whole chain and list every use case with a gap.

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

## Traceability
<see "Traceability section" below; the use case document has the matrix instead>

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

### Use case specification

Use this for each use case in `00-business-use-cases.md`:

```markdown
### UC-01: <verb and object>

| | |
|---|---|
| **Primary actor** | <who wants this> |
| **Other actors** | <people or systems involved, or "None"> |
| **Goal** | <what the actor achieves> |
| **Business value** | <why it matters> (inferred) |
| **Trigger** | <what starts it> |
| **Preconditions** | <what must already be true> |
| **Outcome** | <what is true afterwards> |
| **Permissions** | <roles or scopes the code requires> |
| **Evidence** | `path/to/file.py:123` |

**Main flow**
1. <actor or system does something, in business language>

**Alternatives and failures**
- <condition>: <what happens>

**Business rules**
- <rule the code enforces, including defaults and limits>
```

### Traceability section

Use this in every document after the use cases. This example is from a high-level design:

```markdown
## Traceability

**Previous:** [Architecture](01-architecture.md) · **Next:** Database model (not yet written)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-09](00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [API processes](01-architecture.md#where-background-work-runs) | `keep/rulesengine` | Not yet written |
```

- "Builds on" names elements in the previous document. "Continues in" names elements in the next one.
- Use one row per use case and element. For `sequence`, `class` and `lld`, include only the use cases that flow or module serves.
- Where several documents come next, such as two sequence diagrams for one concept, link them all.

### Traceability matrix

The use case document holds the overall picture, one row per use case:

```markdown
| Use case | Architecture | HLD | ERD | Object model | Sequence | Class | LLD |
|---|---|---|---|---|---|---|---|
| UC-01 | [Secret stores](01-architecture.md#diagram-3-optional-components) | Not yet written | Not yet written | Not yet written | Not yet written | Not yet written | Not yet written |
```

If an existing matrix has fewer columns, expand it to this layout and keep its content.

## Use case diagrams

Mermaid has no use case diagram type, so draw one with `flowchart LR` in this style:

```mermaid
flowchart LR
    operator(["👤 Operator"])
    tool(["⚙️ Monitoring tool"])

    subgraph system["System name: business area"]
        uc01(("UC-01<br/>Receive alerts"))
        uc02(("UC-02<br/>Investigate an alert"))
        uc03(("UC-03<br/>Remove duplicates"))
    end

    tool --- uc01
    operator --- uc02
    uc01 -.->|"include"| uc03
```

- Put actors outside the boundary and use cases inside it: people and roles with 👤, external systems with ⚙️, scheduled triggers with ⏰.
- Join actors to use cases with plain lines. These show participation, not data flow, so they have no arrowheads.
- `include` points from a use case to one it always runs. `extend` points from an optional use case to the one it adds to. Use them only when the code shows the relationship, and sparingly.
- Here a dashed arrow means include or extend, not "inferred" as in other diagrams. Say so in a line under the diagram, and list inferred items under "Inferred".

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

Reply briefly with: the file path, the two or three most useful findings, anything inferred or unresolved, any traceability gaps, and the next command in the chain. For `sequence`, `class` and `lld`, suggest a specific target taken from the previous document, e.g. `/reverse-engineer sequence UC-02`.

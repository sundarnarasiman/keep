# Low-level design: ai_suggestion_bl

> Reverse engineered from commit `1a38c9cf` on 2026-12-27. Checked again against commit `92f065ab` on 2026-12-28.

## Summary

This is the guide for changing the code that asks an AI service to group alerts into incidents: `keep/api/bl/ai_suggestion_bl.py`. It covers what is asked and how the answer is read, which errors are remembered and which aren't, what happens if creating an incident fails halfway, and how to change the model or the question. The most important things to know are that the answer is saved before it is fully checked, that errors while creating incidents are only logged, and that no test covers the module. Its faults also depend on each other, so the [order of fixing them](#before-you-change-something) matters.

Read these first:

- [Group alerts into incidents with AI](../sequence/suggest-incidents.md) for the order in which things happen, and what the user sees.
- [Classes](../class/ai_suggestion_bl.md) for how the code is organised.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| The routes in `incidents.py` | Load the alerts and the service map | Check the number of alerts, or whether all were found |
| `suggest_incidents` | Finds an earlier answer or asks the AI, and saves the answer | Check that every alert is in a group |
| `_prepare_prompts` | Writes the question | Remove private data, or limit its length |
| `_get_ai_completion` | Sends it to OpenAI | Set a time limit |
| `_process_incidents` | Turns alert numbers into alerts | Check the numbers |
| `commit_incidents` | Saves feedback, then creates the incidents through `IncidentBl` | Check that they belong to the suggestion, or report errors |

## Diagram 1: From alerts to suggestions

This is `suggest_incidents`.

```mermaid
flowchart TB
    start(["Alerts and service map"])
    many{"More than 50?"}
    hash["hash_suggestion_input"]
    known{"Earlier answer<br/>for this tenant?"}
    ask["_prepare_prompts and<br/>_get_ai_completion"]
    parse["IncidentClustering.parse_raw"]
    save["add_suggestion, commit"]
    proc1["_process_incidents"]
    proc2["_process_incidents"]
    ok(["Suggestions"])
    e400(["400"])
    clean(["500, nothing saved<br/>trying again can help"])
    stuck(["500, answer saved<br/>trying again doesn't help"])

    start --> many
    many -->|"yes"| e400
    many -->|"no"| hash --> known
    known -->|"no"| ask --> parse --> save --> proc1 --> ok
    known -->|"yes"| proc2 --> ok
    ask -.->|"AI fails"| clean
    parse -.->|"not the expected form"| clean
    save -.->|"database error"| clean
    proc1 -.->|"wrong number, severity<br/>or empty group"| stuck
    proc2 -.->|"the same error again"| stuck
```

## Diagram 2: Creating the incidents

This is `commit_incidents`.

```mermaid
flowchart TB
    start(["Incidents from the browser"])
    fb["add_feedback, commit"]
    next{"Another incident?"}
    acc{"Accepted?"}
    create["IncidentBl.create_incident<br/>commit"]
    link["IncidentBl.add_alerts_to_incident<br/>commit"]
    add["Add to the answer"]
    log["Log the error"]
    done(["202, list of created incidents"])

    start --> fb --> next
    next -->|"no"| done
    next -->|"yes"| acc
    acc -->|"no"| next
    acc -->|"yes"| create --> link --> add --> next
    create -.->|"error"| log
    link -.->|"error: an incident<br/>without alerts remains"| log
    log --> next
```

## Algorithms

### Finding an earlier answer

1. `get_last_alerts` returns the alerts, newest first. Unknown fingerprints, and alerts that Keep can't read, are left out without a notice. If none is left, the AI is still asked, with an empty list.
2. `hash_suggestion_input` makes a SHA-256 hash of the fingerprints, in this order.
3. `get_suggestion_by_input` looks for the tenant and the hash, and takes the first row it gets. No order is given, so with two rows it isn't defined which one is used.

**Only the fingerprints and their order count, not the alerts' content.** In the test, the newest alert was resolved and its severity lowered. The order stayed the same, so the earlier answer was used, with the old severity and the old reasons. See [question 6](#open-questions).

**The order must stay part of the hash.** The AI answers with positions in this list. If the fingerprints were sorted for the hash only, an earlier answer would point to the wrong alerts.

### Asking the AI

- Alerts are numbered from 1, and written out as JSON with all their fields. A very small alert takes about 850 characters, so 50 of them are more than 40,000. Real alerts are usually larger.
- The services follow in the same way. Their number isn't limited.
- The answer must follow a JSON description, but `strict` isn't set, so the service may deviate from it.
- `temperature` is 0.2, unless `KEEP_AI_DISABLE_TEMPERATURE` is set.

### Reading the answer

| Answer | Result |
|---|---|
| No text, cut off, or without `incidents` | 500, not saved |
| Alert number too high | 500, **saved** |
| Group without alerts | 500, **saved** |
| Severity other than the five known words | 500, **saved** |
| Alert number 0, or a negative number | Accepted, but counted from the end of the list. 0 is the **last** alert |
| The same alert twice in one group | Accepted. The review shows it twice and counts it twice. The created incident has it once |
| An alert in two groups | Accepted. It can end up in two incidents |
| An alert in no group | Accepted. **The user isn't told** |
| No groups at all | Accepted, saved, and returned again each time |

### Creating an incident

- `create_incident` gets the whole incident from the browser, but keeps only some fields: the name, description, severity, and also `user_generated_name`, `user_summary` and `assignee`. The web app doesn't send the last three filled in, but an API user can.
- The alerts are linked by the `fingerprint` of each alert in the request. They aren't compared with the suggestion.
- If the user drags all alerts out of a group, but leaves it ticked, an incident without alerts is created.

## Data written

| Table | When | Removed |
|---|---|---|
| `aisuggestion` | After an answer has been read | Never |
| `aifeedback` | At the start of each commit, even if nothing is accepted | Never |
| `incident`, `lastalerttoincident` | For each accepted incident, by `IncidentBl` | See the [incident design](incident.md#data-written) |

`aisuggestion` contains fingerprints and the AI's texts, but not the full alerts that were sent.

## Configuration

| Setting | Read | Note |
|---|---|---|
| `OPENAI_API_KEY` | By the OpenAI library, for each request | An empty value counts as set, and fails later with 500 |
| `OPENAI_BASE_URL` | The same | For another service that understands OpenAI's requests |
| `OPENAI_ORG_ID`, `OPENAI_PROJECT_ID` | The same | Not mentioned in Keep's documentation |
| `OPENAI_MODEL_NAME` | When Keep starts | Earlier answers from another model are still used |
| `KEEP_AI_DISABLE_TEMPERATURE` | For each request | |

`OPEN_AI_ORGANIZATION_ID` is in Keep's documentation, but only the web app reads it. The limit of 50 alerts is fixed in the code, in the API and again in the web app.

## Error handling

- **While suggesting:** every error while preparing the question, asking, saving or reading the answer becomes a 500 with "AI service is unavailable.", even if the cause is in Keep. The real error is only in the log. For an earlier answer, the error isn't caught at all, and becomes a general server error.
- **While creating:** every error is logged, and the loop goes on. The answer is 202 in any case. Whoever calls the API must compare the number of incidents to notice.
- **One database error can stop the rest.** All incidents share one database session. In the test, linking the first incident failed with a database error. The second incident then failed too, because the session wasn't reset. What remained was one incident without alerts.
- **If the feedback can't be saved,** no incident is created, and the user gets a server error.

## Concurrency and speed

- `create_with_ai` blocks its process while the AI works. See [question 1](../sequence/suggest-incidents.md#open-questions) in the sequence document.
- **This also hides a second problem.** Because of the blocking, two equal requests in the same process run one after the other, and the second uses the saved answer. In two processes, both ask the AI. In the test, that gave two AI calls and two rows. Removing the blocking makes this more likely.
- The number of incoming requests isn't limited, so each new selection of alerts costs an AI call.
- Creating incidents takes several commits, live messages and workflow events for each one, all while the user waits.

## Extension points

| To change | Where | Watch out for |
|---|---|---|
| The model | `OPENAI_MODEL_NAME` | It must support answers in a given JSON form. The incident report uses the same setting |
| The AI service | `OPENAI_BASE_URL`, or `__init__` and `_get_ai_completion` | Many services follow the JSON description less closely. Check the severity words first |
| The question | `_prepare_prompts` | Earlier answers stay in use. Add a version to `suggestion_input` to avoid that |
| A new field from the AI | `_get_ai_completion`, `IncidentCandidate` and `_process_incidents` | All three are needed. Make it optional, or earlier answers can't be read any more |
| Keeping a field on the incident | `create_incident_from_dto`, in the part for AI | Only the listed fields are kept |
| Another kind of suggestion | `AISuggestionType` | Add the type to `get_suggestion_by_input`, which ignores it today |
| The limit of 50 | `suggest_incidents`, and the web app's review screen | Both must change |

## Tests

| Area | Tests |
|---|---|
| Temperature setting | `tests/test_ai_utils.py` |
| Everything else | **None found** |

A small stand-in for the AI service is enough to test this module without an account. I used one for the results in this document: a local web server that gives a fixed answer, with `OPENAI_BASE_URL` pointing to it. Replacing `_get_ai_completion` works too.

**Worth testing first:** each row of [Reading the answer](#reading-the-answer), the same request twice, saved feedback, and a failure at the second of three incidents.

```bash
poetry run pytest tests/test_ai_utils.py --non-integration
```

## Before you change something

1. **Fix the reading of answers before changing the model.** Otherwise a model that is less exact creates answers that fail for good.
2. **When you move the check before the saving, think of the rows that already exist.** Faulty answers in `aisuggestion` keep failing until they are deleted or skipped.
3. **When you remove the blocking, also handle equal requests at the same time.** A database session must not be shared between threads, so running the whole method in another thread needs its own session.
4. **When you repair the feedback, decide what it should contain.** The `accepted` choice isn't passed on today. Incident IDs are new for each request, so they don't tell which suggested group was meant.
5. **Changing the order of the alerts makes all earlier answers useless,** or wrong, if the hash doesn't change with it.

## Traceability

**Previous:** [Classes: ai_suggestion_bl](../class/ai_suggestion_bl.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [`AISuggestionBl`](../class/ai_suggestion_bl.md#diagram-1-aisuggestionbl-and-what-it-uses), [`IncidentCandidate`, `IncidentCommit`](../class/ai_suggestion_bl.md#diagram-2-the-forms-of-a-suggestion), [`AISuggestion`, `AIFeedback`](../class/ai_suggestion_bl.md#diagram-3-what-is-saved) | [Suggesting](#diagram-1-from-alerts-to-suggestions), [creating](#diagram-2-creating-the-incidents), [algorithms](#algorithms), [errors](#error-handling) | `keep/api/bl/ai_suggestion_bl.py` |

**Not covered:** the review screen in the web app is also part of UC-10. It is described in the [sequence document](../sequence/suggest-incidents.md), but has no low-level design. `IncidentBl` has [its own](incident.md).

## Sources

| Element | Source |
|---|---|
| Suggesting | `keep/api/bl/ai_suggestion_bl.py:233`, `:240`, `:248`, `:261`, `:276`, `:294` |
| Hash and earlier answer | `keep/api/bl/ai_suggestion_bl.py:59`, `:79`, `keep/api/core/db.py:1872` |
| Question | `keep/api/bl/ai_suggestion_bl.py:356`, `:370` |
| Request to the AI | `keep/api/bl/ai_suggestion_bl.py:407`, `:415` |
| Reading the numbers | `keep/api/bl/ai_suggestion_bl.py:477`, `:483` |
| Creating | `keep/api/bl/ai_suggestion_bl.py:309`, `:319`, `:329`, `:338`, `:345` |
| Fields that are kept | `keep/api/core/db.py:4191` |
| Routes | `keep/api/routes/incidents.py:960`, `:997` |
| Settings | `keep/api/consts.py:54`, `keep/api/utils/ai_utils.py:6` |
| Limit in the web app | `keep-ui/features/alerts/alert-create-incident-ai/ui/alert-create-incident-ai-modal.tsx:107` |
| Tables | `keep/api/models/db/ai_suggestion.py:15`, `:38` |

## Inferred

- **"Before you change something"** is advice drawn from the code and the tests, not a project rule.
- **"Never removed"** and **"none found"** are based on searching the code for the names.
- **"Many services follow the description less closely"** is general knowledge about AI services, not something tested here.

## Open questions

Questions 1 to 3 and 6 were tested with Keep's own code, the real OpenAI library, a stand-in for the AI service and a temporary SQLite database. The database error in question 2 was forced. More questions are in the [sequence document](../sequence/suggest-incidents.md#open-questions) and in [Classes](../class/ai_suggestion_bl.md#open-questions).

1. **Should the user be told about alerts that are in no group?** (UC-10) They disappear from the review screen without a notice.
2. **Should all accepted incidents be created together, or none?** (UC-10) Today each one stands alone, and a failure can leave an incident without alerts (`keep/api/bl/ai_suggestion_bl.py:345`).
3. **Should an incident without alerts be allowed here?** (UC-10) It is created if the user drags all alerts out of a ticked group.
4. **How long should AI answers be kept?** (UC-10) They are never removed, and an old answer is used again however old it is.
5. **Should the number of AI calls be limited?** (UC-10) Each one costs money, and nothing limits how many a user or an API key can cause.
6. **Should an old answer be used when the alerts have changed?** (UC-10) The key is made from the fingerprints only (`keep/api/bl/ai_suggestion_bl.py:245`), so the user may see reasons and a severity that no longer fit. Adding each alert's `event_id` to `suggestion_input` would give a new answer after each event, but also cost more AI calls.

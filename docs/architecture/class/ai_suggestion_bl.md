# Classes: ai_suggestion_bl

> Reverse engineered from commit `a8fbb107` on 2026-12-27. Checked again against commit `92836ded` on 2026-12-28.

## Summary

The module `keep/api/bl/ai_suggestion_bl.py` has one class, `AISuggestionBl`. It asks an AI service to group alerts, remembers the answer, and creates the incidents the user accepts. Around it are four classes that describe the data on its way between the AI, the API and the browser, and two table classes that store the answer and the user's feedback. The AI isn't behind an interface: the class creates the OpenAI client itself, so another kind of AI service can only be used if it understands OpenAI's requests. `OPENAI_BASE_URL` then gives its address.

This document shows how the code is organised. For the order in which things happen, see [Group alerts into incidents with AI](../sequence/suggest-incidents.md).

## Diagram 1: AISuggestionBl and what it uses

```mermaid
classDiagram
    class AISuggestionBl {
        +string tenant_id
        +Session session
        -OpenAI _client
        +suggest_incidents(alerts_dto, topology_data, user_id) IncidentsClusteringSuggestion
        +commit_incidents(suggestion_id, incidents_with_feedback, user_id, incident_bl) list~IncidentDto~
        +get_suggestion_by_input(suggestion_input) AISuggestion
        +hash_suggestion_input(suggestion_input) string
        +add_suggestion() AISuggestion
        +add_feedback() AIFeedback
        +get_feedback(suggestion_type) list~AIFeedback~
        -_prepare_prompts(alerts_dto, topology_data)
        -_get_ai_completion(system_prompt, user_prompt)
        -_process_incidents(incidents, alerts_dto) list~IncidentDto~
    }
    class OpenAI {
        <<openai library>>
    }
    class IncidentBl {
        +create_incident(incident_dto, generated_from_ai)
        +add_alerts_to_incident(incident_id, alert_fingerprints)
    }
    class AlertDto
    class TopologyServiceDtoOut
    class AISuggestion {
        <<table>>
    }
    class AIFeedback {
        <<table>>
    }

    AISuggestionBl "1" *-- "1" OpenAI : creates
    AISuggestionBl ..> IncidentBl : receives, to create incidents
    AISuggestionBl ..> AlertDto : sends to the AI
    AISuggestionBl ..> TopologyServiceDtoOut : sends to the AI
    AISuggestionBl ..> AISuggestion : saves and finds
    AISuggestionBl ..> AIFeedback : saves
```

In all diagrams, `-` marks an internal member, and parameter lists are shortened.

## Diagram 2: The forms of a suggestion

```mermaid
classDiagram
    class IncidentClustering {
        +list~IncidentCandidate~ incidents
    }
    class IncidentCandidate {
        +string incident_name
        +list~int~ alerts
        +string reasoning
        +string severity
        +list~string~ recommended_actions
        +float confidence_score
        +string confidence_explanation
    }
    class IncidentsClusteringSuggestion {
        +list~IncidentDto~ incident_suggestion
        +string suggestion_id
    }
    class IncidentCommit {
        +bool accepted
        +dict original_suggestion
        +dict changes
        +IncidentDto incident
    }
    class IncidentDto {
        +UUID id
        +IncidentSeverity severity
        +list alerts
    }

    IncidentClustering "1" *-- "0..*" IncidentCandidate : answer of the AI
    IncidentsClusteringSuggestion "1" *-- "0..*" IncidentDto : answer to the browser
    IncidentCommit "1" *-- "1" IncidentDto : request from the browser
    IncidentCandidate ..> IncidentDto : _process_incidents
```

## Diagram 3: What is saved

```mermaid
classDiagram
    class AISuggestion {
        <<table>>
        +UUID id
        +string tenant_id
        +string user_id
        +dict suggestion_input
        +string suggestion_input_hash
        +AISuggestionType suggestion_type
        +dict suggestion_content
        +string model
        +datetime created_at
    }
    class AIFeedback {
        <<table>>
        +UUID id
        +UUID suggestion_id
        +string user_id
        +string feedback_content
        +int rating
        +string comment
    }
    class AISuggestionType {
        <<enumeration>>
        INCIDENT_SUGGESTION
        SUMMARY_GENERATION
        OTHER
    }

    AISuggestion "1" --> "0..*" AIFeedback : feedbacks
    AISuggestion --> AISuggestionType
```

There is no link from an `Incident` back to the `AISuggestion` it came from.

## Walkthrough

### AISuggestionBl

- **A new object for each request.** Both routes create one, using the session of the request.
- **Creating the object fails without an API key,** with a 400. This also applies to `commit_incidents`, which doesn't use the AI. An **empty** key counts as set: the object is created, and only asking the AI fails. The default compose file passes an empty key if none is set.
- `IncidentBl` is passed to `commit_incidents`, so `AISuggestionBl` doesn't create it.
- Comments in the code say that other models and a key for each tenant are planned. Today there is one key for the whole installation.

### The answer of the AI is described twice

The expected answer is written down in two places, and they differ:

| | `_get_ai_completion`, sent to the AI | `IncidentCandidate`, used to read the answer |
|---|---|---|
| Severities | `critical`, `high`, `warning`, `info`, `low` | `Low`, `Medium`, `High`, `Critical`, as a description only |
| Confidence score | Any number. The instructions say 0.0 to 1.0 | Any number |
| Alert numbers | Any whole number, "1-based" | Any whole number |

`IncidentCandidate` doesn't check its severity list, so any word passes. `IncidentDto` then accepts only the five lower-case words. In the test, `High` and `Medium` caused an error. By then, the answer has already been saved, so the same alerts fail again. See [question 3](../sequence/suggest-incidents.md#open-questions) in the sequence document.

### IncidentCandidate and IncidentDto

`_process_incidents` turns one into the other. The AI only returns alert numbers, and Keep adds the alerts, times, services and sources itself.

- `name`, `description`, `confidence_score`, `confidence_explanation`, `recommended_actions` and `alert_ids` aren't declared as fields of `IncidentDto`. They are extra fields, which it allows.
- The suggested incident is marked as a candidate and as predicted. The created incident is neither.
- The ID is only for the browser, and to say which incident the user's changes belong to. The created incident gets a new one.

### AISuggestion and AIFeedback

- **The type isn't part of the search.** `get_suggestion_by_input` compares only the tenant and the hash. This is safe while there is one type. In the test, it also returned a suggestion of the type `SUMMARY_GENERATION`.
- `feedback_content` is declared as text, but stored in a JSON column and filled with a dictionary. This mismatch is why feedback is lost ([question 2](../sequence/suggest-incidents.md#open-questions)).
- `AIFeedback` has no `tenant_id`. `get_feedback` finds the tenant through `AISuggestion`.

### Other code that uses OpenAI

`IncidentReportsBl` creates its own client, and shares only the model name and `get_ai_temperature_kwargs` with this module:

| | `AISuggestionBl` | `IncidentReportsBl` |
|---|---|---|
| Without an API key | 400 | Leaves out the AI part |
| With an empty API key | 500 | Leaves out the AI part |
| Answer saved | Yes | No |
| Data sent | All alert details | Selected fields of up to 40 incidents |

See [the incident report](incident.md#diagram-4-the-incident-report).

### Unused code

- `get_feedback` has no callers.
- `rating` and `comment` are never filled in.
- `original_suggestion` is required in the request, but never read.
- `SUMMARY_GENERATION` and `OTHER` are never used.

## Traceability

**Previous:** [Group alerts into incidents with AI](../sequence/suggest-incidents.md) · **Next:** [Low-level design](../lld/ai_suggestion_bl.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [Asking for suggestions](../sequence/suggest-incidents.md#diagram-1-asking-for-suggestions), [reviewing and creating](../sequence/suggest-incidents.md#diagram-2-reviewing-and-creating) | [`AISuggestionBl`](#diagram-1-aisuggestionbl-and-what-it-uses), [`IncidentCandidate`, `IncidentCommit`](#diagram-2-the-forms-of-a-suggestion), [`AISuggestion`, `AIFeedback`](#diagram-3-what-is-saved) | [`ai_suggestion_bl`](../lld/ai_suggestion_bl.md) |

**Participants described elsewhere:** [`IncidentBl`](incident.md#diagram-1-incidentbl-and-what-it-uses) and [`WorkflowManager`](workflowmanager.md). The routes and "Database" are functions, and the review screen is part of the web app.

## Sources

| Element | Source |
|---|---|
| `AISuggestionBl` | `keep/api/bl/ai_suggestion_bl.py:27` |
| Client and missing key | `keep/api/bl/ai_suggestion_bl.py:40`, `docker-compose.common.yml:24` |
| Finding and saving | `keep/api/bl/ai_suggestion_bl.py:48`, `:82`, `:141`, `:199` |
| Description sent to the AI | `keep/api/bl/ai_suggestion_bl.py:413` |
| From `IncidentCandidate` to `IncidentDto` | `keep/api/bl/ai_suggestion_bl.py:468` |
| `IncidentCandidate`, `IncidentClustering`, `IncidentCommit`, `IncidentsClusteringSuggestion` | `keep/api/models/incident.py:314`, `:333`, `:337`, `:344` |
| `IncidentDto`, and extra fields | `keep/api/models/incident.py:63`, `:126` |
| `AISuggestionType`, `AISuggestion`, `AIFeedback` | `keep/api/models/db/ai_suggestion.py:9`, `:15`, `:38` |
| Where the class is used | `keep/api/routes/incidents.py:967`, `:993` |
| `IncidentReportsBl` | `keep/api/bl/incident_reports.py:80` |
| Existing tests | `tests/test_ai_utils.py`, for the temperature setting only |

## Inferred

- **"Unused code"** is based on searching for the names in `keep`, `ee`, `scripts` and `tests`.
- **"Planned"** is based on comments in the code (`keep/api/bl/ai_suggestion_bl.py:33`), which may be out of date.

## Open questions

Question 1 was tested by running the project's classes, and the key in question 3 with the OpenAI library that Keep uses (1.37.1). The rest come from reading the code. More questions, including the most important ones, are in the [sequence document](../sequence/suggest-incidents.md#open-questions).

1. **Which severities should the AI use?** (UC-10) The two descriptions differ, and only one works. Creating the description from `IncidentCandidate`, as `IncidentReportsBl` does with its own class, would keep them the same.
2. **Should an incident show which suggestion it came from?** (UC-10) Without a link, nobody can find out later how sure the AI was, or whether its suggestions turned out well.
3. **Should creating incidents need an API key?** (UC-10) If the key is removed while a user is reviewing, the suggestions can't be saved. If it is only emptied, they can.
4. **Should both AI features share one client?** (UC-10, UC-15) They treat a missing or empty key differently, and a new model or key setting has to be added twice.

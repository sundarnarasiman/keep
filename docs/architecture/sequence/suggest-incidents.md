# Sequence: group alerts into incidents with AI

> Reverse engineered from commit `707b47b7` on 2026-12-27. Checked again against commit `dc45c2b9` on 2026-12-28.

## Summary

This describes how a user selects alerts, asks an AI service to group them, reviews the result, and turns it into incidents ([UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai)). It takes two requests: the first asks for suggestions and saves the AI's answer, and the second creates the incidents the user accepted. No incident is created before the user confirms. The AI's answer is kept and used again for the same alerts, so asking twice doesn't give a new answer. In my tests, the user's corrections, which are meant to improve the AI, were never saved.

**Preconditions**

- The API has `OPENAI_API_KEY`. The web app has `OPENAI_API_KEY` or `OPEN_AI_API_KEY`. Otherwise its button is disabled.
- The user has `write:incident`, which only the `admin` role and API keys with the `webhook` role have.
- The selected alerts exist in Keep.

`docker-compose.common.yml` passes the key to the API only, so with the default compose files the button stays disabled. If the key isn't set there, the API receives an empty one, which counts as "set but empty" in [the table below](#what-the-user-sees-when-something-goes-wrong).

The "Try AI Correlation" buttons on the empty incident list and on an incident without alerts lead to the same screen, with alerts from the loaded page of the feed already selected. They don't check whether AI is configured.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py` and the session that `AISuggestionBl` uses.

## Diagram 1: Asking for suggestions

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/incidents.py
    participant ABL as AISuggestionBl
    participant DB as Database
    participant AI as OpenAI

    User->>UI: select alerts, then "Create incidents with AI"
    UI->>API: POST /incidents/ai/suggest, first 50 fingerprints
    API->>DB: get_last_alerts, newest first
    API->>DB: get_all_topology_data
    API->>ABL: suggest_incidents
    alt No API key, or more than 50 alerts
        ABL-->>UI: 400. See open question 4
    end
    ABL->>DB: find AISuggestion with the same alerts, by hash
    alt Found
        DB-->>ABL: the earlier answer
    else Not found
        ABL->>AI: all alert details and the service map
        Note over API,AI: This process answers no other request meanwhile. See open question 1
        alt The AI fails, or its answer isn't valid
            ABL-->>UI: 500, and the web app tries once more after 10 seconds, if the answer is JSON
        end
        AI-->>ABL: groups of alert numbers, name, severity, reason
        ABL->>DB: insert AISuggestion, commit
    end
    ABL->>ABL: _process_incidents, alert numbers become alerts
    ABL-->>UI: suggested incidents and suggestion_id
    UI-->>User: suggestions, all ticked
```

## Diagram 2: Reviewing and creating

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/incidents.py
    participant ABL as AISuggestionBl
    participant IBL as IncidentBl
    participant DB as Database
    participant WM as WorkflowManager
    participant Push as soketi

    User->>UI: edit texts and press Save Changes, drag alerts, untick some
    User->>UI: Create Incidents
    UI->>UI: compare with the original suggestions
    UI->>API: POST /incidents/ai/{suggestion_id}/commit
    API->>ABL: commit_incidents
    alt No API key, or the request can't be read or saved
        API-->>UI: 400, 422 or 500. The user sees nothing, see open question 9
    end
    ABL->>DB: insert AIFeedback, commit
    Note over ABL,DB: Its content is empty. See open question 2
    loop Each incident that is ticked
        ABL->>IBL: create_incident, generated_from_ai
        IBL->>DB: insert Incident, commit
        IBL-)Push: incident-change
        IBL->>WM: insert_incident, created, without alerts
        ABL->>IBL: add_alerts_to_incident
        IBL->>DB: link alerts, calculate severity, commit
        IBL-)Push: incident-change
        IBL->>WM: insert_incident, updated
        opt Something fails
            ABL->>ABL: log the error, go on with the next one
        end
    end
    API-)Push: incident-change
    API-->>UI: 202, list of created incidents
    UI-->>User: "Incidents created successfully"
```

`IncidentBl` is described in more detail in [Classes: incident](../class/incident.md) and its [low-level design](../lld/incident.md#diagram-1-adding-alerts-to-an-incident).

## Walkthrough

### What is sent to the AI service

- **All stored details of each alert,** including fields that only the monitoring tool knows, such as labels or links. Nothing is removed or hidden.
- **The whole service map** of the tenant (every service with a dependency), even if the alerts concern only one service.
- Fixed instructions, and a description of the expected answer. Keep doesn't ask the service to follow this description strictly, so the answer can differ from it.

The address can be changed with `OPENAI_BASE_URL`, for example to use a model inside the company.

### What the AI decides, and what is kept

| From the AI | On the created incident |
|---|---|
| Which alerts belong together | Linked alerts, as changed by the user |
| Name | `ai_generated_name`, as changed by the user |
| Reason | `generated_summary`, as changed by the user |
| Severity | **Replaced.** When the alerts are linked, Keep uses their highest severity |
| Recommended actions | Not kept, and not shown to the user |
| Confidence score and explanation | Shown, and can be edited, but not kept |

Everything stays in `AISuggestion`, where no screen or request shows it. The incident gets the type `ai`.

### Using an earlier answer again

- The key is a hash of the alerts' fingerprints in the order in which they were last received. It doesn't include the alerts' content, the service map or the model.
- **The same alerts therefore give the same answer,** also for another user, and after the model has been changed. The web app has no way to ask for a new one.
- A new event for one of the alerts usually changes the order, and so leads to a new request. In my test, this didn't happen when the newest alert received the new event.
- The incidents get new IDs each time.

### Editing the suggestions

- Name, description, and confidence score and explanation can be edited. The severity can't.
- **Edits count only after "Save Changes".** In the test, pressing "Create Incidents" while still editing created the incident with the AI's name, without a warning. By reading the code, dragging an alert while editing also discards the unsaved text.

### What the user sees when something goes wrong

| Situation | API | User sees |
|---|---|---|
| No API key | 400 | **Nothing.** The start screen returns without a message |
| `OPENAI_API_KEY` is set but empty | 500 | "AI service is unavailable.", after two tries |
| The AI service fails | 500, after up to three tries by the OpenAI library | The same |
| Something between browser and API answers 500 without JSON, for example a proxy | Not reached, or still working | **Nothing**, and no second try |
| No answer within two minutes | The API goes on waiting, if it isn't stopped first ([question 1](#open-questions)) | **Nothing**, as for "No API key" |
| The AI finds no groups | 202, empty list | **Nothing**, and the same again each time |
| An incident couldn't be created, or none was | 202, without that incident | **"Incidents created successfully"** |
| The second request fails as a whole | 400, 422 or 500 | **Nothing.** The review screen stays open |

The web app has a clear message for "No API key", but doesn't reach it: errors other than 500 are caught earlier and ignored. I ran the review screen in a simulated browser for all these rows except "set but empty" and "two minutes".

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `OPENAI_API_KEY` | Not set | Needed by the API, for suggesting **and** for creating |
| `OPENAI_MODEL_NAME` | `gpt-4o-2024-08-06` | The model |
| `OPENAI_BASE_URL` | OpenAI | Another address |
| `KEEP_AI_DISABLE_TEMPERATURE` | `false` | Leaves out a setting that some models refuse |
| `OPEN_AI_API_KEY` or `OPENAI_API_KEY` in the web app | Not set | Enables the button |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [ai_suggestion_bl](../class/ai_suggestion_bl.md), [incident](../class/incident.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-10](../00-business-use-cases.md#uc-10-group-alerts-into-incidents-with-ai) | [`AISuggestion`, `AIFeedback`](../04-object-model.md#diagram-4-incidents), [forms of an incident](../04-object-model.md#how-an-incident-changes-form) | Both diagrams | [`ai_suggestion_bl`](../class/ai_suggestion_bl.md), [`incident`](../class/incident.md) |

**Not part of this flow:** the AI page in the web app (`/ai`) belongs to a separate, external service that groups alerts by itself. It is [outside the use cases](../04-object-model.md#traceability). The AI assistant is described in [Manage an incident](manage-incident.md#diagram-5-asking-the-ai-assistant).

## Sources

| Element | Source |
|---|---|
| Both requests | `keep/api/routes/incidents.py:950`, `:981` |
| Reading the alerts | `keep/api/core/db.py:1758`, `:1796` |
| Reading the service map | `keep/topologies/topologies_service.py:157` |
| Suggesting | `keep/api/bl/ai_suggestion_bl.py:233`, `:246`, `:268` |
| Finding an earlier answer | `keep/api/bl/ai_suggestion_bl.py:48`, `:68` |
| Instructions and request to the AI | `keep/api/bl/ai_suggestion_bl.py:352`, `:405` |
| From numbers to alerts | `keep/api/bl/ai_suggestion_bl.py:468` |
| Creating, and ignored errors | `keep/api/bl/ai_suggestion_bl.py:298`, `:345` |
| Feedback | `keep/api/bl/ai_suggestion_bl.py:141`, `keep/api/models/db/ai_suggestion.py:42` |
| Which details are kept | `keep/api/core/db.py:4191` |
| `IncidentBl` | `keep/api/bl/incidents_bl.py:75`, `:127` |
| Model and temperature | `keep/api/consts.py:54`, `keep/api/utils/ai_utils.py:16` |
| Button | `keep-ui/widgets/alerts-table/ui/alert-actions.tsx:181` |
| Review screen, retry, ignored errors | `keep-ui/features/alerts/alert-create-incident-ai/ui/alert-create-incident-ai-modal.tsx:87`, `:127`, `:246`, `:397`, `:422` |
| Editing a suggestion | `keep-ui/features/alerts/alert-create-incident-ai/ui/alert-create-incident-ai-card.tsx:41`, `:148`, `:154` |
| Other ways to start | `keep-ui/widgets/alerts-table/ui/alert-table-server-side.tsx:431`, `keep-ui/features/incidents/incident-list/ui/incidents-not-found.tsx:50` |
| Error without JSON | `keep-ui/shared/api/ApiClient.ts:114` |
| Compose file | `docker-compose.common.yml:24` |
| Existing tests | `tests/test_ai_utils.py`, for the temperature setting only |

## Inferred

- **"Meant to improve the AI"** follows from the text on the review screen. No code that reads the feedback was found: `get_feedback` has no callers.
- **What the user sees** comes from running the review screen alone in a simulated browser, with a stand-in for the API. The other parts of the web app were only read.
- **The limit of 30 seconds** is Gunicorn's own default. `keep/api/config.py` and the start command don't set another one.

## Open questions

Questions 1 to 6 were tested with Keep's own routes and the real OpenAI library, using a small stand-in for the AI service and a temporary SQLite database. Questions 9 and 10 were tested by running the web app's review screen in a simulated browser.

1. **Should other users have to wait for the AI?** (UC-10) `create_with_ai` is an `async` function, but calls the AI in a way that blocks (`keep/api/bl/ai_suggestion_bl.py:407`).
   - In the test, the AI took 3 seconds, and a simple request sent after half a second was answered only when the AI had finished.
   - This stops everything in that process, including incoming alerts. The Docker image starts four (`keep/api/config.py:26`), and the others go on.
   - The OpenAI library waits up to 10 minutes for an answer by default, and tries up to three times.
   - Gunicorn, the web server in the Docker image, normally stops a process that doesn't react for 30 seconds, and Keep doesn't change this limit. A slow AI answer could therefore end the process, together with the workflows waiting in its memory. This wasn't tested.
2. **Should the user's corrections be saved?** (UC-10) `AIFeedback` expects text, but receives a dictionary, which is dropped without an error (`keep/api/bl/ai_suggestion_bl.py:316`). In the test, the saved row had no content. Even if this is fixed, whether an incident was accepted or rejected isn't part of what is passed on.
3. **Should a faulty AI answer be kept?** (UC-10) The answer is saved before it is checked (`keep/api/bl/ai_suggestion_bl.py:276`).
   - In the test, an answer with an alert number that doesn't exist, or with a group without alerts, gave an error. The same alerts then failed every time, even when the AI would have answered correctly.
   - The number 0 is accepted, and means the last alert in the list.
4. **Should every failure give a message?** (UC-10) See [the table](#what-the-user-sees-when-something-goes-wrong). If linking the alerts fails, an incident without alerts is also left behind.
5. **Should an empty list be refused?** (UC-10) The API then takes the newest alerts of the tenant, because an empty list means "no filter" (`keep/api/core/db.py:1796`). In the test, they were all sent to the AI service. If there are more than 50, the request is refused. The web app always sends a selection.
6. **Should the second request be checked?** (UC-10) `suggestion_id` isn't compared with anything. In the test, sending the same request twice created the incidents twice, and a made-up ID worked too. MySQL and PostgreSQL should refuse a made-up ID.
7. **Should workflows start before the alerts are added?** (UC-10, UC-13) The "created" event has no alerts, and the severity from the AI. A workflow that sends a message on "created" therefore reports 0 alerts, and possibly the wrong severity.
8. **Is it acceptable to send all alert details to an outside service?** (UC-10) Alerts can contain host names, customer data or passwords in error messages. The review screen doesn't mention that the data leaves Keep.
9. **Should a failed "Create Incidents" show an error?** (UC-10) The message is set, but only the start screen displays it, not the review screen (`keep-ui/features/alerts/alert-create-incident-ai/ui/alert-create-incident-ai-modal.tsx:422`). In the test, a 500 left the review screen unchanged. A user would probably press the button again, which can create incidents twice if the first request had partly worked.
10. **Should unsaved edits be kept or cause a warning?** (UC-10) See [Editing the suggestions](#editing-the-suggestions).
11. **Can the second try after a proxy timeout work?** (UC-10) A comment in the web app says that the second try is meant for the 30-second limit of the Next.js server. It happens only for a 500 with JSON (`keep-ui/features/alerts/alert-create-incident-ai/ui/alert-create-incident-ai-modal.tsx:131`). Whether Next.js answers with JSON in that case wasn't checked.

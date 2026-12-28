# Sequence: manage an incident to resolution

> Reverse engineered from commit `eaadf841` on 2026-12-26. Checked again against commit `a09e1a89` on 2026-12-27.

## Summary

This describes what happens when a person works on an incident: opening it, taking ownership, changing its status, commenting, and merging or splitting it ([UC-11](../00-business-use-cases.md#uc-11-manage-an-incident-to-resolution)). Every action is a request from the browser to the API, and the person waits for the answer. Most actions go through `IncidentBl`, which saves the change, tells other browsers and starts matching workflows. Not every action does all three, and the differences are easy to miss, so a [table](#what-each-action-triggers) lists them. The AI assistant is separate: it runs through the web app's own server and uses the same API to make changes.

**Preconditions**

- The incident exists: raised by a [rule or application](correlate-alerts.md), imported, or created by a user.
- The user has `read:incident` to view it and `write:incident` to change it. Its alerts and workflow runs need `read:incidents`, and the incident list needs `read:alert`. The built-in roles Admin and NOC can read all of these.
- The AI assistant needs `OPEN_AI_API_KEY` or `OPENAI_API_KEY` in the web app.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: Reviewing and taking ownership

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/incidents.py
    participant DB as Database

    User->>UI: open the incident
    UI->>API: GET /incidents/{id}
    API->>DB: get_incident_by_id, get_rule
    API-->>UI: IncidentDto
    UI->>API: GET its alerts, workflow runs and activity, as each tab opens
    API-->>UI: lists
    User->>UI: assign to me
    UI->>API: POST /incidents/{id}/assign
    API->>DB: save AlertAudit, commit
    API->>DB: save assignee, commit
    API-->>UI: 202
    UI->>API: reload the incident and the list
```

## Diagram 2: Changing the status

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as api/routes/incidents.py
    participant IBL as IncidentBl
    participant Enr as EnrichmentsBl
    participant DB as Database
    participant WM as WorkflowManager

    User->>API: POST /incidents/{id}/status
    API->>IBL: change_status
    IBL->>DB: get_incident_by_id
    alt Not found
        API-->>User: 404
    end
    opt New status is resolved or acknowledged
        IBL->>Enr: batch_enrich, same status for all its alerts
        Enr->>DB: save AlertEnrichment and AlertAudit, commit
    end
    opt New status is resolved
        IBL->>IBL: set end_time
    end
    opt Someone else owns it, or nobody does
        IBL->>DB: set assignee to this user, add AlertAudit
    end
    IBL->>DB: set status, add AlertAudit, commit
    IBL->>WM: insert_incident, updated
    API-->>User: IncidentDto
```

## Diagram 3: Commenting

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as api/routes/incidents.py
    participant DB as Database
    participant Push as soketi
    participant Others as Other browsers

    User->>API: POST /incidents/{id}/comment, with mentioned users
    API->>DB: add AlertAudit
    loop Each mentioned user
        API->>DB: add CommentMention
    end
    API->>DB: commit all together
    API-)Push: incident-comment
    Push-)Others: forward the message
    Others->>API: reload the activity
    API-->>User: AlertAudit
```

## Diagram 4: Merging and splitting

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as api/routes/incidents.py
    participant IBL as IncidentBl
    participant DB as Database
    participant WM as WorkflowManager

    Note over User,WM: Merge
    User->>API: POST /incidents/merge
    API->>DB: merge_incidents_to_id
    alt Destination not found
        API-->>User: 400
    end
    loop Each source incident
        DB->>DB: mark as merged, unlink its alerts, commit
        DB->>DB: link the alerts to the destination, commit
        opt Database error
            DB->>DB: undo only what isn't committed, add to the failed list
        end
    end
    alt All merged
        API-->>User: list of merged incidents
    else Some failed
        Note over API,User: Server error. See open question 2
    end

    Note over User,WM: Split
    User->>API: POST /incidents/{id}/split
    API->>IBL: add_alerts_to_incident(destination)
    IBL->>DB: link alerts, commit
    IBL->>WM: insert_incident, updated
    API->>IBL: delete_alerts_from_incident(source)
    IBL->>DB: unlink alerts, commit
    IBL->>WM: insert_incident, updated
    API-->>User: alerts that were moved
```

## Diagram 5: Asking the AI assistant

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant Next as Next.js /api/copilotkit
    participant AI as OpenAI
    participant API as Keep API
    participant Tool as Connected tool

    User->>UI: ask a question
    UI->>Next: question, incident details and alerts
    Next->>AI: chat request
    AI-->>Next: answer, or an action to carry out
    Next-->>UI: answer or action
    opt The assistant chose an action
        alt Look something up, such as a trace
            UI->>API: POST /providers/{id}/invoke/{method}
            API->>Tool: request
            Tool-->>UI: result, through the API
        else Change the incident
            UI->>API: PUT /incidents/{id} or POST /incidents/{id}/enrich
        end
    end
    UI-->>User: answer
```

The conversation is kept in the browser's local storage, not in Keep's database.

## What each action triggers

| Action | Recorded in the activity | Starts workflows | Refreshes other browsers |
|---|---|---|---|
| Create | No | `created` | Yes |
| Edit name, summary or link to a past incident | No | `updated` | Yes |
| Edit the assignee | Yes | `updated` | Yes |
| Assign to me | Yes | No | No |
| Change status | Yes | `updated` | **No** |
| Change severity | Only if a comment is sent | `updated` | Yes |
| Comment | Yes | No | Yes, the activity only |
| Add or remove alerts, split | No | `updated` | Yes |
| Merge | **No** | **No** | **No** |
| Delete | No | `deleted` | Yes |
| Set the status to `deleted` through the API | Yes | `updated`, not `deleted` | **No** |
| Confirm a suggested incident | No | No | No |
| Add or remove extra fields (enrich, unenrich) | Yes | No | Yes |

The browser of the person making the change reloads its own data after most of these actions.

Confirming [fails with an error today](../04-object-model.md#open-questions), so its row comes from reading the code.

## Walkthrough

### Status

- **Alerts follow the incident only for `resolved` and `acknowledged`.** Setting an incident back to `firing` doesn't change its alerts. In the test, they stayed `resolved`.
- **Whoever changes the status becomes the owner,** even if someone else owned the incident.
- **The change to the alerts is temporary.** The next event for an alert removes it, as described in the [object model](../04-object-model.md#alert).
- **It isn't one transaction.** The alerts are saved first. If the second save fails, the alerts are resolved but the incident isn't.
- **Alert workflows don't run** for the alerts changed this way. Only incident workflows do.
- **Any status can be chosen.** The web app's menu includes `merged`, which marks the incident as merged without a destination. It hides `deleted`, but the API accepts it.
- Reopening an incident leaves the old `end_time` in place until it is resolved again.

### Severity

- Setting the severity by hand turns on `forced_severity`. From then on, alerts no longer change it.

### Merging

- The source incidents stay in the database, with the status `merged` and a link to the destination.
- The alert count, severity, services and sources of the destination are recalculated.
- **A merge that fails halfway loses the alerts.** The source is already marked as merged and its alerts are unlinked before they are linked to the destination. In a test where the linking failed, the source was `merged` with no alerts, and the destination didn't have them either. The alerts themselves still exist, but belong to no incident.

### Splitting

- **Splitting an incident into itself removes the chosen alerts from it.** The web app doesn't offer this, but the API accepts it.

### Comments

- The comment is saved before other browsers are told. If soketi can't be reached, the user gets an error **although the comment was saved**, and may send it again. The other actions only log this problem.

### Summaries

- Users can write a summary, or have the AI assistant create one in the web app.
- A background job for summaries is queued only when `EE_ENABLED` and `REDIS` are on and the incident has more than 5 alerts (`MIN_INCIDENT_ALERTS_FOR_SUMMARY_GENERATION`) and no summary by a user. No function that does this job [was found](../lld/incident.md#open-questions).

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [incident](../class/incident.md), [workflowmanager](../class/workflowmanager.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-11](../00-business-use-cases.md#uc-11-manage-an-incident-to-resolution) | [`Incident`, `CommentMention`](../04-object-model.md#diagram-4-incidents), [incident states](../04-object-model.md#incident) | All diagrams | [`incident`](../class/incident.md) |
| [UC-13](../00-business-use-cases.md#uc-13-automate-the-response-to-alerts-and-incidents) | [`Workflow`](../04-object-model.md#diagram-5-workflows) | [`WorkflowManager`](#diagram-2-changing-the-status), as one step | [`workflowmanager`](../class/workflowmanager.md) |

"As one step" means this document shows where the use case fits in, not how it works inside. Related flows: [correlate alerts](correlate-alerts.md), and [run workflows](run-workflows.md), which continues from `insert_incident`.

## Sources

| Element | Source |
|---|---|
| Viewing an incident | `keep/api/routes/incidents.py:353`, `:546`, `:651`, `keep/api/routes/alerts.py:1368` |
| Create, edit, delete | `keep/api/routes/incidents.py:97`, `:384`, `:445` |
| Assign | `keep/api/routes/incidents.py:811` |
| Status | `keep/api/routes/incidents.py:844`, `keep/api/bl/incidents_bl.py:478` |
| Alerts changed with the incident | `keep/api/bl/enrichments_bl.py:672`, `keep/api/core/db.py:1390` |
| Severity | `keep/api/routes/incidents.py:868`, `keep/api/core/db.py:5134` |
| Comment and mentions | `keep/api/routes/incidents.py:896` |
| Merge | `keep/api/routes/incidents.py:499`, `keep/api/core/db.py:4930` |
| Removing alerts, saved separately | `keep/api/core/db.py:4762` |
| Telling browsers about a comment | `keep/api/routes/incidents.py:936` |
| Confirm, enrich, unenrich | `keep/api/routes/incidents.py:1025`, `:1054`, `:1105` |
| Split | `keep/api/routes/incidents.py:464` |
| Events after a change | `keep/api/bl/incidents_bl.py:319`, `:377` |
| Editing in the database | `keep/api/core/db.py:4241` |
| Background summary | `keep/api/bl/incidents_bl.py:224` |
| Browser actions | `keep-ui/entities/incidents/model/useIncidentActions.tsx:75` |
| Status menu | `keep-ui/features/incidents/change-incident-status/ui/incident-change-status-select.tsx` |
| AI assistant | `keep-ui/app/api/copilotkit/route.ts`, `keep-ui/app/(keep)/incidents/[id]/chat/incident-chat.tsx` |
| AI summary | `keep-ui/app/(keep)/incidents/[id]/incident-overview.tsx:85` |
| Live updates in the browser | `keep-ui/utils/hooks/useIncidents.ts:206` |
| Existing tests | `tests/test_incidents.py`, `tests/e2e_tests/incidents_alerts_tests/test_mentions_in_incident_comments.py` |

## Inferred

- **The order in which people work** (review, assign, change status, comment) follows the use case. The code allows these actions in any order.

## Open questions

Questions 1 and 2, and the test results above, come from running the functions involved with a temporary SQLite database. The rest come from reading the code.

1. **Should an edit clear fields that weren't sent?** Editing an incident resets the user's summary and the link to a past incident if the request leaves them out (`keep/api/core/db.py:4277`, `:4285`). In the test, changing only the name removed both.
   - The web app's edit form sends both fields, so it isn't affected.
   - The web app's "generate summary" action sends only the summary. In the test, that replaced the user's own summary with the AI text and removed the link.
   - Sending a severity through the same request stored the word `high` in a number column. MySQL and PostgreSQL would probably reject it. The web app uses a separate request for severity.
2. **What should the user see if some incidents fail to merge?** The code tries to report which ones failed, but builds the error message incorrectly (`keep/api/routes/incidents.py:530`). In the test, this raised a `ValueError`, so the user would get a general server error although some incidents were merged. The incidents that failed may have [lost their alerts](#merging).
3. **Should other users see a status change at once?** Unlike the severity request, this one doesn't pass on the live update connection (`keep/api/routes/incidents.py:854`).
4. **Should comments on a status change be saved?** The request accepts a comment and mentioned users, but both are ignored (`keep/api/routes/incidents.py:856`). The web app doesn't send them today.
5. **Should merging be recorded and announced?** It leaves no activity entry, starts no workflows and refreshes no other browsers.
6. **Can a split leave alerts in both incidents?** They are added to the new incident before being removed from the old one, in separate saves (`keep/api/routes/incidents.py:483`).
7. **Is search kept up to date when an incident's status changes its alerts?** The new alert status is saved in the database, but `EnrichmentsBl.batch_enrich` doesn't update Elasticsearch (`keep/api/bl/enrichments_bl.py:672`). This matters only when Elasticsearch is turned on.

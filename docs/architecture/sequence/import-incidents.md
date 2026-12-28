# Sequence: import incidents from other tools

> Reverse engineered from commit `7f673819` on 2026-12-27. Checked again against commit `3c62efdb` on 2026-12-28.

## Summary

This describes how incidents from PagerDuty, ServiceNow and Grafana Incident get into Keep ([UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools)). A tool can send an incident at once (only PagerDuty is set up for this), or Keep pulls all of them, once a week by default. Both ways end in `process_incident`, which updates the incident if Keep already has it, and creates it otherwise. The tool is always right: **each import overwrites what people changed in Keep**, and brings back incidents they deleted or merged. The ID of an imported incident is calculated from its number in the tool, so incidents with the same number get mixed up.

**Preconditions**

- The tool is connected ([UC-01](connect-tools.md)), and is one of the three that support incidents.
- To send incidents, the tool needs an API key with `write:incident`, such as the shared `webhook` key.
- To be pulled, pulling must be allowed for the tool.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: PagerDuty sends an incident

```mermaid
sequenceDiagram
    autonumber
    participant PD as PagerDuty
    participant API as api/routes/incidents.py
    participant Prov as PagerdutyProvider
    participant PI as process_incident
    participant DB as Database

    PD->>API: POST /incidents/event/pagerduty
    API->>Prov: format_incident
    Prov-->>API: IncidentDto, or an empty list
    alt REDIS is on
        API-)PI: enqueue async_process_incident for an ARQ worker
    else
        API-)PI: background task, after the answer
    end
    API-->>PD: 202
    PI->>DB: find, then update or create. See diagram 3
```

The answer is 202 even if saving fails later. PagerDuty also sends events that aren't incidents, such as notes. For these, `format_incident` returns an empty list, and nothing happens.

## Diagram 2: Keep pulls incidents

```mermaid
sequenceDiagram
    autonumber
    participant Pull as pull_data_from_providers
    participant Prov as Provider
    participant Tool as Tool
    participant PI as process_incident
    participant DB as Database

    Note over Pull: Started when someone opens certain alert pages
    loop Each connected tool that is due
        Pull->>DB: update_provider_last_pull_time, commit
        Pull->>Prov: get_alerts_by_fingerprint
        opt The tool supports incidents
            Pull->>Prov: get_incidents
            Prov->>Tool: read incidents, page by page
            opt PagerDuty
                Prov->>Tool: read the alerts of each incident
            end
            alt Something fails, even for one PagerDuty incident
                Pull->>Pull: log the error, save no incidents. See open question 7
            else
                Prov-->>Pull: list of IncidentDto
                Pull->>PI: process_incident, with the whole list
            end
        end
        Pull->>Pull: service map, then the alerts from the second step
    end
```

What starts a pull, and how often, is described in [Receive an alert](receive-alerts.md). If reading the incidents fails, the error is logged, and the next try is a week later. What is saved until then depends on the tool:

| Tool | If a request fails |
|---|---|
| PagerDuty | On a later page of the list, the pages read before are kept. In all other cases, nothing is saved |
| ServiceNow | The incidents read before are kept. If the first request fails, it looks like "no incidents" |
| Grafana Incident | Nothing is saved |

## Diagram 3: Saving an incident

This is `process_incident`.

```mermaid
sequenceDiagram
    autonumber
    participant PI as process_incident
    participant IBL as IncidentBl
    participant PE as process_event
    participant DB as Database
    participant WM as WorkflowManager

    loop Each incident
        PI->>DB: get_incident_by_id
        opt Not found
            PI->>DB: get_incident_by_fingerprint
        end
        alt Found
            PI->>IBL: update_incident
            IBL->>DB: overwrite the fields, commit
            IBL->>WM: insert_incident, updated, even if nothing changed
        else New
            PI->>IBL: create_incident
            IBL->>DB: insert Incident, commit
            IBL->>WM: insert_incident, created
        end
        opt It has alerts (only pulled from PagerDuty)
            PI->>PE: process the alerts as in UC-02
            PE-->>PI: alerts that aren't repeats
            PI->>IBL: sync_add_alerts_to_incident
            IBL->>DB: link the alerts, commit
            Note over IBL,DB: Then an error. The figures aren't updated. See open question 4
        end
    end
    opt An incident can't be saved
        PI->>PI: log the error, skip all that follow
    end
```

Browsers aren't told about imported incidents, because `process_incident` creates `IncidentBl` without the live update connection. Users see them after the next reload. For alerts that come with a PagerDuty incident, `process_event` does send its usual `poll-alerts` message.

## Walkthrough

### The three tools

| | PagerDuty | ServiceNow | Grafana Incident |
|---|---|---|---|
| Sends incidents by itself | Yes, set up by Keep | Possible, but must be set up by hand | No. The request fails with a server error |
| Pulled | The newest 300 | All | All |
| Alerts of the incident | Yes, when pulled | No | No |
| Name in Keep | `PD-<title>-<id>` | `SN-<title>-<number>` | **None** |
| Severity | From the urgency, or else the priority | From the impact | From the severity |
| Alert count shown | As PagerDuty says, 0 if missing | Always 0 | The number of **all** pulled incidents |
| Creation time | From the tool | From the tool | **The time of the last import** |
| End time | No | Yes | Yes |
| Person in charge | No | Yes | No |

- **Grafana incidents have no name**, because the title is put in a field that isn't saved. They all look alike in the list.
- **The creation time of Grafana incidents moves with every import,** because the tool's time is also put in a field that isn't saved. In the test, importing the same incident twice gave two different times. On the [dashboard](report-performance.md#the-same-measure-calculated-differently), these incidents therefore appear at the time of the last import, and the report's "time to detect" becomes far too long.
- Without an end time, PagerDuty incidents are missing from the [time to resolve](report-performance.md#the-same-measure-calculated-differently).
- For PagerDuty, one pull makes a request for each incident. In my test, 1,000 waiting incidents led to 303 requests.
- With a routing key only, nothing is pulled from PagerDuty.

### How Keep recognises an incident

1. The provider makes an ID from the incident's number or ID in the tool, using MD5. The same text always gives the same ID.
2. `process_incident` looks for this ID in the tenant.
3. If it isn't there, it looks for the `fingerprint`, which is the same text without MD5.

Neither contains the name of the tool or of the connection. So `1` from Grafana and `1` from ServiceNow are the same incident to Keep.

### What an import does to work done in Keep

In the test, a user changed an imported ServiceNow incident, which was then imported again without any changes in the tool:

| Field | After the import |
|---|---|
| Name | Back to the name from the tool |
| Status `acknowledged` | Back to `firing` |
| Severity | Back to the tool's severity |
| Summary | **Deleted** |
| Link to a past incident | Deleted (from reading the code) |
| Number of alerts | 0, although 2 linked alerts are still there |
| Person in charge | Kept if the tool names nobody, otherwise overwritten |
| Deleted incident | **`firing` again** |
| Merged incident | **`firing` and visible again.** It still points to the incident it was merged into |
| Severity marked as set by hand | The mark is removed |
| End time | Kept if the tool has none, so an incident that was opened again in the tool keeps its old end time (from reading the code) |

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `KEEP_PULL_DATA_ENABLED` | `true` | Allows pulling |
| `KEEP_PULL_INTERVAL` | 10080 minutes (one week) | Time between pulls |
| `KEEP_PAGERDUTY_MAX_ITERATIONS` | 2, which gives 3 pages of 100 | **Setting it breaks pulling.** See open question 6 |
| `REDIS` | `false` | Sent incidents are processed by ARQ workers, with retries |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [incident](../class/incident.md), [tasks](../class/tasks.md), [providers](../class/providers.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`BaseIncidentProvider`](../04-object-model.md#diagram-6-providers-and-service-topology) | [Sending](#diagram-1-pagerduty-sends-an-incident), [pulling](#diagram-2-keep-pulls-incidents) | [`providers`](../class/providers.md) |
| [UC-03](../00-business-use-cases.md#uc-03-import-incidents-from-other-tools) | [`Incident`](../04-object-model.md#diagram-4-incidents), [forms of an incident](../04-object-model.md#how-an-incident-changes-form) | [Saving](#diagram-3-saving-an-incident) | [`tasks`](../class/tasks.md), [`incident`](../class/incident.md) |

Related flows: [Receive an alert](receive-alerts.md) for the alerts, and [Run workflows](run-workflows.md), which continues from `insert_incident`.

## Sources

| Element | Source |
|---|---|
| Request | `keep/api/routes/incidents.py:734`, `:773`, `:777`, `:798` |
| Saving | `keep/api/tasks/process_incident_task.py:15`, `:54`, `:71`, `:85`, `:97`, `:137` |
| ARQ | `keep/api/arq_worker.py:47` |
| Pulling | `keep/api/routes/preset.py:50`, `:108`, `:124` |
| Interval | `keep/api/consts.py:9` |
| `BaseIncidentProvider` | `keep/providers/base/base_provider.py:933` |
| PagerDuty | `keep/providers/pagerduty_provider/pagerduty_provider.py:628`, `:949`, `:977`, `:1113`, `:1147`, `:1162` |
| ServiceNow | `keep/providers/servicenow_provider/servicenow_provider.py:320`, `:338`, `:344`, `:382` |
| Grafana Incident | `keep/providers/grafana_incident_provider/grafana_incident_provider.py:133`, `:147`, `:196`, `:238`, `:250` |
| Setting up PagerDuty | `keep/providers/providers_service.py:443` |
| Overwriting | `keep/api/core/db.py:4261`, `:4277`, `:4285`, `keep/api/models/incident.py:228` |
| Live update for alerts | `keep/api/tasks/process_incident_task.py:97`, `keep/api/tasks/process_event_task.py:673` |
| Finding by fingerprint | `keep/api/core/db.py:4293` |
| Workflow events | `keep/api/bl/incidents_bl.py:114`, `:388` |
| Existing tests | `tests/test_pagerduty_provider.py`, `tests/test_servicenow_provider.py`, for turning tool data into `IncidentDto`. None found for the request, `process_incident` or Grafana Incident |

## Inferred

- **"All look alike in the list"** comes from the missing name in the database. The web app wasn't run.
- **ServiceNow "must be set up by hand"**: the request accepts ServiceNow data, but no code sets it up.
- **Names from ServiceNow.** By default, ServiceNow sends people and groups as internal IDs, and Keep doesn't ask for names. The person in charge and the service are therefore probably shown as IDs. This comes from general knowledge of ServiceNow.
- **How real tools answer** wasn't checked. Made-up data and stand-ins took their place.

## Open questions

Questions 1 to 7 were tested by running the project's code on a temporary SQLite database.

1. **Should an import overwrite people's work?** (UC-03, UC-11) See [the table](#what-an-import-does-to-work-done-in-keep). `update_incident_from_dto_by_id` takes every field from the tool, and always empties the summary if the tool has none (`keep/api/core/db.py:4285`).
2. **Should incidents with the same number be kept apart?** (UC-03) The ID is made from the number alone (`keep/providers/servicenow_provider/servicenow_provider.py:338`), and must be unique in the whole database.
   - **Two connections or tools in one tenant:** in the test, the incident from a second ServiceNow replaced the first one's.
   - **Two tenants:** in the test, the second tenant couldn't save the incident, and all incidents after it in the list were lost as well.
   - ServiceNow and Grafana Incident count upwards, so the same numbers are likely.
3. **Should unchanged incidents start workflows?** (UC-03, UC-13) Each import sends "updated" for every incident it finds, even without changes. A pull from ServiceNow does this for all incidents, including old ones that were resolved long ago.
4. **Should alerts be counted for imported incidents?** (UC-03) Linking them ends with a `KeyError`, so the severity, services and times of the alerts are never used. The cause is described in the [incident design](../lld/incident.md#open-questions).
5. **Should one faulty incident stop the others?** (UC-03) One `try` covers the whole list. In the test, the second of three failed, and the third wasn't saved.
6. **Are these smaller points intended?** (UC-03)
   - Setting `KEEP_PAGERDUTY_MAX_ITERATIONS` stops pulling with a `TypeError`, because the value stays text (`keep/providers/pagerduty_provider/pagerduty_provider.py:949`).
   - The request fails with a server error for tools without incidents, for Grafana Incident, and for PagerDuty data in another form. ServiceNow data in another form is answered with 202, and nothing is saved.
   - Every new or updated incident logs the error "Tenant ID is not set in incident", which has no effect.
7. **Should one PagerDuty incident be able to stop the whole pull?** (UC-03) The incidents are saved only after all of them have been read (`keep/providers/pagerduty_provider/pagerduty_provider.py:1120`).
   - In the test, reading the alerts of the second of three incidents failed, and none of the three was returned. An incident without a title had the same effect, through an `AttributeError`.
   - With 300 incidents and as many requests, a single failure is enough. The next try is a week later by default.

# Sequence: monitor and find alerts

> Reverse engineered from commit `5c13a497` on 2026-12-27. Checked again against commit `2923b4f5` on 2026-12-28.

## Summary

This describes how people watch and search alerts in the web app ([UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts)). The page turns every filter, search and time range into one CEL expression and sends it to `POST /alerts/query`, which translates it to SQL. When new alerts arrive, soketi tells the browser, which then updates the visible rows or reloads the list. Filters can be saved as views (called presets), and a view can play a sound while it contains firing alerts, as long as Keep's browser tab is visible. The alert pages always search the database, even when Elasticsearch is turned on.

**Preconditions**

- The user is signed in and has `read:alert`. Creating or changing a saved view needs `write:presets`, deleting one needs `delete:presets`, and adding a filter needs `write:incident`. The `noc` role has none of these.
- Live updates need soketi. Without it, users see new alerts only when they reload or change a filter.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/alerts.py`, `facets.py` and `db.py`.

## Diagram 1: Opening the feed and filtering

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/alerts.py
    participant CEL as cel_to_sql
    participant DB as Database
    participant Pull as pull_data_from_providers

    User->>UI: open the feed or a saved view
    UI->>API: GET /alerts/facets
    API-->>UI: list of filters
    UI->>UI: join search, time range and filters into one CEL text
    UI->>API: POST /alerts/query, with CEL, sorting and page
    API-)Pull: run after the answer is sent
    API->>CEL: convert_to_sql_str_v2
    alt The expression can't be read
        API-->>UI: 400
    end
    API->>DB: count the matches, then read one page
    alt The database reports an error
        API-->>UI: no alerts, count 0. See open question 1
    end
    API->>DB: enrich_alerts_with_incidents
    API-->>UI: alerts and total count
    UI->>API: POST /alerts/facets/options
    API->>DB: count the matches for each filter value
    API-->>UI: values and counts
    User->>UI: choose a filter value, or type an expression
    UI->>API: POST /alerts/query again, from the first page
```

## Diagram 2: Live updates

```mermaid
sequenceDiagram
    autonumber
    participant PE as process_event
    participant Push as soketi
    participant UI as Browser (keep-ui)
    participant API as Keep API

    UI->>API: POST /pusher/auth, for the tenant's channel
    API-->>UI: permission to listen
    PE-)Push: poll-alerts, with the fingerprints if there are at most 100
    Push-)UI: forward the message
    alt The user paused updates
        UI->>UI: ignore the message
    else All these alerts are already on the page
        UI->>API: POST /alerts/batch, with the fingerprints
        API-->>UI: their latest state
        UI->>UI: replace the rows and sort the page
        Note over UI: The filter isn't checked again. See open question 2
    else Some are not on the page, or no fingerprints were sent
        loop Every 6 seconds. Meant to stop after 15 seconds, see open question 8
            UI->>API: POST /alerts/query
            API-->>UI: alerts and total count
        end
    end
```

## Diagram 3: Looking at one alert

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/alerts.py
    participant DB as Database

    User->>UI: click a row
    UI->>UI: open the side panel with the data already loaded
    UI->>API: GET /alerts/{fingerprint}/audit
    API->>DB: get_alert_audit, the latest 50 entries
    alt Nothing was recorded for this alert
        API-->>UI: 404
    else Something was recorded
        API-->>UI: activity
    end
    opt The user chooses History in the menu
        UI->>API: GET /alerts/{fingerprint}/history
        API->>DB: get_alerts_by_fingerprint, up to 1,000 events
        API-->>UI: earlier events
    end
```

## Diagram 4: Saving a view, and playing a sound

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    actor User
    participant UI as Browser (keep-ui)
    participant API as Keep API
    participant DB as Database

    Admin->>UI: save the current filter as a view
    UI->>UI: convert the CEL to SQL for Elasticsearch
    UI->>API: POST /preset
    API->>DB: insert Tag if new, commit
    API->>DB: insert Preset, commit
    API->>DB: insert PresetTagLink, commit
    API-->>UI: PresetDto
    Note over User,UI: Any user who can see the view
    UI->>API: GET /preset
    API->>DB: shared views, and the user's own private ones
    API-->>UI: list of views
    loop Every 5 seconds, while there are noisy views
        UI->>API: POST /alerts/query, count only, one view at a time until one has alerts
        API-->>UI: number of firing alerts that aren't dismissed
        alt At least one
            UI-->>User: play the sound
        else None
            UI->>UI: stop the sound
        end
    end
    User->>UI: click the speaker icon to silence a view
    UI->>UI: remember it in this browser only
```

## Walkthrough

### Finding alerts

- **One row for each fingerprint.** The list shows the latest event of each alert, from `lastalert`. Earlier events are in the history.
- **Only the newest 50,000 alerts can be found** (`KEEP_LAST_ALERTS_LIMIT`). Older ones aren't counted either.
- A value changed by a person or a workflow is used before the value sent by the tool.
- A misspelled field name gives an empty list, not an error.
- `severity > 'low'` compares by importance here. In correlation rules it doesn't, as the [class document](../class/rulesengine.md#two-ways-of-reading-cel) shows.
- Every search also starts `pull_data_from_providers` in the background. It usually does nothing, because each tool is pulled at most once every 7 days. See [Receive an alert](receive-alerts.md#pulling).

### Filters

- Five filters are always there: severity, status, source, incident and dismissed. Users with `write:incident` can add their own, which everyone in the tenant sees.
- The counts for one filter take the other filters into account.
- At most 50 values are shown for each filter.

### Live updates

- When alerts arrive, the backend sends at most one `poll-alerts` message every 15 seconds for each tenant and process. Changes made by a user are sent at once, without this limit.
- The browser is meant to keep reloading for 15 seconds after a message, to catch alerts in between. **In the test, it never stopped.** See open question 8.
- Alerts pulled from a tool don't send a message.
- `poll-presets` makes the browser reload the list of views, not the alerts in them.

### Saved views

- A view is a name and a list of options: the CEL expression, the same filter as SQL, tabs and column settings.
- `feed` is built in and isn't stored in the database.
- The sound is worked out in the browser. It is part of the "Alerts" section of the menu, so no sound plays while that section is closed. See also open question 9.
- If checking one noisy view fails, for example because its expression can't be read, the noisy views after it aren't checked.
- The API has code for the sound too (`search_preset_alerts`), but nothing calls it.

### Where Elasticsearch is used

| Request | Searches | Used by |
|---|---|---|
| `POST /alerts/query` | Always the database | The alert pages, counts and sounds |
| `GET /preset/{name}/alerts` | Elasticsearch, if it is on | API users, the provider images settings page, and the alert history window, which doesn't use the result |
| `POST /alerts/search` | Elasticsearch, if it is on | API users, and the AI assistant in the workflow builder, to learn the field names |
| Workflow steps that read alerts from Keep | Always the database | [Workflows](run-workflows.md) with the `keep` provider |

With several tenants, Elasticsearch is used only for a tenant whose `search_mode` is set to `elastic`.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `KEEP_LAST_ALERTS_LIMIT` | 50,000 | How many alerts can be found |
| `KEEP_PULL_DATA_ENABLED` | `true` | Pulls from tools when someone searches |
| `KEEP_PULL_INTERVAL` | 10,080 minutes (7 days) | Shortest time between pulls |
| `PUSHER_DISABLED` | `false` | Turns off live updates |
| `PUSHER_POLLING_INTERVAL` | 15 seconds | Shortest time between messages |
| `ELASTIC_ENABLED` | `false` | See the table above |
| `ALERT_SIDEBAR_FIELDS` | All parts | Which parts the side panel shows, such as the activity (`timeline`) |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagrams: [cel_to_sql](../class/cel_to_sql.md), and [rulesengine](../class/rulesengine.md), in part

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-07](../00-business-use-cases.md#uc-07-monitor-and-find-alerts) | [`LastAlert`, `AlertDto`](../04-object-model.md#diagram-2-alerts), [`Preset`, `Tag`, `Facet`](../04-object-model.md#diagram-7-access-and-saved-views) | All diagrams | [`cel_to_sql`](../class/cel_to_sql.md); [`rulesengine`](../class/rulesengine.md), only `SearchEngine` and `filter_alerts` |

Related flows: [Receive an alert](receive-alerts.md), which sends the live updates. Changing an alert, such as dismissing or assigning it, is described in [Take ownership of and act on alerts](act-on-alerts.md).

## Sources

| Element | Source |
|---|---|
| Searching | `keep/api/routes/alerts.py:195`, `keep/api/core/alerts.py:372` |
| Fields that can be searched | `keep/api/core/alerts.py:42` |
| Limit on alerts | `keep/api/core/alerts.py:40`, `:227` |
| Filters and counts | `keep/api/routes/alerts.py:94`, `keep/api/core/facets.py:57` |
| Joining the filters | `keep-ui/widgets/alerts-table/ui/useAlertsTableData.ts:236` |
| Updating rows, reloading | `keep-ui/widgets/alerts-table/ui/useAlertsTableData.ts:176`, `:222`, `:299`, `:330` |
| Listening for messages | `keep-ui/utils/hooks/useAlertPolling.ts`, `keep/api/routes/pusher.py:12` |
| Sending messages | `keep/api/tasks/process_event_task.py:582`, `keep/api/consts.py:61`, `keep/api/tasks/notification_cache.py:23`, `keep/api/routes/alerts.py:995` |
| Adding a filter | `keep/api/routes/facets.py:29` |
| Alerts by fingerprint | `keep/api/routes/alerts.py:282`, `:303`, `:784` |
| Activity | `keep/api/routes/alerts.py:1367`, `keep/api/core/db.py:3748` |
| Side panel | `keep-ui/features/alerts/alert-detail-sidebar/ui/alert-sidebar.tsx:56` |
| Saved views | `keep/api/routes/preset.py:201`, `:250`, `:317`, `:347`, `:421` |
| Who sees which views | `keep/api/core/db.py:3473` |
| Saving from the web app | `keep-ui/entities/presets/model/usePresetActions.ts:11` |
| Sound | `keep-ui/features/presets/custom-preset-links/ui/PresetsNoise.tsx:35`, `:58` |
| Where the sound is placed | `keep-ui/components/navbar/AlertsLinks.tsx:108` |
| Choosing where to search | `keep/searchengine/searchengine.py:26` |
| Searching from a workflow | `keep/providers/keep_provider/keep_provider.py:123` |
| Searching from the AI assistant | `keep-ui/features/workflows/ai-assistant/ui/WorkflowBuilderChat.tsx:348`, `keep-ui/utils/hooks/useSearchAlerts.ts:36` |
| Existing tests | `tests/test_search_alerts.py`, `tests/test_search_alerts_configuration.py`, `tests/test_assignee_facet_filter.py`, `tests/cel_to_sql/`, `tests/e2e_tests/incidents_alerts_tests/test_filtering_sort_search_on_alerts.py`, `keep-ui/widgets/alerts-table/ui/__tests__/useAlertsTableData.test.ts` |

## Inferred

- **"Nothing calls it"** is based on searching for the name in `keep` and `keep-ui`.
- **What happens in the browser** comes from reading the code, except questions 8 to 10. The web app as a whole wasn't run.

## Open questions

Questions 1, 3, 4 and 5 were tested by running the project's queries and routes on a temporary SQLite database. Questions 8 to 10 were tested by running the web app's own code (`useAlertsTableData.ts`, `PresetsNoise.tsx`) in a simulated browser, with a stand-in for the API. The rest come from reading the code.

1. **Should users be told when the database fails?** If the database reports an operational error, `query_last_alerts` returns an empty list and a count of 0 (`keep/api/core/alerts.py:418`). The filter counts do the same. In the test, a failed query looked the same as "no alerts". For someone watching alerts, that could look like good news. A noisy view would also go silent.
2. **Should an updated alert leave the page when it no longer fits the filter?** When all changed alerts are already visible, the browser replaces the rows without checking the filter (`keep-ui/widgets/alerts-table/ui/useAlertsTableData.ts:205`). For example, a list of firing alerts would still show one that has been resolved, until the next full reload. The total count isn't updated either.
3. **Should editing a view keep its tabs and columns?** `update_preset` replaces all options with those in the request (`keep/api/routes/preset.py:381`), and the web app sends only the filter. In the test, renaming a view removed its column order and its tab.
4. **How private should private views be?** (UC-07) This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
5. **Should a link to an older alert work?** `GET /alerts/{fingerprint}` looks only among the latest 1,000 alerts (`keep/api/routes/alerts.py:802`). In the test, the oldest of 1,005 alerts wasn't found.
6. **Should the numbers next to the views update by themselves?** They come from `POST /alerts/query`, but a `poll-presets` message reloads only the list of views (`keep-ui/entities/presets/model/usePresetPolling.ts:24`). The numbers seem to change only after a page load, or after a user changes an alert.
7. **Should access limits on views also limit alerts?** (UC-07) Don't rely on them to keep alerts secret. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
8. **Should the list stop reloading after a while?** Each reload starts the 15-second timer again, and reloads happen every 6 seconds, so the timer never runs out (`keep-ui/widgets/alerts-table/ui/useAlertsTableData.ts:299`). In the test, one message made the list reload every 6 seconds until the test ended, 38 seconds later. It happened both when the new alert appeared on the page and when the filter hid it. A failed `POST /alerts/batch` has the same effect. Each open alert page would therefore send about 10 searches a minute after the first such message, until the user pauses updates or leaves the page.
9. **Should a noisy view also sound in a background tab?** The check every 5 seconds stops while the browser tab is hidden, because `refreshWhenHidden` isn't set (`keep-ui/features/presets/custom-preset-links/ui/PresetsNoise.tsx:58`). In the test, a new firing alert started the sound in a visible tab, but not in a hidden one. An operator working in another tab would hear nothing.
10. **Should live updates keep the order by severity?** When rows are replaced, the browser sorts the page again by the text of the value (`keep-ui/widgets/alerts-table/ui/useAlertsTableData.ts:37`). In the test, sorting by highest severity first gave: warning, low, info, high, critical. The next full reload corrects it.
11. **Should the time limit in `POST /alerts/search` work?** (UC-07) The web app sends one, but the server ignores it: it reads only `query.timeframe`, and the web app sends `timeframe` next to `query` (`keep-ui/utils/hooks/useSearchAlerts.ts:41`, `keep/api/routes/alerts.py:1310`). If a time limit is sent in the right place, the database reads it as days and Elasticsearch as seconds. See the [low-level design](../lld/searchengine.md#time-limits).

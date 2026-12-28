# Sequence: take ownership of and act on alerts

> Reverse engineered from commit `436c9d04` on 2026-12-27. Checked again against commit `18939e2b` on 2026-12-28.

## Summary

This describes what happens when a person assigns an alert to themselves, adds a note, changes its status, dismisses it, links a ticket, or runs an action in the source tool ([UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts)). Keep never changes the alert itself. It saves such changes separately, as an "enrichment", and puts them on top of the alert each time it is shown. Most changes made in the web app are thrown away when the alert sends its next event. **Changes made through the API stay by default**, and can then hide what the tool reports.

**Preconditions**

- The alert exists.
- `read:alert` is enough for assigning and for notes, so `noc` users can do both. Everything else needs `write:alert`, and actions in the source tool need `write:providers`. Only `admin` has both. The `webhook` role has `write:alert` too.

In the diagrams, an open arrow (`-)`) means the sender doesn't wait for an answer. "Database" stands for the functions in `keep/api/core/db.py`.

## Diagram 1: Assigning an alert to yourself

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/alerts.py
    participant EBL as EnrichmentsBl
    participant DB as Database
    participant Mail as SendGrid
    participant WM as WorkflowManager

    User->>UI: assign to me
    UI->>API: POST /alerts/{fingerprint}/assign/{last_received}
    API->>DB: get_enrichment
    opt No status was set in Keep yet
        API->>API: add status "acknowledged"
    end
    API->>EBL: enrich_entity, until the next event
    EBL->>DB: save AlertEnrichment and AlertAudit, commit
    opt KEEP_EMAILS_ENABLED
        API->>Mail: email to the user
    end
    API->>WM: insert_events
    API-->>UI: 200
    Note over API,UI: Other browsers aren't told
```

## Diagram 2: Note, status, dismissal and ticket

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/alerts.py
    participant EBL as EnrichmentsBl
    participant DB as Database
    participant Push as soketi
    participant WM as WorkflowManager

    User->>UI: choose an action
    UI->>API: POST /alerts/enrich/note, /enrich or /batch_enrich
    opt The alert is dismissed
        API->>API: also set status "suppressed"
    end
    opt batch_enrich, with a filter instead of a list
        API->>DB: query_last_alerts, at most 1,000
    end
    API->>EBL: enrich_entity or batch_enrich
    EBL->>DB: save AlertEnrichment and AlertAudit, commit
    opt dispose_on_new_alert
        EBL->>DB: mark as temporary, and save a copy for the history
    end
    API-)Push: poll-alerts
    opt The status was changed
        API->>WM: insert_events
    end
    opt The new status is resolved
        loop Each incident of the alert that closes when all alerts are resolved
            API->>DB: set the incident to resolved, commit
        end
    end
    alt Something failed
        API-->>UI: 200, with status "failed". See open question 3
    else
        API-->>UI: 200, with status "ok"
    end
```

If Elasticsearch is on, the changed alert is written there as well.

## Diagram 3: How changes end

```mermaid
sequenceDiagram
    autonumber
    participant Tool as Monitoring tool
    participant PE as process_event
    participant EBL as EnrichmentsBl
    participant W as async_process_watcher
    participant DEB as DismissalExpiryBl
    participant DB as Database

    Note over Tool,DB: The alert sends its next event
    Tool->>PE: event that isn't a repeat
    PE->>EBL: dispose_enrichments
    EBL->>DB: remove everything marked as temporary, add AlertAudit, commit

    Note over W,DB: The end of a dismissal is reached, if the watcher runs
    W->>DEB: check_dismissal_expiry
    DEB->>DB: find dismissals that have ended
    loop Each of them
        DEB->>DB: dismissed off, "suppressed" removed, add AlertAudit
        DEB->>DB: remove all marks for temporary changes. See open question 4
    end
    DEB->>DB: commit all together
```

## Diagram 4: Acting in the source tool

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Browser (keep-ui)
    participant API as api/routes/providers.py
    participant Prov as Provider
    participant Tool as Source tool

    User->>UI: choose an action, such as muting a monitor
    UI->>UI: take the first connected tool of this type. See open question 11
    UI->>API: POST /providers/{provider_id}/invoke/{method}
    API->>Prov: call the method with this name
    Prov->>Tool: request
    alt The tool refuses
        API-->>UI: 400, or the tool's own code
    end
    API-->>UI: result
```

The browser reloads the alert list after an action. Nothing is recorded in Keep about it, and the alert changes only when the tool sends its next event.

## Walkthrough

### What each action does

| Action | Request | Ends with the next event? | Starts workflows | Tells other browsers |
|---|---|---|---|---|
| Assign to me | `/assign` | Yes | Yes | **No** |
| Note | `/enrich/note` | Yes | No | Yes |
| Change status | `/enrich` or `/batch_enrich` | Yes, unless the user switches it off | Yes | Yes |
| Dismiss | `/batch_enrich` | Yes, **even with an end date** | Yes | Yes |
| Link a ticket | `/enrich` | No | No | Yes |
| Other details | `/enrich` | No | No, unless the alert has a status set in Keep. See [below](#other-details) | Yes |
| Remove a detail | `/unenrich` | Doesn't apply | No | Yes |
| Any of them by API | The same | Only with `dispose_on_new_alert=true`, except notes and assigning | As above | As above |

"The next event" means one that differs from the last. Exact repeats don't end anything ([UC-04](../00-business-use-cases.md#uc-04-remove-duplicate-alerts)).

### Owner

- The owner is saved for the time of the last event (`assignees`), and once more as a plain field (`assignee`) for filters.
- **Users can only assign alerts to themselves.** Assigning takes the alert from its present owner without asking.
- The API can also unassign, but the web app doesn't offer it, and says so before assigning.
- The history of an alert doesn't show earlier owners, because no copy is saved. The activity log does.

### Status

- Assigning sets `acknowledged`, unless a status was already set in Keep. The status from the tool isn't looked at. In the test, an alert the tool had already resolved became `acknowledged`.
- Unassigning does the same: in the test, unassigning an alert that nobody owned also made it `acknowledged`.
- The API doesn't check the word. In the test, `banana` was answered with "ok", saved, and shown as `firing`.

### Notes

- **Dismissing or restoring an alert replaces its note** with the comment from the dismissal window, even if that is empty. In the test, a lasting note set through the API was empty after the alert was dismissed without a comment. After the next event it was gone for good. The activity log still has the old text.
- "Change status" replaces the note only if the user types a new one.

### Other details

The "Enrich" panel sends back all details that were changed in Keep, not only the new one. If a status set in Keep is among them, this counts as a status change. In the test, adding the detail `team` to an acknowledged alert started workflows, and was recorded as "status was changed to acknowledged".

### Resolving alerts and their incidents

When all alerts of an incident are resolved, the incident is closed, but only if its rule is `all_resolved`. The rules `first_resolved` and `last_resolved` are **ignored here**, although they work for alerts that a tool resolves. The incident gets no end time, its workflows aren't started, and nothing is added to its activity.

### Dismissal with an end date

- Shown as dismissed until then. The end is worked out each time the alert is read.
- Its status stays `suppressed` until the watcher runs, which needs `WATCHER=true` or ARQ workers.
- The watcher sends the live message `alert-update`, but the web app only listens to `poll-alerts`. The list is therefore not refreshed.

### Settings that change this flow

| Setting | Default | Effect |
|---|---|---|
| `WATCHER` | `false` | Ends dismissals on time |
| `KEEP_WATCHER_LAPSED_TIME` | 60 seconds | How often |
| `KEEP_EMAILS_ENABLED`, `SENDGRID_API_KEY` | `false`, not set | Emails for assigned alerts |
| `KEEP_PLATFORM_URL` | `https://platform.keephq.dev` | Link in the email. **Without it, the link leads to Keep's own cloud** |

## Traceability

**Previous:** [Object model](../04-object-model.md) · **Next:** Class diagram: [tasks](../class/tasks.md)

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`AlertEnrichment`, `AlertAudit`](../04-object-model.md#diagram-2-alerts), [alert states](../04-object-model.md#alert) | [Assigning](#diagram-1-assigning-an-alert-to-yourself), [other changes](#diagram-2-note-status-dismissal-and-ticket), [how they end](#diagram-3-how-changes-end) | [`tasks`](../class/tasks.md), in part |
| [UC-08](../00-business-use-cases.md#uc-08-take-ownership-of-and-act-on-alerts) | [`BaseProvider`](../04-object-model.md#diagram-6-providers-and-service-topology) | [Acting in the source tool](#diagram-4-acting-in-the-source-tool) | [`providers`](../class/providers.md) |

"In part" means that `EnrichmentsBl` and `DismissalExpiryBl` are described there, but the routes in `alerts.py` are not. Related flows: [Monitor and find alerts](monitor-alerts.md), [Manage an incident](manage-incident.md) and [Run workflows](run-workflows.md).

## Sources

| Element | Source |
|---|---|
| Assigning | `keep/api/routes/alerts.py:407`, `:446`, `:456`, `:464`, `:498` |
| Note, single and bulk changes | `keep/api/routes/alerts.py:810`, `:831`, `:1043`, `:1080` |
| Dismissal sets the status | `keep/api/routes/alerts.py:853`, `:1057` |
| Failures answered with 200 | `keep/api/routes/alerts.py:1040`, `:1179` |
| Closing incidents | `keep/api/routes/alerts.py:1016`, `keep/api/bl/enrichments_bl.py:1003` |
| Removing details | `keep/api/routes/alerts.py:1186` |
| What is recorded, and whether workflows start | `keep/api/bl/enrichments_bl.py:617` |
| Temporary changes | `keep/api/bl/enrichments_bl.py:714`, `:784`, `:882`, `keep/api/tasks/process_event_task.py:225` |
| Saving | `keep/api/core/db.py:1279`, `:1363` |
| End of a dismissal | `keep/api/bl/dismissal_expiry_bl.py:25`, `:121`, `:188`, `keep/api/models/alert.py:216` |
| Putting changes on top | `keep/api/utils/enrichment_helpers.py:29` |
| Actions in the source tool | `keep/api/routes/providers.py:677`, `:695` |
| Email | `keep/api/utils/email_utils.py:39` |
| Web app | `keep-ui/features/alerts/alert-menu/ui/alert-menu.tsx:409`, `:415`, `keep-ui/features/alerts/alert-note/ui/alert-note-modal.tsx:80`, `keep-ui/features/alerts/alert-assign-ticket/ui/alert-assign-ticket-modal.tsx:72`, `keep-ui/features/alerts/enrich-alert/ui/EnrichAlertSidePanel.tsx:107`, `keep-ui/features/alerts/dismiss-alert/ui/alert-dismiss-modal.tsx:109`, `keep-ui/features/alerts/alert-change-status/ui/alert-change-status-modal.tsx:89` |
| Existing tests | `tests/test_enrichments.py`, `tests/test_batch_enrich_cel.py`, `tests/test_dismissal_expiry_bug.py`, `tests/test_providers_api.py` |

## Inferred

- **What users see in the web app** comes from reading its code, except the windows for notes, dismissing and tickets, which were run in a simulated browser with a stand-in for the API.
- **"Eleven tools"** in open question 7 is the number of providers whose actions appear in the web app. Twelve define a `ProviderMethod`, but [those of ServiceNow are left out](../class/providers.md#open-questions).

## Open questions

Questions 1 to 7 were tested with Keep's own routes and classes on a temporary SQLite database. Question 10 was tested with the web app's own windows in a simulated browser.

1. **Should API changes stay by default?** (UC-08) `dispose_on_new_alert` is off unless it is sent (`keep/api/routes/alerts.py:1052`). In the test, an alert resolved through the API stayed `resolved` after the tool reported it as firing again. **A real problem can stay hidden this way.**
2. **Can an alert disappear because of a date?** (UC-08) `dismissUntil` must contain milliseconds. In the test, `2027-06-01T00:00:00Z` was saved, and from then on the alert was missing from the list, because it could no longer be read (`keep/api/models/alert.py:232`). The web app sends the right form.
3. **Should failures be reported as failures?** (UC-08) The API answers 200 with `"status": "failed"`, and the web app then shows its success message. In the test, a failed dismissal was reported as "1 alerts dismissed successfully!". Restoring an alert shows the same words. For an unknown alert, the change is saved anyway.
4. **Should notes and owners become permanent when a dismissal ends?** (UC-08) The watcher removes the marks for **all** temporary changes, but leaves the changes (`keep/api/bl/dismissal_expiry_bl.py:188`). In the test, the note "until noon" was still there after the next event.
5. **Should a restored alert become active again at once?** (UC-08) "Restore" in the web app doesn't reset the status. In the test, the alert stayed `suppressed` until its next event. Restoring several alerts together follows the state of the first one.
6. **Can changes get lost?** (UC-08) Each change reads all details, adds its own, and writes everything back (`keep/api/core/db.py:1306`). In the test, a note and a ticket were saved at the same moment, and only the note was kept.
7. **Which provider methods should be callable as actions?** (UC-08) Eleven tools offer actions, and running one needs `write:providers`. This is a security topic, so the [security details](../README.md#security-details) are kept out of this public document.
8. **Should assigning also refresh other browsers?** (UC-08) Otherwise, two people may work on the same alert without knowing it.
9. **Should the closing rules work the same everywhere?** (UC-08, UC-11) See [Resolving alerts and their incidents](#resolving-alerts-and-their-incidents).
10. **Should the windows for notes and tickets tell the truth?** (UC-08)
    - **"Cancel" on a note looks like "Save".** The typed text is shown on the alert, although nothing was sent (`keep-ui/features/alerts/alert-note/ui/alert-note-modal.tsx:107`). It disappears with the next reload. A note that couldn't be saved looks saved as well.
    - If a ticket can't be linked, the window stays open without a message.
11. **Should an action go to the tool that sent the alert?** (UC-08) The web app takes the first connected tool of the same type, not the one the alert came from (`keep-ui/features/alerts/alert-menu/ui/alert-menu.tsx:409`). With two Datadog connections, for example, muting a monitor could be sent to the wrong one. This comes from reading the code.
12. **Should dismissing an alert erase its note?** (UC-08) See [Notes](#notes).

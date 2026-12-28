# Keep business use cases

> Reverse engineered from commit `2173ac0b` on 2026-12-26. Checked again against commit `ff53d50c` on 2026-12-27.

## Summary

Keep gives operations teams one place to handle alerts from all their monitoring tools. It collects alerts, removes repeats, adds business context and groups related alerts into incidents. People then investigate and resolve those alerts and incidents, while workflows automate the routine steps. This document describes 16 use cases in six business areas, based on what the code does today. Business value is inferred, and priority is left for a business owner to decide.

**How to read the diagrams:** plain lines show who takes part in a use case. Dashed arrows labelled "include" point to a use case that always runs as part of another. Dashed arrows labelled "extend" start from an optional use case that adds to another.

## Actors

| Actor | Type | Description | Basis |
|---|---|---|---|
| 👤 Administrator | Person | Full access: configures Keep, and manages alerts and incidents | `admin` role in code |
| 👤 NOC operator | Person | Watches alerts. Can [read everything](sequence/control-access.md#what-the-built-in-roles-allow), take ownership of alerts, add notes and run workflows, but not change other data | `noc` role in code |
| ⚙️ Monitoring tool | External system | Sends alerts to Keep, or is asked for them | `webhook` role and providers |
| ⚙️ Incident tool | External system | Sends its own incidents to Keep, e.g. ServiceNow or PagerDuty | Incident providers |
| ⚙️ Response tool | External system | Receives messages, tickets or commands from Keep, e.g. Slack or Jira | Providers |
| ⚙️ API client | External system | Creates or runs workflows with an API key | `workflowrunner` role in code |
| ⚙️ AI service | External system | Suggests incidents and summarises causes (OpenAI) | AI features in code |
| ⏰ Scheduler | Time | Starts interval workflows and periodic checks | Background threads in code |

Keep's product docs also name job titles such as SRE, DevOps engineer and engineering manager. The code doesn't distinguish between them: apart from the few actions open to NOC operators, people who change data need the Administrator role, unless custom roles are set up through Keycloak.

## Overview diagram

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    noc(["👤 NOC operator"])
    mon(["⚙️ Monitoring and incident tools"])
    time(["⏰ Scheduler"])
    client(["⚙️ API client"])

    subgraph keep["Keep"]
        a(("A. Collect<br/>UC-01 to UC-03"))
        b(("B. Reduce noise,<br/>add context<br/>UC-04 to UC-06"))
        c(("C. Handle alerts<br/>UC-07, UC-08"))
        d(("D. Manage incidents<br/>UC-09 to UC-12"))
        e(("E. Automate<br/>UC-13, UC-14"))
        f(("F. Report and<br/>administer<br/>UC-15, UC-16"))
    end

    resp(["⚙️ Response tools"])
    ai(["⚙️ AI service"])

    mon --- a
    mon --- b
    mon --- d
    mon --- e
    mon --- f
    admin --- a
    admin --- b
    admin --- c
    noc --- c
    admin --- d
    admin --- e
    noc --- e
    client --- e
    time --- b
    time --- c
    time --- d
    time --- e
    admin --- f
    a --- resp
    c --- resp
    d --- ai
    e --- resp
    f --- ai
```

## Use case catalogue

| ID | Use case | Primary actor | Area | Business value (inferred) |
|---|---|---|---|---|
| UC-01 | Connect monitoring and response tools | Administrator | A. Collect | One hub instead of many separate consoles |
| UC-02 | Receive alerts from monitoring tools | Monitoring tool | A. Collect | No alert is missed because it was in another tool |
| UC-03 | Import incidents from other tools | Incident tool | A. Collect | One view of incidents across teams |
| UC-04 | Remove duplicate alerts | Administrator | B. Reduce noise | Less alert fatigue |
| UC-05 | Add business context to alerts | Administrator | B. Reduce noise | Faster decisions about impact and ownership |
| UC-06 | Silence alerts during planned maintenance | Administrator | B. Reduce noise | No false alarms during planned work |
| UC-07 | Monitor and find alerts | NOC operator | C. Handle alerts | Problems are noticed sooner |
| UC-08 | Take ownership of and act on alerts | NOC operator | C. Handle alerts | Clear ownership and an audit trail |
| UC-09 | Correlate alerts into incidents | Administrator | D. Manage incidents | Teams handle one problem, not many alerts |
| UC-10 | Group alerts into incidents with AI | Administrator | D. Manage incidents | Less manual triage |
| UC-11 | Manage an incident to resolution | Administrator | D. Manage incidents | Faster, coordinated recovery |
| UC-12 | Map services and applications | Administrator | D. Manage incidents | Impact on business applications is visible |
| UC-13 | Automate the response to alerts and incidents | Administrator | E. Automate | Faster, consistent response with less manual work |
| UC-14 | Run a workflow on demand | NOC operator | E. Automate | Standard actions without specialist access |
| UC-15 | Report on operational performance | Administrator | F. Report and administer | Evidence for improvement |
| UC-16 | Control who can access Keep | Administrator | F. Report and administer | Protects operational data and actions |

**Priority:** to be decided by a business owner.

---

## A. Collect alerts and incidents

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    mon(["⚙️ Monitoring tool"])
    inc(["⚙️ Incident tool"])

    subgraph area["Keep: collect"]
        uc01(("UC-01<br/>Connect tools"))
        uc02(("UC-02<br/>Receive alerts"))
        uc03(("UC-03<br/>Import incidents"))
        uc04(("UC-04<br/>Remove duplicate<br/>alerts"))
    end

    resp(["⚙️ Response tool"])

    admin --- uc01
    mon --- uc01
    inc --- uc01
    uc01 --- resp
    mon --- uc02
    inc --- uc03
    uc02 -.->|"include"| uc04
    uc03 -.->|"extend"| uc02
```

UC-03 extends UC-02 because alerts attached to an imported incident go through normal alert processing.

### UC-01: Connect monitoring and response tools

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | Monitoring tool, Incident tool, Response tool |
| **Goal** | Link an external tool so Keep can receive from it, query it or act through it |
| **Business value** | One hub instead of many separate consoles (inferred) |
| **Trigger** | The administrator picks a tool on the Providers page |
| **Preconditions** | Valid credentials for the tool |
| **Outcome** | The tool is connected, and its credentials are kept in the secret store |
| **Permissions** | `write:providers` to connect, `update:providers` to change, `delete:providers` to remove |
| **Evidence** | `keep/api/routes/providers.py:470`, `keep/providers/providers_service.py:145` |

**Main flow**
1. The administrator chooses a tool and enters a name and credentials.
2. Keep tests the credentials and checks which permissions they grant.
3. Keep stores the credentials securely and marks the tool as connected.
4. Where the tool supports it, Keep can set up the tool to send alerts automatically.

**Alternatives and failures**
- A required permission is missing: Keep rejects the connection and reports which permissions were checked.
- The tool uses OAuth: the administrator signs in to the tool instead of entering credentials.
- Tools can also be connected from configuration files when Keep starts. Their permissions aren't checked then.

**Business rules**
- Collecting alerts by pulling is on by default for each connected tool.

### UC-02: Receive alerts from monitoring tools

| | |
|---|---|
| **Primary actor** | Monitoring tool |
| **Other actors** | None |
| **Goal** | Get an alert into Keep in a standard form |
| **Business value** | No alert is missed because it was in another tool (inferred) |
| **Trigger** | The tool sends an alert, a message arrives on a queue, or a user loads alerts and a pull is due |
| **Preconditions** | An API key for sending, or a connected tool for pulling |
| **Outcome** | The alert is stored, visible to users, and has been checked against correlation rules and workflows |
| **Permissions** | `write:alert` (the `webhook` role has this) |
| **Evidence** | `keep/api/routes/alerts.py:598`, `:685`, `keep/api/tasks/process_event_task.py:361`, `:662` |

**Main flow**
1. The tool sends an alert, and Keep accepts it immediately.
2. Keep converts it to a standard format.
3. Keep applies maintenance windows (UC-06) and removes duplicates (UC-04).
4. Keep adds business context (UC-05) and saves the alert.
5. Keep starts matching workflows (UC-13) and applies correlation rules (UC-09).
6. Users' screens are told to refresh.

**Alternatives and failures**
- The tool is unknown or the message is malformed: Keep rejects it.
- Processing fails later: the alert is kept in a list of failed events that a user can review and dismiss.
- The alert reports that a problem is resolved: Keep checks whether related incidents can also be closed.

**Business rules**
- Every alert has an identity (its "fingerprint"). New events with the same identity update the same alert.
- Pulling happens at most once every 7 days per tool by default, and only when someone loads alerts.

### UC-03: Import incidents from other tools

| | |
|---|---|
| **Primary actor** | Incident tool |
| **Other actors** | None |
| **Goal** | Show incidents raised elsewhere alongside Keep's own |
| **Business value** | One view of incidents across teams (inferred) |
| **Trigger** | The tool sends an incident, or Keep pulls incidents along with alerts |
| **Preconditions** | A connected tool that supports incidents |
| **Outcome** | The incident exists in Keep. Alerts are attached only when it was pulled from PagerDuty |
| **Permissions** | `write:incident` (the `webhook` role has this) |
| **Evidence** | `keep/api/routes/incidents.py:734`, `keep/api/tasks/process_incident_task.py:47`, `keep/api/routes/preset.py:124` |

**Main flow**
1. The tool sends an incident.
2. Keep looks for a matching incident.
3. Keep updates the match, or creates a new incident.
4. Keep processes any attached alerts as in UC-02 and links them to the incident.

**Alternatives and failures**
- All attached alerts are repeats: the incident is saved, but no alerts are added.
- When pulling from PagerDuty, a problem with one incident stops the whole pull.

**Business rules**
- Incidents are matched by ID first, then by fingerprint. Both come from the incident's number in the tool, so equal numbers from two tools are taken for the same incident.
- **Each import overwrites changes made in Keep,** and brings back incidents that were deleted or merged there.

---

## B. Reduce noise and add context

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    mon(["⚙️ Monitoring tool"])
    time(["⏰ Scheduler"])

    subgraph area["Keep: reduce noise and add context"]
        uc02(("UC-02<br/>Receive alerts"))
        uc04(("UC-04<br/>Remove duplicate<br/>alerts"))
        uc05(("UC-05<br/>Add business<br/>context"))
        uc06(("UC-06<br/>Silence during<br/>maintenance"))
    end

    admin --- uc04
    mon --- uc04
    admin --- uc05
    admin --- uc06
    time --- uc06
    uc02 -.->|"include"| uc04
    uc05 -.->|"extend"| uc02
    uc06 -.->|"extend"| uc02
```

The administrator defines the rules. Keep then applies them to each incoming alert.

### UC-04: Remove duplicate alerts

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | Monitoring tool |
| **Goal** | Stop repeated copies of the same alert from causing extra work |
| **Business value** | Less alert fatigue (inferred) |
| **Trigger** | An alert arrives, or the administrator changes a rule |
| **Preconditions** | None: a default rule always applies |
| **Outcome** | Exact repeats don't create new alert entries, workflow runs or incidents |
| **Permissions** | `read:deduplications`, `write:deduplications` |
| **Evidence** | `keep/api/alert_deduplicator/alert_deduplicator.py:45`, `:197`, `keep/api/routes/deduplications.py:54` |

**Main flow**
1. The administrator reviews how many alerts were removed as duplicates for each tool.
2. Optionally, they define which fields identify an alert and which fields to ignore.
3. Keep compares each new alert with the latest one that has the same identity.
4. Keep stops processing exact repeats.

**Alternatives and failures**
- Same identity but different content: Keep treats it as an update and processes it as normal.

**Business rules**
- A custom rule replaces the default rule for that tool.

### UC-05: Add business context to alerts

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | None |
| **Goal** | Show details such as owner, customer or region on each alert |
| **Business value** | Faster decisions about impact and ownership (inferred) |
| **Trigger** | An alert arrives, or the administrator applies a rule to an existing alert |
| **Preconditions** | At least one active rule |
| **Outcome** | The alert carries the extra details, which people, rules and workflows can use |
| **Permissions** | `write:rules` for mapping, `write:extraction` for extraction |
| **Evidence** | `keep/api/bl/enrichments_bl.py:132`, `:299`, `:363`, `keep/api/routes/mapping.py:95`, `keep/api/routes/extraction.py:41` |

**Main flow**
1. The administrator creates a rule of one of two kinds:
   - **Mapping** looks up details in an uploaded table or in the service map (UC-12).
   - **Extraction** picks out part of an existing field as a new field.
2. Keep applies the active rules to each new alert.
3. The administrator can review each time a rule ran, and why it did or didn't match.

**Alternatives and failures**
- No match: the alert continues unchanged, and the attempt is recorded.

**Business rules**
- Rules run in priority order, highest number first.
- For mapping tables, the first matching row is used.

### UC-06: Silence alerts during planned maintenance

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | Scheduler |
| **Goal** | Avoid alarms caused by planned work |
| **Business value** | No false alarms during planned work (inferred) |
| **Trigger** | An alert arrives during a maintenance window |
| **Preconditions** | An enabled window covering the current time, with a condition that matches the alert |
| **Outcome** | The alert is dropped, or kept but marked as silenced |
| **Permissions** | `read:maintenance`, `write:maintenance` |
| **Evidence** | `keep/api/bl/maintenance_windows_bl.py:48`, `:155`, `keep/api/routes/maintenance.py:37` |

**Main flow**
1. The administrator sets a start, an end and a condition for which alerts are affected.
2. Keep checks each new alert against the active windows.
3. Keep drops matching alerts and records that it did so.

**Alternatives and failures**
- The window is set to "suppress": the alert is kept and shown as suppressed instead of being dropped.
- Keep is configured to restore alerts (`MAINTENANCE_WINDOW_STRATEGY=recover_previous_status`, with the periodic check running): after the window ends, suppressed alerts return to their previous status and are processed again.

**Business rules**
- By default a matching alert is **dropped, not saved**, so it can't be reviewed later.
- Each window can be set to ignore certain alert statuses.

---

## C. Handle alerts

```mermaid
flowchart LR
    noc(["👤 NOC operator"])
    admin(["👤 Administrator"])
    time(["⏰ Scheduler"])

    subgraph area["Keep: handle alerts"]
        uc07(("UC-07<br/>Monitor and<br/>find alerts"))
        uc08(("UC-08<br/>Own and act<br/>on alerts"))
        uc14(("UC-14<br/>Run a workflow<br/>on demand"))
    end

    resp(["⚙️ Response tool"])

    noc --- uc07
    admin --- uc07
    noc --- uc08
    admin --- uc08
    time --- uc08
    uc08 --- resp
    uc08 -.->|"extend"| uc07
    uc14 -.->|"extend"| uc07
```

### UC-07: Monitor and find alerts

| | |
|---|---|
| **Primary actor** | NOC operator |
| **Other actors** | Administrator |
| **Goal** | See what is wrong now and find specific alerts |
| **Business value** | Problems are noticed sooner (inferred) |
| **Trigger** | The user opens the alert feed or a saved view |
| **Preconditions** | Signed in |
| **Outcome** | The user has found the alerts that need attention |
| **Permissions** | `read:alert`; `write:presets` to create saved views |
| **Evidence** | `keep/api/routes/alerts.py:195`, `:303`, `keep/api/routes/preset.py:201`, `:250`, `keep-ui/features/presets/custom-preset-links/ui/PresetsNoise.tsx` |

**Main flow**
1. The user opens the alert feed, which updates as alerts change.
2. They filter by severity, status, source or other fields, or type a search expression.
3. They open an alert to see its details, history and activity.

**Alternatives and failures**
- An administrator saves a filter as a view (a "preset"), either private or shared. A private view is only hidden: others who know its name or ID can still open and change it.
- A saved view can be "noisy": the browser plays a sound while it contains active alerts. The sound starts only while Keep's browser tab is visible.

**Business rules**
- NOC operators can use saved views but can't create them.
- In the web app, NOC operators are taken to the alert pages ([not with every login method](sequence/control-access.md#what-the-built-in-roles-allow)), although their role allows them to read incidents too.

### UC-08: Take ownership of and act on alerts

| | |
|---|---|
| **Primary actor** | NOC operator |
| **Other actors** | Administrator, Response tool, Scheduler |
| **Goal** | Make it clear who is handling an alert, and deal with it |
| **Business value** | Clear ownership and an audit trail (inferred) |
| **Trigger** | The user chooses an action on one or more alerts |
| **Preconditions** | The alert exists |
| **Outcome** | The alert's owner, status or notes are updated and the action is recorded. Actions in the source tool aren't recorded |
| **Permissions** | `read:alert` to take ownership and add notes; `write:alert` for status, dismissal and tickets; `write:providers` for actions in the source tool |
| **Evidence** | `keep/api/routes/alerts.py:407`, `:810`, `:831`, `keep/api/routes/providers.py:672`, `keep/api/bl/enrichments_bl.py:617`, `:882` |

**Main flow**
1. The user assigns the alert to themselves, and Keep marks it as acknowledged.
2. They add a note with what they found.
3. An administrator changes the status, for example to resolved.
4. Keep records who did what. Assigning an alert or changing its status also starts any matching workflows.

**Alternatives and failures**
- **Dismiss:** an administrator hides an alert, either indefinitely or until a set time.
- **Link a ticket:** an administrator attaches a ticket link to the alert.
- **Act in the source tool:** some tools offer actions, such as muting a Datadog monitor.
- **Resolve:** if all alerts of an incident are now resolved, and its rule is to close then, the incident is closed too.

**Business rules**
- Ownership, notes and dismissals made in the web app last until the alert **next changes**, then are cleared. This includes dismissals with an end date.
- Changes to the status made through the API stay until someone removes them, unless the request asks otherwise.
- Users can only assign alerts to themselves.
- Dismissing or restoring an alert replaces its note, even if no new comment is entered.

---

## D. Manage incidents

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    time(["⏰ Scheduler"])

    subgraph area["Keep: manage incidents"]
        uc09(("UC-09<br/>Correlate alerts<br/>into incidents"))
        uc10(("UC-10<br/>Group alerts<br/>with AI"))
        uc11(("UC-11<br/>Manage an incident<br/>to resolution"))
        uc12(("UC-12<br/>Map services and<br/>applications"))
    end

    ai(["⚙️ AI service"])
    mon(["⚙️ Monitoring tool"])

    admin --- uc09
    admin --- uc10
    admin --- uc11
    admin --- uc12
    time --- uc09
    uc10 --- ai
    uc11 --- ai
    uc12 --- mon
    uc12 -.->|"extend"| uc09
```

UC-12 extends UC-09 because service maps can also be used to create incidents.

### UC-09: Correlate alerts into incidents

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | Scheduler |
| **Goal** | Have related alerts grouped into one incident automatically |
| **Business value** | Teams handle one problem, not many alerts (inferred) |
| **Trigger** | An alert arrives that matches a correlation rule, or the regular check of applications finds alerts |
| **Preconditions** | At least one correlation rule, or the topology processor and an application. Correlation by rules is on by default |
| **Outcome** | A new incident exists, or the alert was added to an existing one |
| **Permissions** | `write:rules`, `update:rules`, `delete:rules` |
| **Evidence** | `keep/rulesengine/rulesengine.py:73`, `:249`, `keep/api/core/db.py:2496`, `keep/api/models/db/rule.py:37`, `keep/topologies/topology_processor.py:133` |

**Main flow**
1. The administrator defines a rule: which alerts match, how to group them (such as by service) and a time window.
2. When a matching alert arrives, Keep looks for an open incident for the same rule and group.
3. Keep adds the alert to it, or starts a new incident.
4. The incident becomes visible once the rule's conditions are met.
5. Keep starts any workflows that respond to incidents.

**Alternatives and failures**
- **Approval required:** the incident stays a suggestion until someone confirms it.
- **By application:** if the topology processor is turned on, Keep regularly checks for alerts on services belonging to an application and raises one incident for that application. Its incident also gets the alerts of **all other services** on the map (see open question 3).

**Business rules**
- Only an active ("firing") alert can start a new incident.
- A new incident is started when the previous one is closed, or its latest alert is older than the time window. The two are linked as recurrences.
- A rule can require a minimum number of alerts (default 1), and can require any or all of its conditions to match (default any).
- Closing can be automatic when the first, last or all alerts are resolved. The default is **never**.

### UC-10: Group alerts into incidents with AI

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | AI service |
| **Goal** | Get suggested incidents for a set of alerts |
| **Business value** | Less manual triage (inferred) |
| **Trigger** | The user selects alerts and asks for AI suggestions |
| **Preconditions** | An OpenAI API key is configured for the API and for the web app |
| **Outcome** | Accepted suggestions become incidents |
| **Permissions** | `write:incident` |
| **Evidence** | `keep/api/routes/incidents.py:944`, `:975`, `keep/api/bl/ai_suggestion_bl.py:298` |

**Main flow**
1. The user selects alerts and requests suggestions.
2. Keep sends the alerts and the service map to the AI service.
3. The user reviews, edits, accepts or rejects each suggested incident.
4. Keep creates the accepted incidents with their alerts.

**Alternatives and failures**
- AI isn't configured in the web app: the button is disabled.
- AI isn't configured in the API: the request is refused, but the web app shows no message.
- Creating the incidents fails: the web app shows no message either.

**Business rules**
- Nothing is created until a person accepts it.

### UC-11: Manage an incident to resolution

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | AI service |
| **Goal** | Coordinate the response and close the incident |
| **Business value** | Faster, coordinated recovery (inferred) |
| **Trigger** | An incident is raised, or a user creates one manually |
| **Preconditions** | None |
| **Outcome** | The incident is resolved, with a record of what happened |
| **Permissions** | `write:incident` |
| **Evidence** | `keep/api/routes/incidents.py:91`, `:459`, `:496`, `:810`, `:839`, `:895`, `keep/api/bl/incidents_bl.py:478` |

**Main flow**
1. The user opens the incident and reviews its alerts, timeline, affected services and workflow runs.
2. They take ownership, and set the severity if needed.
3. They acknowledge the incident and add comments, mentioning colleagues.
4. They fix the problem and mark the incident as resolved.

**Alternatives and failures**
- **Merge:** several incidents are combined into one, and the originals are marked as merged.
- **Split:** some alerts are moved to another incident.
- **Ask the AI assistant:** the user chats about the incident, if AI is configured for the web app.

**Business rules**
- Acknowledging or resolving an incident does the same to **all its alerts**.
- Changing the status makes that person the incident's owner.
- Status changes, ownership and comments are recorded in the incident's activity.

### UC-12: Map services and applications

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | Monitoring tool |
| **Goal** | Show how services depend on each other and which applications they support |
| **Business value** | Impact on business applications is visible (inferred) |
| **Trigger** | The user opens the service map, or imports data |
| **Preconditions** | A connected tool that provides service maps, or manually entered services |
| **Outcome** | An up-to-date map that can add context (UC-05) and drive correlation (UC-09) |
| **Permissions** | `read:topology`, `write:topology` |
| **Evidence** | `keep/api/routes/topology.py:44`, `:84`, `:157`, `:295`, `:499` |

**Main flow**
1. Keep imports services and their dependencies from connected tools.
2. The user adds or corrects services and dependencies.
3. They group services into applications.

**Alternatives and failures**
- The whole map can be exported to a file. Importing one **replaces the whole map**. A wrong file deletes it.
- One tool fails during an import: the others still continue.

**Business rules**
- Incidents are raised from the map only for services that belong to an application and depend on another service.
- Each pull creates the services of a tool again. Applications can lose or change their services when this happens.
- Services of a disconnected tool stay on the map, and can't be deleted by hand.

---

## E. Automate the response

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    noc(["👤 NOC operator"])
    client(["⚙️ API client"])
    time(["⏰ Scheduler"])

    subgraph area["Keep: automate"]
        uc13(("UC-13<br/>Automate the<br/>response"))
        uc14(("UC-14<br/>Run a workflow<br/>on demand"))
    end

    resp(["⚙️ Response tool"])
    mon(["⚙️ Monitoring tool"])

    admin --- uc13
    client --- uc13
    time --- uc13
    admin --- uc14
    noc --- uc14
    client --- uc14
    uc13 --- resp
    uc13 --- mon
    uc14 --- resp
```

### UC-13: Automate the response to alerts and incidents

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | API client, Scheduler, Response tool, Monitoring tool |
| **Goal** | Have routine steps happen without a person, such as notifying a team or opening a ticket |
| **Business value** | Faster, consistent response with less manual work (inferred) |
| **Trigger** | A matching alert, an incident being created, updated or deleted, or a time interval |
| **Preconditions** | An enabled workflow, with the tools it uses connected (UC-01) |
| **Outcome** | The actions are done, and the run is recorded with its result and logs |
| **Permissions** | `write:workflows` to create and change, `delete:workflows` to delete |
| **Evidence** | `keep/workflowmanager/workflowmanager.py:124`, `:287`, `keep/workflowmanager/workflowscheduler.py:75`, `keep/api/routes/workflows.py:611` |

**Main flow**
1. The administrator builds a workflow in the visual editor, from a template or as a file.
2. They test it and turn it on.
3. When the trigger occurs, Keep gathers information from connected tools.
4. If the conditions are met, Keep carries out the actions, such as sending a message.
5. The administrator can review each run.

**Alternatives and failures**
- A step fails: Keep records the error and runs the workflow's failure action, if it has one.
- A tool isn't connected: for a timer, the run is recorded as "providers not configured". For an alert or incident, the workflow is skipped and **no run is recorded**.
- A run lasts more than 2 hours: Keep marks it as failed.

**Business rules**
- By default, a workflow doesn't run twice at once for the same alert. The second run waits, but for no more than 2 minutes. A timed workflow that takes longer than that is started again while it is still running.
- A workflow can be limited to run only when chosen fields change, such as severity.
- Each saved change creates a version that can be viewed later.

### UC-14: Run a workflow on demand

| | |
|---|---|
| **Primary actor** | NOC operator |
| **Other actors** | Administrator, API client, Response tool |
| **Goal** | Start a prepared action for a specific alert or incident |
| **Business value** | Standard actions without specialist access (inferred) |
| **Trigger** | The user runs a workflow from an alert, an incident or the workflow page, or a client calls the API |
| **Preconditions** | The workflow exists |
| **Outcome** | The workflow has been started, and its progress can be followed |
| **Permissions** | `execute:workflows`, plus any limits set in the workflow |
| **Evidence** | `keep/api/routes/workflows.py:357`, `keep/workflowmanager/workflow.py:206`, `keep/workflowmanager/workflowscheduler.py:284` |

**Main flow**
1. The user chooses a workflow and fills in any inputs it asks for.
2. Keep checks that they are allowed to run it.
3. Keep starts the workflow and records who ran it.

**Alternatives and failures**
- The user isn't on the workflow's allowed list: Keep refuses.

**Business rules**
- A workflow can be limited to named people or roles. Administrators can always run it.
- In the web app, NOC operators can only start workflows from the alert pages, because other pages are closed to them.

---

## F. Report and administer

```mermaid
flowchart LR
    admin(["👤 Administrator"])
    mon(["⚙️ Monitoring tool"])

    subgraph area["Keep: report and administer"]
        uc15(("UC-15<br/>Report on<br/>performance"))
        uc16(("UC-16<br/>Control access"))
    end

    ai(["⚙️ AI service"])

    admin --- uc15
    admin --- uc16
    mon --- uc15
    uc15 --- ai
```

### UC-15: Report on operational performance

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | AI service, Monitoring tool |
| **Goal** | Understand how often problems occur and how quickly they are fixed |
| **Business value** | Evidence for improvement (inferred) |
| **Trigger** | The user opens a dashboard or the incident report |
| **Preconditions** | Alerts and incidents have been recorded |
| **Outcome** | The user sees trends and measures. Dashboards follow the chosen period, the incident report doesn't |
| **Permissions** | `read:dashboards`, `write:dashboards`; `read:alert` for the incident report; `read:metrics` for other tools |
| **Evidence** | `keep/api/routes/dashboard.py:148`, `keep/api/routes/incidents.py:315`, `keep/api/bl/incident_reports.py:96`, `keep/api/routes/metrics.py:55` |

**Main flow**
1. The user builds a dashboard showing alerts, incidents, workflow runs and time to resolve.
2. They open the incident report.
3. Keep shows average time to detect and resolve, severity, affected services and recurring incidents.

**Alternatives and failures**
- AI is configured: the report also lists the most frequent causes.
- Another monitoring tool, such as Prometheus, can collect Keep's figures.

**Business rules**
- The incident report covers at most 100 incidents, starting with the oldest, and the AI analysis at most the 40 most recent of those. The filters chosen in the web app have no effect on it.
- Dashboard charts cover the last 24 hours unless a period is chosen. Widgets for saved views and alert quality then cover all alerts.

### UC-16: Control who can access Keep

| | |
|---|---|
| **Primary actor** | Administrator |
| **Other actors** | None |
| **Goal** | Give people and systems only the access they need |
| **Business value** | Protects operational data and actions (inferred) |
| **Trigger** | Someone joins or leaves, or a new system needs access |
| **Preconditions** | A login method is configured |
| **Outcome** | The person or system can do what their role allows |
| **Permissions** | `read:settings`, `write:settings`, `delete:settings` |
| **Evidence** | `keep/identitymanager/rbac.py:56`, `keep/api/routes/auth/users.py:83`, `keep/api/routes/settings.py:246`, `keep/identitymanager/authverifierbase.py:123` |

**Main flow**
1. The administrator adds a user and chooses a role.
2. For a system, they create an API key with a role.
3. Keep checks the role on every request. With Keep's own accounts, it uses the role from the time of signing in.

**Alternatives and failures**
- An external login service is used: users sign in there instead. With Keycloak, groups, custom roles and per-item permissions are also available.
- Keep is in read-only mode: all changes are refused, except with a special key.

**Business rules**
- With Keep's own accounts, a deleted user, or one with a lower role, **keeps the old access**, because the sign-in never expires.
- There are four built-in roles: `admin`, `noc`, `webhook` and `workflowrunner`.
- With login turned off (`NO_AUTH`, the setting in the default compose file), **everyone is an administrator**.

---

## Traceability

| Use case | Architecture | HLD | ERD | Object model | Sequence | Class | LLD |
|---|---|---|---|---|---|---|---|
| UC-01 | [API processes and secret files](01-architecture.md#diagram-2-default-deployment), [External secret store](01-architecture.md#diagram-3-optional-components) | [`ProvidersService`](02-high-level-design.md#provider-integrations), [`secretmanager`](02-high-level-design.md#provider-integrations) | [`provider`, `providerexecutionlog`, `providerimage`, `secret`](03-database-model.md#diagram-7-providers-and-secrets) | [`Provider`, `BaseProvider`](04-object-model.md#diagram-6-providers-and-service-topology), [forms of a provider](04-object-model.md#how-a-provider-changes-form) | [Connect a tool](sequence/connect-tools.md) | [`providers`](class/providers.md) | [`providers`](lld/providers.md) |
| UC-02 | [Webhooks, pulling and consumers](01-architecture.md#how-alerts-arrive), [Alert processing](01-architecture.md#where-background-work-runs), [Redis and ARQ workers](01-architecture.md#diagram-3-optional-components) | [`api/routes`](02-high-level-design.md#alert-processing), [`event_subscriber`](02-high-level-design.md#alert-processing), [`api/tasks`](02-high-level-design.md#alert-processing), [`providers`](02-high-level-design.md#provider-integrations) | [`alert`, `lastalert`, `alertraw`, `alertfield`](03-database-model.md#diagram-2-alerts) | [`Alert`, `LastAlert`, `AlertDto`](04-object-model.md#diagram-2-alerts), [forms of an alert](04-object-model.md#how-an-alert-changes-form) | [Receive an alert](sequence/receive-alerts.md) | [`tasks`](class/tasks.md); [`providers`](class/providers.md), in part | [`tasks`](lld/tasks.md); [`providers`](lld/providers.md), in part |
| UC-03 | [Incident import](01-architecture.md#where-background-work-runs), [Pulling](01-architecture.md#how-alerts-arrive) | [`api/tasks`](02-high-level-design.md#alert-processing), [`IncidentBl`](02-high-level-design.md#incidents-and-correlation) | [`incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) | [`Incident`](04-object-model.md#diagram-4-incidents), [`BaseIncidentProvider`](04-object-model.md#diagram-6-providers-and-service-topology), [forms of an incident](04-object-model.md#how-an-incident-changes-form) | [Import incidents](sequence/import-incidents.md) | [`tasks`](class/tasks.md), in part; [`providers`](class/providers.md), in part; [`incident`](class/incident.md), in part | [`tasks`](lld/tasks.md), in part; [`providers`](lld/providers.md), in part; [`incident`](lld/incident.md), in part |
| UC-04 | [Alert processing](01-architecture.md#where-background-work-runs) | [`api/alert_deduplicator`](02-high-level-design.md#alert-processing) | [`alertdeduplicationrule`, `alertdeduplicationevent`](03-database-model.md#diagram-3-alert-processing-rules), [`lastalert`](03-database-model.md#diagram-2-alerts) | [`AlertDeduplicationRule`](04-object-model.md#diagram-3-rules-applied-to-alerts) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](class/tasks.md) | [`tasks`](lld/tasks.md) |
| UC-05 | [Alert processing](01-architecture.md#where-background-work-runs) | [`EnrichmentsBl`](02-high-level-design.md#alert-processing) | [`mappingrule`, `extractionrule`, `enrichmentevent`, `enrichmentlog`](03-database-model.md#diagram-3-alert-processing-rules), [`alertenrichment`](03-database-model.md#diagram-2-alerts) | [`MappingRule`, `ExtractionRule`, `EnrichmentEvent`](04-object-model.md#diagram-3-rules-applied-to-alerts), [`AlertEnrichment`](04-object-model.md#diagram-2-alerts) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](class/tasks.md) | [`tasks`](lld/tasks.md) |
| UC-06 | [Alert processing and watcher](01-architecture.md#where-background-work-runs) | [`MaintenanceWindowsBl`](02-high-level-design.md#alert-processing) | [`maintenancewindowrule`](03-database-model.md#diagram-3-alert-processing-rules), [`alertaudit`](03-database-model.md#diagram-2-alerts) | [`MaintenanceWindowRule`](04-object-model.md#diagram-3-rules-applied-to-alerts), [alert states](04-object-model.md#alert) | [Receive an alert](sequence/receive-alerts.md#diagram-2-from-raw-message-to-saved-alert), as one step | [`tasks`](class/tasks.md) | [`tasks`](lld/tasks.md) |
| UC-07 | [Browser to backend](01-architecture.md#how-the-browser-reaches-the-backend), [soketi](01-architecture.md#live-updates), [Elasticsearch](01-architecture.md#diagram-3-optional-components) | [api/core lists and cel_to_sql](02-high-level-design.md#search-and-queries), [`searchengine`](02-high-level-design.md#search-and-queries), [`widgets`](02-high-level-design.md#frontend) | [`lastalert`, `alert`, `alertenrichment`, `alertfield`](03-database-model.md#diagram-2-alerts), [`preset`, `tag`, `presettaglink`, `facet`](03-database-model.md#diagram-8-tenants-access-and-saved-views) | [`LastAlert`, `AlertDto`](04-object-model.md#diagram-2-alerts), [`Preset`, `Tag`, `Facet`](04-object-model.md#diagram-7-access-and-saved-views) | [Monitor alerts](sequence/monitor-alerts.md) | [`cel_to_sql`](class/cel_to_sql.md); [`rulesengine`](class/rulesengine.md), in part | [`cel_to_sql`](lld/cel_to_sql.md), [`searchengine`](lld/searchengine.md) |
| UC-08 | [API processes](01-architecture.md#what-runs-while-the-user-waits), [Watcher](01-architecture.md#where-background-work-runs), [SendGrid](01-architecture.md#data-leaving-the-system) | [`EnrichmentsBl`](02-high-level-design.md#alert-processing), [`DismissalExpiryBl`](02-high-level-design.md#alert-processing), [`providers`](02-high-level-design.md#provider-integrations), [`features`](02-high-level-design.md#frontend) | [`alertenrichment`, `alertaudit`](03-database-model.md#diagram-2-alerts) | [`AlertEnrichment`, `AlertAudit`](04-object-model.md#diagram-2-alerts), [alert states](04-object-model.md#alert) | [Act on alerts](sequence/act-on-alerts.md) | [`tasks`](class/tasks.md), in part; [`providers`](class/providers.md), in part | [`tasks`](lld/tasks.md), in part; [`providers`](lld/providers.md), in part |
| UC-09 | [Alert processing and topology processor](01-architecture.md#where-background-work-runs) | [`rulesengine`](02-high-level-design.md#incidents-and-correlation), [`TopologyProcessor`](02-high-level-design.md#service-topology) | [`rule`, `incident`, `lastalerttoincident`](03-database-model.md#diagram-4-incidents) | [`Rule`, `Incident`, `LastAlertToIncident`](04-object-model.md#diagram-4-incidents), [incident states](04-object-model.md#incident) | [Correlate alerts](sequence/correlate-alerts.md); [Receive an alert](sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved), as one step | [`rulesengine`](class/rulesengine.md); [`topologies`](class/topologies.md) | [`rulesengine`](lld/rulesengine.md); [`incident`](lld/incident.md), in part; [`topologies`](lld/topologies.md) |
| UC-10 | [OpenAI, called by the API](01-architecture.md#what-runs-while-the-user-waits) | [`AISuggestionBl`](02-high-level-design.md#incidents-and-correlation) | [`aisuggestion`, `aifeedback`, `incident`](03-database-model.md#diagram-4-incidents) | [`AISuggestion`, `AIFeedback`](04-object-model.md#diagram-4-incidents), [forms of an incident](04-object-model.md#how-an-incident-changes-form) | [Suggest incidents](sequence/suggest-incidents.md) | [`ai_suggestion_bl`](class/ai_suggestion_bl.md), [`incident`](class/incident.md) | [`ai_suggestion_bl`](lld/ai_suggestion_bl.md), [`incident`](lld/incident.md) |
| UC-11 | [API processes](01-architecture.md#what-runs-while-the-user-waits), [OpenAI, called by Next.js](01-architecture.md#diagram-3-optional-components) | [`IncidentBl`](02-high-level-design.md#incidents-and-correlation), [`features`](02-high-level-design.md#frontend) | [`incident`, `lastalerttoincident`, `commentmention`](03-database-model.md#diagram-4-incidents), [`alertaudit`, `alertenrichment`](03-database-model.md#diagram-2-alerts) | [`Incident`, `CommentMention`](04-object-model.md#diagram-4-incidents), [incident states](04-object-model.md#incident) | [Manage an incident](sequence/manage-incident.md) | [`incident`](class/incident.md) | [`incident`](lld/incident.md) |
| UC-12 | [Topology import](01-architecture.md#what-runs-while-the-user-waits), [Pulling](01-architecture.md#how-alerts-arrive), [Topology processor](01-architecture.md#where-background-work-runs) | [`TopologiesService`](02-high-level-design.md#service-topology) | [`topologyservice`, `topologyservicedependency`, `topologyapplication`, `topologyserviceapplication`](03-database-model.md#diagram-6-service-topology) | [`TopologyService`, `TopologyServiceDependency`, `TopologyApplication`](04-object-model.md#diagram-6-providers-and-service-topology) | [Map services](sequence/map-services.md), [Correlate alerts](sequence/correlate-alerts.md#diagram-4-incidents-by-application), as one step | [`topologies`](class/topologies.md); [`rulesengine`](class/rulesengine.md), in part; [`tasks`](class/tasks.md), in part; [`providers`](class/providers.md), in part | [`topologies`](lld/topologies.md); [`tasks`](lld/tasks.md), in part; [`providers`](lld/providers.md), in part |
| UC-13 | [Workflow scheduler](01-architecture.md#where-background-work-runs), [Provider APIs](01-architecture.md#diagram-2-default-deployment), [SendGrid](01-architecture.md#data-leaving-the-system) | [`workflowmanager`](02-high-level-design.md#workflow-automation), [`parser`](02-high-level-design.md#workflow-automation), [`step`](02-high-level-design.md#workflow-automation), [`providers`](02-high-level-design.md#provider-integrations) | [`workflow`, `workflowversion`, `workflowexecution`, `workflowexecutionlog`, `workflowtoalertexecution`, `workflowtoincidentexecution`, `action`](03-database-model.md#diagram-5-workflows) | [`Workflow`, `Step`, `WorkflowExecution`](04-object-model.md#diagram-5-workflows), [workflow run states](04-object-model.md#workflow-run) | [Run workflows](sequence/run-workflows.md); [Receive an alert](sequence/receive-alerts.md#diagram-3-after-the-alert-is-saved), as one step; [Correlate alerts](sequence/correlate-alerts.md#diagram-1-checking-an-alert-against-the-rules), as one step; [Manage an incident](sequence/manage-incident.md#diagram-2-changing-the-status), as one step | [`workflowmanager`](class/workflowmanager.md); [`providers`](class/providers.md), in part | [`workflowmanager`](lld/workflowmanager.md); [`providers`](lld/providers.md), in part |
| UC-14 | [On-demand workflows](01-architecture.md#where-background-work-runs) | [`workflowmanager`](02-high-level-design.md#workflow-automation) | [`workflow`, `workflowexecution`](03-database-model.md#diagram-5-workflows) | [`Workflow`, `WorkflowExecution`](04-object-model.md#diagram-5-workflows), [workflow run states](04-object-model.md#workflow-run) | [Run workflows](sequence/run-workflows.md#diagram-3-running-one-workflow), as one step | [`workflowmanager`](class/workflowmanager.md) | [`workflowmanager`](lld/workflowmanager.md) |
| UC-15 | [OpenAI, called by the API](01-architecture.md#what-runs-while-the-user-waits), [Prometheus and Grafana](01-architecture.md#diagram-3-optional-components) | [`IncidentReportsBl`](02-high-level-design.md#reporting), [`dashboard.py`](02-high-level-design.md#reporting), [`metrics.py`](02-high-level-design.md#reporting) | [`dashboard`](03-database-model.md#diagram-8-tenants-access-and-saved-views), [`incident`](03-database-model.md#diagram-4-incidents), [`workflowexecution`](03-database-model.md#diagram-5-workflows) | [`Dashboard`](04-object-model.md#diagram-7-access-and-saved-views), [incident states](04-object-model.md#incident) | [Report on performance](sequence/report-performance.md) | [`dashboard`](class/dashboard.md), [`incident`](class/incident.md) | [`dashboard`](lld/dashboard.md), [`incident`](lld/incident.md) |
| UC-16 | [Identity provider](01-architecture.md#diagram-3-optional-components) | [`identitymanager`](02-high-level-design.md#identity-and-access) | [`tenant`, `tenantapikey`, `user`](03-database-model.md#diagram-8-tenants-access-and-saved-views) | [`Tenant`, `TenantApiKey`, `User`, `AuthenticatedEntity`, `Role`](04-object-model.md#diagram-7-access-and-saved-views) | [Control access](sequence/control-access.md) | [`identitymanager`](class/identitymanager.md) | [`identitymanager`](lld/identitymanager.md) |

## Sources

Each use case lists its own evidence. These apply across the document:

| Element | Source |
|---|---|
| Roles and what they allow | `keep/identitymanager/rbac.py:21` |
| NOC operators limited to alert pages | `keep-ui/middleware.ts:77`, `keep-ui/components/navbar/IncidentLinks.tsx:34` |
| Feature list in the web app | `keep-ui/components/navbar/NoiseReductionLinks.tsx`, `keep-ui/app/(keep)/` |
| 2-hour workflow limit | `keep/api/core/db.py:111` |
| 7-day pull interval | `keep/api/consts.py:9` |
| Alert feed, saved views and filters | `tests/e2e_tests/incidents_alerts_tests/test_filtering_sort_search_on_alerts.py` |
| Connecting tools, creating and running workflows | `tests/e2e_tests/test_end_to_end.py` |
| Mentions in incident comments | `tests/e2e_tests/incidents_alerts_tests/test_mentions_in_incident_comments.py` |
| Manually built service map | `tests/e2e_tests/test_topology.py` |

## Inferred

- **Business value** for every use case. The code shows what happens, not why it matters.
- **Business areas A to F** are a grouping made for this document. They partly follow the web app's menu.
- **Primary actors** where several roles can do the same thing. The NOC operator was chosen for UC-07, UC-08 and UC-14 because the code explicitly grants that role access.
- **Actor names** such as "Incident tool" and "Response tool" describe how a provider is used. In the code, one provider can play several of these parts.

## Open questions

Questions 2 and 3 were later confirmed by running the project's code. The rest come from reading it. The other documents contain more detailed questions.

1. **Should alerts dropped during maintenance leave more of a trace?** By default they aren't saved as alerts; only an activity record is kept (UC-06).
2. **Is it intended that a dismissal "until" a date ends early?** The web app marks dismissals as temporary, so they are cleared when the alert next changes, even before the chosen date (UC-08). See [how changes end](sequence/act-on-alerts.md#diagram-3-how-changes-end).
3. **Can application incidents include unrelated alerts?** `keep/topologies/topology_processor.py:195` and `:203` pass alerts for every mapped service, not only those in the application. With several applications, an incident also gets the other applications' alerts (UC-09, UC-12). See the [test](class/topologies.md#topologyprocessor).
4. **Should NOC operators be able to see incidents?** Their role allows it, but the web app hides incidents from them (UC-07).
5. **Is SLA tracking supported?** The product docs (`docs/overview/usecases.mdx`) list SLA compliance. The code reports time to resolve, but no SLA targets or breach alerts were found in the parts reviewed.
6. **Are mentioned colleagues told about it?** Mentions in incident comments are stored, but no notification to the mentioned person was found (UC-11).
7. **Is the Notifications Hub planned?** The page exists but only shows placeholder text, so it isn't a use case here.
8. **Are "AI plugins" a use case?** An external correlation service can be connected through settings, but its behaviour isn't in this repository, so it was left out.

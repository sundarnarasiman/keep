# Low-level design: rulesengine

> Reverse engineered from commit `26466bef` on 2026-12-26.

## Summary

This is the guide for changing the code that groups alerts into incidents: `RulesEngine` in `keep/rulesengine`, and the functions it depends on in `keep/api/core/db.py`. It covers how a rule is read, how groups and incidents are chosen, error handling, and what the tests do and don't cover. The most important things to know are that reading a rule is stricter than it looks, that an error in one alert can stop the remaining rules, and that nothing prevents two processes from creating the same incident. The tests cover naming, thresholds and resolution well, but not unusual alert data or parallel processing.

Read these first:

- [Correlate alerts](../sequence/correlate-alerts.md) for the order in which things happen.
- [Classes](../class/rulesengine.md) for how the code is organised.

## Responsibilities

| Part | Does | Doesn't do |
|---|---|---|
| `RulesEngine.run_rules` | Compares alerts with rules, and updates incidents | Save alerts, or check who may see an incident |
| `RulesEngine.filter_alerts` | Returns the alerts that match an expression | Use rules or the database |
| Functions in `keep/api/core/db.py` | Find, create and update incidents | Read CEL |
| `IncidentBl` | Resolves incidents, tells browsers, starts workflows | Decide which alerts belong together |
| `correlation_rules_provisioning.py` | Loads rules from files, and checks them strictly | Run them |

## Diagram: How one rule is checked against one alert

```mermaid
flowchart TB
    start(["Rule and alert"])
    split["_extract_subrules<br/>split at ') || ('"]
    prep["Prepare the alert<br/>first source only, drop odd field names"]
    each{"Another condition?"}
    nulls["Replace null with empty text"]
    compile["Compile the CEL"]
    evaluate["Evaluate"]
    result{"Result?"}
    add["Add to the matched conditions"]
    coerce["_coerce_eq_type_error<br/>compare as text"]
    cresult{"Match?"}
    any{"Any matched?"}
    match(["The rule matches"])
    nomatch(["The rule doesn't match"])
    err(["Error is logged<br/>this rule skips this alert"])

    start --> split --> prep --> each
    each -->|"yes"| nulls --> compile
    compile -->|"invalid"| err
    compile -->|"valid"| evaluate --> result
    result -->|"true"| add --> each
    result -->|"false, or missing inside a field such as labels"| each
    result -->|"types don't fit"| coerce --> cresult
    result -->|"other error"| err
    cresult -->|"yes"| add
    cresult -->|"no"| err
    each -->|"no more"| any
    any -->|"yes"| match
    any -->|"no"| nomatch
```

The important path is the one from "types don't fit" to the error. It ends the check for the whole rule, including conditions that already matched.

## Algorithms

### Reading a rule (`_check_if_rule_apply`)

The table shows what the current code returns. I ran each expression on an alert with severity `high`, no `service`, and no field called `custom`.

| Rule | Result | Why |
|---|---|---|
| `(severity == "high") \|\| (severity == "low")` | Match | |
| `(labels.x == "a") \|\| (severity == "high")` | Match | A missing name inside `labels` only fails its own condition |
| `(service == "web") \|\| (severity == "high")` | **Error, no match** | An empty or missing main field stops the whole rule |
| `(custom == "a") \|\| (severity == "high")` | **Error, no match** | Same |
| `service != "web"` | Match | An empty field counts as different |
| `priority == "5"`, where `priority` is the number 5 | Match | Compared again as text |
| `priority == "5" && severity == "high"`, same alert | **Error, no match** | Comparing again as text works only for a single comparison |
| `name == "nullable"`, for an alert with that name | **Error, no match** | `null` is replaced everywhere, even inside other words |

Severity and source are also read differently from saved views. See [Two ways of reading CEL](../class/rulesengine.md#two-ways-of-reading-cel).

### Choosing the group (`_calc_rule_fingerprint`)

1. For each field in `grouping_criteria`, follow the dots into the alert.
2. Join lists with commas.
3. If there are no fields, or any value is empty, use the group `none`.
4. For multi-level rules, use only the first field. It must hold a set of named items, and each item gives one group, taken from `multi_level_property_name`.
5. The caller joins the values with commas to make `rule_fingerprint`.

A number, or a missing parent field, raises an error here. See [open question 1](../sequence/correlate-alerts.md#open-questions) in the sequence document.

### Choosing the incident (`get_incident_for_grouping_rule`)

1. Take the newest incident with the same tenant, rule and group.
2. Treat it as expired if it is resolved, merged or deleted.
3. Otherwise, treat it as expired if its newest alert event is more than `timeframe` seconds old. An alert that is already in the incident has just been saved, so it always [keeps the incident open](../sequence/correlate-alerts.md#diagram-2-finding-or-starting-an-incident).

`timeframe` is always in seconds. `timeunit` is stored, but no code was found that uses it when checking rules.

### Naming (`_get_or_create_incident`)

- Without a template, the incident gets the rule's name. With `multi_level`, the group is added in front.
- With a template, each `{{ alert.field }}` is replaced with the alert's value, or `N/A` if it is missing.
- **Later alerts rebuild the name** from all alerts in the incident, joining different values with commas.
- A template without any variables is ignored for the first alert, and used from the second one on.
- `incident_prefix` adds the prefix and the incident's running number in front.

### Showing the incident

The decision is drawn in [Correlate alerts, diagram 3](../sequence/correlate-alerts.md#diagram-3-deciding-when-the-incident-becomes-visible). For `create_on = all`, the conditions can be met by different alerts together, but every alert in the incident must still be firing.

## Data written

| Step | Table | Saved when |
|---|---|---|
| New incident | `incident`, hidden | At once |
| Alert linked | `lastalerttoincident` | At once |
| Counts, severity, times, sources, services | `incident` | At once, separately from the link |
| Visible, new name | `incident` | After the visibility decision |
| Resolved | `incident` | Last |

See the [database model](../03-database-model.md#diagram-4-incidents) for the columns.

## Configuration

| Setting | Default | Effect | Read in |
|---|---|---|---|
| `KEEP_CORRELATION_ENABLED` | `true` | Turns rules on. Must be exactly `true` | `keep/api/consts.py` |
| `KEEP_CORRELATIONS_DIRECTORY` | Not set | Folder with one rule per file, read at startup | `correlation_rules_provisioning.py` |
| `KEEP_CALCULATE_START_FIRING_TIME_ENABLED` | `true` | If off, repeats aren't counted towards `threshold` | `process_event_task.py` |

Settings for application incidents are in [Correlate alerts](../sequence/correlate-alerts.md#settings-that-change-this-flow).

## Error handling

| Where | What is caught | Effect |
|---|---|---|
| Checking a rule against an alert | Any error | Logs it, and moves to the next alert |
| Checking, when CEL raises `ValueError` without "Invalid name" | Caught, but not skipped | Continues with the result of the previous check. If there was none, the whole run stops. [A very large number in an alert causes this](../class/rulesengine.md#values-that-cel-cant-read) |
| Working out the group, the name, or the incident | **Nothing** | Stops `run_rules`. `process_event` logs it, and the remaining rules are skipped |
| Saving the incident | `StaleDataError` | Tries up to 3 times |
| Creating the incident | Database errors | Tries up to 3 times |
| Starting workflows | Any error | Logged by `IncidentBl` |

When investigating a rule that doesn't work, search the logs for `Failed to evaluate rule`. Users see nothing.

## Concurrency

- **`RulesEngine` can be used from several threads,** because each caller creates its own.
- **Creating incidents isn't protected.** Two alerts for the same group, processed at the same time, can both find no incident and each create one. No unique rule or lock prevents it.
- **Changing rules is protected.** `correlation_rule_session` lets one process at a time change a tenant's rules. SQLite and PostgreSQL lock the tenant row, and MySQL uses a named lock.
- `run_rules` works in the caller's database session and commits it several times. Don't pass a session with unfinished changes that you might want to undo.

## How rules are checked when saved

| Check | API | Files |
|---|---|---|
| Required fields are present | Yes | Yes |
| The CEL can be read | **No** | Yes |
| `resolveOn`, `createOn` and `timeUnit` have known values | **No** | Yes |
| Grouping fields aren't empty text | **No** | Yes |
| The name is unique | Only against rules from files | Yes |

The file check uses a different CEL reader from `RulesEngine`, so an accepted rule can still fail when it runs.

## Extension points

| To add | Where | Watch out for |
|---|---|---|
| A rule option | `Rule`, `RuleCreateDto.rule_fields`, `update_rule` in both `routes/rules.py` and `db.py`, the web app's rule form, and a migration | Creating and updating use different code. The update request isn't checked by `RuleCreateDto` |
| A way to resolve | `ResolveOn` and `IncidentBl.resolve_incident_if_require` | `check_incident_resolution` and `TopologyProcessor` have their own versions |
| A way to create | `CreateIncidentOn` and `_run_cel_rules` | Unknown values never show the incident |
| A change to how CEL is read | `_check_if_rule_apply` and `filter_alerts` | Workflows, maintenance windows and the lists in the web app read CEL in their own ways |

## Tests

| Area | Tests |
|---|---|
| Matching, grouping, expiry, candidates | `tests/test_rules_engine.py` |
| Names, templates, prefixes, assignee | `tests/test_rules_engine.py` |
| Threshold and automatic resolution | `tests/test_rules_engine.py` |
| `filter_alerts` | `tests/test_alert_evaluation.py`, `tests/test_rules_engine.py` |
| Rule endpoints | `tests/test_rules_api.py` |
| Rules from files, and locking | `tests/test_correlation_rules_provisioning.py` |
| Application incidents | `tests/test_topology.py`, two tests |

**No tests were found for:** severity compared with `>` or `<` in a rule, "or" conditions with missing fields, grouping by a number, parallel creation of incidents, or a full run of `TopologyProcessor`. Add tests before changing any of these.

```bash
poetry run pytest tests/test_rules_engine.py tests/test_rules_api.py tests/test_alert_evaluation.py --non-integration
```

## Before you change something

1. **How rules are read:** existing rules may depend on today's behaviour. Compare old and new results on real rules first.
2. **`_calc_rule_fingerprint`:** open incidents are found by the exact text it produces. A change starts new incidents for every open group.
3. **`add_alerts_to_incident`:** it is also used by people adding alerts, merging, AI suggestions and `TopologyProcessor`.
4. **`send_workflow_event`:** `TopologyProcessor` depends on it too.

## Traceability

**Previous:** [Classes: rulesengine](../class/rulesengine.md) · **Next:** the code itself

| Use case | Builds on | In this document | Continues in |
|---|---|---|---|
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`RulesEngine`, `IncidentBl`](../class/rulesengine.md#diagram-1-rulesengine-and-its-callers) | [Checking a rule](#diagram-how-one-rule-is-checked-against-one-alert), [algorithms](#algorithms), [concurrency](#concurrency) | `keep/rulesengine`, `keep/api/core/db.py` |
| [UC-09](../00-business-use-cases.md#uc-09-correlate-alerts-into-incidents) | [`Rule`, `Incident`](../class/rulesengine.md#diagram-2-rules-and-incidents) | [How rules are checked when saved](#how-rules-are-checked-when-saved), [data written](#data-written) | `keep/api/routes/rules.py`, `keep/api/bl/correlation_rules_provisioning.py` |

**Not covered:** `TopologyProcessor` (UC-12) has [its own low-level design](topologies.md). `SearchEngine` (UC-07) is also outside this module, and still needs one.

## Sources

| Element | Source |
|---|---|
| Main loop | `keep/rulesengine/rulesengine.py:73`, `:94`, `:116` |
| Splitting conditions | `keep/rulesengine/rulesengine.py:399` |
| Dropping odd field names | `keep/rulesengine/rulesengine.py:415` |
| Checking a rule | `keep/rulesengine/rulesengine.py:460`, `:483`, `:496`, `:508` |
| Comparing as text | `keep/rulesengine/rulesengine.py:514` |
| Grouping | `keep/rulesengine/rulesengine.py:566` |
| Naming | `keep/rulesengine/rulesengine.py:227`, `:249`, `:302`, `:338` |
| Conditions met together | `keep/rulesengine/rulesengine.py:361` |
| Choosing and creating the incident | `keep/api/core/db.py:2496`, `:2532` |
| Linking alerts | `keep/api/core/db.py:4489` |
| Protecting rule changes | `keep/api/core/db.py:2231`, `:2248` |
| Creating and updating rules | `keep/api/routes/rules.py:53`, `:125`, `keep/api/core/db.py:2321`, `:2381` |
| Checking rules from files | `keep/api/bl/correlation_rules_provisioning.py:77`, `:110` |
| Repeats counted towards the threshold | `keep/rulesengine/rulesengine.py:151`, `keep/api/tasks/process_event_task.py:197` |

## Inferred

- **"Before you change something"** is advice drawn from the code, not a project rule.
- **"No tests were found"** is based on reading the test names and searching for the terms.
- **Duplicate incidents from parallel processing** follow from there being no lock. This wasn't tested.

## Open questions

Questions 1 to 3 were tested by running the methods, taken from the source file, with the project's version of `cel-python`. The rest come from reading the code. More questions are in [Correlate alerts](../sequence/correlate-alerts.md#open-questions) and [Classes](../class/rulesengine.md#open-questions).

1. **Should an "or" rule fail when one field is missing?** `(service == "web") || (severity == "high")` doesn't match a `high` alert that has no service, although its second condition is true (`keep/rulesengine/rulesengine.py:508`). Alerts from different tools often lack some fields, so this may be common.
2. **Should special characters in an alert stop the rules?** With the name template `Disk {{alert.path}}` and the value `C:\data`, naming raised an error (`keep/rulesengine/rulesengine.py:338`). It isn't caught, so the remaining rules would be skipped too.
3. **Should equal values be left out of names?** With `{{alert.service}} on {{alert.host}}` and the value `web` for both, the first alert gave `web on web`, but the next one changed it to `web on ` (`keep/rulesengine/rulesengine.py:290`).
4. **Should the API check the CEL when saving a rule?** Rules from files are checked, but the API accepts any text, and the mistake appears only in the logs.
5. **Is `timeunit` needed?** It is required when saving a rule, but doesn't seem to affect anything. The request field for the time window is called `timeframeInSeconds`, so the unit may only be there for display.

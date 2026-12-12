# server / monitoring

## Purpose

Keeps a health status for everything, raises alerts when one worsens, and prepares what the dashboards show.

## Responsibilities

- Health statuses: healthy, warning, failing or unknown, each with a reason.

  | For | Derived from |
  |---|---|
  | A run | Its failure rules and health signals reported by the runner |
  | A pipeline | Its latest run and gate results |
  | A model version | Key measures against the previous version and over time, calibration, data drift, time since last evaluated |
  | Data | Data checks and drift on each new dataset version |
  | The system | Server and runner connections, queue, lost and parked runs, storage, step delay |

- Health rules, all in one form: signal, warning limit, failing limit, window, warm-up, action. The built-in defaults, and overrides by project, by model, pipeline or dataset, and by run.
- Applying windows: a status changes only after the condition has held for the window and recovers only after it has been clear for the same window. Unknown before warm-up ends or when a check is overdue.
- Observe mode, and switching rules off.
- Rules that projects define: assembled from what the rule applies to, a recorded signal, a comparison, a condition, limits, a window and an action. Trying a rule against recorded history before it is saved. Checking that the author's role allows the rule's action. Export and import of rule sets.
- Limits that fit the model: for each model version, limits on the key measure worked out from its noise and its smallest change that matters; showing how each limit was derived; warning when an evaluation set is too small.
- Drift over time for each model version: keeping input, output and performance drift by period, matching outcomes to predictions, and the reading of likely concept change.
- Rule history: which rule set a status, the value, the limit in force, and when.
- Per-rule counts of how often each rule tripped and how often it was acknowledged without action, so that poor limits can be found.
- Summaries for the project dashboard: runs by status, items needing attention, latest builds, models by stage, compute in use, cost where recorded.
- Pipeline statistics: success rate, duration trend, most frequent failing gate.
- Scheduling drift checks and re-evaluations, as jobs given to the orchestrator.
- Alerts: one per change of status, sent to the owner of the thing, each linking to where it can be acted on. Acknowledging and muting.

## Not responsible for

- Computing measures, drift scores or health signals. Runners do that; see the runner's [evaluation](../../runner/evaluation/README.md), [data](../../runner/data/README.md) and [probes](../../runner/probes/README.md).
- Storing measures. See [registry](../registry/README.md).
- Evaluating rules whose action is to pause a run. Those run inside the runner's [kernel](../../runner/kernel/README.md) as conditional breakpoints; this component keeps their status. Starting a tuning study from one belongs to [tuner](../tuner/README.md).
- Monitoring a model that serves live traffic somewhere else. Out of scope.

## Depends on

registry, sessions, orchestrator, pipelines, tuner

## Requirements

| Id | Phase |
|---|---|
| DSH-1, DSH-3, DSH-11 to DSH-19 | 2 |
| DSH-6 | Platform 1 |
| DSH-4, DSH-5, DSH-7, DSH-21, DRF-1, DRF-3, DRF-4 | Platform 2 |
| DSH-20 | Reach |

## Open design points

- The proposed defaults are unvalidated (design question D19). Each rule ships in observe mode first.
- Whether a rule can combine two signals, or whether such readings stay built in.
- How a rule is tried against history quickly when the history is long.
- Where alerts go beyond the product: email, chat tools, webhooks.
- How summaries stay current without recomputing everything on each change.
- Whether health history is kept, so the dashboard can show when something became unhealthy.

Described in [Dashboard design](../../../../../docs/design/dashboard.md) [Health rules and limits](../../../../../docs/design/health-rules.md) and [Model drift](../../../../../docs/design/model-drift.md).

## Status

Not started.

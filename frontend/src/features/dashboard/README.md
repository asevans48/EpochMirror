# frontend / features / dashboard

## Purpose

Shows how everything is going at a glance: health, build statuses, key measures and charts.

## Shows

- Project dashboard: headline tiles, a needs-attention list, builds with history, live runs with trends, model health, compute and system, recent activity
- Model health dashboard: key measures across versions and over time, diagnostics, feature importance, data drift, pipeline history
- Run charts: any recorded measure over steps, with runs, branches and trials overlaid and markers for snapshots and changes
- A health status with its reason on every run, pipeline, model version, dataset and on the system
- Alerts when a status worsens, with acknowledge and mute
- Model drift for a version: input, output and performance drift on one shared time axis, a reading of likely concept change, where errors concentrate, behaviour change from the previous version, and internal drift per layer
- For each model's limits, how they were derived from its noise and its smallest change that matters
- For any status, the rule that set it, the value, the limit and the time
- The rules in force for a project, model or run, with built-in defaults and overrides shown apart

## User actions

- Filter by project, time range and compute target
- Open anything shown, to act on it
- Switch any chart to its table view
- Change limits for a project, a model, pipeline or dataset, or a run; reset to default
- Put a rule in observe mode, or switch it off
- Acknowledge or mute an alert
- Define a new rule from recorded signals, try it against history, and save it in observe mode
- Set a model's smallest change that matters
- Choose the reference and window for drift; start a retrain or set drift as a trigger or gate
- Arrange a dashboard and save the view

## Requirements

DSH-1 to DSH-21, DRF-1 to DRF-9

## Phase

2 for runs and training health, Platform 1 for system health, Platform 2 for builds, model health and alerts

Chart rules (one vertical axis per chart, reserved status colours, a table view for every chart) are in [Dashboard design](../../../../docs/design/dashboard.md). The default rules are in [Health rules and limits](../../../../docs/design/health-rules.md). The drift view is in [Model drift](../../../../docs/design/model-drift.md).

## Status

Not started.

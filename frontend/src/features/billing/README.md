# frontend / features / billing

## Purpose

Shows what things cost: the billing dashboard, the estimate before a job starts, and spend while it runs.

## Shows

- Headline figures for a chosen range: estimated spend, change against the previous range, forecast for the billing period, budget remaining
- Spend over time as a stacked bar chart, one bar per period, stacked by tool or by service
- The aggregate control: hour, day, week, month, year
- The comparison with the previous range, as a marker on each bar
- The period still in progress, marked as incomplete
- A table beneath the chart, at the same range, aggregate and filters, by tool and service: usage with its unit, estimated spend, share, change, and a total
- Budgets in scope: used, forecast, limit
- The largest items in the range: runs, studies, pipeline runs, conversations
- What is inside any bar segment or table row
- Estimated spend, billed amounts, or both side by side with the difference, and the date billed amounts run through
- Billed lines not started by the product, as their own line
- Fixed costs, as their own line or spread as the team chose, with a note of which
- "Estimated" on every figure, and what is not included
- Unpriced usage, shown as unpriced
- Elsewhere in the product, through a shared control: the estimate before something is started, and spend so far while it runs

## User actions

- Choose the range, the aggregate, and tool or service
- Filter by project, user, compute target or connection, and billing account
- Turn comparison on and off
- Show estimated, billed, or both; include or leave out fixed costs
- Select a legend entry to see one segment alone
- Group the table by tool or by service; sort it; show one column per period; export it
- Open a segment or row to see what caused it, and go from there to the run, study or conversation

## Chart rules

The dashboard follows the chart rules in [Dashboard design](../../../../docs/design/dashboard.md): one vertical scale, no pies or dials, a table view for every chart, status shown with an icon and a word. For the stacked bars in particular: at most eight segments with the rest as "Other", a colour that follows the tool or service and not its rank, a thin gap between segments, a legend in stack order, and status colours never used for a segment.

## How it fits with other features

Billing settings (price list, billing accounts, budgets, where secrets are kept) are edited in [settings](../settings/README.md). The cost estimate and running-spend controls live in [components](../../components/README.md), so that runs, compute, pipelines, tuning and the assistant can show them without importing this feature.

## Requirements

BIL-4 to BIL-15, BIL-18 to BIL-26

## Phase

Platform 1 for the dashboard, estimates, running spend and fixed costs; Platform 3 for budgets, forecast, comparison, drill-down and billed amounts

Described in [Cost and billing](../../../../docs/design/cost-and-billing.md).

## Status

Not started.

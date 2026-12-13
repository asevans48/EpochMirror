# server / billing

## Purpose

Works out what things cost: before they start, while they run, and after. Keeps the records behind the billing dashboard, and decides when a budget has been reached.

## Responsibilities

- Metering: receiving usage from every component that holds something chargeable, and keeping one record per piece of usage.

  | Reported by | What |
  |---|---|
  | [orchestrator](../orchestrator/README.md) | Compute a job holds, by target and resource, for how long, including while paused |
  | [artifacts](../artifacts/README.md) | Storage held, measured at intervals; data moved out, where the provider reports it |
  | [assistant](../assistant/README.md) | Tokens in and out per connection, per reply; tokens used to index documentation |
  | [inference](../inference/README.md) | Compute held by endpoints and batch jobs, through the orchestrator |

- Labelling every record with a tool (the part of the product that caused it), a service (who charges), the project, the user, the compute target or connection, the billing account, and the run, study, pipeline run or conversation.
- Prices: asking each provider that charges for the prices of the items in use, through [compute](../compute/README.md) and the artifact store's provider, on a schedule and on request. Keeping each price with its source (fetched or entered by hand), the date it took effect and when it was last fetched or confirmed. Keeping the last price when a fetch fails. Adjustments for negotiated rates. Prices entered by hand where no API offers them.
- Billed amounts: bringing in what cloud providers billed and what hosted model providers report as usage and cost; matching lines to the product's records by the labels on what it started; keeping unmatched lines apart as not started by the product; recording the date billed amounts run through; the difference from the estimate.
- Fixed costs the team adds: name, amount, period, dates, service. Spreading each as the team chose: not at all, among jobs by resource-hours with unused capacity shared out or kept apart, among projects by shares, or as a rate the team set. Spreading a fixed cost evenly over time for the chart.
- Estimated spend: usage multiplied by the price in force at the time, stored so that a later price change does not alter it. Usage with no price kept as unpriced.
- Estimates before a job starts, as a range, from the price and from how long similar jobs took; saying so when there is too little to go on.
- Spend so far and projected total for anything running.
- The forecast to the end of the billing period, per project and in total.
- The figures for the billing dashboard: totals for a range; spend per period at an aggregate of hour, day, week, month or year, by tool or by service; the same for the previous range; the breakdown by tool and service; the things behind any one figure, ranked.
- Budgets: on the installation, a project, a tool, a service, a billing account or a user; working out the share used and the forecast against each.
- Billing accounts: name, service, identifier, the stored credential used, the projects that charge to each.
- Who may see what, by role.
- Export of usage and spend. Retention.
- Later: what a model version cost to produce; scheduled reports.
- Metering the tokens used by prompt evaluations, including judge models, per run and per connection, and counting them against budgets.

## Not responsible for

- Holding credentials. See [auth](../auth/README.md), which keeps them in a secret store.
- Talking to a provider's price or billing interface directly. Each provider does that behind its own contract in [compute](../compute/README.md) or [assistant](../assistant/README.md).
- Deciding how shared hardware is costed. The team enters the fixed cost and chooses how it is spread.
- Raising alerts. Spend and budget use are signals; [monitoring](../monitoring/README.md) applies the rules and sends the alert.
- Carrying out a budget's action. The [orchestrator](../orchestrator/README.md) refuses new starts or pauses jobs when told a budget is reached.
- Payments, invoices, card details. Out of scope.
- The provider's bill. What is kept here is an estimate.

## Depends on

registry, auth

## Requirements

| Id | Phase |
|---|---|
| BIL-1 to BIL-6, BIL-8 to BIL-10, BIL-12, BIL-13, BIL-25, BIL-26 | Platform 1 |
| BIL-7, BIL-11, BIL-14 to BIL-20, CMP-13 | Platform 3 |
| BIL-23 | Assistant 2 |
| PRM-14 (tokens used by prompt evaluations) | Refine 2 |
| BIL-21, BIL-22 | Reach |

Described in [Cost and billing](../../../../../docs/design/cost-and-billing.md).

## Open design points

- How billed lines are matched where a provider's labels do not reach the bill, and what the billing credential must be able to read (design question D33).
- Whether hosted model providers offer prices through an API (design question D34).
- How often prices are fetched, and how a price change part-way through a job is applied.
- How often storage is measured, and how long records at the hour aggregate are kept before being rolled up to days.
- How time zones are handled when a day or a billing period is cut.

## Status

Not started.

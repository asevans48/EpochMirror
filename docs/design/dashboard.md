# Dashboard design

Status: Draft for review
Last updated: 2026-12-12

The frontend had screens for doing things (stepping a run, planning a surgery, approving a gate) but no screen for seeing how everything is going. This note designs that: charts, graphs, health, build statuses and key measures. It describes behaviour and layout, not implementation.

## Short answer

Three dashboards, at three levels, plus the run charts that feed them.

| Dashboard | Question it answers | Who opens it |
|---|---|---|
| Project dashboard | Is anything wrong in this project, and what is happening right now? | Everyone, when they want one project's state |
| Model health | Is this model still good, and is its data still the same? | Whoever owns a model |
| Run charts | How is this run, or this group of runs, progressing? | Whoever is training |

The screen a user lands on is [home](home.md), not a dashboard. Home is one person's starting point across all their projects, in lists: pick a model, see errors, see what is building. The project dashboard is one project's health, in charts. Each links to the other.

Each is built from the same parts: a row of filters, a row of headline tiles, a "needs attention" list, then charts. Everything links through to the screen where the user can act.

## What "health" means

Health is a status with a reason. It is never a bare colour.

| Status | Meaning |
|---|---|
| Healthy | All rules pass |
| Warning | A rule is close to its limit, or a soft rule has tripped |
| Failing | A hard rule has tripped |
| Unknown | Not enough information yet, or not evaluated recently |

Five kinds of thing have a health status. The table gives the idea; the full set of default rules, with limits, windows and actions, is in [Health rules and limits](health-rules.md). Users can change them.

| Thing | Healthy when | Example reason shown when not |
|---|---|---|
| Run | No failure rule tripped; loss finite and not stalled; for neural networks, gradients and update sizes in range | "Loss has not improved for 300 iterations" |
| Build or pipeline | Latest run passed every gate | "Stopped at gate: recall 0.71 against 0.78 for production" |
| Model version | Key measure within the limits worked out for that model; evaluated recently; calibration within limit; no drift status failing | "Recall down 7 points against version 3 (limit for this model: 5)" |
| Data | New version matches expected columns; missing values within limit; drift within limit | "Drift high on 2 of 14 features: tenure, monthly charge" |
| System | Server up; no lost runners; queue not stuck; storage below limit; step delay within target | "Runner on cloud-gpu lost 4 minutes ago" |

Online learning layers and bandit layers are runs, so they have run health, with their own signals: update size, quality with and without the layer, share of exploration, rewards pending.

Model health here is measured inside the product: from evaluation runs, dataset versions, batch predictions and feedback. Monitoring a model that is serving live traffic somewhere else is out of scope, in line with production serving being out of scope. See assumption A13.

## Project dashboard

### Layout

```
+-----------------------------------------------------------------------+
| Filters: project | time range | compute target            [live] |
+-----------------------------------------------------------------------+
| Running | Needs attention | Builds passing | Models in production | Compute in use | Cost this month |
+-----------------------------------------------------------------------+
| Needs attention (list)                   | Builds (table with history) |
+------------------------------------------+-----------------------------+
| Live runs (table with sparklines)        | Model health (table)        |
+------------------------------------------+-----------------------------+
| Compute and system (meters)              | Recent activity (list)      |
+-----------------------------------------------------------------------+
```

### Parts

| Part | Content | Form |
|---|---|---|
| Headline tiles | Six numbers, each with its change over the time range and a small trend line | Stat tiles |
| Needs attention | Everything in warning or failing, most severe first: status, what it is, the reason, how long ago, and a link | List |
| Builds | One row per pipeline: latest status, the stage or gate that failed, a strip of the last ten runs as small status marks, success rate, typical duration | Table |
| Live runs | One row per run: name, model family, status, health, cursor, compute target, and a small loss trend | Table |
| Model health | One row per promoted model: version, health, key measure with its change, data drift status, when last evaluated | Table |
| Compute and system | Per compute target: in use against capacity. Queue length. Storage used against limit. Step delay. Budget used. | Meters and tiles |
| Recent activity | Promotions, approvals, surgeries, studies adopted, runs parked or restored | List |

The "Cost this month" tile and "Budget used" are estimated spend, and link to the billing dashboard, which has the full picture by tool and service. See [Cost and billing](cost-and-billing.md).

The dashboard leads with what needs attention. A dashboard on which everything looks equally important has failed.

## Model health dashboard

One model, across its versions and its data.

| Part | Content | Form |
|---|---|---|
| Header | Model name, production version, health status with reason | — |
| Headline tiles | Key measures for the production version, each with its change against the version before | Stat tiles |
| Measure across versions | The key measure for each version, with the production version marked and a line at the gate's threshold | Line with reference line |
| Measure over time | The same measure for the production version on each evaluation since it was promoted | Line |
| Diagnostics | For a classifier: confusion matrix, ROC curve, calibration. For a regression: predicted against actual, residuals. | As in the chart table below |
| Feature importance | Features ranked, for the production version, with the version before shown for comparison | Ranked bars |
| Data drift | Drift score per feature between the training data and the newest data, with the limit marked | Ranked bars with reference line |
| Model drift | A link to the full drift view: inputs, outputs, performance, behaviour and internals over time. See [Model drift](model-drift.md). | — |
| Drift over time | Feature by dataset version | Heatmap |
| Pipeline history | The last runs that produced or tried to produce a version | Status strip |

For an LLM the diagnostics change (loss and perplexity on held-out text, results on an evaluation set of prompts, ratings from the playground), and feature importance and drift are replaced by block contribution and by drift in the prompts seen.

## Run charts

Shown in the workspace and when comparing runs.

- Any recorded measure over steps.
- Several runs, branches or trials overlaid on one chart, each keeping its colour everywhere it appears.
- Training and validation shown together for the same measure, since their gap is the point.
- Measures on different scales in separate charts stacked on a shared horizontal axis, with one cursor across all of them.
- Markers on the horizontal axis for snapshots, hyperparameter changes, surgeries and tripped rules.
- Smoothing and a logarithmic scale as options, with the unsmoothed line still visible.
- Clicking a point offers "rewind to the nearest snapshot".

## Which chart for which measure

The job the reader has to do decides the form.

| Measure | The reader's job | Form |
|---|---|---|
| Counts of runs, builds, models by status | Read a few headline numbers | Stat tiles |
| Budget, storage, compute in use | Read one ratio against a limit | Meter, or a list of meters |
| Loss, error, reward over steps | See a trend | Line |
| Training and validation error against a parameter, or over steps | See where they part | Two lines on one scale, labelled at their ends, with the lowest validation point marked |
| A measure across several seeds | See the middle and how much it varies | One line with a band for the spread; single seeds on request |
| Many runs, one of interest | See one against the rest | Line, with the selected run in the accent colour and the others grey |
| Measure across versions against a threshold | Compare with a target | Line with a reference line |
| Build history | See a pattern of pass and fail | Strip of status marks, newest at the right |
| Build duration | See a trend | Line |
| Feature importance, drift per feature | Rank and compare | Horizontal bars, largest first, one colour |
| Per-prediction explanation | See pushes up and down | Diverging horizontal bars around zero |
| Confusion matrix | Find the large off-diagonal cells | Grid shaded in one colour, with the count in each cell |
| Drift, feature by version | Find where it changed | Grid shaded in one colour |
| ROC, precision-recall, calibration | Read a curve against a baseline | Line, with the baseline drawn and the chosen threshold marked |
| Predicted against actual, residuals | See spread and outliers | Scatter with a reference line |
| Distribution of a feature or of residuals | See shape | Histogram |
| Attention | Find the bright cells | Grid shaded in one colour |
| Bandit: estimate and uncertainty per action | Compare ranges | Range bar per action with the estimate marked |
| Trials in a study | See improvement | Dot per trial, best one marked |

## Rules every chart follows

1. **One vertical axis per chart.** Loss and accuracy never share a chart with two scales. They get two charts on a shared horizontal axis.
2. **Status colours are reserved.** Green, amber and red mean healthy, warning and failing, and are never used for "the third run". Every status is shown with an icon and a word as well as a colour.
3. **Colour follows the thing, not its rank.** A run, branch or model version keeps its colour across every chart and through every filter change.
4. **Few colours.** Up to about six series are told apart by colour. Beyond that, highlight one and grey the rest, or split into small charts side by side.
5. **Magnitude uses one colour from light to dark.** No rainbow scales on grids.
6. **No pie charts, donuts or dials.** A share of a whole is a bar; a ratio against a limit is a meter.
7. **Labels on the chart.** A legend whenever there are two or more series, with the few most important lines labelled at their ends.
8. **Every chart has a table view**, and a tooltip on hover showing the exact values.
9. **Filters sit in one row above the charts** and apply to everything below.
10. **Only real data is drawn.** If there is not enough data for a chart, it says so; it does not show a placeholder curve.
11. **Numbers are shown with their change and their time range.** "0.93" alone says little. "0.93, up 0.02 on version 3" says something.

The interface already uses teal for the current position and violet for branches and trials. Those are identity colours and stay out of status. Amber is used both for breakpoints and for warnings; both mean "look here", so that is consistent.

The set of series colours has not yet been chosen or checked for colour-blind readers. That check is done with a validator when the frontend's design system is built, and is a condition of DSH-9.

## Key measures by model family

What the dashboards and run charts show by default.

| Family | While training | After training |
|---|---|---|
| Linear and logistic regression | Loss, coefficients over iterations | Error measures or classification measures; coefficients with their size |
| Trees and boosting | Training and validation error per round, number of leaves | Task measures; feature importance; the round with the best validation error |
| Clustering | Within-cluster spread per iteration, points that changed cluster | Silhouette score, cluster sizes |
| Neural network | Loss, validation measure, gradient size and update size per layer, learning rate | Task measures; calibration |
| LLM, pretraining or fine-tuning | Loss, perplexity, gradient and update size per block, tokens per second | Results on an evaluation set; sample replies at snapshots |
| LLM with added layers | The above, plus contribution and health of each added layer | Output with and without the added layers on an evaluation set |
| Chain | Measures per stage and for the whole chain | Where in the chain errors arise |
| Online learning layer | Update size, quality with and without the layer | Change in quality since the layer was attached |
| Bandit layer | Reward, share of each action, uncertainty per action, share of exploration, rewards pending | Estimated reward gained over the default action |
| Agent in an environment | Evaluation return with its spread across seeds, episode length, exploration, value expected against return received, loss | Return against the random baseline and, where known, the best possible; share of successes |
| Pipelines | Stage in progress, time so far | Success rate, duration trend, most frequent failing gate |
| Compute and system | Runs per target, queue length, step delay | Usage, cost, parked and lost runs |

## What is not on the dashboard

- Picking a model to work on, the list of errors, and the list of what is building across projects. These are on [home](home.md).
- Requests per second, response time and uptime of a model serving live traffic. Production serving is out of scope.
- Custom charts built by the user from arbitrary queries. Users choose from recorded measures; a general chart builder is not planned.

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md).

| Id | Requirement | Priority |
|---|---|---|
| DSH-1 | Project dashboard: state at a glance | P1 |
| DSH-2 | Run charts: any measure over steps, runs overlaid | P1 |
| DSH-3 | Health status for every live run, with the reason | P1 |
| DSH-4 | Build and pipeline status with history | P1 |
| DSH-5 | Model health per promoted version | P1 |
| DSH-6 | System health | P1 |
| DSH-7 | Alerts when a status worsens | P1 |
| DSH-8 | Links to act, shared filters, live updates | P1 |
| DSH-9 | Table view for every chart; status never by colour alone; series colours checked for colour-blind readers | P1 |
| DSH-10 | User-arranged dashboards and saved views | P2 |

## Open design points

- Validation of the default health rules proposed in [Health rules and limits](health-rules.md) (design question D19).
- Where alerts go beyond the product itself: email, chat tools, webhooks.
- How much history the dashboard keeps and at what detail, for runs with millions of steps.
- Whether the project dashboard replaces the runs home as the opening screen.
- Which measures count as "key" for a model, and whether the pipeline's gate measures are used by default.

## Related

- [The home screen and repositories](home.md): the landing screen, which this does not replace.
- [Health rules and limits](health-rules.md): the default rules behind every status shown here.
- [Traditional machine learning models](traditional-ml.md): the evaluation measures and charts shown here.
- [Stitch prompts](stitch-prompts.md): prompts 22 to 26 generate these screens.

# Health rules and limits

Status: Proposed defaults, not yet validated
Last updated: 2026-12-12

This note defines the default health rules for EpochMirror: what is measured, the limits for warning and failing, and what the product does when a rule trips. It answers design question D19.

The limits are starting points drawn from common practice. None has been tested on this product. The last section says how they will be validated before anyone is alerted by them.

## How a rule works

Every rule has the same parts.

| Part | Meaning |
|---|---|
| Signal | What is measured |
| Warning limit | Past this, the status becomes warning |
| Failing limit | Past this, the status becomes failing |
| Window | How long the condition must hold before the status changes, and how long it must be clear before the status recovers |
| Warm-up | A period at the start during which the rule does not apply |
| Action | What the product does: notify only, pause the run, suspend learning, or stop the pipeline |

Six principles shape the defaults.

1. **Limits are relative where possible.** A loss of 2.0 is good for one model and terrible for another. Most rules compare a signal with the run's own recent history or with the previous version, not with a fixed number.
2. **Windows scale with the run.** A window of 200 iterations is long for a small model and nothing for an LLM. Windows are given as a share of the planned run, with a minimum.
3. **A status changes slowly and recovers slowly.** The condition must hold for the whole window to change the status, and be clear for the whole window to restore it. One bad reading never raises an alert.
4. **Unknown is not healthy.** Before warm-up ends, or when something has not been checked recently, the status is unknown and is shown as such.
5. **Few rules take action.** Most only notify. A rule pauses a run only when carrying on would waste compute or do damage.
6. **Failing means a person should look now.** If a condition is often fine, it is a warning, however alarming it sounds.

A thing's status is the worst status among its rules. The dashboard's needs-attention list shows things, not rules, each with the reason from its worst rule.

### Terms used in the tables

| Term | Meaning |
|---|---|
| Smoothed | Averaged over the last 50 iterations, or 1% of the planned run if that is larger |
| Best | The lowest smoothed value so far in this run |
| Short window | The larger of 50 iterations or 1% of the planned run |
| Standard window | The larger of 200 iterations or 5% of the planned run |
| Long window | The larger of 600 iterations or 15% of the planned run |
| Standard warm-up | The larger of 100 iterations or 2% of the planned run |
| Update size | For one layer, the size of one iteration's change to its weights divided by the size of the weights |
| Relative | As a share of the value compared with. "5% worse" on a recall of 0.80 means 0.76. |

Where a run has no planned length, the minimums apply.

### Failure rules are health rules

The scope already had failure rules, which pause a run and can start a tuning study (TUN-1). They are the same thing: a failure rule is a health rule whose action is to pause. There is one rule system, not two.

### Where rules are evaluated

- Rules that pause a run are evaluated in the runner, as conditional breakpoints, so they act at the next boundary even if the connection to the server is down.
- Every other rule is evaluated on the server by the monitoring component, from signals the runners report.
- The server keeps every status, its reason and its history.

## Training runs

These apply to any model trained by gradient steps: linear models, neural networks and LLMs.

| Id | Rule | Warning | Failing | Window and warm-up | Action |
|---|---|---|---|---|---|
| R-1 | Values not finite | — | Loss, or any watched value, is NaN or infinite | Immediate, no warm-up | Pause |
| R-2 | Diverging | Smoothed loss 25% above best | Smoothed loss double the best | Short window; standard warm-up | Pause when failing |
| R-3 | Not learning | Smoothed loss has improved less than 1% from its starting value by the end of warm-up | The same, by the end of a standard window after warm-up | As stated | Notify |
| R-4 | Plateau | Smoothed loss has improved less than 1% over a standard window | — | Standard window; standard warm-up | Notify |
| R-5 | Overfitting | Validation loss 5% above its best for 3 evaluations in a row | Validation loss 15% above its best for 5 evaluations in a row | As stated | Notify |
| R-6 | Updates too small | Update size of a trainable layer below 0.00001 | Below 0.0000001 | Standard window; standard warm-up | Notify |
| R-7 | Updates too large | Update size of a trainable layer above 0.03 | Above 0.1 | Short window; no warm-up | Notify |
| R-8 | Gradient surge | Gradient size 10 times its running median | 100 times its running median | Short window; standard warm-up | Notify |
| R-9 | Inactive units | More than 25% of a layer's units never activate | More than 50% | Standard window; standard warm-up | Notify |
| R-10 | Slow | Iterations per second below half the run's median | — | 5 minutes | Notify |
| R-11 | Stuck | — | No iteration finished in 20 times the median iteration time, and at least 2 minutes | Immediate | Notify |

Notes on these:

- **R-4 is a warning only, on purpose.** A plateau late in a run usually means the model has converged, which is success. R-3 catches the bad case: a run that never started learning.
- **R-6 and R-7** use update size because it is comparable across layers and models where raw gradient size is not. A value around 0.001 is commonly taken as healthy. Frozen layers are excluded.
- **R-9** applies to layers whose units can switch off entirely.
- **R-10 and R-11** do not apply while a run is paused.

### LLM pretraining and fine-tuning

The rules above apply per block as well as overall. These are added.

| Id | Rule | Warning | Failing | Window and warm-up | Action |
|---|---|---|---|---|---|
| L-1 | Loss spikes | More than 5 single iterations with loss 3 times the smoothed loss | — | Standard window | Notify |
| L-2 | Degenerate replies | In the sample replies at a snapshot, more than half of a reply is one repeated token | The same at 3 snapshots in a row | As stated; applies after standard warm-up | Notify |
| L-3 | Forgetting | On a reference evaluation set, the measure is 10% worse than before fine-tuning began | 25% worse | 2 evaluations in a row | Notify |

L-3 needs a reference evaluation set from before the fine-tune. Without one its status is unknown.

### Added layers

For every layer added by surgery, from the first iteration after it. These are what the tuner watches.

| Id | Rule | Warning | Failing | Window and warm-up | Action |
|---|---|---|---|---|---|
| A-1 | No gradient | Gradient at the layer below 1% of its level in the first 50 iterations | Gradient at the layer is zero | Short window | Notify |
| A-2 | Not contributing | Contribution still below 0.001 after 10% of the planned run | Still below 0.001 after 30% | As stated | Notify |
| A-3 | Overwhelming | The layer's addition is larger than the stream it is added to | Three times larger | Short window | Notify |
| A-4 | Hurting | On the sample inputs, output with the layer is 2% worse than without, for 3 evaluations in a row | 10% worse, for 3 evaluations in a row | As stated | Notify |
| A-5 | No progress since surgery | — | Smoothed loss has not improved by 1% since the surgery, over a standard window with a minimum of 300 iterations | As stated | Pause, and offer a tuning study |

A-2 applies to layers that started as a no-op. A-4 needs the with-and-without comparison, which is clean only when the original layers are frozen; otherwise its status is unknown.

## Classic machine learning runs

| Id | Rule | Warning | Failing | Window | Action |
|---|---|---|---|---|---|
| C-1 | No longer improving | Validation measure has not improved for 10 rounds | — | As stated | Notify. After 50 rounds, pause and offer the best round. |
| C-2 | Large gap | Validation error more than double training error | — | 5 rounds | Notify |
| C-3 | Did not converge | The solver or clustering stopped at its iteration limit without converging | — | At end of fit | Notify |
| C-4 | One answer only | — | The model predicts the same class for every validation row | At evaluation | Notify |
| C-5 | Too good | Validation accuracy of 100%, or area under the ROC curve of 0.999 or more | — | At evaluation | Notify, with the advice to check for leakage |
| C-6 | Empty cluster | A cluster has no points | — | At end of fit | Notify |
| C-7 | Values not finite | — | Any fitted value or prediction is NaN or infinite | Immediate | Pause |

C-1 pausing at 50 rounds is not a failure; it is the product offering early stopping. C-5 is a warning because a perfect score is occasionally real, but on real data it far more often means the answer has leaked into the inputs.

## Online learning layers

| Id | Rule | Warning | Failing | Window | Action |
|---|---|---|---|---|---|
| O-1 | Getting worse | Error up 5% | Error up 10% | Last 200 updates against the 200 before | Suspend learning when failing |
| O-2 | Not helping | Error with the layer is no better than without | Error with the layer is 10% worse than without | Last 200 updates | Suspend learning when failing |
| O-3 | Updates clipped | More than 10% of updates clipped by the guard rail | More than 30% | Last 200 updates | Notify |
| O-4 | No feedback | No feedback for 24 hours | — | As stated | Notify. Status becomes unknown after 7 days. |

### Bandit layers

| Id | Rule | Warning | Failing | Window | Action |
|---|---|---|---|---|---|
| B-1 | Reward falling | Average reward down 7% | Down 15% | Last 500 decisions against the 500 before | Suspend learning when failing; use the default action |
| B-2 | Exploring too much | Share of exploration above the limit set for the layer (default 25%) | — | Last 200 decisions | Notify |
| B-3 | Not settling | Share of exploration still above 20% after 2,000 decisions | — | As stated | Notify |
| B-4 | Rewards missing | More than 20% of decisions have no reward | More than 50% | Last 500 decisions | Suspend learning when failing |
| B-5 | Reward out of range | — | A reward outside the range declared for the layer | Immediate | Reject the reward; suspend learning after 5 |
| B-6 | Beliefs out of date | — | The layers beneath the tap have been retrained and the beliefs not rebuilt | Immediate | Stop using the bandit; use the default action |
| B-7 | No better than default | After 2,000 decisions, estimated reward is no higher than the default action alone | — | As stated | Notify |

Rules B-1 to B-4 have no status until 200 decisions have been made.

## Pipelines and builds

| Id | Rule | Warning | Failing | Action |
|---|---|---|---|---|
| P-1 | Latest run | — | The latest run stopped at a gate or ended in error | Notify |
| P-2 | Success rate | Fewer than 8 of the last 10 runs passed | Fewer than 5 of the last 10 | Notify |
| P-3 | Slow | The latest run took more than 1.5 times the median of the last 10 | A stage still running after 3 times its median | Notify |
| P-4 | Waiting for a person | An approval has been waiting 24 hours | — | Notify the approvers |
| P-5 | Missed schedule | A scheduled run did not start within one interval | Did not start within three intervals | Notify |
| P-6 | Not reproducible | — | A replay check gave a different result for the same build | Notify |
| P-7 | Old environment | The environment image is more than 90 days old | — | Notify |
| P-8 | No recent success | No successful run in 30 days for a model that is in production | — | Notify |

A run inside a pipeline follows the run rules above, with one difference: where a rule would pause, the pipeline's own setting decides whether it waits for a person or fails the stage (PIP-8). The default in a pipeline is to fail the stage, so automation is never left hanging.

## Model versions

For each promoted version. "Key measure" is the measure the pipeline's gate uses; if there is none, the user chooses one.

### Limits that fit the model

One fixed limit cannot be right for every model. A drop of two points means something for a classifier tested on a million rows and nothing for one tested on two hundred. So the limits on a model's key measure are worked out for that model, from two numbers.

| Number | What it is | Where it comes from |
|---|---|---|
| Noise | How much the measure moves by chance when nothing has changed | Computed: by resampling the evaluation set; from the spread across folds where the model was cross-validated; from repeated runs with different seeds where they exist |
| Smallest change that matters | The size of drop worth acting on | A judgement. A default by kind of measure, which the model's owner should set. |

The limits are then:

- **Warning**: worse by more than the larger of twice the noise and the smallest change that matters.
- **Failing**: worse by more than the larger of four times the noise and two and a half times the smallest change that matters.

The first term stops alerts on chance movement. The second stops alerts on changes too small to care about, which a very large evaluation set would otherwise detect.

Default smallest change that matters, by kind of measure:

| Kind of measure | Examples | Default |
|---|---|---|
| A share between 0 and 1 | Accuracy, precision, recall, F1 | 0.02 (two points) |
| Area under the ROC curve | | 0.01 |
| An error, lower is better | Root mean squared error, mean absolute error | 5% of its value |
| R² | | 0.02 |
| Silhouette score | | 0.05 |
| Perplexity or loss on held-out text | | 3% of its value |
| Share of evaluation prompts passed | | 0.03 (three points) |

**A worked example.** A churn classifier is evaluated on 9,642 rows, of which about 2,600 are customers who churned. Its recall is 0.78. The noise in that recall is about 0.008. The warning limit is the larger of 0.016 and 0.02, so two points; the failing limit is the larger of 0.032 and 0.05, so five points.

The same model evaluated on only 500 rows, about 135 of them churners, has noise of about 0.036. Its warning limit becomes seven points and its failing limit fourteen. The product says so plainly: this evaluation set cannot detect a two-point change, and about 6,400 rows would be needed to. That is rule M-9.

Every value of a key measure is shown with its noise, and every limit shows how it was derived.

### Rules

| Id | Rule | Warning | Failing | Action |
|---|---|---|---|---|
| M-1 | Against the previous version | Key measure worse than the version it replaced by more than the model's warning limit | By more than its failing limit | Notify |
| M-2 | Performance drift | Key measure worse than when this version was promoted by more than the model's warning limit, in 2 evaluations in a row | By more than its failing limit, in 2 evaluations in a row | Notify |
| M-3 | Below the gate | — | Key measure below the gate's threshold by more than the noise | Notify |
| M-4 | Calibration | Calibration error above 0.05 | Above 0.10 | Notify |
| M-5 | Output drift | Drift score of the model's outputs between 0.1 and 0.25 | Above 0.25 | Notify |
| M-6 | Input drift | Any of the model's five most important features has high drift | More than a quarter of its features have high drift | Notify |
| M-7 | Not checked | Not evaluated in 14 days | — | Notify. Status becomes unknown after 30 days. |
| M-8 | Poor ratings | More than 30% of the last 100 ratings are negative | More than 50% | Notify |
| M-9 | Evaluation set too small | Twice the noise is larger than the smallest change that matters | — | Notify, with the number of rows that would be enough |
| M-10 | Behaviour change | More than 10% of predictions on the reference set differ from the previous version | — | Notify |
| M-11 | Outcomes missing | Fewer than 20% of predictions in the current window have an outcome, once the expected delay has passed | — | Notify. Performance drift is unknown until outcomes arrive. |

Notes on these:

- **M-2** needs at least two evaluations a week apart; until then it is unknown.
- **M-4** applies to classifiers.
- **M-6** is deliberately hard to fail. Drifting inputs are a reason to re-evaluate; it is the measured drop in M-1 to M-3 that says the model is worse.
- **M-8** applies where ratings are collected, and has no status below 30 ratings.
- **M-10** is a warning only. Two versions can score the same and still disagree on many cases, which is worth knowing and is not a fault.
- When M-2 trips while M-6 is healthy, the reason shown is "likely concept change": the relationship between inputs and outcome appears to have moved. See [Model drift](model-drift.md).
- Internal drift, the movement of a model's weights and activations, has no default rule, because no one limit is right across models. Projects can write their own.

Health is measured from evaluations, dataset versions, batch predictions, feedback, and prediction records sent in for models used elsewhere (assumption A13).

## Data

For each new dataset version, compared with the version before, or with the training data of a model that uses it.

Drift for a column is scored with the population stability index, a standard measure of how far a distribution has moved. The conventional reading is used: below 0.1 is low, 0.1 to 0.25 is moderate, above 0.25 is high.

| Id | Rule | Warning | Failing | Action |
|---|---|---|---|---|
| D-1 | Columns | A column is present that was not expected | An expected column is missing, or its type has changed | Stop the pipeline when failing, if a data gate is set |
| D-2 | Row count | Fewer than half, or more than double, the previous version | Fewer than a tenth, or none | As above |
| D-3 | Missing values | A column's share missing is up 5 percentage points | Up 20 percentage points, or the column is entirely empty | As above |
| D-4 | Drift | Any column has high drift, or more than a quarter have moderate drift | More than a quarter of columns have high drift | As above |
| D-5 | Target shift | The balance of classes has moved 5 percentage points | 15 percentage points | As above |
| D-6 | New categories | More than 1% of rows hold a category value never seen before | More than 10% | Notify |
| D-7 | Out of range | More than 1% of rows fall outside the range seen in training | More than 10% | Notify |
| D-8 | Shared rows | More than 0.5% of test rows also appear in the training set | More than 5% | Notify |
| D-9 | Duplicates | More than 5% of rows are exact duplicates | — | Notify |
| D-10 | Constant column | A column holds a single value | — | Notify |
| D-11 | Rare class | The smallest class is under 5% of rows | — | Notify, with advice on stratified splits and on choosing measures |

Drift rules have no status for fewer than 500 rows: the score is too noisy to trust.

D-11 is advice, not a fault. Rare classes are common and legitimate.

## System

| Id | Rule | Warning | Failing | Action |
|---|---|---|---|---|
| S-1 | API errors | More than 1% of requests failing over 5 minutes | More than 5% | Notify administrators |
| S-2 | Runner connection | A runner out of contact for 1 minute | For 10 minutes; its run is marked lost | Notify the run's owner |
| S-3 | Step delay | Median delay beyond compute time above 300 ms over 5 minutes | Above 1 second | Notify |
| S-4 | Queue | A job waiting 15 minutes | A job waiting 2 hours, or asking for resources no target has | Notify |
| S-5 | Artifact storage | Above 80% of its limit | Above 95% | Notify administrators |
| S-6 | Snapshot upload | A snapshot not confirmed in the artifact store after 10 minutes | A snapshot upload failed | Notify |
| S-7 | Budget | Above 80% of the project budget | At 100% | Pause or stop jobs at 100%, as the project is set |
| S-8 | Parking overdue | A run paused on paid compute 10 minutes past its idle time and still not parked | — | Notify |
| S-9 | Orphaned compute | — | A provisioned machine with no run for 15 minutes | Notify administrators; release it if the project allows |
| S-10 | Version gap | A runner's version is outside the range the server supports | — | Notify |
| S-11 | Device memory | A runner's device memory above 95% | A run ended because memory ran out | Notify |
| S-12 | Old parked runs | A run parked for 30 days | — | Notify, with the storage it holds |

S-3's warning limit is the responsiveness target in NFR-6. S-9 matters because an orphaned cloud machine costs money silently.

## Changing the rules

Limits can be set at four levels. The most specific wins.

| Level | Example |
|---|---|
| Built-in | The tables in this note |
| Project | "In this project, a plateau is not reported" |
| Model, pipeline or dataset | "For churn-model, the smallest change that matters in recall is one point" |
| Run | "For this run, the plateau window is 2,000 iterations" |

Every change is written to the audit log. Rules are versioned, so the reason for a past status can always be shown: which rule, which limit at the time, what value.

A rule can also be switched off, or put in **observe mode**, where it is evaluated and recorded but raises no alert and takes no action. Observe mode is how a new rule or a new limit is tried before it is trusted.

## Defining new rules

Projects can define their own rules as well as change the limits of the built-in ones. A new rule is assembled from parts; no code is needed.

| Part | Choices |
|---|---|
| Applies to | Runs, added layers, online or bandit layers, pipelines, model versions, datasets, or the system. Narrowed by model family, by tag, or by name. |
| Signal | Anything the product records: any measure, any watch, any health signal, any drift score, any system reading, cost. For a segment of the data if wanted. |
| Compared with | A fixed value; the best so far in this run; the previous window; the previous version; a reference snapshot or dataset version; the model's own noise |
| Condition | Above, below, risen by, fallen by, or outside a range. As an amount or as a share. |
| Limits | A warning limit, a failing limit, or both |
| Window and warm-up | In iterations, evaluations, decisions or time; as a count or as a share of the planned run |
| Action | Notify; pause the run; suspend learning; stop the pipeline; start a pipeline |
| Mode | Observe, active or off |

Examples of rules a project might write:

- Recall for the segment "new customers" below 0.60 on a model version: failing.
- Cost of a single run above $20: warning. Above $50: pause.
- On a bandit layer, an action chosen in fewer than 2% of the last 1,000 decisions: warning.
- Internal drift: the last block's activations have moved more than 0.3 from the promotion snapshot: warning, and start the retraining pipeline.
- Validation loss on a language model more than 3% above its best for 4 evaluations in a row: pause.

Four safeguards apply to rules that projects write:

1. **Observe first.** A new rule starts in observe mode. It becomes active only when someone switches it.
2. **Try it on the past.** Before saving, the rule is run against the project's recorded history and the product shows how often it would have tripped, and on what. A rule that would have tripped forty times last month is probably wrong.
3. **Actions need the right role.** Anyone who can edit a project can write a rule that notifies. A rule that pauses, suspends, stops or starts something needs an administrator, or the owner of the thing it acts on.
4. **Recorded like everything else.** Rules are versioned and audited, and can be kept in a file with the project, like a pipeline definition.

A rule needs a signal the product records. Where a project needs a signal that is not recorded, it is added as a watch, or as a new measure through the plugin interface, and then a rule can be written on it.

A set of rules can be exported from one project and brought into another.

## Keeping alerts useful

- One alert per change of status, not one per check.
- A further alert only if the status gets worse.
- An alert can be acknowledged (seen, being dealt with) or muted for a set time, 24 hours by default. Both are recorded.
- A muted thing still shows its true status on the dashboard.
- Alerts go to the person who owns the thing: the run's owner, the pipeline's approvers, the administrators.
- A rule that alerts often and is acted on rarely has the wrong limit. The product reports, per rule, how often it tripped and how often it was acknowledged without action.

## How these defaults will be validated

The limits above are judgement, not measurement. Before they alert anyone:

1. Every rule ships in observe mode first.
2. The rules are run against the reference models and datasets used for testing, including runs known to be healthy and runs made to fail on purpose (a learning rate set too high, a layer initialised to zero, a dataset with a column removed).
3. For each rule we count: failures it caught, failures it missed, and alarms on healthy runs.
4. Limits are adjusted until healthy reference runs raise no failing status and the deliberate failures are caught.
5. With first users, rules stay in observe mode for their first weeks, and the same counts are reviewed with them before alerts are switched on.

The aim is that on defaults a healthy project raises no failing alerts, and a typical project raises few enough warnings that each one is read.

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md).

| Id | Requirement | Priority |
|---|---|---|
| DSH-11 | Rules share one form, and built-in defaults exist for every kind of thing and model family | P1 |
| DSH-12 | Limits can be overridden by project, by model, pipeline or dataset, and by run; changes are audited | P1 |
| DSH-13 | A status changes and recovers only after the rule's window; progress rules do not apply to paused runs | P1 |
| DSH-14 | One alert per change of status; alerts can be acknowledged or muted | P1 |
| DSH-15 | Observe mode | P1 |
| DSH-16 | For any status, present or past, the rule, value, limit and time can be shown | P1 |
| DSH-17 | Projects can define new rules from recorded signals, without code | P1 |
| DSH-18 | A rule can be tried against recorded history before it is saved | P1 |
| DSH-19 | Rules that take action need the right role | P1 |
| DSH-20 | Rule sets can be exported and brought into another project | P2 |
| DSH-21 | Model-version limits are worked out for each model from its noise and its smallest change that matters | P1 |
| EVL-11 | The noise in every key measure is estimated and shown with it | P1 |

## Open design points

- The validation above has not been done. Every number here may change.
- Whether update size is cheap enough to compute for every trainable layer of a large model at every iteration, or must be sampled.
- How the key measure is chosen when a model has no pipeline gate.
- Whether drift should use a different score for small samples or for columns with many categories.
- Where alerts go beyond the product itself: email, chat tools, webhooks.
- How the noise in a measure is estimated cheaply for large evaluation sets and for language models, where one evaluation is expensive.
- Whether a rule can combine two signals ("performance falling while inputs are steady"), or whether such readings stay built in.

## Related

- [Model drift](model-drift.md): the drift view behind rules M-2, M-5, M-6 and M-10.
- [Dashboard design](dashboard.md): where statuses and alerts are shown.
- [Seeing inside an LLM, layer by layer](llm-layer-view.md): the signals behind the added-layer rules.
- [Neural linear bandits on LLM layers](neural-linear-bandits.md): the signals behind the bandit rules.
- [Traditional machine learning models](traditional-ml.md): the measures and data checks behind the model and data rules.

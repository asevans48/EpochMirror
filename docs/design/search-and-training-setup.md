# Search and training set-up: stopping trials early, the automatic comparison, and the learning rate

Status: Draft for review
Last updated: 2026-12-12

Three things a user does over and over when tuning: run a search without paying for trials that are plainly losing; get a first honest ranking of models without setting each one up by hand; and choose a learning rate, a schedule and a clipping threshold. This note plans all three. It describes behaviour, not implementation.

## Short answer

- **A study can stop poor trials early.** Trials are compared at set points and only the best continue. A stopped trial is kept, marked as stopped and not as failed, and can be resumed.
- **An automatic comparison** runs the catalogue's suggested models, each with a small search, inside a budget of time and cost, and ranks them on the leaderboard. It is light on purpose: it gives a starting point and every model it trained can be opened.
- **A learning-rate finder** runs a short trial on a branch, raises the rate step by step, and shows where loss falls fastest and where it breaks.
- **A schedule is drawn before the run starts**, and the rate actually used is drawn over it as the run goes.
- **Gradient clipping is visible.** The size of the gradient before clipping and the share of steps clipped are recorded, because a run that clips on every step has a different problem.

## Stopping trials early

Grid and random search (TUN-10) run every trial to the end. Most of that compute goes on trials that were behind from early on.

### How it works

The user chooses the points at which trials are compared: after a number of rounds, iterations or epochs. At each point the trials that reached it are ranked on validation error, and only the best share continue.

| Rule | What it does | Offered when |
|---|---|---|
| **Keep the best share** | At each point, the best third (or another share) continue and the rest stop. Often called successive halving. | By default |
| **Stop below the middle** | A trial stops when it is worse than the median of earlier trials at the same point | Trials arrive one at a time and the number is not known in advance |
| **None** | Every trial runs to the end | The user wants every curve |

A worked example. Twenty-seven trials of a gradient boosted model, compared at 30, 90 and 270 rounds, keeping the best third each time:

| Point | Trials reaching it | Continue | Rounds run in this stretch |
|---|---|---|---|
| 30 rounds | 27 | 9 | 27 × 30 = 810 |
| 90 rounds | 9 | 3 | 9 × 60 = 540 |
| 270 rounds | 3 | finish | 3 × 180 = 540 |

1,890 rounds were run. Running all 27 to the end would have taken 7,290. The study used 26% of the compute, and says so.

### What the product keeps honest

- **A stopped trial is not a failed trial.** It has its own status, "stopped early", with the point it reached, its rank there and the rule that stopped it.
- **A stopped trial keeps its snapshot** and can be resumed, alone or with others. It is a branch on the timeline like any trial (TUN-7).
- **Trials are compared only at the same point.** A trial at 30 rounds is never ranked against one at 270.
- **Slow starters are the usual casualties.** A trial with a low learning rate starts behind and may have won in the end. The study marks stopped trials whose settings make a slow start likely, and offers to resume them.
- **The noise still applies.** Where the trials at a point are within noise of each other, the study says the cut was close.

### Models with no iterations

A model fitted in one step has nothing to compare part-way. For these the points can be shares of the training rows or a number of folds: fit on a tenth of the data, keep the best, fit those on more. This is later work (TUN-13).

## The automatic comparison

A user with a dataset and a task wants to know, before investing in any one model, roughly how the usual candidates do. Setting up five models and five searches by hand is an afternoon.

### What it does

From a dataset version, a task and a split, the product:

1. Takes the suggested set from [the model catalogue](model-catalogue.md): the trivial baseline, a simple model, and one or two stronger ones that suit the data's profile.
2. Shows the plan before anything starts: which models, how many trials each, the ranges searched (the catalogue's), the preparation each needs, the estimated time and cost. The user can remove a model, add one, or change the budget.
3. Runs a small search for each, stopping poor trials early, scored on the validation set or folds.
4. Puts the best of each on the leaderboard with its noise, and marks those within noise of each other as tied.
5. Says what it did not try, and why.

### What keeps it light, and honest

| Rule | Why |
|---|---|
| It never touches the test set | The ranking is for choosing. The test set is for the end (DAT-8). |
| It has a budget in time and cost, and stops at it | A comparison is not open-ended |
| Every model it trains is an ordinary run | It can be opened, stepped, continued and tuned further. Nothing is a black box. |
| It uses only the catalogue's models and ranges | The user can see exactly what was searched |
| It reports a ranking, not a winner | "Boosted trees 0.331, MLP 0.347, forest 0.352; the last two are within noise of each other" |
| It says what it left out | A model skipped for size or time is named |

It does not invent features, stack models or search architectures. Trying preparation choices and a plain average of the best models is later work (TUN-16). The product calls it an automatic comparison and never "AutoML", so that nobody expects more of it than it does.

The assistant's short list (AST-40) and the automatic comparison draw on the same catalogue. The assistant gives reasons; the comparison gives numbers. The assistant can propose a comparison as a draft.

## The learning rate

### The finder

The learning rate is the setting most often wrong, and the usual way to find it is to guess.

The finder takes a snapshot, starts a short trial on a branch, and raises the learning rate a little at every step, from very small to very large, over about a hundred steps. It charts loss against the rate on a logarithmic axis.

| Part of the curve | What it means |
|---|---|
| Flat at the start | The rate is too small to move the model |
| Falling | The useful range. Loss falls fastest somewhere in it. |
| Lowest point | Already too high for steady training |
| Rising sharply | Training breaks. The trial stops here. |

The product marks a suggested range and a suggested peak rate: where loss fell fastest, which is usually about a tenth of the rate at the lowest point. It says that this is a starting point.

The trial runs on a branch. The run's own weights, optimiser state and position are untouched, and the finder's trial is on the timeline like any branch. A finder can be run at any pause, not only at the start: after surgery, or after unfreezing layers, the useful range has usually moved.

### Schedules

A schedule is how the rate changes through a run. The user chooses one and sees it before starting.

| Schedule | Shape |
|---|---|
| Constant | Flat |
| Warm-up | Rises from small to the chosen rate over the first steps, then holds or decays |
| Step | Drops by a factor at set points |
| Cosine | Falls smoothly to a low rate |
| One cycle | Rises to a peak, then falls below where it started |
| Lower when stuck | Drops when validation error has not improved for a set number of evaluations |

The chosen schedule is drawn over the planned length of the run. Once the run starts, the rate actually used is drawn over the plan on the same chart, so a change made at a pause (TRN-7) shows as the point where the two lines part. A schedule that depends on what happens, such as "lower when stuck", is drawn as a plan only up to the present.

### Gradient clipping

Clipping limits the size of the gradient, by its overall size (norm) or value by value. It keeps a run from breaking on a bad batch, and matters most for recurrent networks and for language models.

It also hides things. So the product records, at every step, the size of the gradient before clipping, and whether the step was clipped.

- **A chart of gradient size before clipping**, on a logarithmic scale, with the threshold as a line.
- **The share of steps clipped**, over the last steps and over the run.
- **A suggested threshold** from the sizes seen so far, such as a little under the size that 90% of steps stay below.

A threshold that clips a few steps in a hundred is doing its job. One that clips most steps is acting as a second, hidden learning rate, and the cause is usually elsewhere: the rate, the initialisation, or the data. Health rule R-12 warns when that happens.

## Where this is computed

Stopping rules and the automatic comparison belong to the server's `tuner`, which already runs studies: it decides which trials continue and starts the runs. The finder, schedules and clipping belong to the runner's `training` component, next to the optimiser.

## Limits to be honest about in the product

- **Stopping early can stop the eventual winner.** The study names the trials most at risk and lets them be resumed.
- **The automatic comparison is a first look.** A dedicated study of one model will usually beat the figure it got in the comparison.
- **The finder's curve depends on the batch size and on where the model is.** It is run again when either changes.
- **A suggested rate or threshold is a suggestion.** It is marked as one.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| TUN-11 | A study can stop poor trials early, by a rule and at points chosen when it is set up | P1 |
| TUN-12 | A stopped trial is kept, marked as stopped early, compared only at the same point, and can be resumed; the study reports the compute saved | P1 |
| TUN-13 | Stopping early for models fitted in one step, by share of rows or number of folds | P2 |
| TUN-14 | An automatic comparison of the catalogue's suggested models, each with a small search, inside a budget | P1 |
| TUN-15 | The automatic comparison shows its plan first, never uses the test set, produces ordinary runs, marks ties and says what it left out | P1 |
| TUN-16 | The automatic comparison tries preparation choices and an average of the best models | P2 |
| TRN-10 | A learning-rate finder, run on a branch at any pause | P1 |
| TRN-11 | A schedule chosen from a set and drawn in advance, with the rate actually used drawn over it | P1 |
| TRN-12 | Gradient clipping, with gradient size before clipping and the share of steps clipped recorded, and a suggested threshold | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Which stopping rule is the default, and how the points are spaced. Design question D49.
- How the automatic comparison divides its budget between models. Design question D56.
- How a trial is marked as a likely slow starter without the product claiming to know.
- Whether the finder is offered automatically before a first run.
- How a suggested clipping threshold is worked out when the gradient sizes drift during training.

## Related

- [Bias, variance and tuning](bias-variance-and-tuning.md): the validation error that trials are ranked on, and the protected test set
- [The model catalogue](model-catalogue.md): the suggested set and the ranges searched
- [Traditional machine learning models](traditional-ml.md): grid and random search
- [Health rules and limits](health-rules.md): rule R-12
- [Search insight](search-insight.md): a search that learns from its trials, which settings mattered, and quality against cost
- [Training performance](training-performance.md): the profiler, mixed precision, the batch-size finder and gradient accumulation
- [Stitch prompts](stitch-prompts.md), prompts 83 to 86; on their own in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- Server component: [tuner](../../backend/src/epochmirror/server/tuner/README.md). Runner component: [training](../../backend/src/epochmirror/runner/training/README.md). Frontend feature: [tuning](../../frontend/src/features/tuning/README.md)

# server / tuner

## Purpose

Helps when training fails. Watches runs against failure rules, and runs tuning studies in which a reinforcement learning tuner searches for settings that work.

The motivating case: a new deep layer added to an LLM fails to train. The user wants to see what reinforcement learning can do to tune its parameters.

## Responsibilities

- Failure rules: health rules whose action is to pause the run, such as values not finite, divergence, and no progress since a surgery. The rules and their limits are defined with all other health rules, in [Health rules and limits](../../../../../docs/design/health-rules.md); this component decides what is offered when one trips, in particular starting a tuning study.
- Tuning studies. A study has:
  - a starting snapshot,
  - a set of actions the user approves (learning rate, schedule, initialisation scale, optimiser settings, which addresses are trainable, layer size),
  - a reward (one or more measures after a fixed number of iterations), and
  - a budget in trials, time and cost.
- The tuner: a reinforcement learning agent that chooses the next action from the results so far.
- Trials: each one is a branch from the starting snapshot, run through the ordinary control path, possibly on a different compute target and at the same time as others.
- Adopting a trial into the main line.
- Pausing, stepping trial by trial, and stopping a study.
- Grid search and random search over ranges the user sets, on any run, as a study with the same trials, budget and adoption.
- Sweeps for the tuning view: a study over one parameter, or two as a grid, on a model and a split, scored on validation rows or folds. Never on the test set.
- Cross-validation as a study: k related runs, one per fold, with per-fold and combined measures. Combined with a search, each trial is scored across folds.
- Stopping poor trials early in a search: pausing each trial at the points the user chose, ranking the trials that reached a point on validation error, and resuming only those that continue, by the rule chosen (the best share, or not below the median). A stopped trial is a paused branch with a status of "stopped early", its rank and the rule; it can be resumed. Trials are ranked only against others at the same point.
- Reporting what a study that stops early used, against what running every trial to the end would have used. Marking stopped trials whose settings make a slow start likely.
- The automatic comparison: from a dataset version, a task and a split, a plan made from the catalogue's suggested set, shown with its estimated time and cost before anything starts; then one small search per model under one budget, the best of each on the leaderboard with its noise, ties marked, and a list of what was not tried. It never uses the test set, and every run in it is an ordinary run.
- Sweeps asked for by [prompts](../prompts/README.md): over generation options, prompt variants and retrieval settings. They are studies like any other.

## Why it is on the server

A study spans many branches and possibly many runners. The tuner issues the same commands a user could, through [sessions](../sessions/README.md) and the [orchestrator](../orchestrator/README.md). Everything it does is therefore recorded, visible and steppable.
- A search that learns (TUN-17): after a set number of random trials, fitting a small model over the results so far and choosing each new trial's settings from it; recording for each chosen trial whether it was exploring or refining, and its predicted score with uncertainty, so both can be shown beside the score it got. Saying at set-up, from the number of settings and the cost of a trial, whether random search would do as well. The fitting is arithmetic over a table of results and loads no machine learning framework.
- The importance of settings for any study (TUN-18): each setting's share of the variation in score, with a spread, and a remainder for combinations and noise; marked as weak when trials are few.
- Quality against a second measure (TUN-19): for a leaderboard, study or automatic comparison, the models that no other is both better and cheaper than; ranking only what meets a limit on the second measure. The measures themselves come from the registry.
- Later: a search over two measures at once (TUN-20); a study started from the results of an earlier one (TUN-21).

## Not responsible for

- Training a layer directly against a reward signal (TUN-8). That is a training mode in the runner's [training](../../runner/training/README.md).
- Evaluating failure conditions inside the run. The runner's [kernel](../../runner/kernel/README.md) evaluates them as conditional breakpoints.
- General architecture search. Out of scope. The automatic comparison stays inside the catalogue's models and ranges.

## Depends on

registry, orchestrator, sessions

## Requirements

| Id | Phase |
|---|---|
| TUN-10, EVL-4, EVL-13, EVL-17 | Model 1 |
| TUN-11, TUN-12, TUN-14, TUN-15 | Refine 1 |
| TUN-17 to TUN-19 | Refine 5 |
| TUN-1 to TUN-7, TUN-9 | Model 5 |
| TUN-13, TUN-16, TUN-20, TUN-21 | Reach |

TUN-1 depends only on breakpoints and could move to phase 2.
Search insight is described in [Search insight](../../../../../docs/design/search-insight.md).

## Open design points

- The intended role of reinforcement learning (assumption A5).
- Which method the tuner uses, and whether a simpler search is offered alongside it (design question D14). A neural linear bandit, reusing the bandit layer from the runner's [online](../../runner/online/README.md) component, is one candidate.
- How much the tuner can learn from one study to the next.
- Whether the tuner is rebuilt on the gym's agents, with a training run as its environment (design question D45). Search and studies already apply to an agent's run (GYM-43).
- Structural actions such as changing a layer's size require surgery in each trial; how these are validated up front.
- Which stopping rule is the default and how its points are spaced (design question D49).
- How the automatic comparison divides its budget between models (design question D56).
- Which method the learning search uses, and whether its model can be fitted here without a framework; if not, the fitting moves to a runner (design question D59).
- How the importance of settings and its spread are computed (design question D60).

## Status

Not started.

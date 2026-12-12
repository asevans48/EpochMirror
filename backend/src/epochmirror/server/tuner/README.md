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
- Cross-validation as a study: k related runs, one per fold, with per-fold and combined measures. Combined with a search, each trial is scored across folds.

## Why it is on the server

A study spans many branches and possibly many runners. The tuner issues the same commands a user could, through [sessions](../sessions/README.md) and the [orchestrator](../orchestrator/README.md). Everything it does is therefore recorded, visible and steppable.

## Not responsible for

- Training a layer directly against a reward signal (TUN-8). That is a training mode in the runner's [training](../../runner/training/README.md).
- Evaluating failure conditions inside the run. The runner's [kernel](../../runner/kernel/README.md) evaluates them as conditional breakpoints.
- General architecture search. Out of scope.

## Depends on

registry, orchestrator, sessions

## Requirements

| Id | Phase |
|---|---|
| TUN-10, EVL-4 | Model 1 |
| TUN-1 to TUN-7, TUN-9 | Model 5 |

TUN-1 depends only on breakpoints and could move to phase 2.

## Open design points

- The intended role of reinforcement learning (assumption A5).
- Which method the tuner uses, and whether a simpler search is offered alongside it (design question D14). A neural linear bandit, reusing the bandit layer from the runner's [online](../../runner/online/README.md) component, is one candidate.
- How much the tuner can learn from one study to the next.
- Structural actions such as changing a layer's size require surgery in each trial; how these are validated up front.

## Status

Not started.

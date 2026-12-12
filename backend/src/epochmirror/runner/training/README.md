# runner / training

## Purpose

Defines training jobs of every kind: what an iteration does, where the data comes from, and how results are evaluated and exported.

## Kinds of training

| Kind | Description | Phase |
|---|---|---|
| From scratch | Linear models and neural networks on tabular or tensor data | 1 |
| Classic machine learning | Trees, boosting, clustering, through the second framework adapter | Model 1 |
| LLM pretraining | From untrained weights on a tokenised corpus | Model 2 |
| Fine-tuning | In full, on chosen addresses only, or adapters only. Usually follows a head replacement. | Model 3 |
| Reward-driven | Chosen addresses trained against a reward signal in place of a supervised loss | Model 5 |

## Responsibilities

- Training jobs: optimiser, loss, schedule, data source, stopping rule.
- Data sources: tabular files, in-memory tensors, text with tokenisation. The runner reads data directly from storage it can reach.
- Changing hyperparameters on a paused run, recorded on the timeline.
- Asking for an evaluation at a pause point without altering training state. The measures themselves come from [evaluation](../evaluation/README.md).
- Export in the framework's standard formats.

## Not responsible for

- Advancing or pausing the job. See [kernel](../kernel/README.md).
- Freezing layers, replacing heads or attaching adapters. See [surgery](../surgery/README.md); training uses what surgery has set up.
- Training across a chain. See [chains](../chains/README.md).
- Updating an online learning layer. See [online](../online/README.md).
- Choosing what to try when training fails. See the server's [tuner](../../server/tuner/README.md).
- Data cleaning or feature engineering. Out of scope.

## Depends on

graph, frameworks, kernel, timeline

## Requirements

| Id | Phase |
|---|---|
| TRN-1, TRN-2 | 1 |
| TRN-7, TRN-8 | 2 |
| CMP-12 | Platform 1 |
| TRN-6, TRN-9 | Model 1 |
| TRN-3, TRN-4 | Model 2 |
| TRN-5 | Model 3 |
| TUN-8 | Model 5 |

## Open design points

- How data position is captured so that rewind, parking and recovery return to the same batch order.
- How evaluation is isolated so it cannot disturb random number generator state.
- How users supply their own loss or iteration while keeping phase boundaries.
- Where the reward signal comes from in reward-driven training.
- How retraining the layers beneath a bandit layer's tap (to predict reward better) is run as a job, and how it hands over to the rebuild in [online](../online/README.md).

## Status

Not started.

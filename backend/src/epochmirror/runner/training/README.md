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
| Inside an agent | The learn phase of an agent in the gym: the same forward, loss, backward and update, asked for by [rl](../rl/README.md) | Gym 1, Gym 2 |
| Distillation | A student trained on a fixed teacher's outputs, mixed with the true labels. Set up by [compression](../compression/README.md) | Refine 3 |

## Responsibilities

- Training jobs: optimiser, loss, schedule, data source, stopping rule.
- Data sources: tabular files, in-memory tensors, text with tokenisation. The runner reads data directly from storage it can reach.
- Changing hyperparameters on a paused run, recorded on the timeline.
- Asking for an evaluation at a pause point without altering training state. The measures themselves come from [evaluation](../evaluation/README.md).
- Export in the framework's standard formats.
- The learning-rate finder: from a snapshot, a short trial on a branch in which the rate rises at every step from very small to very large; loss recorded against the rate; the trial stopped when loss breaks; a suggested range and peak rate. The run it was started from is not changed.
- Schedules: constant, warm-up, step, cosine, one cycle, and lower when validation error stops improving. The planned rate for every step of the run is available before it starts, and the rate actually used is recorded at every step.
- Gradient clipping by norm or by value. At every step, the size of the gradient before clipping and whether the step was clipped are recorded. A suggested threshold from the sizes seen. The share of steps clipped is the signal for health rule R-12.
- Mixed precision (TRN-13): tried first on a short branch that reports time per iteration and peak memory before and after, the loss both ways, and any values that were not finite; the run is switched only if the user accepts.
- The profiler (TRN-14): an iteration's time divided into waiting for data, moving to the device, forward, loss, backward, optimiser update and the product's own recording, from the kernel's phase boundaries; forward and backward by layer, and memory by layer, for a set number of iterations on request; the bottleneck in a sentence; the compute target named; the profile's own overhead reported; the profile kept with the run. The time waiting for data is reported always, for health rule R-13.
- The batch-size finder (TRN-15), on a branch: the largest batch that fits with headroom, and examples per second at each size tried.
- Gradient accumulation (TRN-16): several passes before one optimiser update. An iteration remains one update, and the cursor carries the pass within it.
- Holding the seeded source for augmentation with the run's state, so that it is in every snapshot.
- Later (TRN-17): an average of recent weights kept beside the live weights.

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
| TRN-7, TRN-8, EVL-19 (stopping at the best validation error, with its snapshot kept) | 2 |
| CMP-12 | Platform 1 |
| TRN-6, TRN-9 | Model 1 |
| TRN-10 to TRN-12 | Refine 1 |
| TRN-13 to TRN-16 | Refine 5 |
| TRN-17 | Reach |
| TRN-3, TRN-4 | Model 2 |
| TRN-5 | Model 3 |
| CPR-3 (the distillation run) | Refine 3 |
| TUN-8 | Model 5 |

## Open design points

- How data position is captured so that rewind, parking and recovery return to the same batch order.
- How evaluation is isolated so it cannot disturb random number generator state.
- How users supply their own loss or iteration while keeping phase boundaries.
- Where the reward signal comes from in reward-driven training.
- How the detailed profile is taken, and what overhead is acceptable (design question D62). See [Training performance](../../../../../docs/design/training-performance.md).
- How retraining the layers beneath a bandit layer's tap (to predict reward better) is run as a job, and how it hands over to the rebuild in [online](../online/README.md).

## Status

Not started.

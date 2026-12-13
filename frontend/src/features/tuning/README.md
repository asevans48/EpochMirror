# frontend / features / tuning

## Purpose

Shows failure rules and studies, and the tools for setting up training: the learning-rate finder, the schedule and gradient clipping. Also what a study learned, and where a run's time goes.

## Shows

- Failure rules on a run and which one tripped
- A study: its starting snapshot, allowed actions, reward and budget
- Trials as a list and as branches on the timeline, each with the adjustment tried and its reward
- Reward over trials
- Budget used: trials, time and cost
- In a search that stops trials early: the comparison points, how many trials reached each and how many continued, each trial's status (finished, stopped early at a point, running), its rank where it stopped, and the compute used against running every trial to the end. Stopped trials that probably started slowly are marked.
- The automatic comparison: the plan before it starts (models, trials each, ranges, preparation, estimated time and cost), progress against the budget, the ranking with noise and ties marked, the chip "Test set not used", and what was not tried.
- The learning-rate finder: loss against the rate on a logarithmic axis, the suggested range shaded and the suggested peak marked, the point where the trial stopped.
- The schedule: the planned rate over the run, and the rate actually used drawn over it, with any change made at a pause marked.
- Gradient clipping: gradient size before clipping on a logarithmic scale with the threshold as a line, the share of steps clipped over the last steps and over the run, and a suggested threshold.
- A search that learns: which trials were random and which were chosen, for each chosen trial whether it was exploring or refining, and its predicted score with uncertainty beside the score it got. Predicted against actual as a chart. At set-up, a line saying whether random search would do as well.
- What mattered: each setting's share of the variation in score as a bar with its spread, a remainder for combinations and noise, and the score against each setting's value as small charts. Marked as weak when trials are few, and as holding only within the ranges searched.
- Quality against a second measure (time per prediction on a named compute target, size, time or cost to train): one point per model, the unbeaten ones marked by shape and word as well as colour, a limit line the user can drag, and the table beside it.
- The profile of a run: one bar for an iteration divided into waiting for data, moving to the device, forward, loss, backward, optimiser update and own recording, with milliseconds and shares; forward and backward by layer; memory over an iteration and by layer; the bottleneck in a sentence; the compute target; the profile's own overhead. Two profiles side by side, before and after a change.
- The mixed-precision trial: time per iteration and peak memory before and after, the loss both ways on one chart, and any values that were not finite.
- The batch-size finder: examples per second at each size tried, the largest that fits, and the offer to run the learning-rate finder again.
- Gradient accumulation: the passes per update, and the effective batch size.

## User actions

- Define failure rules
- Start a study from a paused run
- Open any trial in the workspace and step through it
- Pause, step and stop the study
- Adopt the best trial into the main line
- Choose a stopping rule and its points; resume a stopped trial
- Start an automatic comparison; change its plan; open any of its runs
- Run the finder at a pause; use the suggested rate
- Choose a schedule; set a clipping threshold
- Choose the kind of search; set the number of random trials first
- Narrow the next study to the settings that mattered
- Set a limit on the second measure and rank what meets it
- Profile a run for a number of iterations; compare two profiles
- Try mixed precision on a branch; accept or discard it
- Run the batch-size finder; set accumulation

## Requirements

TUN-1 to TUN-9, TUN-11 to TUN-21, TRN-10 to TRN-17

## Phase

Model 5 for failure rules and the tuner; Refine 1 for stopping early, the automatic comparison, the finder, schedules and clipping; Refine 5 for the learning search, importance of settings, quality against cost, the profiler, mixed precision, the batch-size finder and accumulation; Reach for a search over two measures, a study started from an earlier one, and averaged weights

Described in [Search and training set-up](../../../../docs/design/search-and-training-setup.md), [Search insight](../../../../docs/design/search-insight.md) and [Training performance](../../../../docs/design/training-performance.md).

## Status

Not started.

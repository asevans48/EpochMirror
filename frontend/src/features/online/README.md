# frontend / features / online

## Purpose

Shows an online learning layer at work.

## Shows

- The layer and the model it is attached to
- The feedback stream, with each update and its size
- A quality measure over time, with and without the layer
- The layer's own timeline of snapshots
- Guard rail settings and alerts
- For a bandit layer, at each decision: every action with its expected reward, uncertainty, drawn value, the action chosen and an exploration mark
- For a bandit layer, at each update: the reward and how the estimates moved
- For a bandit layer, over time: reward, how often each action is chosen, uncertainty per action, share of exploration, pending rewards
- Shadow mode: the bandit's recommendation beside what was actually done

## User actions

- Attach a layer to a trained model
- Pause the stream and apply one update
- Inspect what an update changed
- Roll the layer back
- Set guard rails
- Choose the kind of layer: gradient correction or neural linear bandit
- For a bandit: choose the layer to read and how positions are reduced, define the actions, the reward source and the exploration rule
- Step one decision or one update
- Freeze, switch shadow mode, rebuild after retraining

## Requirements

ONL-1 to ONL-15

## Phase

Model 4

## Status

Not started.

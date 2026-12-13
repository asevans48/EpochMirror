# frontend / features / playground

## Purpose

Where users use a model: predictions for predictive models, chat for language models.

## Shows

- A prediction form that fits the model: input fields for tabular models, file upload, text
- Output that fits the model: a value, class probabilities, a cluster, streamed text
- Chat with history and generation options
- For a chain: the output of every stage
- For a model with an online learning layer: output with and without it
- Side by side: two versions or snapshots on the same input
- Play, for an agent from the gym: the environment's frame, the action being taken and how each action is rated, the running return, and whether actions are greedy or sampled
- While a steering from the [inspector](../inspector/README.md) is active on the run: the mark "Steered" on every output made under it, with the direction and strength (INS-23). The mark is a shared component; the playground does not import the inspector.

## User actions

- Choose the version or snapshot to use
- Switch to stepped mode and pause a reply at any token or layer
- Save a turn to an evaluation set
- Rate or correct an answer, as feedback to an online learning layer
- Start a batch prediction job
- For an agent: play, pause, step one timestep, switch between greedy and sampled, take over and choose the actions, hand back

## Requirements

INF-1 to INF-10, GYM-39

## Phase

1 for predictions, Model 2 for chat, Model 4 for chains and feedback, Gym 2 for play

## Status

Not started.

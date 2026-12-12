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

## User actions

- Choose the version or snapshot to use
- Switch to stepped mode and pause a reply at any token or layer
- Save a turn to an evaluation set
- Rate or correct an answer, as feedback to an online learning layer
- Start a batch prediction job

## Requirements

INF-1 to INF-10

## Phase

1 for predictions, Model 2 for chat, Model 4 for chains and feedback

## Status

Not started.

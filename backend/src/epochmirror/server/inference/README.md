# server / inference

## Purpose

Lets users use their models: routes prediction and chat requests to a runner that has the right model loaded.

## Responsibilities

- Finding or starting a runner with the requested model version, snapshot or chain loaded.
- Routing prediction requests and chat turns to it, and streaming replies back.
- Side-by-side requests against two versions or snapshots.
- Batch prediction over a dataset as a job, with results stored as an artifact.
- Saving a prediction or chat turn to an evaluation set, or sending it as feedback to an online learning layer.
- Stable endpoints per registered model version, for integration and light use.
- Keeping chat history for a conversation.
- Prediction records: input, output and version for predictions made in the product, kept under the project's retention rules.
- Offering a language model built in the product, served at an endpoint, as a connection for the assistant (AST-27).
- Accepting prediction records, and outcomes that arrive later, for a model used elsewhere, through the API or as a dataset.
- Routing the calls of a prompt evaluation to the runner that hosts the model, when [prompts](../prompts/README.md) asks, so that a case can be opened in stepped mode.

## Not responsible for

- Executing the model. See the runner's [serving](../../runner/serving/README.md).
- Production serving at scale. Out of scope.
- The assistant. Chat here is with a user's own model. See [assistant](../assistant/README.md).

## Depends on

registry, orchestrator, sessions, auth

## Requirements

| Id | Phase |
|---|---|
| INF-5 | 2 |
| INF-7, DRF-2 | Platform 2 |
| INF-9 | Model 4 |
| INF-10, AST-27 | Reach |

Basic routing is needed in phase 1 for INF-1.

## Open design points

- How long a runner is kept warm for predictions before its compute is released.
- Whether predictions against a paused training run use that run's runner or a copy.
- Limits on endpoints so that "light use" does not become production serving by accident.
- How much of a prediction record is kept, and how outcomes are matched (design question D21).

## Status

Not started.

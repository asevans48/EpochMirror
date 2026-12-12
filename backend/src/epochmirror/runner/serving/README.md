# runner / serving

## Purpose

Executes predictions and chat on a model loaded in the runner. This is how users use what they have built.

## Responsibilities

- Predictions from any trained model, or any model at a pause point.
- Output that fits the model family:

  | Family | Output |
  |---|---|
  | Regression | A value |
  | Classifier | Class probabilities |
  | Clustering | The assigned cluster and distances |
  | Generative language model | Streamed text, as chat |
  | Chain | The final output and the output of each stage |
  | Model with an online learning layer | Output with the layer, and optionally without |

- Chat: turning a conversation into model input, streaming the reply token by token.
- Generation options: temperature, length limit, system prompt.
- Stepped mode: a prediction or chat reply is an ordinary run under the [kernel](../kernel/README.md), so it can be paused at any token or layer and inspected.
- Batch prediction over a dataset.

## Not responsible for

- Routing requests to this runner, chat history, endpoints. See the server's [inference](../../server/inference/README.md).
- Production serving at scale. Out of scope.

## Depends on

graph, frameworks, kernel, probes

## Requirements

| Id | Phase |
|---|---|
| INF-1, INF-2 | 1 |
| INF-3, INF-4, INF-6 | Model 2 |
| INF-8 | Model 4 |

## Open design points

- How a prediction against a paused training run avoids disturbing its state.
- Which chat formats are supported for pretrained models, and what chat means for a model the user built from scratch with no chat training.

## Status

Not started.

# runner / evaluation

Layer: Core

## Purpose

Says how good a model is, and why it predicts what it predicts. This matters most for traditional models, where it is the main thing a user looks at.

## Responsibilities

- Standard measures by task, on each split:

  | Task | Measures |
  |---|---|
  | Regression | Root mean squared error, mean absolute error, R² |
  | Classification | Accuracy, precision, recall, F1, area under the ROC curve |
  | Clustering | Within-cluster spread, silhouette score |
  | Forecasting | Error per horizon |
  | Language model | Loss and perplexity on held-out text; results on an evaluation set of prompts |

- The data behind diagnostic charts: confusion matrix, ROC and precision-recall curves, calibration, predicted against actual, residuals, spread against number of clusters.
- Feature importance: the model's own measure where it has one, and a measure that works for every family.
- Per-prediction explanation: how much each feature pushed one prediction up or down.
- Classification threshold: measures at any threshold, and the chosen threshold stored with the model version.
- The noise in each measure: how much it moves by chance, estimated by resampling the evaluation set, from fold spread, or from repeated runs. Reported with every value.
- Behaviour change between two versions: on a fixed reference set, the share of predictions that differ, which way, and the cases.
- Measures and drift by segment of the data.
- Measure against the amount of training data.
- All of the above at any pause point or snapshot, without disturbing training state.

## Not responsible for

- Splitting the data. See [data](../data/README.md).
- Deciding when to evaluate. [training](../training/README.md), pipelines and the user ask for it.
- Running the folds of a cross-validation. See the server's [tuner](../../server/tuner/README.md).
- Ranking model versions. See the server's [registry](../../server/registry/README.md).
- Drawing charts. This component returns the numbers; the frontend draws them.
- What each layer of an LLM contributed. See [probes](../probes/README.md).

## Depends on

graph, frameworks, data, kernel, serving

## Requirements

| Id | Phase |
|---|---|
| EVL-2 | 1 |
| EVL-3, EVL-7, EVL-11 | 2 |
| DRF-5 | Platform 2 |
| EVL-5, EVL-6 | Model 1 |
| EVL-9, EVL-10, DRF-9 | Reach |

## Open design points

- Which libraries compute the measures and the explanations, and what explanations cost on large models (design question D18).
- How the caution about explanations (they describe the model, not the world; correlated features share credit) is carried with the numbers.
- How evaluation on a large test set is kept from holding up a paused run.
- How noise is estimated cheaply (design question D20).

Described in [Traditional machine learning models](../../../../../docs/design/traditional-ml.md).

## Status

Not started.

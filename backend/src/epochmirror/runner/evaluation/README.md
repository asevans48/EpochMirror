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
- For an agent in the gym the measures are return, episode length and success rate over evaluation episodes, which [rl](../rl/README.md) runs; this component supplies their noise across episodes and seeds, and the comparison that is marked as not enough to tell on fewer than three seeds.
- Measures and drift by segment of the data.
- Error against the amount of training data, for training and for validation, with what the last doubling gained.
- Training error and validation error at every evaluation, with the gap and the step of lowest validation error.
- The bias and variance reading for a trained model: high bias, high variance, neither or cannot tell, from the two errors, the gap, the noise and the best seen for this data.
- Trivial baselines for each task, for the leaderboard.
- Later: bias and variance estimated separately for squared error, by refitting on resampled training sets.
- All of the above at any pause point or snapshot, without disturbing training state.
- The cases behind an evaluation, for the error browser: each case with its input in short form, prediction, truth and how wrong; filters; ordering worst first (most confident and wrong, largest error, highest loss); a case in full with its explanation and nearest training rows. The cases behind any part of a diagnostic chart.
- Measures by segment, and the search for the segments, defined by one or two columns, where error is furthest above the overall error, with the size, the difference, its noise and the number of segments searched.
- Candidates for wrong labels: predictions made across folds, so that every row is scored by a model that did not see it, and the rows where a confident prediction disagrees with the label. Test set rows are listed separately.
- Two models' errors on the same split: both wrong, only the first, only the second.
- Measures by group, for columns a project names, including columns that are not features: size, share predicted positive, share of real positives found, share of real negatives wrongly flagged, precision and calibration; for regression the average and the average signed error; each with noise, gaps and ratios.
- Checks of a predictive model under small changes to the input: a number moved slightly, a value missing, a category not seen in training, a group column changed alone.
- The calibration step (EVL-26): a two-number curve, a stepped curve or a temperature, fitted on rows the model was not trained on and across folds; stored with the model as fitted preprocessing is and applied wherever it predicts; calibration error before and after.
- A threshold from costs (EVL-27): expected cost against the threshold on the validation set, the lowest marked, compared with flagging nothing and with the current threshold; how far the best threshold moves if the costs are wrong; a threshold from a capacity.
- Dependence curves and what-if for tabular models (EVL-28): the average prediction as one feature varies and the curves for a sample of rows, only where the data has rows; for one row, the prediction and its explanation with changed values.
- The loss at a given set of weights, for [interpretability](../interpretability/README.md)'s landscape.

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
| EVL-3, EVL-7, EVL-11, EVL-12, EVL-16 | 2 |
| DRF-5 | Platform 2 |
| EVL-5, EVL-6, EVL-10, EVL-15 | Model 1 |
| EVL-9, EVL-20 to EVL-24 | Refine 1 |
| EVL-26 to EVL-28 | Refine 5 |
| GOV-7, GOV-8, GOV-14 | Refine 4 |
| GYM-35, GYM-36 (noise and comparison for agents) | Gym 2 |
| EVL-18, DRF-9 | Reach |

## Open design points

- Which libraries compute the measures and the explanations, and what explanations cost on large models (design question D18).
- How the caution about explanations (they describe the model, not the world; correlated features share credit) is carried with the numbers.
- How evaluation on a large test set is kept from holding up a paused run.
- How noise is estimated cheaply (design question D20).

Described in [Traditional machine learning models](../../../../../docs/design/traditional-ml.md), [Imbalance, augmentation and calibration](../../../../../docs/design/imbalance-augmentation-and-calibration.md) and, for dependence curves and what-if, [Interpretability](../../../../../docs/design/interpretability.md).

## Status

Not started.

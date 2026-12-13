# frontend / features / evaluation

## Purpose

Shows how good a model is and why it predicts what it does.

## Shows

- Measures for the task on each split, at any pause point or snapshot, each with its noise
- Diagnostic charts by task: confusion matrix, ROC, precision-recall and calibration for classifiers; predicted against actual and residuals for regression; spread and silhouette for clustering
- A threshold control for classifiers, with measures updating as it moves
- Feature importance, and for one prediction how much each feature pushed it up or down
- The leaderboard for a task and dataset version
- Cross-validation: per-fold and combined measures
- Search studies: trials, their settings and their scores
- Training and validation error on one chart, with the gap and the step of lowest validation error
- The tuning view, opened from any model by "Tune": training and validation error against one parameter, the axis running from simpler to more flexible, each point with its spread, the best value and the simplest value within noise of it marked, and the two sides labelled. Never test error.
- Two parameters as a grid of validation error, with the value in each cell
- The learning curve: error against the amount of training data, and what the last doubling gained
- The reading: high bias, high variance, neither or cannot tell, with its figures and what usually helps
- A trivial baseline on every leaderboard
- For a split: how many times its test set has been used, and by which models
- The error browser: the cases of an evaluation with a summary line that stays in view, filters (right or wrong, true and predicted class, segment, a range of any feature, confidence), ordered worst first; a case opened in full with its explanation and nearest training rows. Rows, thumbnails, text or forecasts, by model.
- From any diagnostic chart, the cases behind the part selected.
- Segments the product proposes, each with its size, error, difference from the overall error and noise, and how many segments were searched.
- Labels that are probably wrong, for review, with test set rows listed separately.
- Two models' errors: both wrong, only one wrong, as three counts that open as cases.
- Saved sets of cases, with how many are right for each later version.
- Calibration before and after a fitted step: the two curves on one chart against the diagonal, calibration error for each, and a line that ranking measures do not change.
- A threshold from costs: the two costs as fields, expected cost against the threshold with the lowest marked, flagging nothing and the current threshold as reference lines, the counts at the chosen threshold, and how far the best threshold moves if the costs are wrong by half.
- Dependence curves for a tabular model: the average prediction as one feature varies, the curves for a sample of rows behind it, and where the data has rows along the axis.
- What-if for one row: its values as editable fields, the prediction and its explanation with the original beside them, and a mark when a changed value is outside what the training data held.

## User actions

- Evaluate now, on a chosen split
- Set and save the threshold
- Compare two versions or snapshots
- Open a fold or a trial in the workspace
- Start a cross-validation or a grid or random search
- Adopt the best trial
- Open the tuning view; choose the parameter; start a sweep to fill in missing values; open the run behind any point
- Evaluate on the test set, by name, with a confirmation
- Ask the assistant what to try next
- Open the cases behind a chart; filter and order them; open one; send it to the playground
- Open or save a proposed segment; make it a health rule
- Mark a label as wrong, right or unsure; make a new dataset version from the corrections
- Save a set of cases; use it as an evaluation set
- Fit a calibration step; choose its kind; keep or remove it
- Enter costs or a capacity; save the threshold with them
- Choose the feature for a dependence curve; open a row in what-if; change values and reset

## Requirements

EVL-2 to EVL-28, TUN-10, DAT-8

## Phase

1 for basic measures, 2 for charts, threshold and leaderboard, Model 1 for explanations, cross-validation and search, Refine 1 for the error browser, Refine 5 for calibration, a threshold from costs, dependence curves and what-if

Described in [Traditional machine learning models](../../../../docs/design/traditional-ml.md) [Bias, variance and tuning](../../../../docs/design/bias-variance-and-tuning.md), [The error browser](../../../../docs/design/error-browser.md), [Imbalance, augmentation and calibration](../../../../docs/design/imbalance-augmentation-and-calibration.md) and [Interpretability](../../../../docs/design/interpretability.md).

## Status

Not started.

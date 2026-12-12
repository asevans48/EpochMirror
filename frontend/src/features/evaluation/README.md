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

## User actions

- Evaluate now, on a chosen split
- Set and save the threshold
- Compare two versions or snapshots
- Open a fold or a trial in the workspace
- Start a cross-validation or a grid or random search
- Adopt the best trial

## Requirements

EVL-2 to EVL-11, TUN-10

## Phase

1 for basic measures, 2 for charts, threshold and leaderboard, Model 1 for explanations, cross-validation and search

Described in [Traditional machine learning models](../../../../docs/design/traditional-ml.md).

## Status

Not started.

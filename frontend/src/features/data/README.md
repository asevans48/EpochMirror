# frontend / features / data

## Purpose

Shows what a dataset looks like and whether it has changed.

## Shows

- Dataset versions
- A profile per column: type, share missing, range, distribution; class balance for the target
- The recorded split: sizes, method, seed
- Drift between two versions, or between training data and recent prediction inputs, column by column
- Preprocessing steps attached to a model, and what each learned from the training data
- Results of data checks

## User actions

- Register a dataset version
- Define a split
- Add preprocessing steps
- Compare two versions
- Set drift and missing-value limits

## Requirements

EVL-1, DAT-1 to DAT-4

## Phase

1 for splits, Model 1 for preprocessing, Platform 2 for profiles, drift and data checks

Described in [Traditional machine learning models](../../../../docs/design/traditional-ml.md).

## Status

Not started.

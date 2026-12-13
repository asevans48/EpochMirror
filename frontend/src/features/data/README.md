# frontend / features / data

## Purpose

Shows what a dataset looks like and whether it has changed.

## Shows

- Dataset versions
- A profile per column: type, share missing, range, distribution; class balance for the target
- Splits, each with a name and a version: sizes, method, seed, the balance of the target in each set, the results of its checks, the models that use it, and how often its test set has been used
- The split creator: proportions, method (random, stratified, grouped, time-ordered), folds, a suggested method with its reason, and a preview before saving
- Drift between two versions, or between training data and recent prediction inputs, column by column
- Preprocessing steps attached to a model, and what each learned from the training data
- Results of data checks
- When a class is rare: a statement of how rare, the measures that fit put first, and the remedies (class weights, fewer of the common class, more of the rare class) compared on the same split with doing nothing. A line that remedies touch training rows only, and that probabilities need calibrating afterwards.
- The augmentation preview: real training examples beside their varied copies, one row per variation, each with its strength and an on and off switch; the seed; a line that validation and test data are never varied.
- Leaking features: each flagged feature with its evidence (how well it predicts the target alone, or when it is recorded), and dismiss with a reason.

## User actions

- Register a dataset version
- Create a split or folds; read its checks; accept or change the suggested method
- Add preprocessing steps
- Compare two versions
- Set drift and missing-value limits
- Choose a remedy for a rare class, or none
- Turn variations on and off, set their strengths, draw new examples for the preview
- Dismiss a flagged feature with a reason, or drop it from the model's inputs

## Requirements

EVL-1, DAT-1 to DAT-14

## Phase

1 for the plain split, 2 for the split creator and its checks, Model 1 for folds and preprocessing, Platform 2 for profiles, drift and data checks, Refine 5 for rare-class remedies, augmentation and leaking features

Described in [Traditional machine learning models](../../../../docs/design/traditional-ml.md) [Bias, variance and tuning](../../../../docs/design/bias-variance-and-tuning.md) and [Imbalance, augmentation and calibration](../../../../docs/design/imbalance-augmentation-and-calibration.md).

## Status

Not started.

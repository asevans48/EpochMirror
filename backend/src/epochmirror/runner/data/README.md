# runner / data

Layer: Foundation

## Purpose

Everything about the data a run reads: where it is, how it is split, what it looks like, whether it has changed, and the preprocessing that must travel with the model.

It is in the runner because training data never passes through the server (CMP-12).

## Responsibilities

- Reading datasets directly from storage the runner can reach: tabular files, tensors, text.
- Splits: dividing data into training, validation and test sets, and recording the method, proportions, seed, and whether the split was stratified or time-ordered, so that it can be reproduced and reused across models.
- Making a split by a chosen method: random; stratified by the target or a column; grouped, so that rows sharing a value stay in one set; time-ordered, so that the latest rows are held out. Folds by the same methods, with a test set held out first.
- Suggesting a method from the profile: stratified for an unbalanced target, grouped where a column looks like a repeating identifier, time-ordered where there is a date and the task is about the future.
- Checking a split: the same row in two sets, a group in two sets, training rows later than validation rows, a set too small to measure with, a class missing from a set, target balance differing between sets.
- Giving a study or a sweep the training and validation rows only. The test rows are handed out only for an evaluation asked for by name.
- Dataset profile: per column, its type, share missing, range and distribution; for the target, the balance of classes. Only the profile is sent to the server, not the rows.
- Drift: a score per column between two dataset versions, or between training data and recent prediction inputs. The same score for a model's outputs. For language models, drift in prompts measured on their representation at a chosen layer.
- Reading prediction records as data, including those sent in for a model used elsewhere.
- Fitted preprocessing: scaling, encoding categories, filling missing values. Fitted on the training split only, stored with the model, applied identically at prediction.
- Data checks for pipeline gates: expected columns and types, missing values within limits, drift within limits.
- Remedies for a rare class (DAT-11): class weights, sampling fewer of the common class, making more of the rare class. Applied to training rows only, and inside each fold's training part. Validation and test sets are never touched.
- Augmentation (DAT-12) for images, sequences and text, each variation with a strength; applied to training data only; drawn from a seeded source that [training](../training/README.md) holds with the run's state, so a rewound run sees the same batch. The preview: real examples beside their varied copies. The batch as the model saw it, at a pause.
- The check for leaking features (DAT-13): a feature that alone predicts the target almost perfectly, a feature recorded after the outcome where there are dates, a feature that is the target under another name. Reported with its evidence; health rule D-15.
- Later (DAT-14): mixing two examples into one, augmentation settings found by search, rewording text by a model.

## Not responsible for

- Registering datasets and their versions. See the server's [registry](../../server/registry/README.md).
- Deciding when drift is checked or what happens when it is high. See the server's [monitoring](../../server/monitoring/README.md) and [pipelines](../../server/pipelines/README.md).
- Tokenisation for text. See [builders](../builders/README.md) for training a tokeniser and [training](../training/README.md) for using one.
- Labelling, cleaning tools and feature stores. Out of scope.

## Depends on

frameworks

## Requirements

| Id | Phase |
|---|---|
| EVL-1 | 1 |
| DAT-5, DAT-7, DAT-8 | 2 |
| DAT-1, DAT-2 | Platform 2 |
| DAT-3, DAT-6 | Model 1 |
| DAT-11 to DAT-13 | Refine 5 |
| DRF-8, DAT-10, DAT-14 | Reach |

The checks used by DAT-4 are computed here; the gate itself belongs to the server's pipelines component.

## Open design points

- How drift is scored and what the default limits are.
- Which column is taken to be a group or a date when the profile is unsure.
- How a split's membership is recorded for data too large to list row by row.
- How preprocessing steps are defined: a fixed set of built-in steps, or any transformer from the underlying library.
- How a profile is computed for data too large to read in full.
- How preprocessing becomes a stage of a chain once chains exist.

Described in [Traditional machine learning models](../../../../../docs/design/traditional-ml.md) and [Imbalance, augmentation and calibration](../../../../../docs/design/imbalance-augmentation-and-calibration.md). Which variations come first, and how augmentation on a GPU is replayed exactly, is design question D61.

## Status

Not started.

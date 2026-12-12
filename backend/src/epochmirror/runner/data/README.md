# runner / data

Layer: Foundation

## Purpose

Everything about the data a run reads: where it is, how it is split, what it looks like, whether it has changed, and the preprocessing that must travel with the model.

It is in the runner because training data never passes through the server (CMP-12).

## Responsibilities

- Reading datasets directly from storage the runner can reach: tabular files, tensors, text.
- Splits: dividing data into training, validation and test sets, and recording the method, proportions, seed, and whether the split was stratified or time-ordered, so that it can be reproduced and reused across models.
- Folds for cross-validation.
- Dataset profile: per column, its type, share missing, range and distribution; for the target, the balance of classes. Only the profile is sent to the server, not the rows.
- Drift: a score per column between two dataset versions, or between training data and recent prediction inputs. The same score for a model's outputs. For language models, drift in prompts measured on their representation at a chosen layer.
- Reading prediction records as data, including those sent in for a model used elsewhere.
- Fitted preprocessing: scaling, encoding categories, filling missing values. Fitted on the training split only, stored with the model, applied identically at prediction.
- Data checks for pipeline gates: expected columns and types, missing values within limits, drift within limits.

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
| DAT-1, DAT-2 | Platform 2 |
| DAT-3 | Model 1 |
| DRF-8 | Reach |

The checks used by DAT-4 are computed here; the gate itself belongs to the server's pipelines component.

## Open design points

- How drift is scored and what the default limits are.
- How preprocessing steps are defined: a fixed set of built-in steps, or any transformer from the underlying library.
- How a profile is computed for data too large to read in full.
- How preprocessing becomes a stage of a chain once chains exist.

Described in [Traditional machine learning models](../../../../../docs/design/traditional-ml.md).

## Status

Not started.

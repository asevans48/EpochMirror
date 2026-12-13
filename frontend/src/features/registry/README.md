# frontend / features / registry

## Purpose

Shows what exists and where it came from.

## Shows

- Projects
- Models and their versions, with stage labels
- Chains
- Datasets and their versions
- Provenance of a version: code, spec, data, image, compute target, parent, surgeries, trials
- The audit log
- On a model version: a button "Compress", and tabs for its card, its results by group and its safety checks, which the [compression](../compression/README.md) and [governance](../governance/README.md) features supply

## User actions

- Register a dataset
- Promote a version by hand
- Export a model
- Open the run that produced a version

## Requirements

REG-1 to REG-8, PIP-7

## Phase

1 for models and runs, Platform 2 for datasets and provenance, Platform 3 for the audit log

## Status

Not started.

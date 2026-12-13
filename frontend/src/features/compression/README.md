# frontend / features / compression

## Purpose

Where a user makes a model smaller and sees what it cost. Opened from a model version in the registry with the button "Compress". It has no entry of its own in the navigation rail.

## Shows

- The method: quantise, prune or distil
- For quantisation: the precision, the scope by address, the calibration data
- For pruning: single weights or whole parts, the share, in one go or gradually
- For distillation: the teacher, the student, the mix, the temperature; and the run, with the student beside the teacher and beside the same student trained on labels alone
- Sensitivity by layer: one bar per layer or block for the quality lost when it alone is compressed, the cost of measuring, and the plan proposed from it, which the user can edit
- The before and after: the key measure with noise, predictions changed, size on disk, memory in use, speed, and the compute target the speed was measured on
- The variants of one model: a table, and two charts, quality against size and quality against speed, each with one vertical scale, with the variants that no other beats marked
- A link to compare a variant with its parent layer by layer

## User actions

- Choose a method and its settings
- Measure sensitivity; accept or edit the proposed plan
- Apply; undo by rewinding
- Start a distillation run, and the comparison run on labels alone
- Open a variant in the workspace; compare it with its parent
- Register a variant as a model version

## How it fits with other features

Removing whole parts is shown and applied through [surgery](../surgery/README.md). The lockstep comparison with the parent is in [compare](../compare/README.md). A distillation run is an ordinary run in the [workspace](../workspace/README.md).

## Requirements

CPR-1 to CPR-10

## Phase

Refine 3; CPR-8 in Refine 4; CPR-9 and CPR-10 in Reach

Described in [Compression](../../../../docs/design/compression.md).

## Status

Not started.

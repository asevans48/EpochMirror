# frontend / features / inspector

## Purpose

Shows the values at the selected address.

## Shows

- Tabs for weights, activations and gradients
- Summary statistics, histogram, heatmap
- Optimiser state, schedule and the current batch
- For transformers: attention per head, residual stream, top predicted tokens
- For transformers: the decoded prediction at every block, the contribution of each block to the chosen token, and a with-and-without toggle for the selected layer
- For classic models: the tree or split built in this iteration, cluster centres
- Watches as small charts over steps

## User actions

- Add a watch
- Fetch the full tensor
- Compare with another snapshot
- Overwrite a value (intervention)

## Requirements

INS-1 to INS-11

## Phase

1, extended in phase 2, Model 1, Model 2 and Model 4

## Status

Not started.

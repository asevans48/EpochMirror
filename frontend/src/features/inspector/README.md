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
- For penalised linear models: coefficients against regularisation strength, and how many are not zero
- For forests and boosted trees: error as each tree or round is added
- For a convolutional layer: the feature map of every filter for the chosen input, the filters, the shapes, and the patch of the input a position can see
- For an image: the regions that moved the prediction, with the method named and a caution
- For a recurrent layer: the network unrolled, the state as units against timesteps, cell state and gates
- Gradient size going backwards, through layers and through time
- A layer in two dimensions, coloured by label, marked as a projection
- Watches as small charts over steps
- For a diffusion model: the strip of the sample at each denoising step, the noise predicted at the current step, what the sample is heading for, the noise schedule with the current step marked, and how much each step changed
- A concept probe: held-out accuracy by layer with its noise, the control on shuffled labels on the same chart, the layer from which the concept can be read, and the line that readable does not mean used.
- Steering: the direction and where it came from, the layer, the strength, outputs with and without it side by side, and dose and response (the share of outputs showing the concept and the share still coherent, against strength, both shares on one scale). The mark "Steered" wherever an output was made under it.
- Activation patching: the two inputs and their outputs, the number of forward passes and the estimate first, then a grid of layers by positions showing the share of the output difference restored, with the value in each cell.
- The loss landscape: the loss along the line between two snapshots for training and validation data; a slice around the current weights as a grid of loss with values; the line that a slice is two directions among many.

## User actions

- Add a watch
- Fetch the full tensor
- Compare with another snapshot
- Overwrite a value (intervention)
- Choose the input the views are drawn for
- Pick a filter, a unit or a timestep to follow
- Label inputs for a concept, or choose a labelled set; choose layers; run a probe
- Take a direction from a probe or from two sets of inputs; steer at a strength; stop steering
- Choose two inputs to patch between; open any cell's run in the workspace
- Draw the loss between two snapshots; draw a slice again with new directions

## Requirements

INS-1 to INS-17, INS-19 to INS-26

## Phase

1, extended in phase 2, Model 1, Model 2 and Model 4; Refine 6 for concept probes, steering, patching and the loss landscape

The experiments are described in [Interpretability](../../../../docs/design/interpretability.md).

## Status

Not started.

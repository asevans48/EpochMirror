# runner / probes

## Purpose

Reads the internal state of a run: weights, activations, gradients, loss and more, at any address.

## Responsibilities

- Reading a value at an address while a run is paused.
- Summaries: shape, type, norm, mean, standard deviation, histogram, NaN and infinity counts. Summaries are what travel to the server by default; full tensors are sent only on request.
- The per-step summary named by each detail profile, for example one line per layer or per block.
- Watches: recording chosen values at every step without pausing.
- Inspecting optimiser state, schedule and the current batch.
- Comparing two states of one model, address by address.
- Internal drift: against a reference snapshot, per layer, how far the weights have moved and how far the activations on a fixed reference set have moved.
- Transformer views: attention patterns, residual stream, top predicted tokens.
- Decoded prediction: what the model would output if it stopped at a chosen layer, with a reliability note.
- Contribution: how much a block, part of a block or head changed the residual stream, what it pushed towards or away from, and its effect on the chosen output.
- Bypass: the output with and without a chosen layer.
- Health signals, recorded as watches and reported to the server: smoothed loss, update size and gradient size per trainable layer, share of inactive units, and for added layers the gradient reaching them and their contribution over time. These feed the health rules.
- Classic model views: trees, splits, cluster centres. For penalised linear models, the coefficients at each regularisation strength. For forests and boosted trees, error as each tree or round is added, and for a forest the error on the rows each tree did not see.
- Convolutional views, for a chosen input: the feature map of every filter in a layer; the filters; the shapes in and out with kernel, stride and padding; the patch of the input a position can see.
- What mattered in an image: the regions that moved the prediction, by a gradient method and by covering parts of the image. The second needs many forward passes and runs as a short job.
- Recurrent views: the state at every timestep as units against time; cell state and gate openings for LSTM and GRU; the decoded output at any timestep.
- Gradient going backwards: its size at each layer from output to input, and for a recurrent layer at each timestep from last to first, with any truncation.
- The overview's health strip: per layer, activation size, share of units inactive or stuck at a limit, gradient size, update size.
- A layer in two dimensions: a projection of that layer's activations for a sample of inputs, with their labels.
- Interventions: overwriting a value in a paused run, recorded on the timeline.
- For a diffusion model: the sample at each denoising step, the noise predicted at that step, what the sample would be if the remaining noise were removed at once, the noise level from the schedule, and the size of the change at each step.
- Writing an activation during a forward pass at the request of [interpretability](../interpretability/README.md): adding a direction (steering) or placing a stored activation (patching). The narrow mechanism is built for Refine 6; overwriting any value by hand (INS-8) reuses it in Model 4. Each write is recorded as an intervention.

## Not responsible for

- Pausing the run. See [kernel](../kernel/README.md).
- Comparing two different models. See [bridge](../bridge/README.md).
- Rendering. Probes return data; the frontend displays it.

## Depends on

graph, frameworks, kernel, storage, timeline

## Requirements

| Id | Phase |
|---|---|
| INS-1, INS-2 | 1 |
| INS-3, INS-4, INS-5 | 2 |
| INS-7, INS-12 to INS-19 | Model 1 |
| INS-6, INS-9, INS-10, INS-11, INS-21 | Model 2 |
| INS-8, DRF-6 | Model 4 |
| INS-20 | Reach |

## Open design points

- How watches stay cheap enough to meet the overhead target (NFR-5).
- How much is summarised on the runner and how much is sent, given the responsiveness target for remote runs (NFR-6).
- Which summaries are computed by default.
- Whether to offer a more faithful decoding that trains a small translator per layer.
- Which token positions are decoded by default.
- The two methods for what mattered in an image, and the cost of the slower one (design question D47).
- Which projection draws a layer in two dimensions, and how blocks are recognised in an imported model.
- Whether the health strip is computed at every iteration or only at pauses and evaluations.

The LLM views are described in [Seeing inside an LLM, layer by layer](../../../../../docs/design/llm-layer-view.md).

## Status

Not started.

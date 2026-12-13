# runner / compression

## Purpose

Makes a trained model smaller and faster, and measures what that cost. Three methods: quantisation, pruning and distillation.

## Responsibilities

- Quantisation after training: to 16-bit floating point, 8-bit integer, or 4-bit for language model weights; for the whole model or for chosen addresses; with calibration data where the method needs it. Never the test set.
- Pruning of single weights by size, to a chosen share.
- Planning the removal of whole units, channels, attention heads or layers, and handing it to [surgery](../surgery/README.md), which checks shapes, takes the snapshot and applies it.
- Gradual pruning: a run in which a little is removed, the model trains, and a little more is removed, each step on the timeline.
- Setting up distillation: the fixed teacher, the student, the mix of teacher outputs and true labels, the temperature. The run itself belongs to [training](../training/README.md).
- Sensitivity by layer: compressing one layer or block at a time and recording the quality lost. Giving the cost of the measurement first; sampling layers on a large model.
- Proposing a plan from the sensitivities within a margin the user sets, and verifying it by applying it.
- The before and after, on the same evaluation set and a named compute target: the key measure with noise (from [evaluation](../evaluation/README.md)), the share of predictions changed, size on disk, memory in use, time per prediction or tokens per second.
- Keeping a compressed model's addresses the same as its parent's wherever the structure is unchanged, so the two can be compared in lockstep by [bridge](../bridge/README.md).
- Recording the method and plan for the version's provenance.
- Later: training with quantisation simulated; a search for the largest compression within a margin.

## Not responsible for

- Applying structural changes. See [surgery](../surgery/README.md).
- The distillation run's iterations. See [training](../training/README.md).
- Showing the variants of one model side by side. The server's [registry](../../server/registry/README.md) holds them.
- Gates on a compressed version. See the server's [pipelines](../../server/pipelines/README.md).
- Rerunning safety checks on a compressed language model. See the server's [governance](../../server/governance/README.md).

## Depends on

graph, frameworks, surgery, training, evaluation, timeline

## Requirements

| Id | Phase |
|---|---|
| CPR-1 to CPR-6 | Refine 3 |
| CPR-9, CPR-10 | Reach |

CPR-2 is shared with surgery, and CPR-3 with training. Described in [Compression](../../../../../docs/design/compression.md).

## Open design points

- Which methods are built in first, and where speed is measured (design question D52).
- How a quantised layer is represented in the model graph.
- Whether a compressed model can be trained further.

## Status

Not started.

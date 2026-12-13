# runner / interpretability

## Purpose

Runs experiments that ask what a model has learned and where: concept probes, steering, activation patching and the loss landscape. None of them changes the model's weights.

## Responsibilities

- Concept probes (INS-22): from inputs labelled for a concept, collecting activations at each chosen layer, training a small linear classifier on them, and reporting held-out accuracy by layer with its noise. The same probe trained on shuffled labels is always run as the control. The model is not changed.
- Directions: from a concept probe, or from the difference between average activations on two sets of inputs. A direction is stored with the layer it belongs to and the examples it came from.
- Steering (INS-23): adding a direction at a chosen layer with a chosen strength while the model predicts or chats. Recorded as an intervention on the timeline; every output made under it is marked. Dose and response: the share of outputs showing the concept, and the share still coherent, at each strength.
- Activation patching (INS-24): for two inputs that give different outputs, placing the activation from one run into the other at each layer and position, and recording the share of the output difference restored. The number of forward passes and an estimate are given first; layers and positions are sampled above a limit.
- The loss landscape (INS-25): the loss along the straight line between two snapshots, and on a two-dimensional slice around the current weights along two random directions scaled layer by layer, for training and for validation data. Run as a job, with its estimate first.
- Recording each experiment with its inputs, seed, layer and settings, so that it can be repeated and opened later.
- Later (INS-26): dictionaries of features learned from a layer's activations, and a feature's strongest examples.

## Not responsible for

- Reading and writing activations. See [probes](../probes/README.md), which does both on this component's behalf.
- Fitting the probe's classifier as a training run with its own timeline. A probe is small and is fitted directly; it is not a run.
- The loss at a point, and dependence curves and what-if for tabular models. See [evaluation](../evaluation/README.md).
- Overwriting any value by hand (INS-8). See [probes](../probes/README.md).
- Making a steering permanent. That is a recorded edit by [surgery](../surgery/README.md).
- Explanations of single predictions and feature importance (EVL-5, EVL-6). See [evaluation](../evaluation/README.md).
- Judging whether an output is coherent or shows a concept. A grader from the server's [prompts](../../server/prompts/README.md) component does that, or a person.

## Depends on

graph, frameworks, probes, kernel, timeline, evaluation, serving, storage

## Requirements

| Id | Phase |
|---|---|
| INS-22 to INS-25 | Refine 6 |
| INS-26 | Reach |

Described in [Interpretability](../../../../../docs/design/interpretability.md).

## Open design points

- Which controls a concept probe uses, and how a steering made permanent is recorded (design question D63).
- How large a patching grid or a landscape slice may be before it must be sampled (design question D64).
- Whether activations collected for one probe are kept for the next, and for how long.

## Status

Not started.

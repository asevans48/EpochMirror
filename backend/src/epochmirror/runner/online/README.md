# runner / online

## Purpose

Online learning layers: a small trainable layer attached to a trained model, which keeps learning from feedback while the model is in use. The model underneath stays fixed.

The idea is to fine-tune a neural network's output continuously, without retraining the network. It extends to things like neural linear bandits on the layers of an LLM.

## Kinds

Every kind meets one contract: say where it reads from and whether it writes back, produce an output or a decision, accept feedback and update, expose state a person can read, and capture and restore state exactly.

| Kind | Learns by | Produces | Step units |
|---|---|---|---|
| Gradient correction | Small gradient steps on feedback | An adjusted version of the model's output | Update |
| Neural linear bandit | Exact Bayesian updates on rewards | A choice among actions | Decision, update |
| Others | Through the plugin interface | | |

## Responsibilities

- Attaching an online learning layer to a model's output, or later to any address.
- A long-lived run that answers predictions and applies updates as feedback arrives.
- One update per example or small batch. Each update is a boundary: the stream can be paused, one update applied, and the change inspected.
- The layer's own timeline: snapshots by policy, rollback to any earlier point, without touching the model underneath.
- Comparing the output with and without the layer on the same input.
- Accepting feedback from the API, from a file or stream, and from the frontend's prediction and chat screens.
- Guard rails: a limit on the size of each update, and suspending learning with an alert when a quality measure drops.

For bandit layers, also:

- The tap: reading features from any layer, and reducing token positions to one vector. An optional projection to a smaller width.
- Beliefs per action, the exploration rule (Thompson sampling, upper confidence bound, none), and the draw.
- Matching late, out-of-order and missing rewards to decisions; expiring decisions that never get one.
- The decision log.
- What is shown at a decision and at an update: expected reward, uncertainty, drawn value, choice, exploration mark, and the change a reward caused.
- Snapshotting beliefs, counts, the random source and the decision log, so replay reproduces the choices.
- Rebuilding beliefs after the layers beneath the tap are retrained, and refusing to use stale beliefs.
- Shadow mode, a default action, an exploration limit, freeze and forgetting.
- Acting as a gate or router inside a model or chain.

## Not responsible for

- The structural attachment itself. It asks [surgery](../surgery/README.md).
- Routing feedback to this runner. See the server's [inference](../../server/inference/README.md).
- Answering the prediction. See [serving](../serving/README.md).

## Depends on

graph, frameworks, kernel, probes, timeline, surgery, training, serving

## Requirements

| Id | Phase |
|---|---|
| ONL-1 to ONL-15 | Model 4 |

ONL-6, ONL-7, ONL-14 and ONL-15 are priority P2 and may follow the rest.

## Open design points

- The intended behaviour of the online learning layer (assumption A6).
- Where the long-lived run lives and how feedback reaches it (design question D13).
- What the actions, reward and main placement of a bandit are (assumption A12).
- How a bandit's beliefs are kept affordable at LLM widths (design question D17).
- Whether the decision log keeps features or only inputs.
- How the retraining of layers beneath the tap is triggered.
- Which forms a gradient correction can take: a linear correction, a small network, an adapter.
- How feedback that arrives late, out of order or without a matching prediction is handled.
- How the quality measure for guard rails is defined when correct answers are scarce.

Bandit layers are described in [Neural linear bandits on LLM layers](../../../../../docs/design/neural-linear-bandits.md).

## Status

Not started.

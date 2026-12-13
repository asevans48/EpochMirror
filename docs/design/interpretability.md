# Interpretability: concept probes, steering, patching, the loss landscape and what-if

Status: Draft for review
Last updated: 2026-12-12

The product can already show what is inside a model: activations, attention, what each block contributes. This note adds tools that ask questions of it. Is a given idea readable from this layer? What happens to the output if that idea is pushed up or down? Which part of the network carries the fact that made the answer? Is the model sitting in a narrow valley or a wide one? And for a tabular model: how does the prediction move as one feature changes? It describes behaviour, not implementation.

Every one of these is an experiment on a model, not a measurement of it, and the results are easy to over-read. Each section says what the result does not show.

## Short answer

- **A concept probe** tests, layer by layer, whether a concept can be read from a model's activations, against a control.
- **Steering** adds a direction to the activations at a layer and shows how the output changes with its strength.
- **Activation patching** copies activations from one run into another, position by position, to find which carry what made the outputs differ.
- **The loss landscape** shows loss along a line between two snapshots, and on a slice around the current weights.
- **What-if and dependence curves** show how a tabular model's prediction moves as a feature changes.
- **None of them changes the model.** Each runs on a branch or as a recorded intervention.

## A word on names

The runner component called `probes` reads values out of a running model. A **concept probe** is something else: a small classifier trained on those values. This note always says "concept probe" for the second.

## Concept probes

### The question

"By which layer does this network know that a ticket is angry?"

### How it works

1. The user gives a set of inputs labelled for the concept: a dataset column, or two folders of examples.
2. The product runs the model on them and records the activations at each chosen layer. The model is not trained.
3. At each layer it trains a small linear classifier to predict the label from the activations, and scores it on held-out inputs.
4. It does the same with the labels shuffled, as a control.

### What is shown

One chart: layers across, held-out accuracy up, one line for the concept and one for the control, each with its noise. Where the concept's line rises clear of the control, the concept is readable from that layer on.

### What it does not show

**Readable is not the same as used.** A probe finds that the information is present in a layer. It does not show that the model relies on it. Steering and patching, below, test that. The product puts this sentence on the chart.

A probe with enough capacity can find almost anything. That is why the probe is linear and why the control is always drawn.

## Steering

### The question

"If I push this model along the 'formal' direction, does it write more formally?"

### How it works

A direction in a layer's activations comes from one of two places: a concept probe, or the difference between the average activation on two sets of inputs, such as formal replies and casual ones. During prediction or chat, the product adds that direction, multiplied by a strength, to the activations at the layer.

### What is shown

- The output with and without steering, side by side, on the same input and seed.
- **A dose and response chart**: strength across; up, the share of outputs that show the concept, by a grader. On the same chart, the share of outputs that are still coherent, because pushing hard enough breaks any model.
- The layer, the direction's source and the strength, on every output produced under it.

### How it behaves

- Steering is a **recorded intervention**. It is on the timeline, and no output made under it can be mistaken for the model's own.
- A steering can be saved, named and applied in the playground.
- Making it permanent is a surgery: a fixed offset added at that layer, checked and undoable like any other. A steered model registered as a version records that in its lineage and on its model card.

### What it does not show

That steering along a direction changes the output shows the direction matters. It does not show that the direction means what its name says. A "formal" direction may also carry length, or politeness, or topic.

## Activation patching

### The question

"Which part of the network carries the fact that the Eiffel Tower is in Paris?"

### How it works

1. Two inputs that differ in one thing and give different outputs: a clean one and a changed one.
2. The model runs on both and all activations are kept.
3. For each layer and each position in turn, the product runs the changed input again, replacing that one activation with the clean run's, and measures how much of the difference in output comes back.

### What is shown

A grid: positions across, layers down, each cell shaded by the share of the difference restored, with the number in the cell. Typically the subject's last token matters in the early and middle layers, and the final token in the late ones: the fact is looked up in one place and carried to another.

Any cell opens that patched run in the workspace, to be stepped like any other.

### What it does not show

Patching one place at a time misses effects that need two places together. And a result holds for the pair of inputs tried; the grid can be averaged over many pairs, and says how many.

### Cost

One forward pass per cell. The product gives the count and the estimate first, and can patch whole layers before single positions to narrow the search.

## The loss landscape

### The question

"Did these two runs find the same solution? Is this one in a sharp place?"

### Two views

| View | What it shows |
|---|---|
| **Between two snapshots** | Loss at points along the straight line from one set of weights to another: two branches, before and after a surgery, or two runs. A hump between them means two separate solutions; a flat path means one. |
| **Around the current weights** | Loss on a two-dimensional slice through the weights along two random directions, scaled layer by layer so that the picture can be compared between models. A wide basin and a narrow one look different. |

Both are drawn for training loss and validation loss. The slice is a grid of cells in one colour with the value in each.

### What it does not show

A slice is two directions out of millions. It can show that a place is sharp along those two; it cannot show that a place is flat in all. Different random directions give a somewhat different picture, and the product offers to draw again.

### Cost

One evaluation per point. It runs as a job on a sample of the evaluation set, with the estimate first.

## What-if and dependence curves, for tabular models

The explanation for one prediction (EVL-6) says how much each feature pushed it. Two further views show how the prediction would move.

| View | What it shows |
|---|---|
| **Dependence curve** | One feature across, the model's prediction up: the average over the data as a thick line, and thin lines for a sample of individual rows. Where the thin lines disagree with each other, the feature's effect depends on other features. |
| **What-if** | For one row, the user changes values and sees the prediction and its explanation change at once. The original stays beside it. |

Cautions the product states: a dependence curve varies one feature and holds the rest, which can describe rows that could not exist when features are tied together, such as age and tenure. It is drawn only over the range where the data has rows, and the rows are shown as marks along the axis. And it shows what the model does, not what would happen to a customer.

## Later

- **Dictionaries of features** learned from a layer's activations, to find directions without naming a concept first (INS-26).

## Where this is computed

A runner component, `interpretability`, runs these experiments. It uses `probes` to read and write activations, `training` to fit a concept probe, and `evaluation` for the loss at each point and the dependence curves. Writing an activation during a forward pass is the same mechanism as overwriting a value by hand (INS-8); these tools use it in two fixed ways.

## Limits to be honest about in the product

- **These are experiments, and results can mislead.** Every view carries its one-line caution.
- **A concept is whatever the labelled examples make it.** Two hundred examples of "formal" define formal for that probe.
- **Cost grows with the model.** Patching and the landscape are priced before they run.
- **Nothing here is evidence that a model is safe or correct.** It is a way to look.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| INS-22 | A concept probe by layer, with a control | P1 |
| INS-23 | Steering along a direction, as a recorded intervention, with dose and response | P1 |
| INS-24 | Activation patching between two inputs, as a grid of layers by positions | P1 |
| INS-25 | The loss between two snapshots, and on a slice around the current weights | P1 |
| INS-26 | Dictionaries of features learned from activations | P2 |
| EVL-28 | Dependence curves and what-if for tabular models | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Which controls a concept probe uses, and how a steering made permanent is recorded. Design question D63.
- How large a patching grid or a landscape slice may be before it must be sampled. Design question D64.
- How directions are scaled so that steering strengths mean the same across layers.
- Whether patching is offered for networks that are not transformers.

## Related

- [Seeing inside an LLM, layer by layer](llm-layer-view.md): decoded prediction, contribution and bypass, which these build on
- [Neural network views](neural-network-views.md): a layer drawn in two dimensions, the picture a concept probe puts a number on
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): the graders that score a steering's effect
- [Governance](governance.md): a steered model on its card; none of this is a safety check
- [Stitch prompts](stitch-prompts.md), prompts 103 to 107; on their own in [Stitch prompts to add: insight and performance](../stitch/insight-and-performance.md)
- Runner component: [interpretability](../../backend/src/epochmirror/runner/interpretability/README.md). Frontend features: [inspector](../../frontend/src/features/inspector/README.md), [evaluation](../../frontend/src/features/evaluation/README.md)

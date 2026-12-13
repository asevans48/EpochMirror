# Compression: quantisation, pruning and distillation

Status: Draft for review
Last updated: 2026-12-12

A trained model is often too large or too slow for where it has to run. Three methods make it smaller: store its numbers less precisely, remove parts of it, or train a smaller model to imitate it. Each trades quality for size and speed, and the trade is different for every model. This note plans the three methods and, more to the point, the view of what each one cost. It describes behaviour, not implementation.

## Short answer

- **Quantisation** stores weights in fewer bits. **Pruning** removes weights or whole parts. **Distillation** trains a small student from a large teacher.
- **Each produces a new model version** with the original as its parent. Nothing is changed in place.
- **Every compression comes with a before and after**, on the same evaluation set and the same hardware: quality with its noise, size, memory, speed, and how many predictions changed.
- **Sensitivity by layer is measured first.** Some layers can be compressed for nothing and a few cost most of the loss. The product finds which.
- **A compressed model can be stepped and inspected** like any other, and compared with its parent layer by layer.
- **Variants are shown together**, quality against size and against speed, so the choice can be seen.

## Quantisation

Weights are usually stored as 32-bit numbers. Stored in 16 or 8 bits, or 4 for a language model's weights, the model is a half, a quarter or an eighth of the size, and often faster.

| Choice | Options |
|---|---|
| Precision | 16-bit floating point; 8-bit integer; 4-bit, for language model weights |
| Scope | The whole model, or chosen addresses. Any layer can be kept at higher precision. |
| Calibration data | Where the method needs sample inputs to set its ranges: a set the user names, never the test set |

A worked example: a classifier of 124.6 million parameters.

| Variant | Size | Accuracy | Predictions changed | Time per prediction |
|---|---|---|---|---|
| Original, 32-bit | 498.4 MB | 0.912 ± 0.009 | — | 41 ms |
| 16-bit throughout | 249.2 MB | 0.912 | 1 in 1,000 | 39 ms |
| 8-bit throughout | 124.6 MB | 0.871 | 87 in 1,000 | 17 ms |
| 8-bit, with the embeddings, block 1 and the head at 16-bit | 171.3 MB | 0.907 | 14 in 1,000 | 19 ms |

The third row lost four points, well beyond noise. The fourth kept three sensitive parts at higher precision, gave back 47 MB, and is within noise of the original. Finding that fourth row is what the sensitivity view is for.

## Sensitivity by layer

Before compressing, the product can measure what each part costs: it compresses one layer or block at a time, leaves the rest alone, and records the quality lost. The result is a chart with one bar per layer.

From it the product proposes a plan: which layers to compress and which to keep, to stay within a margin the user sets. The user edits the plan.

Two cautions. Layers are measured one at a time, and losses do not simply add, so the plan is checked by applying it. And the measurement costs one evaluation per layer; the product gives the estimate first and can sample layers on a large model.

## Pruning

| Kind | Removes | Effect |
|---|---|---|
| **Unstructured** | Individual weights, usually the smallest | The model is sparser. It is smaller when stored, and faster only on hardware and software that take advantage of the gaps. The product measures and says. |
| **Structured** | Whole units, channels, attention heads or layers | The model is genuinely smaller and faster everywhere. Costs more quality for the same share removed. |

Pruning can be done in one go, or gradually: remove a little, train, remove a little more. Gradual pruning is a run with surgery at intervals, and each step is on the timeline.

Structured pruning is a kind of [surgery](../scope/01-scope.md): it changes the model's structure, is checked for shapes first, takes a snapshot, and can be undone. An attention head or a unit that never activates, already visible in the inspection views, is the natural first candidate.

## Distillation

A smaller student model is trained to match a larger teacher's outputs, not only the true labels. The teacher's outputs carry more than the labels do: that a ticket is mostly "billing" and slightly "technical" is information.

| Choice | Meaning |
|---|---|
| Teacher | Any model version |
| Student | Any model, built from a template or the catalogue, smaller than the teacher |
| Mix | How much the student learns from the teacher's outputs and how much from the true labels |
| Temperature | How much the teacher's outputs are softened, so that the smaller probabilities show |
| Data | The training set, or unlabelled data too, since the teacher supplies the targets |
| Match inside | Later: the student also matches the teacher's activations at chosen layers |

The student is an ordinary model and distillation is an ordinary training run. It is the planned, specific case of using one model's outputs as another's training signal (XMD-5). It can be paused and stepped. At any pause the user sees the student beside the teacher on the same input.

The honest comparison is the student distilled against **the same student trained on the labels alone**. If distillation does not beat that, the teacher added nothing. The product runs both when asked and shows the three together: teacher, student from labels, student distilled.

## Before and after

Every compression ends with the same report.

| Measure | Notes |
|---|---|
| Quality | The model's key measure on the same evaluation set, with its noise. A fall within noise is said to be within noise. |
| Predictions changed | The share of cases where the output differs from the parent's, and the cases (DRF-5). Quality can hold while many individual predictions change. |
| Size on disk | |
| Memory in use | When loaded and running |
| Speed | Time per prediction, or tokens per second, on a named compute target. Speed on a laptop says little about speed on a GPU. |
| For a language model | Sample replies side by side, and the safety checks rerun (see [Governance](governance.md)) |

## Looking inside a compressed model

A compressed model has addresses like any model. It can be stepped, and compared with its parent in lockstep on one input: layer by layer, how far the activations have drifted apart, and the first layer where the difference grows. That turns "8-bit lost four points" into "it goes wrong in block 1".

## Choosing between variants

All compressed variants of one model appear in one table and on two charts: quality against size, and quality against speed. Each chart has one vertical scale. Variants that no other variant beats on both counts are marked. The original is always shown, as the reference.

## In pipelines and the registry

A compressed version is a model version. It records its parent, the method and the plan, and passes through the same gates. A gate can require that its quality stays within a set margin of its parent, and that its safety checks do not fall.

## Where this is computed

A runner component, `compression`, applies the methods, measures sensitivity and takes the before and after. Structural pruning goes through `surgery`. Distillation is a training job. The server keeps the records and the comparison between variants.

## Limits to be honest about in the product

- **Speed depends on where the model runs.** Every figure names its compute target. A sparse model may be no faster at all.
- **The evaluation set may not show the damage.** Compression tends to hurt rare cases first. The before and after includes results by segment where segments exist.
- **Sensitivity measured one layer at a time is a guide.** The plan is verified by applying it.
- **A compressed language model can lose behaviour that the main measure does not see.** Hence the safety checks rerun.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| CPR-1 | Quantise a model version to lower precision, whole or by address, producing a new version | P1 |
| CPR-2 | Prune weights or whole parts, in one go or gradually | P1 |
| CPR-3 | Distil a smaller student from a teacher, as an ordinary run | P1 |
| CPR-4 | A before-and-after report for every compression | P1 |
| CPR-5 | Sensitivity by layer, and a proposed plan | P1 |
| CPR-6 | Compression recorded and undoable; a compressed model stepped and compared with its parent | P1 |
| CPR-7 | Variants shown together, quality against size and speed | P1 |
| CPR-8 | Gates on a compressed version's margin from its parent | P1 |
| CPR-9 | Training with quantisation simulated | P2 |
| CPR-10 | A search for the largest compression within a margin | P2 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Which methods are built in first, and on which hardware speed is measured. Design question D52.
- How a quantised model is represented in the model graph so that addresses stay stable.
- Whether a compressed model can be trained further, and what that means for 4-bit weights.
- How sensitivity is sampled on a model with hundreds of layers.

## Related

- [Seeing inside an LLM, layer by layer](llm-layer-view.md): attention heads and blocks, the candidates for pruning
- [Model drift](model-drift.md): behaviour change between versions
- [Governance](governance.md): safety checks rerun on a compressed model; compression recorded on the model card
- [Cost and billing](cost-and-billing.md): what a smaller model saves to run
- [Stitch prompts](stitch-prompts.md), prompts 91 and 92; on their own in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- Runner component: [compression](../../backend/src/epochmirror/runner/compression/README.md). Frontend feature: [compression](../../frontend/src/features/compression/README.md)

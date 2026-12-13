# runner / surgery

## Purpose

Changes a model's structure in place, safely and reversibly. This is how users do typical LLM fine-tuning (strip the head, add layers) and how they add new deep layers to a pretrained model.

## Responsibilities

- Head replacement: remove a model's output head and attach new layers and a new head, in one operation.
- Freeze and unfreeze at any address.
- Insert a layer or block at any position.
- Initialise inserted layers so the model's output is unchanged at insertion.
- Remove, replace and reorder layers.
- Attach adapters.
- Resize: widen a layer, extend an embedding table.
- Validate every change for shape compatibility before applying it, and refuse with a clear reason.
- One sequence for every change: describe, validate, snapshot, apply, record.
- Before-and-after comparison: the model's output on the same inputs before and after a change, at the moment of the change and at any later snapshot. For an inserted block that starts as a no-op the two must be identical; for a replaced head they are not comparable, and the check is that shapes fit and values are finite.
- Marking added layers so that their training health is watched from the first iteration.
- Removing whole units, channels, attention heads or layers when [compression](../compression/README.md) plans a structured pruning: the same checks, snapshot and undo as any surgery.

## Not responsible for

- Training the changed model. See [training](../training/README.md).
- Copying weights in from another model. See [bridge](../bridge/README.md).
- Applying the change inside the framework. Surgery describes and validates; the [framework adapter](../frameworks/README.md) applies.
- Address remapping rules. See [graph](../graph/README.md).
- Online learning layers. They are attached by [online](../online/README.md), which uses surgery to do it.

## Depends on

graph, frameworks, timeline, kernel

## Requirements

| Id | Phase |
|---|---|
| SRG-1 to SRG-11 | Model 3 |
| CPR-2 (removing whole units, channels, heads or layers for pruning) | Refine 3 |

SRG-1 (freeze and unfreeze) could move to phase 2 if needed earlier.

## Open design points

- Output-preserving initialisation for each kind of inserted layer.
- How optimiser state is carried over when parameters are added or removed.
- How a surgery is described so that it can be stored in lineage, replayed, and proposed by the tuner.
- What "the head" is for an imported model whose structure we did not define.
- Which inputs are used for the before-and-after check.
- Whether the old head is kept after a replacement so the original task can still be compared.

What the user sees when adding layers is described in [Seeing inside an LLM, layer by layer](../../../../../docs/design/llm-layer-view.md).

## Status

Not started.

# Seeing inside an LLM, layer by layer

Status: Draft for review
Last updated: 2026-12-11

This note answers two questions about the product:

1. How does a user see an individual layer of an LLM?
2. When a user adds layers, do they see the output?

It describes behaviour, not implementation. Requirements it adds are listed at the end.

## Short answers

**Seeing a layer.** A layer's raw output is a large table of numbers that nobody can read directly. So the product shows each layer through six views, each answering a different question. The most useful one decodes the layer's state into words: "if the model stopped here, this is what it would say next."

**Adding layers.** Yes. The user sees the output at three moments: at insertion (to confirm nothing broke), during training (to see what the new layers are contributing), and afterwards (old model and new model side by side on the same prompt). At every moment the new layers can be switched off to compare with and without.

## What "a layer" means in an LLM

An LLM of the kind we support first (decoder-only) is a stack of identical blocks between an input step and an output step.

```mermaid
flowchart LR
    T[Tokens] --> E[Embedding]
    E --> B1[Block 1]
    B1 --> B2[Block 2]
    B2 --> D[...]
    D --> BN[Block N]
    BN --> H[Head]
    H --> P[Next-token probabilities]
```

Each block has two working parts:

- **Attention**, made of several heads. Each head lets a token position pull in information from earlier positions.
- **MLP**, which transforms the information at each position on its own.

Running through the whole stack is one shared channel, called the **residual stream**. It holds one vector per token position. Each block reads from the stream and adds its result back to it. A block does not replace the stream; it edits it.

This gives four levels a user can stop at:

| Level | Example | Number in a small LLM |
|---|---|---|
| Block | Block 7 | 12 |
| Part of a block | Block 7 attention, block 7 MLP | 2 per block |
| Attention head | Block 7, head 4 | 12 per block |
| Unit | One neuron in block 7's MLP | Thousands per block |

The default for a generating LLM is one token at a time, with a one-line summary per block. The user drills in from there. This is the detail profile in [01 — Scope](../scope/01-scope.md).

## The six views of a layer

At any block, or part of a block, the inspector offers these.

| View | Question it answers | What the user sees |
|---|---|---|
| Position | Where am I? | The stack with the current block highlighted, and the token being produced |
| Summary | Is this layer healthy? | Size of the stream before and after, per token position; counts of NaN and infinite values |
| Decoded prediction | What does the model think so far? | The top candidate next tokens if the model stopped at this layer, with probabilities |
| Contribution | What did this layer do? | How much it changed the stream, and which tokens it pushed towards or away from |
| Attention | Where did it look? | For each head, which earlier tokens each position drew from |
| With and without | Does this layer matter? | The model's final output with this layer active and with it bypassed |

### Decoded prediction

This is the view that makes a layer readable. The state of the stream after a layer is passed through the model's own head, as if the remaining layers were not there. The result is a ranked list of tokens.

Shown for every block at once, it gives a picture of the model making up its mind. An illustrative example, for the prompt "The capital of France is":

| After block | Top candidates |
|---|---|
| 2 | " the", " a", " not" |
| 5 | " located", " the", " in" |
| 8 | " the", " Paris", " France" |
| 10 | " Paris", " the", " France" |
| 12 (final) | " Paris" |

The numbers above are made up to show the shape of the view; they are not measurements.

This technique is known in research as the logit lens. It has a known weakness: early layers were never meant to be read by the head, so their decoded predictions can be misleading. The view should say so, and should show how confident the decoding is. A more faithful variant trains a small translator per layer; whether we offer it is an open design point below.

### Contribution

Because each block adds to the stream, its addition can be isolated and measured:

- **Size**: how large the block's addition is compared with the stream it was added to. A block that adds almost nothing is doing little for this input.
- **Direction**: the addition decoded into tokens, as "pushed towards" and "pushed away from" lists.
- **Effect on the answer**: how much this block raised or lowered the score of the token the model finally chose. Shown for every block as a bar chart, this tells the user which blocks did the work for this token.

### With and without

Any block can be bypassed, so the stream passes it unchanged, and the output compared. This is cheap because of how blocks add to the stream.

It needs careful wording in the product. Bypassing an original block of a trained model tests "what happens when it is removed", which is not quite "what it does": the later blocks were trained expecting it. For a newly added block that started as a no-op, the comparison is clean, which is why this view matters most for added layers.

### Attention and units

Attention is shown as a grid per head: rows and columns are the tokens, and brightness is how strongly one position drew from another. All heads of a block are shown as thumbnails so the user can pick out the ones doing something distinctive.

Individual units are available but not promoted. A single unit in an LLM rarely means one thing, and the product should not suggest otherwise.

## Stepping through one token

What the user experiences when stepping a reply block by block:

1. The token sequence is shown across the top, with the position being produced marked.
2. The user steps. The cursor moves to block 1. The stack highlights it and the decoded prediction column gains its first row.
3. Each further step adds a row. The user watches candidates change as blocks are passed.
4. At a block of interest the user drills in: the block expands into attention and MLP, and the user can stop between them.
5. In attention, the head thumbnails appear. In the MLP, the contribution view shows what was added.
6. After the last block the head runs, the token is chosen, and the cursor moves to the next token.

At any pause the user can snapshot, bypass the current block, or overwrite a value and continue.

## Adding layers: what the user sees, and when

There are two different cases, and the output behaves differently in each.

### Case 1: new blocks inserted into the stack

This is the "new deep layers in an LLM" case.

| Moment | What the user sees |
|---|---|
| Planning | The stack with the proposed blocks drawn in. Parameter counts before and after. A check that shapes fit. |
| At insertion | A before-and-after check on a set of prompts: the output with the new blocks is identical to the output without them, because they start as a no-op. The largest difference is shown and should be zero. |
| During training | For each new block: its contribution growing from nothing; its decoded contribution (which tokens it is learning to push towards); the training health signals below. The loss, as for any run. |
| At any pause or snapshot | A with-and-without toggle on the new blocks. The same prompt answered by the model with the new blocks active and with them bypassed, side by side. |
| Afterwards | Chat with the original model and the modified model side by side. A comparison over an evaluation set. |

Because the new blocks started as a no-op and the original blocks are frozen, bypassing the new blocks gives exactly the original model. Everything the new blocks have learned is the difference between the two sides.

### Case 2: head replaced, new layers before a new head

This is typical fine-tuning: strip the head, add layers and a new head for a new task.

| Moment | What the user sees |
|---|---|
| Planning | The stack with the old head marked for removal, and the new layers and new head drawn in. |
| At insertion | The new head's output on a set of inputs. It is not expected to match anything: the new head is untrained and its output starts as noise. The check here is that shapes fit and values are finite. |
| During training | The new head's output on fixed sample inputs, updated as training proceeds: for a classifier, class probabilities settling on the right answers. Contribution and health for each new layer. |
| At any pause or snapshot | Predictions in the playground from the model as it stands. Comparison between two snapshots on the same input. |
| Afterwards | Evaluation on held-out data. If the old head was kept aside, the original model is still available for comparison on the original task. |

In this case the decoded prediction view uses the new head. For a classifier it reads: "if the model stopped at this layer, which class would it choose?" That shows at which depth the model has enough information to decide.

### Training health of a new layer

A new layer can fail quietly. These signals are shown for every added layer and are available to failure rules:

| Signal | What it reveals |
|---|---|
| Gradient reaching the layer | Whether any learning signal arrives at all |
| Size of each update relative to the weights | Too small: not learning. Too large: unstable. |
| Contribution over time | Whether the layer is starting to do something, has stalled, or is overwhelming the stream |
| Share of units that never activate | Dead units |
| Output with and without, over time | Whether the layer is helping or hurting |

When a failure rule trips on these, the run pauses. This is the starting point for a tuning study: see [the tuner](../../backend/src/epochmirror/server/tuner/README.md).

## Where this is computed

- All six views are produced in the runner by [probes](../../backend/src/epochmirror/runner/probes/README.md), next to the model. Only summaries and top-candidate lists are sent to the server and the frontend. Full tensors are sent only when asked for.
- Decoding a layer costs one pass through the head per position, which is small beside a pass through the whole stack. Decoding every block for every position of a long sequence adds up, so the default is the position being produced, with other positions on request.
- With-and-without needs a second pass through the blocks after the bypassed one. It runs on request, not at every step.
- Health signals for new layers are recorded as watches, so they are available without pausing.
- On a remote run the same views apply. The cost is the round trip per step, which is why the block-level summary is one message and the deeper views are fetched when opened.

## Limits to be honest about in the product

- Decoded predictions from early blocks are unreliable. Label them.
- Bypassing an original block overstates or understates its role, because later blocks depend on it. Say so next to the toggle.
- Attention shows where a head looked, not why, and not what it did with what it found.
- A single unit seldom has a single meaning.
- These views show what happened for one input. A pattern needs many inputs; that is what the evaluation-set comparisons are for.

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md):

| Id | Requirement | Phase |
|---|---|---|
| INS-9 | Decoded prediction at any block or layer of a transformer | Model 2 |
| INS-10 | Contribution of any block, part of a block or head | Model 2 |
| INS-11 | Bypass any layer and compare the output with and without | Model 2 |
| SRG-10 | Before-and-after output comparison for any surgery, at insertion and at any later snapshot | Model 3 |
| SRG-11 | Training health signals for every added layer, usable by failure rules | Model 3 |

## Open design points

- Whether to offer the more faithful decoding that trains a small translator per layer. It is more accurate for early blocks but needs its own training run per model.
- Which token positions are decoded by default: the one being produced, or all.
- The set of prompts used for the at-insertion check: supplied by the user, drawn from the dataset, or both.
- How the six views carry over to models that are not decoder-only.
- How bypass is offered for layers that change the shape of what passes through, where skipping is not possible.
- Whether the old head is kept after a head replacement so the original task can still be compared.

## Related

- [Neural network views](neural-network-views.md): the counterpart views for convolutional and recurrent networks.
- [Neural linear bandits on LLM layers](neural-linear-bandits.md): a layer's state used as the features for an online learner.
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): a case from a prompt evaluation opened in these views.
- [Compression](compression.md): attention heads and blocks as candidates for pruning; a compressed model compared with its parent block by block.
- [Interpretability](interpretability.md): experiments on these layers: whether a concept can be read from a block, steering along a direction, and patching activations between two prompts.

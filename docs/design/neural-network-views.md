# Neural network views: convolutional, recurrent and others

Status: Draft for review
Last updated: 2026-12-12

The product has a detailed view for the layers of a language model, and a general inspector that shows any tensor as numbers and a histogram. Between the two there was nothing made for the other common networks. A convolutional layer's output is a stack of images, and a recurrent layer's is a state moving through time; a histogram shows neither. This note adds views that fit each. It describes behaviour, not implementation.

## Short answer

- **Each kind of network gets the view that suits its shape.** Convolutional layers are shown as feature maps and filters. Recurrent layers are shown unrolled through time.
- **One overview for any network:** the layers in order, each with its shapes and a short strip of health figures, so a problem can be seen at a glance and then opened.
- **"What mattered" for the input:** for an image, the parts that moved the prediction. This is the counterpart to feature contributions for tabular models.
- **Gradients are shown moving backwards:** through the layers of any network, and through time for a recurrent one.
- **A diffusion model is stepped by denoising step:** the sample forming out of noise, one step at a time.
- The general inspector stays. These views sit in front of it.

## The overview, for any network

| Shown | Detail |
|---|---|
| The structure, grouped | Layers drawn in the groups they were built in: a convolutional block, a residual block with its skip connection drawn around it, a recurrent cell. Shapes on the connections; parameter counts on the layers. |
| A health strip beside each layer | Size of the activations; share of units that never activate, or that are stuck at their limit; size of the gradient arriving; size of the last update relative to the weights |
| Where the gradient goes | At a pause on the backward pass: gradient size at each layer, from the output back to the input, so a gradient that fades or grows on the way is seen |
| The layer's outputs in two dimensions | A sample of inputs, drawn as points from that layer's activations and coloured by their label. Moving from layer to layer shows the classes pulling apart. |

The health strip uses the same signals as the health rules for training runs (updates too small or too large, gradient surge, inactive units), so a rule that trips points to a layer the user can already see.

The two-dimensional picture is a projection, and projections distort: distances in it are not distances in the layer. The product says so beside it.

## Convolutional networks

A convolutional layer slides small filters over its input. Each filter produces one **feature map**: an image showing where that filter's pattern was found.

| View | What it shows |
|---|---|
| Feature maps | For one chosen input, the output of every filter in the layer as a small image. Stepping forward a layer shows the picture becoming smaller and more abstract. |
| Filters | The filters themselves. In the first layer these are small images and can be read (edges, blobs). Deeper filters have many channels and are shown as figures and as the inputs that excite them most. |
| Shapes | Height, width and channels in and out, and how the kernel, the stride and the padding produced them. |
| Receptive field | For one position in a feature map, the patch of the original input it can see, outlined on the input. |
| Pooling | Before and after, side by side. |
| What mattered | Over the input image, the regions that moved the prediction. |

**What mattered, and its caution.** Two methods are offered, because they fail differently: one from gradients, which is fast, and one that covers parts of the image and measures the change, which is slower and easier to trust. Both describe what the model responded to, not what is true of the image, and they can disagree. The product shows the method used and carries the same caution as feature explanations for tabular models.

Stepping: a convolutional network opens at the iteration when training, as any network does. Drilling in goes to the layer, and for one input the layer's feature maps are the natural thing to look at.

## Recurrent networks

A recurrent network reads a sequence one element at a time and carries a state from each to the next. The useful picture is the network **unrolled**: the same cell drawn once per timestep, left to right.

| View | What it shows |
|---|---|
| Unrolled through time | One column per timestep: the input, the state after it, the output. The run can be stepped one timestep at a time along it. |
| State over time | The hidden state as a grid: units down, timesteps across, one colour from low to high. Units that hold a value for many steps, and units that reset, can be seen. |
| Gates, for LSTM and GRU | At each timestep, how open each gate is: how much is forgotten, how much is let in, how much is let out. Shown as lines over time for a chosen unit, or averaged over the layer. |
| Cell state, for LSTM | Beside the hidden state, since it is what carries information over long spans. |
| Gradient through time | At a pause on the backward pass: the size of the gradient at each timestep, from the last back to the first. A gradient that shrinks to nothing is the network failing to learn from early inputs; one that grows without limit is the other failure. Both are named. |
| Truncation | Where the backward pass is cut off, when it is, marked on the same axis. |
| What the state knows | A decoded prediction at any timestep: the output the network would give if the sequence ended here. |

Stepping: iteration when training; timestep when running a sequence. Inside a timestep, the cell's own operations can be stepped where finer detail is wanted.

The gradient through time is the same idea as the backward pass over an episode in [the gym](gym.md), and as the backward pass through layers: credit moving back to what caused the result. The three are drawn alike.

## Other networks

| Network | View | Priority |
|---|---|---|
| Residual networks | The overview, with skip connections drawn; any block can be bypassed to see the output with and without it (INS-11) | P1, with the overview |
| Autoencoders | The input beside its reconstruction, with the error between them; the bottleneck drawn in two dimensions | P2 |
| Embedding layers | Nearest neighbours of a chosen item; the embedding in two dimensions | P2 |
| One-dimensional convolutional networks | The convolutional views, with feature maps as lines over the sequence | P2 |
| Transformers that are not language models | The layer views in [Seeing inside an LLM, layer by layer](llm-layer-view.md) apply | As planned there |
| Variational autoencoders and GANs | The autoencoder views; for a GAN, generated samples beside real ones, and the two networks' losses on one chart | P2 |
| Vision transformers | The layer views, with attention drawn over the patches of the image | P2 |
| Embedding models trained by contrast | Nearest neighbours; the embedding in two dimensions; pairs the model places close that should be far | P2 |
| Networks on graph data | Not planned. Considered and set aside for now. | — |

## Diffusion models

A diffusion model generates by starting from pure noise and removing a little of it at each of many steps. That is a natural step unit, and the one the product pauses on.

| Part | What it shows |
|---|---|
| The strip | The sample at each denoising step so far, from noise at the left to the current step. Any step can be opened. |
| At this step | The sample now; the noise the network predicted; what the sample would be if all remaining noise were removed in one go, which shows what the model is heading for |
| The schedule | The noise level at every step, as one line, with the current step marked |
| How much changed | The size of the change to the sample at each step. Early steps decide the layout; late steps add detail. |
| Guidance | Where the model is steered by a class or a text: the prediction with and without it, and the guidance strength |

At any step the user can step forward, step back, or branch: continue from this step with a different seed or a different guidance strength, and compare the two results. A branch from step 10 shares its layout with the original; a branch from step 40 differs only in detail. That is the quickest way to see what each part of the process decides.

Inside one denoising step the network is an ordinary network. Stepping by layer and the overview above apply to it.

Training a diffusion model is stepped by iteration like any network. At each pause the product can generate a small fixed set of samples from fixed seeds, so the same samples can be seen improving across snapshots.

Language-style evaluation does not apply to generated images. The product shows samples and the training loss, and does not claim a single quality figure. Measures that compare generated and real images in bulk are left for later.

## Where this is computed

In the runner, next to the model, by the same component that reads every other value. Feature maps and states are sent as small images and summaries, and the full tensors only when asked for, as for everything else.

"What mattered" by covering parts of the image needs many forward passes. It runs as a short job on the run's own compute and reports its cost first where that compute is paid for.

## Limits to be honest about in the product

- **Feature maps are easy to over-read.** A map that lights up on an ear is not proof the network has learned "ear". The product shows the map and makes no claim about its meaning.
- **Maps of what mattered can mislead**, as above.
- **Deep filters cannot be pictured directly.** Only first-layer filters are images.
- **A grid of states is readable to a few hundred units.** Beyond that it is sampled or summarised, and says so.
- **These views need a chosen input.** They show the network on one example, or a small sample, not on the whole dataset.
- **Imported models are grouped as well as their structure allows.** A model brought in as code may not say which layers form a block; then it is shown flat.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| INS-14 | For convolutional layers: feature maps, filters, shapes and receptive field | P1 |
| INS-15 | For an image input: the regions that moved the prediction, by two methods, with a caution | P1 |
| INS-16 | For recurrent layers: the unrolled view, state over time, gates and cell state | P1 |
| INS-17 | Gradient size shown moving backwards, through layers and through time | P1 |
| INS-18 | An overview of any network: grouped structure with a health strip per layer | P1 |
| INS-19 | A layer's activations for a sample of inputs drawn in two dimensions | P1 |
| INS-20 | Views for autoencoders and embedding layers | P2 |
| BLD-15 | Templates for residual networks, autoencoders and one-dimensional convolutional networks | P2 |
| BLD-18 | Diffusion models, from a template or pretrained | P1 |
| BLD-19 | Templates for variational autoencoders, GANs, vision transformers and embedding models trained by contrast | P2 |
| RUN-17 | Generation by a diffusion model stepped one denoising step at a time | P1 |
| INS-21 | For a diffusion model: the sample at each step, the predicted noise, the schedule, and a branch from any step | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md). Templates for convolutional and recurrent networks are BLD-4.

## Open design points

- Which two methods for "what mattered" are offered first, and what the slower one costs on large images. Design question D47.
- How blocks are recognised in an imported model.
- Which projection is used for the two-dimensional picture, and how its distortion is conveyed.
- How many feature maps are drawn before the view must sample.
- Whether the health strip is computed at every iteration or only at pauses and evaluations.
- Which diffusion formulations and samplers are supported first. Design question D58.

## Related

- [Seeing inside an LLM, layer by layer](llm-layer-view.md): the views for transformer layers
- [The model catalogue](model-catalogue.md): when each kind of network suits
- [Health rules and limits](health-rules.md): the signals in the health strip
- [The gym](gym.md): the backward pass over an episode
- [Stitch prompts](stitch-prompts.md), prompts 79 to 81; on their own in [Stitch prompts to add: machine learning views](../stitch/ml-and-network-views.md). Prompt 97, the diffusion model, is in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- [Search and training set-up](search-and-training-setup.md): the learning-rate finder, schedules and gradient clipping, which use the gradient sizes shown here
- [Compression](compression.md): a compressed network compared with its parent layer by layer
- [Interpretability](interpretability.md): concept probes by layer and the loss landscape, for any network
- [Training performance](training-performance.md): time and memory by layer
- Runner component: [probes](../../backend/src/epochmirror/runner/probes/README.md). Frontend features: [inspector](../../frontend/src/features/inspector/README.md), [graph](../../frontend/src/features/graph/README.md)

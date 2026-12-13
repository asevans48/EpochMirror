# 02 — Requirements

Status: Draft for review
Last updated: 2026-12-12

Each requirement has an id, a priority and a statement that can be tested.

**Priorities**

- **P0**: first release (MVP)
- **P1**: required for the full product described in the vision
- **P2**: valuable, but the vision holds without it

Terms such as run, runner, cursor, address, snapshot and compute target are defined in [04 — Glossary](04-glossary.md). The phase in which each requirement is delivered is in [05 — Roadmap](05-roadmap.md).

## Home (HOM)

| Id | Priority | Requirement |
|---|---|---|
| HOM-1 | P1 | After signing in, a user arrives at a home screen, which is also the first entry in the navigation. It covers every project the user belongs to. |
| HOM-2 | P1 | Home lists the models from the user's chosen repositories, grouped by repository: name, family, the repository, path, branch and commit it came from, latest version and stage, health status with its reason, and what is running or building for it now or when it last ran. Models can be searched, filtered by repository, project, family and status, sorted, and shown as rows or cards. |
| HOM-3 | P1 | From a model on home, a user can open it (its paused or running run in the workspace if there is one, otherwise its page in the registry), start a new run, open its pipeline, and pin it. |
| HOM-4 | P1 | Home lists errors in one place: runs that ended with an error, failed builds and image builds, failed pipeline stages and gates, lost runs, jobs that could not be placed, and repositories that could not be read. Each shows what failed, the reason, when it was first and last seen, and how many times. The same error from the same place is one entry. |
| HOM-5 | P1 | An error can be opened to see the full message, the log lines around it, the build it came from (commit, image, data version), every occurrence and the models affected. From there a user can rerun, ask the assistant, mark it as dealt with, and, for a run with a snapshot, open the workspace at the last snapshot before the failure. |
| HOM-6 | P1 | Home lists everything in progress for the chosen repositories: image builds, builds, pipeline runs with their current stage, training runs, studies and batch jobs. Each shows its progress, who or what started it, where it runs, time elapsed, time left where it can be estimated, and estimated spend so far. Queued items show what they are waiting for. |
| HOM-7 | P1 | Home lists what finished in the last 24 hours, each with its result. |
| HOM-8 | P1 | Home updates as things happen, without a reload. |
| HOM-9 | P1 | Home offers the user's most recent runs, models and assistant conversations, to continue where they left off. |
| HOM-10 | P1 | With no repository chosen, home says how to choose or connect one and still lists the models in the installation. With nothing building and no errors, each section says so and keeps its place. |
| HOM-11 | P1 | Home shows only the models, errors and builds of projects the user belongs to, and only the actions their role allows. |
| HOM-12 | P2 | A user can reorder or hide the sections of home and save filters. |

Home is described in [The home screen and repositories](../design/home.md). It does not replace the project dashboard (DSH-1).

## Repositories (REP)

| Id | Priority | Requirement |
|---|---|---|
| REP-1 | P1 | A project administrator can connect a source repository to a project by its address, with a credential that can read it, held as a secret. The connection can be tested. A repository can be connected to more than one project. |
| REP-2 | P1 | The models in a connected repository are found from a manifest file kept in the repository, which lists each model with its spec or entry point, its data and its pipelines. The default branch is read unless another is chosen. |
| REP-3 | P1 | A connected repository is read again when its source service reports a change, on a schedule, and on request. A read that fails is reported as an error, and the last good reading stays in use. |
| REP-4 | P1 | Each user chooses which of the repositories connected to their projects appear on their home screen, in what order and at which branch, and can pin models. The choice is kept for that user between sessions. |
| REP-5 | P1 | Every model found in a repository shows the repository, path, branch and commit it was read at. A build of it pins that commit (PIP-1). |
| REP-6 | P1 | A repository's models are visible only to members of a project it is connected to. The credential that reads it belongs to the project. |
| REP-7 | P1 | Models that are in no repository (made from a template, imported, or created in the product) are listed as in the installation, so that home works with no repository connected. |
| REP-8 | P2 | A hub of pretrained models can be connected as a repository, so that its models can be picked as starting points. |
| REP-9 | P2 | A model spec created or changed in the product can be written back to its repository as a proposed change for review. |

## Build (BLD)

| Id | Priority | Requirement |
|---|---|---|
| BLD-1 | P0 | A user can create linear regression, logistic regression and MLP models from built-in templates by giving sizes and options. |
| BLD-2 | P0 | A user can import an existing PyTorch model without changing its code. |
| BLD-3 | P0 | Every model, built or imported, yields a model graph in which every layer, parameter and activation has a stable address. |
| BLD-4 | P1 | Templates exist for CNN, RNN, LSTM and GRU models. |
| BLD-5 | P1 | A user can load a pretrained LLM from local weights or from a model hub. |
| BLD-6 | P1 | A model can be described in a declarative spec file, and the same spec always produces the same structure. |
| BLD-7 | P1 | Classic machine learning models (decision trees, random forests, gradient boosting, k-means and similar) can be built and run through a second framework adapter. |
| BLD-8 | P1 | A user can define an LLM architecture from scratch (number of blocks, width, attention heads, context length, vocabulary size) and initialise it with untrained weights. |
| BLD-9 | P1 | A user can train a tokeniser on their own corpus and attach it to a model. |
| BLD-10 | P2 | Templates exist for other transformer shapes: encoder-only and encoder-decoder. |
| BLD-11 | P1 | Further classic families are available: regularised linear models, support vector machines, naive Bayes, nearest neighbours, principal components, Gaussian mixtures and isolation forests. |
| BLD-12 | P2 | Forecasting models for time series are available, with splits that respect time order. |
| BLD-13 | P1 | Every built-in model has a catalogue entry in one form: what it does, the tasks and data it suits, its parameters with meanings, defaults and search ranges, which parameters control flexibility and in which direction, whether it needs scaled features, how it treats missing values and categories, how it is stepped, what can be seen inside it, and what to watch for. The catalogue is shown when a model is chosen, filtered and ordered by the dataset's profile, and is indexed for the assistant. |
| BLD-14 | P2 | Further classic models are available: extremely randomised trees, AdaBoost and generalised linear models. |
| BLD-15 | P2 | Templates exist for residual networks, autoencoders and one-dimensional convolutional networks. |
| BLD-16 | P1 | Further classic models are available, each with a catalogue entry: quantile regression, polynomial and interaction terms as a preparation step, linear and quadratic discriminant analysis, hierarchical clustering, density-based clustering and local outlier factor. |
| BLD-17 | P2 | Later classic models are available: Gaussian process regression, generalised additive models, survival models and matrix factorisation for recommendations. |
| BLD-18 | P1 | A user can build a diffusion model from a template, by giving the denoising network, the noise schedule and the number of denoising steps, or load a pretrained one. |
| BLD-19 | P2 | Templates exist for variational autoencoders, GANs, vision transformers and embedding models trained by contrast. |

## Run control (RUN)

| Id | Priority | Requirement |
|---|---|---|
| RUN-1 | P0 | A user can start, pause, resume and stop any run. |
| RUN-2 | P0 | A user can advance a training run by exactly one iteration. |
| RUN-3 | P0 | A user can advance a forward pass by exactly one layer. |
| RUN-4 | P0 | A pause always lands on a defined boundary, and the run's full state is consistent and inspectable there. |
| RUN-5 | P0 | The cursor reports the run's exact position at any time, in every unit that applies. |
| RUN-6 | P0 | Each supported model family has a detail profile: a default step unit and a default summary shown at each step. |
| RUN-7 | P1 | A user can step by phase within an iteration: forward, loss, backward, optimiser update. |
| RUN-8 | P1 | A user can step the backward pass layer by layer. |
| RUN-9 | P1 | A user can step generation token by token and recurrent models timestep by timestep. |
| RUN-10 | P1 | A user can advance by an interval: N iterations, N epochs, a wall-clock duration, or until a condition holds. |
| RUN-11 | P1 | A user can set breakpoints on a location (an address), an event (for example end of epoch) or a condition (for example loss above a value, a NaN, a gradient norm threshold). |
| RUN-12 | P1 | At any pause a user can drill in to a finer step unit or out to a coarser one without restarting the run. |
| RUN-13 | P1 | Classic machine learning models step by their own iteration: boosting round, split, cluster update. |
| RUN-14 | P2 | A user can step by individual operation inside a layer. |
| RUN-15 | P1 | A model whose fitting cannot be paused part-way runs as a single step, and the product says so and why. Evaluation, snapshots, comparison and predictions still apply to it. |
| RUN-16 | P2 | Walk-forward evaluation of a forecasting model can be stepped one timestamp or one window at a time: forecast, reveal the actual value, move on. |
| RUN-17 | P1 | Generation by a diffusion model can be stepped one denoising step at a time, forwards and back, with the same controls as any run. Inside a denoising step, stepping by layer applies. |

## Inspect (INS)

| Id | Priority | Requirement |
|---|---|---|
| INS-1 | P0 | While paused, a user can read weights, activations, gradients and loss at any address. |
| INS-2 | P0 | Any tensor can be summarised: shape, type, norm, mean, standard deviation, histogram, and counts of NaN and infinite values. |
| INS-3 | P1 | A user can set a watch that records chosen values at every step without pausing the run. |
| INS-4 | P1 | A user can inspect optimiser state, the learning-rate schedule and the current data batch. |
| INS-5 | P1 | A user can compare two states of the same model and see what changed at each address. |
| INS-6 | P1 | For transformer models, a user can inspect attention patterns, the residual stream and the top predicted tokens at each position. |
| INS-7 | P1 | For classic machine learning models, a user can inspect the structure built so far: trees, splits, cluster centres. |
| INS-8 | P2 | While paused, a user can overwrite a value (an activation, a weight, a single unit). The intervention is recorded on the timeline. |
| INS-9 | P1 | For transformer models, at any block or layer a user can see the decoded prediction: the top candidate outputs if the model stopped there, with a note on how reliable the decoding is at that depth. |
| INS-10 | P1 | For any block, part of a block or attention head, a user can see its contribution: how much it changed the residual stream, which outputs it pushed towards or away from, and its effect on the output finally chosen. |
| INS-11 | P1 | A user can bypass any layer that can be skipped and compare the model's output with and without it on the same input. |
| INS-12 | P1 | For ridge, lasso and elastic net, a user can see every coefficient against regularisation strength, with the number of coefficients that are not zero and, on its own chart, validation error over the same range. |
| INS-13 | P1 | For random forests and gradient boosted trees, a user can see training and validation error as each tree or round is added, and for a forest the error on the rows each tree did not see. |
| INS-14 | P1 | For a convolutional layer and a chosen input, a user can see the feature map of every filter, the filters themselves (as images in the first layer), the shapes in and out with the kernel, stride and padding that produced them, and for any position the patch of the input it can see. |
| INS-15 | P1 | For an image input, a user can see which regions moved the prediction, by a gradient method and by a method that covers parts of the image, with the method named and a caution shown. |
| INS-16 | P1 | For a recurrent layer, a user can see the network unrolled through time, the hidden state as units against timesteps, and for LSTM and GRU layers the cell state and how open each gate is at each timestep. |
| INS-17 | P1 | At a pause on the backward pass, a user can see the size of the gradient at each layer from the output back to the input, and for a recurrent layer at each timestep from the last back to the first, with fading and growing gradients named and any truncation marked. |
| INS-18 | P1 | Any neural network has an overview: its layers grouped as they were built, with skip connections drawn, shapes and parameter counts, and beside each layer its activation size, share of units inactive or stuck at a limit, gradient size and update size. |
| INS-19 | P1 | For any layer, a user can see a sample of inputs drawn in two dimensions from that layer's activations and coloured by label, with a note that the picture is a projection. |
| INS-20 | P2 | For an autoencoder a user can see each input beside its reconstruction with the error, and the bottleneck in two dimensions. For an embedding layer a user can see an item's nearest neighbours. |
| INS-21 | P1 | For a diffusion model a user can see the sample at each denoising step, the noise predicted at that step, what the sample would be if the remaining noise were removed at once, the noise level from the schedule and how much the sample changed. From any step a user can branch with a different seed or guidance strength and compare the results. |
| INS-22 | P1 | A user can run a concept probe: from inputs labelled for a concept, a small linear classifier is trained on the activations at each chosen layer without changing the model, and its held-out accuracy is shown by layer with its noise, beside the same probe trained on shuffled labels. The view states that readable does not mean used. |
| INS-23 | P1 | A user can steer a model: a direction taken from a concept probe, or from the difference between average activations on two sets of inputs, is added at a chosen layer with a chosen strength during prediction or chat. It is a recorded intervention, every output made under it is marked, and outputs with and without it are shown side by side. The share of outputs showing the concept and the share still coherent are charted against strength. Making a steering permanent is a surgery. |
| INS-24 | P1 | A user can patch activations between two inputs that give different outputs: for each layer and position, the activation from one run is placed into the other and the share of the output difference restored is shown as a grid, with the number of forward passes and an estimate given first. Any cell opens that run in the workspace. |
| INS-25 | P1 | A user can see the loss along the straight line between two snapshots, and on a two-dimensional slice around the current weights along two random directions scaled layer by layer, for training and for validation data, as a job with its estimate first. The view states that a slice is two directions among many and can be drawn again. |
| INS-26 | P2 | Dictionaries of features can be learned from a layer's activations, and a feature's strongest examples shown. |

How these views fit together for an LLM is described in [Seeing inside an LLM, layer by layer](../design/llm-layer-view.md).

## Timeline (TML)

| Id | Priority | Requirement |
|---|---|---|
| TML-1 | P0 | A user can take a snapshot that captures the full run state: weights, optimiser state, random number generator state, data position and counters. |
| TML-2 | P0 | A user can rewind a run to any snapshot and resume from it. |
| TML-3 | P0 | Resuming from a snapshot with nothing changed reproduces the original run. On CPU the results are identical. On GPU they fall within a documented tolerance. |
| TML-4 | P1 | Snapshots can be taken automatically by policy: every N iterations, on a breakpoint, before any surgery. |
| TML-5 | P1 | A user can branch from a snapshot, change something, and run the alternative while the original path is kept. |
| TML-6 | P1 | The timeline records lineage: every snapshot, branch, intervention, hyperparameter change, surgery and tuning trial, with its parent. |
| TML-7 | P1 | Snapshot storage does not duplicate tensors that are unchanged between snapshots. |
| TML-8 | P2 | A user can rewind to any step, including one between snapshots, by replaying from the nearest earlier snapshot. |

## Surgery (SRG)

| Id | Priority | Requirement |
|---|---|---|
| SRG-1 | P1 | A user can freeze and unfreeze any address. |
| SRG-2 | P1 | A user can remove a model's output head and replace it with new layers and a new head, in one operation. |
| SRG-3 | P1 | A user can insert a new layer or block at any position in an existing model, including a pretrained LLM. |
| SRG-4 | P1 | An inserted layer can be initialised so that the model's output is unchanged at the moment of insertion. |
| SRG-5 | P1 | A user can remove, replace and reorder layers. |
| SRG-6 | P1 | A user can attach adapters. |
| SRG-7 | P1 | A user can resize parts of a model: widen a layer, extend an embedding table. |
| SRG-8 | P1 | Each surgery is checked for shape compatibility before it is applied, and is refused with a clear reason if it would break the model. |
| SRG-9 | P1 | Each surgery is recorded on the timeline and can be undone. A snapshot is taken before it is applied. |
| SRG-10 | P1 | For any surgery, a user can compare the model's output before and after on the same inputs, at the moment of the change and at any later snapshot. |
| SRG-11 | P1 | For every added layer, training health is shown and recorded: gradient reaching it, size of its updates relative to its weights, its contribution over time, and the share of units that never activate. Failure rules can use these. |

## Train (TRN)

| Id | Priority | Requirement |
|---|---|---|
| TRN-1 | P0 | A user can train a model from scratch with a chosen optimiser, loss, schedule and data source. |
| TRN-2 | P0 | Tabular files and in-memory tensors can be used as training data. |
| TRN-3 | P1 | Text datasets with tokenisation can be used as training data. |
| TRN-4 | P1 | A user can pretrain an LLM from untrained weights on a tokenised corpus. |
| TRN-5 | P1 | A user can fine-tune a pretrained model in full, on chosen addresses only, or through adapters only. |
| TRN-6 | P1 | A user can train classic machine learning models. |
| TRN-7 | P1 | While paused, a user can change hyperparameters (learning rate, batch size, optimiser). The change is recorded on the timeline. |
| TRN-8 | P1 | A user can run an evaluation at any pause point without altering the training state. |
| TRN-9 | P1 | A trained model can be exported in the framework's standard formats. |
| TRN-10 | P1 | A user can run a learning-rate finder at any pause: a short trial on a branch in which the learning rate rises step by step, with loss charted against the rate and a suggested range and peak rate marked. The run's own state is not changed. |
| TRN-11 | P1 | A user can choose a learning-rate schedule (constant, warm-up, step, cosine, one cycle, or lower when validation error stops improving) and see it drawn over the planned run before starting. During the run the rate actually used is drawn over the plan. |
| TRN-12 | P1 | A user can clip gradients by norm or by value. The gradient's size before clipping and whether each step was clipped are recorded and charted, the share of steps clipped is shown, and the product suggests a threshold from the sizes seen. |
| TRN-13 | P1 | A user can turn on mixed precision for training. It is tried first on a short branch, which reports time per iteration and peak memory before and after, the loss both ways on one chart, and any values that were not finite; the run is switched only if the user accepts. |
| TRN-14 | P1 | A user can profile a run: the time of an iteration divided into waiting for data, moving to the device, forward, loss, backward, optimiser update and the product's own recording; forward and backward by layer on request; memory in use over an iteration and by layer. The product states the bottleneck in a sentence with its figures, names the compute target, reports the profile's own overhead, and keeps the profile with the run. The detailed profile costs nothing when off. |
| TRN-15 | P1 | A user can run a batch-size finder on a branch: the largest batch that fits in memory with headroom, and examples per second at each size tried. The product offers to run the learning-rate finder again when the batch size changes. |
| TRN-16 | P1 | A user can accumulate gradients over several batches before one optimiser update. An iteration remains one update; the cursor shows the pass within it; stepping by phase goes through each pass. |
| TRN-17 | P2 | An average of recent weights can be kept beside the live weights and evaluated in their place. |

## Compression (CPR)

Making a trained model smaller and faster, and seeing what that cost. Described in [Compression](../design/compression.md).

| Id | Priority | Requirement |
|---|---|---|
| CPR-1 | P1 | A user can quantise a model version to lower precision (16-bit floating point, 8-bit integer, or 4-bit for language model weights), for the whole model or for chosen addresses, with calibration data where the method needs it. The result is a new model version whose parent is the original. The test set is never used for calibration. |
| CPR-2 | P1 | A user can prune a model: individual weights by size, or whole units, channels, attention heads or layers, to a chosen share, in one go or gradually with training between steps. Removing whole parts is a surgery and is checked, snapshotted and undoable like any surgery. |
| CPR-3 | P1 | A user can distil a model: train a smaller student on a teacher model's outputs, with a chosen mix of the teacher's outputs and the true labels and a chosen temperature. The student is an ordinary model and the training an ordinary run. The product can train the same student on labels alone for comparison. |
| CPR-4 | P1 | Every compression produces a before-and-after report on the same evaluation set and the same named compute target: the key measure with its noise, the share of predictions that changed, size on disk, memory in use, and time per prediction or tokens per second. A fall within noise is stated as within noise. |
| CPR-5 | P1 | Before compressing, a user can measure sensitivity by layer: the quality lost when each layer or block alone is compressed. The product shows it as a chart, proposes which parts to compress and which to keep within a margin the user sets, gives the cost of the measurement first, and verifies the plan by applying it. |
| CPR-6 | P1 | A compression is recorded on the timeline and in the version's provenance. A compressed model can be stepped and inspected like any model, and compared with its parent in lockstep on one input, showing layer by layer how far the two have drifted apart. |
| CPR-7 | P1 | The compressed variants of one model are shown together with the original: a table, and charts of quality against size and quality against speed, each with one vertical scale, with the variants that no other beats on both counts marked. |
| CPR-8 | P1 | A compressed version passes through the same pipeline gates as any version. A gate can require that its key measure stays within a set margin of its parent's. |
| CPR-9 | P2 | A model can be trained with quantisation simulated, so that it learns weights that survive it. |
| CPR-10 | P2 | The product can search for the largest compression that stays within a margin the user sets. |

## Evaluate (EVL)

| Id | Priority | Requirement |
|---|---|---|
| EVL-1 | P0 | Data can be split into training, validation and test sets. The split is recorded (method, proportions, seed, stratified or time-ordered) so it can be reproduced and reused across models. |
| EVL-2 | P0 | Standard measures for the task are computed on each split. Regression: root mean squared error, mean absolute error, R². Classification: accuracy, precision, recall, F1, area under the ROC curve. |
| EVL-3 | P1 | Diagnostic charts are available by task, at any pause point or snapshot. Classification: confusion matrix, ROC curve, precision-recall curve, calibration curve. Regression: predicted against actual, residuals. Clustering: spread against number of clusters, silhouette, cluster sizes. |
| EVL-4 | P1 | A user can run cross-validation: k related runs, each holding out one fold, with per-fold and combined measures. Any fold can be opened and stepped. |
| EVL-5 | P1 | Feature importance is available for any model on tabular data: the model's own measure where it has one, and a measure that works for every family so that models can be compared. |
| EVL-6 | P1 | For a single prediction, a user can see how much each input feature pushed the prediction up or down. |
| EVL-7 | P1 | For a classifier, a user can move the decision threshold and see precision, recall and the confusion matrix change. The chosen threshold is saved with the model version and used wherever the model predicts. |
| EVL-8 | P1 | A leaderboard ranks all model versions trained for the same task on the same dataset version by a chosen measure. |
| EVL-9 | P1 | Measures can be broken down by segment of the data, to find groups for which the model does worse. |
| EVL-10 | P1 | A user can chart error against the amount of training data used, for training and for validation, with what the last doubling of data gained. |
| EVL-11 | P1 | For every key measure of a model, the noise in it is estimated (by resampling the evaluation set, from the spread across folds, or from repeated runs) and shown with the value. |
| EVL-12 | P1 | Wherever error is shown over iterations, rounds or epochs, training error and validation error are on one chart and one scale, the gap between them is stated, and the step with the lowest validation error is marked. |
| EVL-13 | P1 | From any machine learning model a user can open a tuning view: training error and validation error against one parameter, at every value tried on the same split, each point with its spread across folds or seeds, the best value marked, and the simplest value within noise of the best marked. Each point opens its run. Values not yet tried can be filled in by starting a sweep, which is a study. The view never shows test error. |
| EVL-14 | P1 | In the tuning view the parameter's axis runs from simpler to more flexible for every model, taken from the model's catalogue entry, and the two sides of the lowest point are labelled as too simple and too flexible where the curve has that shape. |
| EVL-15 | P1 | For any trained model the product gives a reading of high bias, high variance, neither, or cannot tell, with the errors, the gap and the noise it is based on, and what usually helps. It is worded as a reading. |
| EVL-16 | P1 | Every leaderboard includes a trivial baseline for the task, placed automatically: the average for regression, the most common class for classification. A model that does not beat it is marked. |
| EVL-17 | P1 | Two parameters can be shown together as a grid of validation error, with the value written in each cell. |
| EVL-18 | P2 | For squared error, bias and variance can be estimated separately by refitting a model on resampled training sets, as a study, and are marked as estimates. |
| EVL-19 | P1 | A run can be set to stop when validation error has not improved for a set number of steps. The snapshot at the lowest validation error is kept and marked, and the run can be rewound to it. |
| EVL-20 | P1 | Any evaluation can be opened in an error browser: its cases listed and filtered by right or wrong, true and predicted class, segment, a range of any feature and the model's confidence, and ordered worst first. A case opens in full with its input, prediction, truth, explanation and nearest training rows, and can be sent to the playground. The browser fits the model: rows, images, text or forecasts. |
| EVL-21 | P1 | Every diagnostic chart opens the error browser on the cases behind the part selected: a cell of a confusion matrix, a range of a residual chart, a bin of a calibration chart, a segment, or a point in the tuning view. |
| EVL-22 | P1 | The product proposes the segments, defined by one or two columns, where error is furthest above the overall error, each with its size, its error, the difference and the noise in it. It states how many segments were searched and marks those not clearly beyond noise. |
| EVL-23 | P1 | The product lists the rows whose label is most likely wrong, found from predictions made across folds. A person marks each as wrong, right or unsure. Corrected labels make a new dataset version; nothing is changed in place, the product never corrects a label itself, and test set labels are corrected only by a named action. |
| EVL-24 | P1 | Two models, or two versions of one model, can be compared on the same split by their errors: the cases both get wrong, and the cases only one gets wrong, each group with its count and opening as cases. |
| EVL-25 | P1 | A filtered set of cases can be saved with a name. For each later model version the product shows how many of its cases are now right. A saved set can be used as an evaluation set and as a pipeline gate, and is marked once models have been tuned against it. |
| EVL-26 | P1 | A user can fit a calibration step for a classifier (a two-number curve, a stepped curve, or a temperature), on rows the model was not trained on and across folds. The step is stored with the model as fitted preprocessing is and applied wherever the model predicts. The calibration chart and calibration error are shown before and after, and the product states that ranking measures do not change. |
| EVL-27 | P1 | A user can choose a classifier's threshold from the cost of a missed positive and of a false alarm, or from a capacity. The product shows expected cost against the threshold on the validation set, marks the lowest, compares it with flagging nothing and with the current threshold, and shows how far the best threshold moves if the costs are wrong. The costs are saved with the threshold. |
| EVL-28 | P1 | For a model on tabular data a user can see how the prediction changes as one feature varies: the average over the data and the curves for a sample of rows, drawn only where the data has rows. For one row a user can change values and see the prediction and its explanation change, with the original beside it. |

## Data (DAT)

| Id | Priority | Requirement |
|---|---|---|
| DAT-1 | P1 | When a dataset is registered, a profile is computed: for each column its type, share missing, range and distribution, and for the target the balance of classes. |
| DAT-2 | P1 | A user can compare two dataset versions, or training data and recent prediction inputs, column by column, with a drift score for each. |
| DAT-3 | P1 | Fitted preprocessing steps (scaling, encoding categories, filling missing values) are fitted on the training split only, stored with the model, and applied identically wherever the model predicts. |
| DAT-4 | P1 | Data checks can be used as pipeline gates: expected columns and types present, missing values within limits, drift within limits. |
| DAT-5 | P1 | A user can create a split of a dataset version by choosing proportions, a seed and a method: random, stratified by the target or a chosen column, grouped so that rows sharing a value stay together, or time-ordered so that the latest rows are held out. The product suggests a method from the dataset's profile and says why. Before saving, the size of each set and the balance of the target in each are shown. |
| DAT-6 | P1 | A user can create folds in place of a single validation set, by the same methods, with a test set held out first. |
| DAT-7 | P1 | A split is checked when it is created: the same row in two sets, a group in two sets, training rows later than validation rows in a time-ordered split, a set too small to measure with, a class missing from a set, and target balance differing between sets. A repeated row blocks saving; the other results are stated on the split and on every result that uses it. |
| DAT-8 | P1 | Searches, studies and the tuning view never use the test set. An evaluation on the test set is asked for by name and recorded with who, when and which model. After repeated use to choose between models, the product says the estimate is no longer clean. |
| DAT-9 | P1 | A split has a name and a version and lists the models that use it. Models are compared on a leaderboard only when they used the same split. |
| DAT-10 | P2 | A new test set can be drawn from newer data, and nested cross-validation is available where no test set can be spared. |
| DAT-11 | P1 | When a class is rare the product says so, puts measures that fit first, and offers remedies: class weights, sampling fewer of the common class, and making more of the rare class. A remedy is applied to training rows only, and inside each fold's training part; validation and test sets keep the true balance. Remedies are compared on the same split with doing nothing, and the product states that probabilities need calibrating after any of them. |
| DAT-12 | P1 | A user can choose augmentations for training data (for images, sequences and text), each with a strength, and see a preview of real examples beside their varied copies before training. Augmentation is applied to training data only, uses a seeded random source held in snapshots so that replay gives the same batch, and its strength can be tuned as a flexibility setting. At a pause the batch is shown as the model saw it. |
| DAT-13 | P1 | Before training, the product checks features for leaks of the target: a feature that alone predicts the target almost perfectly, a feature recorded after the outcome where the dataset has dates, and a feature that is the target under another name. A finding is a warning with its evidence. |
| DAT-14 | P2 | Further augmentation is available: mixing two examples into one, settings found by search, and rewording text by a model. |

Profiles and drift are computed in a runner, next to the data (CMP-12). These two groups are described in [Traditional machine learning models](../design/traditional-ml.md).

## Drift (DRF)

| Id | Priority | Requirement |
|---|---|---|
| DRF-1 | P1 | For any model version, a user can see input drift, output drift and performance drift over time on one shared time axis, against a reference the user can choose. |
| DRF-2 | P1 | Prediction records (input, output, version) are kept for predictions made in the product. For a model used elsewhere, records can be sent in through the API or registered as a dataset. Retention follows the project's rules. |
| DRF-3 | P1 | Outcomes that arrive later are matched to their predictions. Each period shows the share of its predictions that have an outcome, and performance has no status where that share is too low. |
| DRF-4 | P1 | When performance falls while inputs are steady, the product marks a likely concept change, and shows where the errors concentrate by segment, feature range and time. |
| DRF-5 | P1 | A user can see behaviour change between two versions: the share of predictions on a fixed reference set that differ, which way they moved, and the cases. |
| DRF-6 | P1 | For a model that keeps changing, a user can see internal drift against a reference snapshot: per layer, how far the weights have moved and how far the activations on a fixed reference set have moved. |
| DRF-7 | P1 | A drift status can trigger a pipeline and can be used as a gate. |
| DRF-8 | P2 | For language models, drift is shown for prompts (by their representation at a chosen layer), for replies, and for results on the evaluation set. |
| DRF-9 | P2 | Drift can be broken down by segment of the data. |

Drift between dataset versions is DAT-2. The drift view is described in [Model drift](../design/model-drift.md).

## Cross-model (XMD)

| Id | Priority | Requirement |
|---|---|---|
| XMD-1 | P1 | Several models and runs can be live together in one runner, each controlled independently. |
| XMD-2 | P1 | Two or more runs can be stepped in lockstep on the same input and compared at matching addresses. |
| XMD-3 | P1 | A user can copy weights from an address in one model to a compatible address in another. |
| XMD-4 | P2 | A user can inject activations captured from one model or run into another. |
| XMD-5 | P2 | One model's outputs can be used as the training signal for another. |

## Chains (CHN)

| Id | Priority | Requirement |
|---|---|---|
| CHN-1 | P1 | A user can define a chain: models connected so that the output of one feeds the next, with an optional transform between them. |
| CHN-2 | P1 | A chain can mix model families, for example an LLM feeding a classifier feeding a regression. |
| CHN-3 | P1 | A user can step a chain stage by stage and drill into any stage with that model's own step units. |
| CHN-4 | P1 | A user can inspect the values passed between stages. |
| CHN-5 | P1 | A chain is registered and versioned like a model, and predictions and chat work on it as on a single model. |
| CHN-6 | P2 | A chain can be trained end to end, with gradients flowing back across stage boundaries, or with chosen stages held fixed. |
| CHN-7 | P2 | A chain can branch and merge, not only run in a straight line. |

## Online learning (ONL)

| Id | Priority | Requirement |
|---|---|---|
| ONL-1 | P1 | A user can attach an online learning layer to the output of a trained model. The model underneath is not changed. |
| ONL-2 | P1 | The layer updates from a stream of examples or feedback, one update per example or small batch, while the model keeps answering requests. |
| ONL-3 | P1 | Each update is a step: the user can pause the stream, apply one update, and inspect what changed. |
| ONL-4 | P1 | The layer is snapshotted by policy and can be rolled back to any earlier point without touching the model underneath. |
| ONL-5 | P1 | A user can compare the output with and without the layer on the same input. |
| ONL-6 | P2 | Feedback can come from the API, from a file or stream, and from ratings and corrections given in the prediction and chat screens. |
| ONL-7 | P2 | Guard rails: a limit on the size of each update, and automatic suspension of learning with an alert when a quality measure drops. |
| ONL-8 | P1 | An online learning layer can be attached at any address, not only the output. For an LLM, it can read the state of any layer. |
| ONL-9 | P1 | Online learning layers come in kinds under one contract. Two are built in: a gradient correction, which adjusts the model's output by small gradient steps, and a neural linear bandit, which chooses among actions using a Bayesian linear model over a layer's features and learns from rewards. |
| ONL-10 | P1 | For a bandit layer, a user defines the actions, where the features are read (the layer, and how token positions are reduced to one vector), where the reward comes from, and the exploration rule: Thompson sampling, upper confidence bound, or none. |
| ONL-11 | P1 | For a bandit layer, each decision and each update is a step. At a decision the user sees, for every action, the expected reward, the uncertainty, the value drawn, which action was chosen and whether the choice was exploration. At an update the user sees how the reward changed the estimates. |
| ONL-12 | P1 | A bandit layer's snapshot includes its beliefs for every action, its counts, the state of its random source and its decision log. Replaying from a snapshot with the same inputs and rewards reproduces the same choices. |
| ONL-13 | P1 | When the layers that supply a bandit's features are retrained, its beliefs are rebuilt from the stored decisions using the new features. The rebuild is recorded on the timeline, and the old beliefs are not used after the features change. |
| ONL-14 | P2 | Shadow mode: a bandit layer decides and learns without its choice being used, and its recommendations are compared with what was actually done. |
| ONL-15 | P2 | A bandit can act as a gate or router: choosing whether an added block or adapter is active for an input, or which stage of a chain handles a request. |

Bandit layers are described in [Neural linear bandits on LLM layers](../design/neural-linear-bandits.md).

## Tuning (TUN)

| Id | Priority | Requirement |
|---|---|---|
| TUN-1 | P1 | A user can define failure rules for a run: loss not improving over N iterations, divergence, NaN, or quality lower than before a surgery. A tripped rule pauses the run and notifies the user. A failure rule is a health rule whose action is to pause (DSH-11). |
| TUN-2 | P2 | From a paused run, a user can start a tuning study: a reinforcement learning tuner that tries adjustments, each trial starting from a chosen snapshot. |
| TUN-3 | P2 | The tuner acts only within a set the user approves: learning rate, schedule, initialisation scale, optimiser settings, which addresses are trainable, layer size. |
| TUN-4 | P2 | The user defines the reward: one or more measures taken after a fixed number of iterations. |
| TUN-5 | P2 | A study has a budget in trials, time and cost, and stops when it is reached. |
| TUN-6 | P2 | Trials can run at the same time on different compute targets. |
| TUN-7 | P2 | Every trial is a branch on the timeline. A user can open any trial, step through it, and adopt the best one into the main line. |
| TUN-8 | P2 | A user can train chosen addresses directly against a reward signal in place of a supervised loss. |
| TUN-9 | P2 | A study can be paused, stepped trial by trial and stopped like any run. |
| TUN-10 | P1 | A study can use grid search or random search over hyperparameter ranges the user sets, on any run, failing or not. It has trials as branches, a budget and adoption of the best trial, like any study. |
| TUN-11 | P1 | A study can stop poor trials early. Trials are compared on validation error at points chosen when the study is set up, and continue by a chosen rule: the best share at each point continue, or a trial stops when it is worse than the median of earlier trials at the same point. |
| TUN-12 | P1 | A trial stopped early keeps its snapshot, is shown as stopped early and not as failed, with the point it reached, its rank there and the rule, and can be resumed. Trials are ranked only against others at the same point. The study reports the compute used against what running every trial to the end would have used. |
| TUN-13 | P2 | For a model fitted in one step, a study can stop early by fitting on a growing share of the training rows or number of folds. |
| TUN-14 | P1 | From a dataset version, a task and a split, a user can start an automatic comparison: the product runs the model catalogue's suggested set (the trivial baseline, a simple model and one or two stronger ones), each with a small search over its catalogue ranges, within a budget of time and cost, and places the best of each on the leaderboard with its noise. |
| TUN-15 | P1 | An automatic comparison shows its plan and estimated cost before it starts and lets the user change it. It never uses the test set. Every model it trains is an ordinary run that can be opened, stepped and continued. It marks results within noise of each other as tied, and lists what it did not try and why. |
| TUN-16 | P2 | An automatic comparison can also try preparation choices (scaling, encoding, polynomial terms) and a plain average of its best models. |
| TUN-17 | P1 | A study can use a search that learns from its earlier trials: after a set number of random trials, each new trial's settings are chosen from a model of the results so far. Each chosen trial shows why it was chosen (exploring or refining) and its predicted score with uncertainty beside the score it got. When a study is set up the product says, from the number of settings and the cost of a trial, whether random search would do as well. |
| TUN-18 | P1 | For any study a user can see how much each searched setting mattered: the share of the variation in score between trials that it accounts for, with a spread and a remainder for combinations and noise, and the score against each setting's value. The product states that the figures hold within the ranges searched and marks them as weak when trials are few. |
| TUN-19 | P1 | Any leaderboard, study or automatic comparison can be shown against a second measure: time per prediction on a named compute target, model size, or time or cost to train. The models that no other is both better and cheaper than are marked, and a user can set a limit on the second measure and rank only what meets it. |
| TUN-20 | P2 | A search can optimise two measures together and return the set of trials that no other beats on both. |
| TUN-21 | P2 | A study can be started from the results of an earlier study on the same model and split. |

## Gym (GYM)

Reinforcement learning, environments and Markov chains. Described in [The gym](../design/gym.md). In this group "agent" means a learner acting in an environment, "environment" means the world it acts in, and "chain" means a Markov chain.

| Id | Priority | Requirement |
|---|---|---|
| GYM-1 | P1 | A user can bring in an environment that follows the Gymnasium interface, by its id from an installed package or as the team's own code in a connected repository. Environment code runs only on runners. |
| GYM-2 | P1 | An environment is registered with a version that records its id, the package version, its settings, its wrappers, its time limit, its observation and action spaces, and its reward range where it declares one. |
| GYM-3 | P1 | When an environment is registered it is checked, and the results are shown and kept: its spaces; whether the same seed and actions give the same result; whether its state can be saved and restored; whether it can draw a frame; the time one step takes. |
| GYM-4 | P1 | A user can build a finite environment in the product as a table, without code: states, actions, the probability of each next state, rewards, start states and end states. A grid layout can be drawn as a quicker way to make one. |
| GYM-5 | P1 | A user can apply wrappers from a set list to an environment: a time limit, scaled or clipped rewards, normalised observations, stacked frames, repeated actions, recording. Wrappers are part of the environment's version. |
| GYM-6 | P2 | Many copies of an environment can run side by side in one run, and any one copy can be opened. |
| GYM-7 | P2 | A model of how the world moves, learned in the product or supplied, can be used as an environment. |
| GYM-8 | P1 | A user can build a Markov chain by naming states and entering the probability of moving from each to each, as a table or by drawing. A chain whose rows do not each add up to one is refused, with the row named. |
| GYM-9 | P1 | A user can step a chain one transition at a time from a chosen start, sample many paths, and see the probability of being in each state after each step. |
| GYM-10 | P1 | For a finite chain the product computes exactly, and marks as exact: the long-run distribution where one exists, the states that cannot be left, the expected number of steps to reach a chosen state, and which states can reach which. |
| GYM-11 | P1 | A user can add rewards and a discount to a chain, and see each state's value computed exactly. A user can add actions, making an environment under GYM-4. |
| GYM-12 | P2 | A chain's probabilities can be estimated from sequences in a dataset version, with the count behind each estimate and how sure it is. |
| GYM-13 | P2 | A user can fit and step a hidden Markov model. |
| GYM-14 | P1 | A user can create an agent from a template by choosing a method, an environment version, a model to approximate with, how it explores, the discount and the seeds. |
| GYM-15 | P1 | Exact methods (policy evaluation, policy iteration, value iteration) are available on table-built environments, and tabular methods that learn from experience (Monte Carlo, SARSA, Q-learning) on any finite environment. |
| GYM-16 | P1 | Value-based learning with function approximation is available for discrete actions (deep Q-network), with its replay buffer and its slowly updated copy of the model. |
| GYM-17 | P1 | Methods with stochastic policies are available: REINFORCE, advantage actor-critic and proximal policy optimisation. |
| GYM-18 | P1 | Methods with deterministic policies are available for continuous actions: deep deterministic policy gradient and its twin-critic refinement. The noise added to explore is separate from the policy. |
| GYM-19 | P1 | The model that approximates a value function or a policy is an ordinary model in the product. It is created from a template (a table; a linear model on tile-coded, polynomial or radial-basis features; a neural network) or brought in from the registry where its inputs and outputs fit. It has addresses, and can be inspected, frozen, given a new head and operated on like any model. |
| GYM-20 | P2 | Further methods are available (soft actor-critic, multi-step returns, prioritised replay), and a method can be added through the plugin interface. An agent trained elsewhere can be brought in as weights. |
| GYM-21 | P2 | An agent can learn from a dataset of logged experience without acting, and by imitating recorded behaviour. |
| GYM-22 | P2 | Environments with several agents are supported. |
| GYM-23 | P1 | An agent's run can be stepped by sweep, timestep, episode, update and iteration, and within a timestep by phase: observe, act, environment step, store, learn. Each method opens at the unit that suits it. |
| GYM-24 | P1 | At a timestep the user sees the observation; every available action with its value, or its probability, or for continuous actions the centre and spread; the action chosen and whether exploration chose it; the reward and running return; the value expected and its difference from what followed; and whether the episode ended or was cut short by a time limit, shown as different things. |
| GYM-25 | P1 | The environment is shown at every timestep: its rendered frame where it can draw one, and for a table-built environment its states as a grid or diagram with the current state marked. |
| GYM-26 | P1 | An episode can be opened to show reward at each timestep, the return from each, and the return, advantage or target being worked out backwards from the last timestep, one timestep at a time. |
| GYM-27 | P1 | For a finite environment, values and the policy are drawn on the states. Each update marks the entry it changed and by how much. A sweep of an exact method reports its largest change. |
| GYM-28 | P1 | Where a method keeps a replay buffer, the user can see how full it is and how old its contents are, and at any update the experiences that were drawn. |
| GYM-29 | P1 | Breakpoints can be set on a reward, the end of an episode, an episode cut short, a named state, a chosen action, and the difference between expected and received. The pass that chooses an action can be stepped layer by layer. |
| GYM-30 | P1 | Every source of randomness in an agent's run has its own seed, recorded with the run and held in every snapshot: the environment, action choice, exploration, replay sampling and starting weights. Where the environment repeats exactly (GYM-3), a run replayed from a snapshot does exactly the same again. |
| GYM-31 | P1 | An environment and a policy are each marked deterministic or stochastic. A stochastic policy can be run greedily. A deterministic policy's exploration noise is shown and can be switched off. Every result says which was used. |
| GYM-32 | P1 | An agent's run can be rewound to any snapshot where the environment's state can be saved; otherwise to any timestep by repeating the episode's recorded actions from its seed; otherwise to the start of an episode. The product states which applies to each environment. |
| GYM-33 | P1 | From a rewound timestep a user can branch by choosing a different action, or by drawing again from the environment or from the policy. |
| GYM-34 | P1 | From a saved point a user can have what follows played out many times and see the spread of outcomes. For a table-built environment the exact probabilities of the next states are shown. |
| GYM-35 | P1 | A run can be started as a group over several seeds. The group's results are shown as a middle value with its spread. A comparison between agents on fewer than three seeds each is marked as not enough to tell. |
| GYM-36 | P1 | Evaluation episodes run separately from training, at a set interval, on fixed seeds, with exploration off, and report average return with its spread, episode length, and the share of successes where the environment defines success. |
| GYM-37 | P1 | Return is shown against baselines: a random policy always, and the best possible where it can be computed. |
| GYM-38 | P1 | The quality of an approximation can be seen: in a finite environment, the learned value of each state beside its exact value with the error; in any environment, the value predicted at each timestep beside the return then received. |
| GYM-39 | P1 | In the playground a user can watch an agent act, continuously or step by step, switch between greedy and sampled actions, and take over and choose actions. |
| GYM-40 | P1 | An agent version records its environment version, wrappers, seeds, method settings and the evaluation it was judged on, with lineage like any model version. |
| GYM-41 | P1 | Default health rules exist for agents' runs, in the same form as every other health rule. |
| GYM-42 | P2 | Episodes can be recorded and exported, as frames and as the sequence of observations, actions and rewards. |
| GYM-43 | P1 | An agent's run is a run: the timeline, snapshots, branches, comparison, search and studies, pipelines with a gate on evaluation return, every compute target, and metered cost apply to it. |

## Predict and chat (INF)

| Id | Priority | Requirement |
|---|---|---|
| INF-1 | P0 | A user can submit inputs to any trained model, or any model at a pause point, and get predictions. |
| INF-2 | P0 | The prediction screen fits the model: class probabilities for a classifier, a value for a regression. |
| INF-3 | P1 | A user can chat with any generative language model, with the reply streamed as it is produced. |
| INF-4 | P1 | Predictions and chat can run in stepped mode: the user pauses at any token or layer and inspects, with the same controls as any run. |
| INF-5 | P1 | A user can choose which model version or snapshot to use, and compare two of them side by side on the same input. |
| INF-6 | P1 | A user can set generation options: temperature, length limit, system prompt. |
| INF-7 | P1 | A user can run predictions over a whole dataset as a job, with the results stored as an artifact. |
| INF-8 | P1 | Predictions and chat on a chain show the output of each stage. |
| INF-9 | P2 | A prediction or chat turn can be saved to an evaluation set or sent as feedback to an online learning layer. |
| INF-10 | P2 | Each registered model version can be given a stable API endpoint for predictions or chat, for integration and light use. |

## Prompts and retrieval (PRM)

Tuning what surrounds a language model: the prompt, and the passages retrieved for it. Described in [Prompt and retrieval tuning](../design/prompt-and-retrieval-tuning.md). This group is about the models and applications a user builds, not about the product's own assistant.

| Id | Priority | Requirement |
|---|---|---|
| PRM-1 | P1 | A prompt is a versioned object: a template with named variables, system text, examples, generation options and the model it is for. Each version records who made it and why, is never edited in place, and can be compared with another as text. |
| PRM-2 | P1 | A user can create an evaluation set for prompts as a dataset version: cases that give values for the prompt's variables and, where there is one, an expected answer or the facts an answer must contain. Cases can carry tags. |
| PRM-3 | P1 | A prompt version can be run over an evaluation set as a job, on a model version in the registry, a model the team serves, or an external connection. Every output is kept with its tokens, time and cost. |
| PRM-4 | P1 | Outputs can be graded by rules (exact match, required words, a pattern, valid structure, length), by overlap with the expected answer, by a judge model against a written rubric, and by a person. A run can use several graders, and every grade names its grader. |
| PRM-5 | P1 | For a judge model, a sample of cases is also graded by a person and the product shows how often the judge agreed and which way it erred. Grades from a judge whose agreement is unmeasured or low are marked wherever they appear. A judge's rubric is a prompt version. |
| PRM-6 | P1 | Two prompt versions on one model, or one prompt version on two models, can be compared on the same cases: each score with its noise, the difference with its noise, and the cases that got better, got worse and did not change. Each case opens side by side. |
| PRM-7 | P1 | Generation options, the number of examples and variants of a prompt can be swept as a study with a budget, showing the score against each setting with its noise. |
| PRM-8 | P1 | On a model the product runs, any case can be opened in stepped mode, token by token and block by block, with the layer views. |
| PRM-9 | P1 | A user can define a retrieval set-up: a document collection registered as a dataset version, how it is divided into chunks, the embedding model, the kind of search, how many passages are retrieved, optional reranking, and how many are placed in the prompt. A set-up is versioned, its index is built as a job, and the product says which changes need the index built again. |
| PRM-10 | P1 | Retrieval can be measured on its own, with no language model involved: for cases whose relevant passage is known, the share where it is among the first k retrieved, and its rank. |
| PRM-11 | P1 | With retrieval in place, answers are graded for whether they are supported by the passages given and whether they answer the question. Each failing case is attributed to one group: not retrieved; retrieved and not used; used and still wrong; other. |
| PRM-12 | P1 | A retrieval case can be opened: the query, the passages retrieved with scores and ranks, which of them were placed in the prompt, the answer and its grades. A user can mark the passage that should have been found. |
| PRM-13 | P1 | Retrieval settings can be swept as a study, showing both the retrieval measure and the answer score against each setting, with tokens and cost. |
| PRM-14 | P1 | A run on an external connection, including a judge model, obeys the project's setting for what may leave the installation (AST-21), and states before it starts what will be sent and where. Its cost is estimated before it starts, metered, and counted against budgets. |
| PRM-15 | P1 | A prompt version and a retrieval set-up can be registered with a model version and promoted together. A pipeline can evaluate a changed prompt or set-up and gate on its score and on the number of cases that got worse. |
| PRM-16 | P2 | The product can propose variants of a prompt, by rewording and by choosing examples from a pool, and search among them on the tuning part of the cases. |
| PRM-17 | P2 | An embedding model can be fine-tuned on pairs drawn from the project's own cases and compared on the retrieval measure. |
| PRM-18 | P1 | An evaluation set for prompts is divided into a tuning part and a held-out part. Comparisons and sweeps use the tuning part. Each use of the held-out part is asked for by name and recorded, as for a test set (DAT-8). |

## Assistant (AST)

| Id | Priority | Requirement |
|---|---|---|
| AST-1 | P1 | A question box sits at the top right of every screen. Typing a question opens a chat panel, which can be closed, pinned beside the content, or widened. The conversation continues as the user moves between screens. |
| AST-2 | P1 | The assistant is given the current project, screen and selection (run, cursor position, layer, version, chart). The panel shows what is attached. The user can remove it, or attach other things by mention. |
| AST-3 | P1 | A user can ask which kind of model to build for a problem, and which settings and parameters to use, and get a recommendation with reasons, alternatives and starting values, drawn from the project's own dataset profiles, runs, studies and leaderboards. |
| AST-4 | P1 | A user can ask what a term or setting means and how to do something, and get an answer drawn from scored passages of the product's documentation and glossary (AST-36), with links. |
| AST-5 | P1 | Every answer lists what it was based on. Any figure about the project in an answer was read through a tool in that conversation. |
| AST-6 | P1 | The assistant reads only through the published API, with the permissions of the user who is asking. Secret values and API tokens are never given to a model. |
| AST-7 | P1 | Charts, health statuses, errors, layers and rules offer "Ask about this", which opens the assistant with that thing attached. |
| AST-8 | P1 | A suggestion can be applied as a filled-in draft (a new run, a study, a rule, a hyperparameter change) that the user reviews before anything is started or saved. |
| AST-9 | P1 | Replies are streamed. The user can stop a reply, or a sequence of actions, at any time. |
| AST-10 | P1 | Conversations are kept per user and project, and can be reopened, renamed and deleted. |
| AST-11 | P1 | An administrator can add a connection to an OpenAI-compatible endpoint by address and model name, with a key if needed, and record whether it is local or external, how much text it takes, and whether it supports tool calls and streaming. A connection can be tested from settings. |
| AST-12 | P1 | An administrator can add a connection to a hosted model provider. Claude (Anthropic) and OpenAI are supported first. Its key is stored as a secret. Such a connection is marked external. |
| AST-13 | P1 | For each assistant task (route, answer, call tools, plan, advise, diagnose, draft, summarise, score documentation), settings name the connection that performs it and a fallback. Defaults are set for the installation, can be changed per project, and each user can choose from what the project allows. One connection can be chosen for everything. |
| AST-14 | P1 | Each assistant task and each agent has a check set of requests with known good results. A connection can be run against it from settings, and its pass rate and speed are shown beside it before it is assigned. |
| AST-15 | P1 | Every tool call a model produces is checked against the tool's definition and the user's permissions before it runs. A call that fails the check is never run; it is retried once, then passed to the fallback, then reported. |
| AST-16 | P1 | When the assigned connection does not answer in time, the fallback is used and the reply says so. When no connection is set up, the question box says what is needed. The rest of the product is unaffected. |
| AST-17 | P1 | The assistant has a plan mode, in which it reads and writes a plan but proposes no actions, and an act mode, in which it proposes actions one at a time. |
| AST-18 | P1 | A proposed action is shown before it runs: what will be done, to what, with which values, where, and what it may cost. It runs only when the user approves it, and the user can edit it first. |
| AST-19 | P1 | A user can set approval by class of tool: reading and showing need none; controlling a run and making changes ask unless set to automatic; anything that spends money or cannot be undone always asks. |
| AST-20 | P1 | Actions taken through the assistant are in the audit log and on the timeline as done by the assistant on behalf of the user, linked to the conversation, and can be undone from the conversation wherever the product can undo them. |
| AST-21 | P1 | Each project sets what may be sent to external connections: nothing; names and numbers; or samples of data and model outputs too. The default is nothing. Every reply shows which connection wrote it and marks an external one. |
| AST-22 | P1 | Text returned by tools (dataset rows, logs, model outputs, documents) is treated as data and is never followed as an instruction. |
| AST-23 | P1 | Text used, time and cost are recorded per reply, and shown per connection, project and user. A project can set a budget for external connections, and external use stops when it is reached. |
| AST-24 | P2 | A project can keep notes for the assistant (conventions, preferred model families, things not to do), which are given to it in every conversation in that project. |
| AST-25 | P2 | The assistant can be asked to watch a run and report in the conversation when a condition is met. |
| AST-26 | P2 | The product's tools are offered over a standard tool protocol, so that an assistant outside the product can use them with a user's API token. |
| AST-27 | P2 | A language model built in the product and served at an endpoint can be registered as a connection. |
| AST-28 | P2 | A conversation can be shared with the members of its project. |
| AST-29 | P1 | The assistant works as a set of agents: a router, and four specialists for building models, for CI/CD, for questions about the project's models and setup, and for documentation. Each agent has its own instructions and is offered only its own tools. |
| AST-30 | P1 | Every question goes first to the router agent, which hands it to one specialist. Each reply names the agent that wrote it. When the router cannot tell, it asks the user one clarifying question. |
| AST-31 | P1 | The user can choose an agent in place of the router's choice. An agent can hand the conversation to another; the hand-over is shown, and the next agent receives a summary of what was done. |
| AST-32 | P1 | The model builder agent, beyond the advice in AST-3, sets up what it recommends as proposed actions: a run, a study, a surgery plan, a hyperparameter change, a breakpoint or a rewind for a failing run. |
| AST-33 | P1 | The pipelines agent drafts a build and a pipeline definition with triggers and gates from a description, validates it, explains a failed gate, and proposes running a pipeline and promoting a version. Running and promoting always ask for approval. |
| AST-34 | P1 | The models and setup agent answers questions about what exists in the project, how a model version is doing (health, drift, comparison with another version), and how compute targets, settings and the assistant itself are set up. It proposes nothing that changes a model. |
| AST-35 | P1 | The documentation (user documentation, glossary, health rule descriptions, API reference) is split into passages and indexed by words and, where a connection that produces embeddings is set, by meaning. The index is rebuilt on upgrade and matches the installed version. Settings show which kind of index is in use. |
| AST-36 | P1 | For a question, candidate passages are given a relevance score. Only passages above a set score are brought in, best first, up to a limit on length. The answer lists the passages used with their scores. When none passes, the agent says the documentation does not cover the question. |
| AST-37 | P1 | Per project, each specialist agent can be switched off and can be given a connection of its own, which overrides the task assignment for that agent. |
| AST-38 | P2 | A project can add its own documents to the index. They are indexed by an external connection only if the project's external setting allows it. |
| AST-39 | P2 | A project can define an agent of its own: instructions, a subset of the tools, and a connection. The router is told about it. |
| AST-40 | P1 | Asked which model to use, the model builder agent answers from the model catalogue and the dataset's profile with a short list: a baseline, a first choice and an alternative, each with a reason tied to a fact about the data, and what it would not use and why. It says that the leaderboard decides. |
| AST-41 | P1 | Asked about a trained model, the model builder agent reads its training and validation errors, its tuning view and its learning curve, gives the bias and variance reading with its figures, and offers the next step as a draft: a stronger or weaker penalty, a sweep of one parameter, a simpler or more flexible model, or more data. |
| AST-42 | P1 | The model builder agent can propose a split for a dataset, with the method chosen from its profile and the reason, and can explain the warnings on a split. |
| AST-43 | P1 | The assistant can draft the prose of a model card's person-owned fields or of an experiment report from the project's records. The draft is marked as a draft, every figure in it links to the record it was read from, and it is saved only when a person reviews it. |
| AST-44 | P1 | The model builder agent can read a learning-rate finder's result, a run's gradient sizes, an error browser's worst cases and segments, and a sensitivity measurement, and propose as drafts a rate and schedule, a clipping threshold, what to look at next, or a compression plan. Text inside cases is treated as data (AST-22). |
| AST-45 | P1 | The model builder agent can read a study's importance of settings, a profile, a calibration chart and cost curve, and the result of a concept probe, explain each with its cautions, and propose the next step as a draft. |

The assistant is described in [The assistant](../design/assistant.md). It is separate from chat with a user's own model, which is INF-2.

## Compute (CMP)

| Id | Priority | Requirement |
|---|---|---|
| CMP-1 | P0 | A job can run as a local process on the server's machine. |
| CMP-2 | P0 | The compute target is chosen when a job is submitted. The job definition is otherwise the same on every target. |
| CMP-3 | P1 | A job can run in a container on the local machine or on a container host. |
| CMP-4 | P1 | A job can run in a container cluster. |
| CMP-5 | P1 | A job can run on a remote virtual machine the user has registered. |
| CMP-6 | P1 | A job can run on compute that the backend provisions on demand in the user's cloud account and releases afterwards. |
| CMP-7 | P1 | Stepping, inspection, snapshot and rewind work on every compute target. |
| CMP-8 | P1 | Snapshots from any target are kept in the artifact store, and a run can be restored on a different target from where it started. |
| CMP-9 | P1 | Parking: a run left paused on paid compute beyond a set idle time is snapshotted and its compute released. Resuming restores it. |
| CMP-10 | P1 | If compute is lost (crash, pre-emption), the run can be restored from its last snapshot, and the user is told how many iterations were lost. |
| CMP-11 | P1 | A job states the resources it needs (CPU, memory, GPU type and count) and waits in a queue when they are not available. |
| CMP-12 | P1 | A runner reads datasets directly from storage it can reach. Training data does not pass through the server. |
| CMP-13 | P1 | Usage and cost are reported per run and per project, with budgets that pause or stop jobs. Detailed in the BIL group. |
| CMP-14 | P2 | One run can use several GPUs on one machine. |

## Pipelines (PIP)

| Id | Priority | Requirement |
|---|---|---|
| PIP-1 | P1 | A build is a complete, reproducible definition of a job: code reference, model spec, dataset version, environment, parameters and resource needs. |
| PIP-2 | P1 | The backend builds, or accepts, an environment image holding the runner, the dependencies and the user's code, and records its identity. |
| PIP-3 | P1 | A pipeline is a sequence of stages (for example prepare, build, train, evaluate, gate, register, promote) defined in a file kept with the project. |
| PIP-4 | P1 | A pipeline can be triggered by hand, by a source change, on a schedule, by a new dataset version, or by a new version of another model. |
| PIP-5 | P1 | A gate checks a condition and stops the pipeline if it fails: a measure against a threshold, a comparison with the currently promoted version, a replay check, or a user-defined check. |
| PIP-6 | P1 | A gate can require a person's approval. |
| PIP-7 | P1 | Model versions carry a stage label (for example development, staging, production). Promotion moves the label and records who, when and why. |
| PIP-8 | P1 | Any training stage of a pipeline run can be opened in the frontend and paused, stepped and inspected. A pipeline can be set to wait for a person when a breakpoint or failure rule trips. |
| PIP-9 | P1 | Every pipeline run keeps its logs, stage timings, artifacts and gate results. |
| PIP-10 | P2 | On promotion, the model or its image is delivered to a configured destination for the user's serving platform. |
| PIP-11 | P2 | A previous version can be promoted again in one action. |

## Cost and billing (BIL)

| Id | Priority | Requirement |
|---|---|---|
| BIL-1 | P1 | Usage is metered for everything that can cost money: compute time by target and resource (including while paused), storage held, data transferred where it is reported, and tokens in and out per assistant connection. Each record names the tool that caused it, the service that charges, the project, the user, and the run, study, pipeline run or conversation. |
| BIL-2 | P1 | Prices are fetched from the provider's own API wherever one is published: Google Cloud, AWS and a node provider first, for the machine types, regions and storage the product uses. They are refreshed on a schedule and on request. Other prices are entered by hand. Each price records its source, the date it took effect, and when it was last fetched or confirmed. An administrator can set an adjustment on a service for negotiated rates. |
| BIL-3 | P1 | Estimated spend is usage multiplied by the price in force when the usage happened. A later price change does not alter recorded spend. Usage with no price is shown as unpriced, with its quantity, not as zero. |
| BIL-4 | P1 | Every spend figure is labelled as an estimate, and the billing dashboard states what is not included: credits, discounts, taxes, and charges the product did not cause. |
| BIL-5 | P1 | Before a run, study, pipeline run, batch job, endpoint or spending assistant action is started, the user sees an estimate of its cost and duration as a range, with what it was worked out from. Where there is too little to go on, the product says so and gives the rate alone. |
| BIL-6 | P1 | While something that costs is running or paused on paid compute, its spend so far and projected total are shown wherever it is shown. |
| BIL-7 | P1 | A forecast of spend to the end of the billing period is shown for each project and in total, as a range, against the budget. |
| BIL-8 | P1 | A billing dashboard shows, for a chosen time range: estimated spend, the change against the previous range of equal length, the forecast for the current billing period, and budget remaining. |
| BIL-9 | P1 | The billing dashboard has a stacked bar chart of spend over time, one bar per period, stacked either by tool or by service as the user chooses, with a legend, the amount of every segment on hover, and a table view of its numbers. |
| BIL-10 | P1 | The period of the chart and table can be set to hour, day, week, month or year. Changing it keeps the range and filters. The period still in progress is marked as incomplete. |
| BIL-11 | P1 | The chart and table can be compared with the previous range of equal length, and by month with the same months a year earlier. |
| BIL-12 | P1 | Beneath the chart, a table shows the same range, aggregate and filters broken down by tool and service: usage with its unit, estimated spend, share of the total, and change against the previous range, with a total. It can be grouped by tool or by service, sorted by any column, shown with one column per period, and exported. |
| BIL-13 | P1 | The chart and table share filters: project, user, compute target or connection, and billing account. |
| BIL-14 | P1 | From any segment of the chart or row of the table, a user can open the runs, studies, pipeline runs and conversations that caused that spend, ranked by spend. |
| BIL-15 | P1 | A budget can be set for a billing period on the installation, a project, a tool, a service, a billing account or a user. Alerts are raised at set shares of the budget (50%, 80% and 100% by default) and when the forecast passes it. At 100% the budget's setting applies: notify only, refuse new starts, or pause running jobs at the next boundary with a snapshot. |
| BIL-16 | P1 | Billing settings hold the day the billing period starts, the currency, the price list, the budgets, and who is told of budget and spend alerts. |
| BIL-17 | P1 | Billing settings hold the billing accounts that are charged: a name, the service, the account's identifier, the stored credential it uses, and the projects that charge to it. Spend can be shown per billing account. |
| BIL-18 | P1 | Billing is visible according to role: an administrator sees everything, a project administrator sees their project, and other users see their own spend and the estimates for what they start. Whether editors see project totals and each other's spend is a project setting. |
| BIL-19 | P1 | Usage and spend records can be exported, and are kept for a period set in the retention rules. |
| BIL-20 | P1 | Billed amounts are brought in from cloud providers (Google Cloud, AWS, the node provider) and shown beside the estimate by period, service and item, with the difference and the date they are billed through. The dashboard can show estimated, billed, or both. |
| BIL-21 | P2 | For a model version, a user can see what it cost to produce: the runs, studies and pipeline runs in its provenance. |
| BIL-22 | P2 | A spend report can be sent on a schedule to chosen people. |
| BIL-23 | P1 | Usage and cost reports are brought in from hosted model providers (Claude and OpenAI first) and shown beside the estimate, as for cloud providers. Where a model's price was entered by hand, the product shows the price the billed amount implies. |
| BIL-24 | P1 | Everything the product starts on a provider is labelled with its project and run, so that billed lines can be matched to the product's records. Billed lines that cannot be matched are shown separately as not started by the product. |
| BIL-25 | P1 | A team can add fixed costs of its own, such as shared hardware: a name, an amount, a period (monthly, yearly or once), start and end dates, and the service it belongs to, which may be one the team names. |
| BIL-26 | P1 | For each fixed cost the team chooses how it is counted: not spread, as its own line; spread among jobs by the resource-hours they used, with unused capacity shared out or shown separately; spread among projects by shares the team enters; or as a rate per resource-hour the team sets. The dashboard can include or leave out fixed costs, and says which choice is in use. |

Usage on shared hardware is metered whatever is chosen in BIL-26, and can be exported (BIL-19) for a team that does its own allocation. The product does not take payments, hold card numbers or issue invoices. The design is in [Cost and billing](../design/cost-and-billing.md). Budgets for projects (CMP-13), studies (TUN-5) and the assistant's hosted models (AST-23) are met through BIL-15.

## Registry (REG)

| Id | Priority | Requirement |
|---|---|---|
| REG-1 | P0 | The backend keeps metadata for projects, models, model versions, runs, snapshots and lineage. |
| REG-2 | P0 | Measures such as loss are recorded per step and kept with the run. |
| REG-3 | P1 | Datasets are registered by reference with a version. Every run records the dataset version it used. |
| REG-4 | P1 | For any model version, the registry gives full provenance: code, spec, data, environment, compute target, parent model, surgeries and tuning trials. |
| REG-5 | P1 | A user can search and filter models and runs by name, tag, measure and status, and compare runs side by side. |
| REG-6 | P1 | Artifacts (snapshots, exports, evaluation outputs, logs) are kept in an artifact store with retention rules. |
| REG-7 | P1 | Every action that changes state is written to an audit log with who, what and when. |
| REG-8 | P2 | Project metadata can be exported and imported. |

## Governance (GOV)

Model cards, experiment reports, fairness and safety checks. Described in [Governance](../design/governance.md).

| Id | Priority | Requirement |
|---|---|---|
| GOV-1 | P1 | Every model version has a model card, drafted when the version is registered from what the product holds: what the model is, its lineage, its training data and split with their warnings, its results with noise and the trivial baseline, its results by group, its safety checks, its limits and health, and who approved it. |
| GOV-2 | P1 | Fields that only a person can write (intended use, uses it is not for, known limitations, who to ask) are marked as such, and every field shows whether the product or a person filled it and who. A card with a required field empty is marked incomplete and says which. |
| GOV-3 | P1 | A card is versioned with its model version and frozen when the version is promoted; later facts are added in a dated section. A card can be exported as a document and as a structured file. A project can define its own template and required fields. |
| GOV-4 | P1 | A pipeline gate can require a complete card, group differences within the project's limits, and safety checks at or above their floors and not lower than the parent's beyond noise. |
| GOV-5 | P1 | A user can assemble an experiment report from chosen runs, a study, an automatic comparison or a comparison of prompts: the question, the set-up, what was tried, the results with noise and ties marked, charts with their table views, what was not tried, and a conclusion. Every figure is a reference to a recorded value and links to it; none is typed. |
| GOV-6 | P1 | A report is fixed at a moment and shows values as they were then. If a run it cites has since been continued, changed or deleted, the report says so beside the figure. A report can be shared in the project, commented on and exported. |
| GOV-7 | P1 | A project can name the columns that define groups. For any evaluation the measures are shown by group with each group's size and noise: for classification the share predicted positive, the share of real positives found, the share of real negatives wrongly flagged, precision and calibration; for regression the average error and the average signed error. |
| GOV-8 | P1 | Differences between groups are shown as gaps and ratios with their noise. A group too small to measure is shown and marked, not hidden. Two group columns can be crossed. |
| GOV-9 | P1 | A project can set limits on chosen differences between groups. A limit is a health rule and can be a gate. Wherever limits are set, the product states that the common definitions of fairness cannot in general all be met at once, and it does not choose between them. |
| GOV-10 | P1 | A group column can be marked for evaluation only, so that it is kept out of a model's features and remains available to the breakdown. Who may see results by group is set by role. Group columns are not sent to an external connection unless the project's setting allows data to leave. |
| GOV-11 | P1 | Safety checks can be run on a generative model: suites of cases with graders, covering refusal of harmful requests, resistance to instructions planted in supplied text, and not repeating personal data. The result is the share passed per suite with its noise, and the failing cases. |
| GOV-12 | P1 | Safety checks on a model version are shown against the same checks on its parent, after fine-tuning, surgery or compression, with each change stated as within or beyond noise. |
| GOV-13 | P1 | A project can add its own suites and cases. Each built-in suite states its size and source. A result is worded as cases passed in a named suite and is never presented as proof that a model is safe. The product warns when a training dataset overlaps a suite. |
| GOV-14 | P1 | For a predictive model, the product can check how often a prediction changes under small changes to the input (a number moved slightly, a value missing, a category not seen in training) and, where the model uses a group column, when that column alone is changed. |
| GOV-15 | P2 | A user can try a remedy for a difference between groups, such as reweighting the training rows, and see its effect on the differences and on overall quality side by side. |
| GOV-16 | P2 | A card can require named sign-offs by role, and an administrator can see a register of the model versions in use across projects with the state of each card. |

## Security (SEC)

| Id | Priority | Requirement |
|---|---|---|
| SEC-1 | P0 | In single-machine mode the server accepts connections from the local machine only and needs no sign-in. |
| SEC-2 | P0 | User model code runs only inside runners, never inside the server process. |
| SEC-3 | P1 | On a shared server, users sign in (the SGN group) and have a role per project: viewer, editor or administrator. |
| SEC-4 | P1 | Automation uses API tokens with limited scope. Each token has an owner and an expiry, is listed with when it was last used, and can be revoked. |
| SEC-5 | P1 | Runners prove their identity to the server, and traffic between them is encrypted. |
| SEC-6 | P1 | Credentials are stored as secrets and never appear in the frontend or in logs. The kinds are listed in SEC-13. |
| SEC-7 | P2 | Sign-in can be delegated to an organisation's identity provider. |
| SEC-8 | P1 | In single-machine mode, secrets are kept in the operating system's keychain (macOS Keychain, Windows Credential Manager, the Secret Service on Linux). Where no keychain is available, they are kept in an encrypted file unlocked by a key supplied when the server starts. |
| SEC-9 | P1 | On a shared server, secrets are kept in an encrypted store held by the server, with the encryption key kept outside the metadata database. A user's own key for a hosted service is kept there too, tied to that user. |
| SEC-10 | P2 | Secrets can instead be kept in an external secret manager built for machines: a cloud provider's, or a self-hosted vault. |
| SEC-11 | P2 | A secret can be fetched by a command an administrator configures, so that a password manager's command-line tool can be the source. Not a recommended default. |
| SEC-12 | P1 | For each secret, settings show its name, where it is kept, what uses it and when it was last used. A secret can be replaced, and moved from one store to another, without ever being displayed. |
| SEC-13 | P1 | Secrets have kinds, covering everything needed to build, train, store and monitor models: cloud and compute credentials; model and artifact storage credentials; data source credentials; hosted model credentials; API credentials for other services; monitoring and alert credentials; price and billing access; and general named values. Each kind has its own fields, can be tested from settings, and states the least permission it needs. A credential that reads billing is separate from one that starts compute. |

## Sign-in and sessions (SGN)

| Id | Priority | Requirement |
|---|---|---|
| SGN-1 | P1 | The server does not serve the frontend or the API to any other machine until sign-in is set up and an administrator exists. Accepting connections from runners on other machines does not open either to people. |
| SGN-2 | P1 | A user can sign in with Google. The installation uses a Google sign-in client the team registers itself. An administrator limits sign-in to named organisation domains, to invited addresses, or both. |
| SGN-3 | P1 | A user can sign in with an email address and a password. An administrator can switch this off. Passwords must meet a minimum length, are refused if known to be breached, and are never stored in a readable form. |
| SGN-4 | P1 | Accounts are created by invitation or by a domain rule. The first administrator is created when a shared server is set up. A new account has no access to any project until it is given a role. |
| SGN-5 | P1 | Before sign-in, the product shows only the installation's name and the ways to sign in. A failed sign-in does not reveal whether the account exists. Repeated failures are slowed and then lock the account for a time, and the account's owner and an administrator are told. |
| SGN-6 | P1 | A user can set up a second step: codes from an authenticator app, or a passkey or security key. Recovery codes are shown once at set-up. Codes by text message are not offered. |
| SGN-7 | P1 | An administrator sets the second-step policy: who must have one (everyone, administrators, chosen projects); whether Google's own second step is accepted for people who sign in with Google or the product's is required as well; whether a device can be remembered and for how long; and whether a new account must set one up before doing anything. |
| SGN-8 | P1 | A user who has lost their second step can sign in once with a recovery code and set up a new one. Otherwise an administrator resets it, which is recorded. Setting up a shared server gives the first administrator recovery codes. |
| SGN-9 | P1 | Sensitive actions ask the user to verify again if they last did so longer ago than a set time: changing sign-in or session policy; adding, replacing, moving or deleting a secret; changing billing accounts, hand-entered prices or budgets; changing roles or membership; creating an API token; promoting or delivering a model or approving a gate; deleting a model, a dataset version or snapshots in bulk; ending another user's sessions. The assistant cannot satisfy this on a user's behalf. |
| SGN-10 | P1 | An administrator sets how long a session may be idle and how long it may last in all. |
| SGN-11 | P1 | A user can see each of their sessions (device and browser, approximate place, when it started, when it was last active, and which is the current one), their recent sign-ins and failed attempts, and can sign out of any session or of all others. |
| SGN-12 | P1 | An administrator can end any user's sessions and disable an account. A user's other sessions end when their password or second step changes, and all end when the account is disabled or no longer meets policy. |
| SGN-13 | P1 | A change to a user's role or membership takes effect on their next action, without waiting for their session to end. |
| SGN-14 | P1 | When a session ends while a user is working, they sign in again in place. The screen, the selection, drafts not yet applied and the open assistant conversation are as they were, provided the same user signs in. Runs, pipelines and paused runs are unaffected by any session ending. |
| SGN-15 | P1 | Every sign-in, failed sign-in, sign-out, second-step set-up or reset, lock, session ended by someone else, and change to sign-in policy is in the audit log with who, when and from where. A user is told when their account signs in from a device it has not used before. |
| SGN-16 | P2 | Accounts can be created and removed automatically from an organisation's identity provider. |
| SGN-17 | P2 | Sign-in can be switched on in single-machine mode. |

Sign-in is described in [Sign-in and sessions](../design/sign-in-and-sessions.md). Sign-in through other identity providers is SEC-7. Roles are SEC-3, API tokens SEC-4, and runner identity SEC-5.

## Dashboard (DSH)

| Id | Priority | Requirement |
|---|---|---|
| DSH-1 | P1 | A project dashboard shows the current state at a glance: runs by status, items needing attention, latest builds, models by stage, compute in use and, where recorded, cost. |
| DSH-2 | P1 | Run charts show any recorded measure over steps, with several runs, branches or trials overlaid. Measures on different scales are drawn in separate charts on a shared horizontal axis, with markers for snapshots, changes and tripped rules. |
| DSH-3 | P1 | Every live run has a health status (healthy, warning, failing, unknown) derived from its failure rules and health signals, shown with the reason. |
| DSH-4 | P1 | For each pipeline, the dashboard shows the latest result, the stage or gate that failed, recent history, success rate and duration trend. |
| DSH-5 | P1 | Each promoted model version has a health status from rules the user can set: key measures against the previous version and over time, data drift, calibration, and time since last evaluated. |
| DSH-6 | P1 | System health is shown: server and runner connections, queue length, parked and lost runs, storage used, and step delay. |
| DSH-7 | P1 | When a status worsens to warning or failing, the user is alerted in the product, and the alert links to where it can be acted on. |
| DSH-8 | P1 | Every tile and chart links to the screen where the user can act. A project and time-range filter applies to the whole dashboard, and it updates live. |
| DSH-9 | P1 | Every chart has a table view and exact values on hover. Status is never shown by colour alone. Series colours are checked for colour-blind readers before release. |
| DSH-10 | P2 | A user can arrange a dashboard, choose which measures it shows, and save the view. |
| DSH-11 | P1 | Every health rule has the same form: a signal, a warning limit, a failing limit, a window, a warm-up and an action. Built-in default rules exist for training runs of each model family, added layers, online learning and bandit layers, pipelines, model versions, data and the system. |
| DSH-12 | P1 | Limits can be overridden for a project, for a model, pipeline or dataset, and for a single run. The most specific setting wins, and every change is written to the audit log. |
| DSH-13 | P1 | A status changes only after the condition has held for the rule's window, and recovers only after it has been clear for the same window. Rules about progress do not apply while a run is paused. Before warm-up ends, or when a check is overdue, the status is unknown. |
| DSH-14 | P1 | One alert is raised per change of status, not per check. A user can acknowledge an alert or mute it for a set time; both are recorded, and a muted thing still shows its true status. |
| DSH-15 | P1 | A rule can be put in observe mode, in which it is evaluated and recorded but raises no alert and takes no action. New rules and limits start in observe mode. |
| DSH-16 | P1 | For any status, present or past, a user can see which rule set it, the value, the limit in force at the time, and when. |
| DSH-17 | P1 | A project can define new rules without code: what the rule applies to, a signal from anything the product records, what it is compared with, a condition, limits, a window and warm-up, and an action. |
| DSH-18 | P1 | Before a rule is saved, it can be tried against the project's recorded history, and the product shows how often it would have tripped and on what. |
| DSH-19 | P1 | A rule that pauses, suspends, stops or starts something can be created or activated only by an administrator or by the owner of the thing it acts on. Rules that only notify need the editor role. |
| DSH-20 | P2 | A set of rules can be exported from one project and brought into another, and can be kept in a file with the project. |
| DSH-21 | P1 | Limits on a model version's key measure are worked out for that model: from the noise in the measure and from the smallest change that matters, which has a default by kind of measure and can be set per model. The product shows how each limit was derived, and warns when an evaluation set is too small to detect the smallest change that matters. |

The dashboards and their chart rules are described in [Dashboard design](../design/dashboard.md). The default rules and their limits are in [Health rules and limits](../design/health-rules.md).

## Interfaces (INT)

| Id | Priority | Requirement |
|---|---|---|
| INT-1 | P0 | Every capability is available through the backend API: requests for control, and a live stream for run events. |
| INT-2 | P0 | The React frontend provides the workspace: model graph, step controls, inspector, timeline and prediction panel. |
| INT-3 | P1 | The frontend covers each further capability as it is delivered: compute, pipelines, registry, chat, surgery, comparison, chains, online learning, tuning. |
| INT-4 | P1 | The frontend uses only the published API, and that API has a reference document. |
| INT-5 | P2 | A Python client and a CLI wrap the API for notebooks and scripts. |
| INT-6 | P2 | Third parties can add framework adapters, compute providers, probes, step units, model templates and gates through a plugin interface. |
| INT-7 | P2 | Runs recorded in another experiment tracker can be brought in with their settings and measures, read-only and marked as imported, so that they appear in comparisons, leaderboards and reports. |

## Non-functional requirements (NFR)

| Id | Priority | Requirement |
|---|---|---|
| NFR-1 | P0 | Non-invasive: a model that runs in plain PyTorch runs under EpochMirror without edits to its code. |
| NFR-2 | P0 | Your infrastructure: model data, training data and usage data stay on machines and accounts the user has configured. Nothing is sent to us. |
| NFR-3 | P0 | Crash safety: a failure during a snapshot never corrupts existing snapshots. |
| NFR-4 | P0 | Single-machine mode: the server, a local runner and the frontend start with one command on Linux or macOS, with no cloud account, on CPU, CUDA or Apple silicon GPUs. |
| NFR-5 | P1 | Overhead: a run with no probes, watches or breakpoints is at most 5% slower than the same run in the native framework. To be validated by benchmark. |
| NFR-6 | P1 | Remote responsiveness: a step on a remote runner returns its summary within 300 milliseconds beyond the compute time of the step itself. To be validated by benchmark. |
| NFR-7 | P1 | Resilience: restarting the server does not stop runs. A runner that loses its connection pauses at the next boundary, keeps its state, and reconnects. |
| NFR-8 | P1 | Target parity: the same build gives the same results on any compute target with the same class of hardware. |
| NFR-9 | P1 | Scale: models up to about 1 billion parameters can be snapshotted and rewound. Larger models are a stretch goal. |
| NFR-10 | P1 | Every public operation has documentation and automated tests. |
| NFR-11 | P1 | Errors name the address, the cursor position and the reason. |

## Traceability

Each module README in the skeleton lists the requirement ids it is responsible for. A requirement with no owning module, or a module with no requirements, is a gap to resolve during review.

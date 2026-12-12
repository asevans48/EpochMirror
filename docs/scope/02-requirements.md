# 02 — Requirements

Status: Draft for review
Last updated: 2026-12-12

Each requirement has an id, a priority and a statement that can be tested.

**Priorities**

- **P0**: first release (MVP)
- **P1**: required for the full product described in the vision
- **P2**: valuable, but the vision holds without it

Terms such as run, runner, cursor, address, snapshot and compute target are defined in [04 — Glossary](04-glossary.md). The phase in which each requirement is delivered is in [05 — Roadmap](05-roadmap.md).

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
| EVL-9 | P2 | Measures can be broken down by segment of the data, to find groups for which the model does worse. |
| EVL-10 | P2 | A user can chart a measure against the amount of training data used. |
| EVL-11 | P1 | For every key measure of a model, the noise in it is estimated (by resampling the evaluation set, from the spread across folds, or from repeated runs) and shown with the value. |

## Data (DAT)

| Id | Priority | Requirement |
|---|---|---|
| DAT-1 | P1 | When a dataset is registered, a profile is computed: for each column its type, share missing, range and distribution, and for the target the balance of classes. |
| DAT-2 | P1 | A user can compare two dataset versions, or training data and recent prediction inputs, column by column, with a drift score for each. |
| DAT-3 | P1 | Fitted preprocessing steps (scaling, encoding categories, filling missing values) are fitted on the training split only, stored with the model, and applied identically wherever the model predicts. |
| DAT-4 | P1 | Data checks can be used as pipeline gates: expected columns and types present, missing values within limits, drift within limits. |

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
| CMP-13 | P2 | Usage and cost are reported per run and per project, with budgets that pause or stop jobs. |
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

## Security (SEC)

| Id | Priority | Requirement |
|---|---|---|
| SEC-1 | P0 | In single-machine mode the server accepts connections from the local machine only and needs no sign-in. |
| SEC-2 | P0 | User model code runs only inside runners, never inside the server process. |
| SEC-3 | P1 | On a shared server, users sign in and have a role per project: viewer, editor or administrator. |
| SEC-4 | P1 | Automation uses API tokens with limited scope. |
| SEC-5 | P1 | Runners prove their identity to the server, and traffic between them is encrypted. |
| SEC-6 | P1 | Credentials for compute targets and data sources are stored as secrets and never appear in the frontend or in logs. |
| SEC-7 | P2 | Sign-in can be delegated to an organisation's identity provider. |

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

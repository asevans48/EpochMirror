# 01 — Scope

Status: Draft for review
Last updated: 2026-12-12

This document sets the boundary of the product: what it covers, what it does not, and what the first usable version contains. Individual requirements are in [02 — Requirements](02-requirements.md).

## Two applications

| Application | What it is | What it owns |
|---|---|---|
| Backend | A self-hosted server, plus the runners it launches on compute targets | Model builds, job placement, stepping and inspection, snapshots, CI/CD pipelines, metadata, predictions and chat |
| Frontend | A React web application | Everything the user sees and does |

The frontend talks only to the backend's API. Nothing in the frontend runs a model.

The backend has two parts. The **server** coordinates and keeps records. A **runner** is the process that sits next to a model and executes it. The server starts runners wherever the job is sent: on the same machine, in a container, on a virtual machine or in the cloud. See [03 — Architecture](03-architecture.md).

## Capability areas

| Area | Summary | Requirement group |
|---|---|---|
| Home | The landing screen: models from the user's chosen repositories, errors, and what is building | HOM |
| Repositories | Source repositories connected to projects, from which models are found | REP |
| Build | Create models from templates, specs or existing code, including LLMs from scratch. A catalogue describes every built-in model and what it suits. Diffusion models are among them. | BLD |
| Run control | Start, pause, resume, stop and step runs | RUN |
| Inspect | Read and record internal state, with views that fit the model: feature maps for convolutional layers, state through time for recurrent layers, coefficient paths for penalised linear models. Experiments that ask questions of a model: concept probes, steering, activation patching and the loss landscape | INS |
| Timeline | Snapshot, rewind, branch and compare | TML |
| Surgery | Change a model's structure in place, including replacing its head | SRG |
| Train | Train from scratch, pretrain and fine-tune. A learning-rate finder, schedules drawn in advance, and gradient clipping that can be seen. A profiler, mixed precision, a batch-size finder and gradient accumulation | TRN |
| Compression | Quantisation, pruning and distillation, each with a before and after on quality, size and speed, and sensitivity by layer | CPR |
| Evaluate | Measures, diagnostic charts, cross-validation, explanations, leaderboard. The bias and variance trade-off made visible: training against validation error, the tuning view, the learning curve. An error browser: the cases a model gets wrong, the segments where it does worst, and labels that are probably wrong. Calibration, a threshold chosen from costs, dependence curves and what-if | EVL |
| Data | A creator for training, validation and test sets with checks and a protected test set; dataset profiles, drift, fitted preprocessing; remedies for a rare class, augmentation with a preview, a check for leaking features | DAT |
| Drift | How a model's inputs, outputs, performance, behaviour and internals change over time | DRF |
| Cross-model | Compare models and move state between them | XMD |
| Chains | Connect models so one feeds the next | CHN |
| Online learning | A layer that keeps learning from feedback while the model is in use | ONL |
| Tuning | Failure rules and studies: grid and random search that can stop poor trials early, an automatic comparison of the usual models inside a budget, a search that learns from its trials, which settings mattered, quality against cost, and a reinforcement learning tuner that searches for parameters when training fails | TUN |
| Gym | Reinforcement learning in its own right: environments that follow the Gymnasium interface, Markov chains, agents with tabular or approximated values and policies, deterministic and stochastic | GYM |
| Predict and chat | Use a model directly: predictions for predictive models, chat for language models | INF |
| Prompts and retrieval | Tuning what surrounds a language model: versioned prompts measured on evaluation cases with graders, and retrieval set-ups measured on their own and end to end | PRM |
| Assistant | A chat assistant made of agents (model building, CI/CD, models and setup, documentation) behind a router, on language models the team chooses. It answers from the project and from indexed documentation, and proposes actions for approval. | AST |
| Compute | Run jobs on local, container, virtual machine and cloud resources | CMP |
| Pipelines | Reproducible builds and model CI/CD | PIP |
| Cost and billing | Estimates before starting, spend so far, a billing dashboard by tool and service, budgets, billing accounts | BIL |
| Registry | Metadata, provenance and artifacts | REG |
| Governance | Model cards drafted from the records, experiment reports whose figures link to their source, results by group with limits a project sets, and safety checks compared with the parent model | GOV |
| Dashboard | Health, build statuses, charts and key measures at a glance; health rules that projects can change and define | DSH |
| Sign-in and sessions | Signing in with Google or a password, a second step, sessions, asking again for sensitive actions | SGN |
| Security | Roles, API tokens, secrets and where they are kept, isolation | SEC |
| Interfaces | Backend API, frontend, and later a Python client and CLI | INT |

## Model families and their level of detail

Each family has a **detail profile**: the step unit a run opens at, and what the user sees at each step. The user can drill in to a finer unit or out to a coarser one at any pause.

| Family | Examples | Default step | What each step shows | Finer units available |
|---|---|---|---|---|
| Linear models | Linear regression, logistic regression | Iteration | Coefficients, loss, fit against data | None needed |
| Classic machine learning | Decision trees, random forests, gradient boosted trees, k-means, ridge, lasso and elastic net, Gaussian mixtures | The algorithm's own iteration: boosting round, tree, split, cluster update, solver pass | The new tree or split, error after this round, cluster positions | Individual split |
| Classic models fitted in one go | Support vector machines, naive Bayes, nearest neighbours, principal components | One step, stated as such | Measures and diagnostic charts once fitted | None |
| Forecasting | Time-series models | Timestamp, during walk-forward evaluation | Forecast against actual, error so far | Window |
| Neural networks | MLP, CNN, residual networks | Iteration (one training step) | Training and validation loss, a health strip per layer; for a convolutional layer its feature maps | Phase, layer, operation |
| Recurrent networks | RNN, LSTM, GRU | Iteration when training; timestep when running a sequence | The network unrolled: state and gates at each timestep, and the gradient going back through time | Layer, phase |
| LLM, generating or chatting | Decoder-only transformers | Token | The token chosen and the top candidates | Block, layer inside a block, attention head |
| LLM, training or fine-tuning | Pretraining, head replacement, adapters | Iteration | Loss, a summary per block | Phase, block, layer |
| Diffusion model, generating | Denoising networks for images and other continuous data | Denoising step | The sample forming out of noise, the noise predicted at this step, the noise level | Layer inside the denoising network |
| Chain | Any models connected in sequence | Stage (one model in the chain) | What was passed from one stage to the next | Any unit of the model at that stage |
| Online learning layer | A layer attached to a trained model | Update (one example or small batch of feedback) | What the layer changed and the effect on the output | Layer, phase |
| Bandit layer | A neural linear bandit reading an LLM layer | Decision, then update when the reward arrives | Each action's expected reward and uncertainty, the action chosen, what the reward changed | Any unit of the model underneath |
| Tuning study | Reinforcement learning tuner | Trial | The adjustment tried and the reward | Any unit of the run inside the trial |
| Prompt evaluation | A prompt version run over a set of cases, with or without retrieval | Case | The prompt as sent, the passages retrieved, the answer and its grades | Token and block, on a model the product runs |
| Markov chain | Finite chains; chains with rewards | Transition (one move between states) | The state moved to, and the probability of being in each state | None needed |
| Agent, exact or tabular | Value iteration, policy iteration, Q-learning, SARSA on a finite environment | Sweep for exact methods; timestep when learning from experience | Values and policy drawn on the states, and the entry that changed | One state's update |
| Agent with function approximation | Deep Q-network, proximal policy optimisation, deterministic policy gradient, on a linear model or a neural network | Episode when training; timestep when watching or debugging | Return and episode length; at a timestep, the observation, every action rated, the choice, the reward | Timestep, phase within a timestep, update, any layer of the model inside |

"Layer by layer" remains available for every gradient-trained model. It is the default only where it is the natural unit.

Linear regression solved in closed form has a single step. It is supported, but stepping applies to the iterative form.

## Step units

All supported step units, on five axes.

**Structural: where in the model**

- Whole forward pass
- Block (for example one transformer block)
- Layer
- Individual operation (later)

**Sequential: where in the sequence**

- Token, for generation and chat
- Sequence timestep, for recurrent models
- Denoising step, for diffusion models

**Training: where in the optimisation**

- Phase within one iteration: forward, loss, backward, optimiser update
- Iteration (one training step on one batch), or the algorithm's own iteration for classic models
- Interval: N iterations, N epochs, a wall-clock duration, or until a condition holds
- Epoch

**Interaction: where in an agent's experience**

- Transition of a Markov chain
- Phase within one timestep: observe, act, environment step, store, learn
- Timestep (one exchange between an agent and its environment)
- Episode
- Sweep over all states, for exact methods

**Composite: where in a larger structure**

- Stage of a chain
- Update of an online learning layer, or decision of a bandit layer
- Trial of a tuning study
- Case of a prompt evaluation

A timestep on the interaction axis is not a sequence timestep: one is an exchange with an environment, the other a position in a sequence.

We read "timestamp by timestamp" in the original brief as the sequential axis. Wall-clock time is covered by intervals. It may also have meant stepping a forecasting model through time, which is RUN-16. See [assumption A1](06-open-questions.md).

## Primary workflows

These eleven workflows define the product. Each must work end to end.

### 1. Train a machine learning model

Register a dataset and read its profile. Create a split into training, validation and test sets, by a method that suits the data, and read its checks. Choose a model from the catalogue, or ask the assistant which suits the data, or import one; add any preprocessing steps, choose a compute target, start the job. Watch iterations in the frontend, pause and inspect when something looks wrong, snapshot, rewind, adjust, continue. Evaluate with the measures and charts that fit the task, check which features matter, and compare against other models on the leaderboard. Open the tuning view to see training and validation error against a parameter, and find where the model stops being too simple and starts being too flexible. Search over settings or cross-validate where it helps. Evaluate on the test set once, at the end. Register the version, set the threshold if it is a classifier, try predictions.

What traditional models need beyond stepping is set out in [Traditional machine learning models](../design/traditional-ml.md). The models themselves are in [The model catalogue](../design/model-catalogue.md), the trade-off between too simple and too flexible in [Bias, variance and tuning](../design/bias-variance-and-tuning.md), and the views for convolutional and recurrent networks in [Neural network views](../design/neural-network-views.md).

### 2. Fine-tune an LLM by replacing its head

Load a pretrained LLM. Strip its output head. Add new layers and a new head. Freeze the original layers. Train only the new parts, stepping block by block or layer by layer where needed. Evaluate, chat with it, register the version. Every structural change is on the timeline and can be undone.

### 3. Build an LLM from the ground up

Register a text corpus. Train a tokeniser. Define the architecture: number of blocks, width, attention heads, context length. Initialise it. Pretrain it, usually on cloud compute, with a summary per block at each iteration and the option to drill in. Evaluate, then chat with it at any snapshot to hear it improve.

### 4. Add an online learning layer

Take a trained model. Attach an online learning layer to its output. The model underneath stays fixed. As feedback arrives (correct answers, ratings, corrections), the layer updates one example at a time. Pause the stream, step one update, inspect what changed, compare the output with and without the layer, roll the layer back if it drifts.

A second kind of online learning layer is a neural linear bandit. It reads the state of any LLM layer the user chooses, picks among a set of actions (for example reply styles, labels or routes), and learns from rewards with an exact update each time. The user steps decision by decision and sees, for every action, what reward the bandit expects and how sure it is. See [Neural linear bandits on LLM layers](../design/neural-linear-bandits.md).

### 5. Chain models

Define a chain: the output of one model feeds the next, with an optional transform between. Run it, step stage by stage, inspect what passes between stages, drill into any stage. Train one stage, or train the chain end to end. Use the chain for predictions or chat as if it were one model.

### 6. Rescue a failing layer with reinforcement learning

A newly added deep layer fails to train: the loss stalls, diverges, or the output gets worse. Start a tuning study from the last good snapshot. A reinforcement learning tuner tries adjustments within limits the user sets. Each trial is a branch on the timeline. Open any trial and step through it. Adopt the best one into the main line.

### 7. Automate with a pipeline

Define a pipeline: build, train, evaluate, gate, register, promote. Trigger it by hand, on a source change, on new data or on a schedule. When a gate fails, open the failed stage in the frontend and step through it like any other run.

### 8. Ask the assistant

From the question box at the top right, a user asks which model to use for a dataset. A router agent hands the question to the model builder agent, which reads the dataset profile and earlier runs, recommends a model family with starting settings, and says what it read. The user opens the new-run form filled in with those settings and starts the run. Later the run is flagged as failing; the user asks why, the assistant reads the rule and the run's measures, proposes lowering the learning rate on a new branch, and does so when the user approves. Once the model is good, the user asks for it to be retrained weekly; the pipelines agent drafts the pipeline, its triggers and its gate, and runs it when approved. A question about what a gate is goes to the documentation agent, which answers from the passages of the documentation that score best. See [The assistant](../design/assistant.md).

### 9. Train an agent in an environment

Start small. Build a Markov chain, step it, and read off exactly where it settles. Add rewards and actions to make a small environment, solve it exactly, and keep the answer as the truth to compare against. Then bring in an environment that follows the Gymnasium interface and register it; the product reports whether it repeats exactly and how far it can be rewound. Create an agent: choose a method, deterministic or stochastic, and the model that approximates its values or policy, created from a template or brought in from the registry. Train over several seeds. Pause at a timestep and see what the agent observed, how it rated each action, what it chose and what it received. Open an episode and watch the reward pushed back through it. Rewind, choose a different action or let the dice fall again, and compare. Evaluate against a random policy and, where it is known, the best possible. Watch it play, take over, register the version.

The design is in [The gym](../design/gym.md).

### 10. Tune a prompt and its retrieval

Take a language model that answers questions from documents. Write the prompt as a version. Register the documents and define a retrieval set-up: chunk size, embedding model, how many passages come back. Build an evaluation set of cases and hold part of it out. Measure retrieval on its own first: is the right passage found? Run the prompt over the cases and grade the answers, by rules and by a judge model whose agreement with a person has been measured. Read where the failures are: not retrieved, retrieved and not used, or used and still wrong. Change one thing, compare the two versions case by case, and look at the cases that got worse as well as those that got better. Open a puzzling case and step the model through it token by token. Take the figure to quote from the held-out part.

The design is in [Prompt and retrieval tuning](../design/prompt-and-retrieval-tuning.md).

### 11. Refine a model and prepare it for use

Get a first ranking with an automatic comparison of the usual models, inside a budget. Run a search on the best of them that stops poor trials early. For a network, run the learning-rate finder, choose a schedule and see it drawn, and watch how often gradients are clipped. Open the error browser on the result: read the confident mistakes, look at the segments the product proposes, review the labels that are probably wrong. Make the model smaller: measure which layers are sensitive, quantise the rest, and read the before and after. Then account for it: break the results down by group and check them against the project's limits, run the safety checks against the parent model, complete the model card the product drafted, and assemble an experiment report whose every figure links to its run. A pipeline gate checks all of this before the version is promoted.

The designs are in [Search and training set-up](../design/search-and-training-setup.md), [The error browser](../design/error-browser.md), [Compression](../design/compression.md) and [Governance](../design/governance.md).

## Compute targets

A job can be sent to any of these. The job definition is otherwise the same.

| Target | Meaning |
|---|---|
| Local | A process on the machine the server runs on |
| Container | A container on the local machine, on a container host, or in a container cluster |
| Virtual machine | A remote machine the user has registered |
| Cloud | Compute provisioned on demand in the user's cloud account, and released afterwards |

Stepping, inspection, snapshots and rewind work on all of them. A run can be moved from one target to another through a snapshot, for example started locally and continued in the cloud.

## Interpretations carried from the original brief

- **"Stop and push back across models"**: rewind a run; do so for several models; move weights, activations and gradients between models; and chain models. See [assumption A2](06-open-questions.md).
- **"Create new concepts like deep neural layers in LLMs"**: surgery followed by fine-tuning, now including head replacement. See [assumption A3](06-open-questions.md).

## In scope

- A self-hosted backend server and a React frontend.
- A single-machine mode in which the whole product runs on one laptop with no cloud account.
- Jobs on local, container, virtual machine and cloud targets.
- PyTorch as the primary framework for gradient-trained models; a second adapter for classic machine learning.
- Importing a user's existing PyTorch model without changes to its code.
- Loading pretrained LLMs, and defining and pretraining LLMs from scratch, including tokeniser training.
- Full-state snapshots, deterministic rewind and replay under stated conditions, and recorded lineage.
- Structural edits including head replacement, layer insertion and adapters.
- Chains, online learning layers (including neural linear bandits on LLM layers) and reinforcement learning tuning.
- A gym for reinforcement learning: environments that follow the Gymnasium interface, brought in or built as tables; Markov chains built, stepped and analysed exactly; agents with exact, tabular and approximated methods, with deterministic and with stochastic policies; seeded randomness, rewind as far as an environment allows, and comparison with exact answers where they exist.
- Predictions and chat inside the product, including a stepped mode.
- Model CI/CD: reproducible builds, pipelines, triggers, gates, promotion, delivery of the promoted model to a configured destination.
- Metadata for projects, models, versions, datasets, runs, snapshots, pipelines and tuning studies, with provenance and an audit log.
- Evaluation that fits the task, cross-validation, feature importance and explanations, and ordinary hyperparameter search.
- Dataset profiles, drift checks and fitted preprocessing.
- A creator for training, validation and test sets and for folds, with random, stratified, grouped and time-ordered methods, checks for leaks, and a test set kept out of tuning.
- The bias and variance trade-off in the machine learning views: training and validation error together, a tuning view of error against any parameter, the learning curve, and a reading of which way a model errs.
- A catalogue of the built-in models (linear, ridge, lasso, elastic net and logistic regression; decision trees, random forests and gradient boosted trees; nearest neighbours, support vector machines and others) which the assistant uses to help decide what to use.
- Views for neural networks by kind: feature maps and filters for convolutional networks, state and gradient through time for recurrent networks, and an overview with a health strip for any network.
- Further models in the catalogue: quantile regression, discriminant analysis, hierarchical and density-based clustering, local outlier factor, and diffusion models stepped one denoising step at a time. Networks on graph data and linear programming are left out for now.
- Searches that stop poor trials early, and a light automatic comparison of the catalogue's suggested models inside a budget of time and cost.
- A learning-rate finder, learning-rate schedules drawn before a run starts, and gradient clipping with the share of steps clipped shown.
- A browser for what a model gets wrong: cases ordered worst first, every chart opening the cases behind it, the segments where error is highest, labels that are probably wrong, and two models' errors compared.
- Prompt and retrieval tuning for language models: versioned prompts, evaluation cases with a held-out part, graders including a judge model checked against people, comparison case by case, retrieval measured on its own, and failures attributed.
- Compression: quantisation, pruning and distillation, with sensitivity by layer and a before and after on quality, size, memory and speed.
- Governance: a model card for every version, experiment reports, results by group with limits, and safety checks compared with the parent model, all usable as pipeline gates.
- Search insight: a search that learns from its earlier trials, which settings mattered in any study, and any leaderboard viewed against speed, size or cost.
- Preparing for training: remedies for a rare class applied to training rows only, augmentation with a preview, a check for features that leak the target, a fitted calibration step, and a threshold chosen from what each mistake costs.
- Training performance: a profiler that names the bottleneck, mixed precision tried on a branch, a batch-size finder and gradient accumulation.
- Interpretability experiments: concept probes by layer with a control, steering with dose and response, activation patching, the loss landscape, and dependence curves and what-if for tabular models.
- Dashboards for projects, model health and runs, with health statuses and alerts.
- Model drift: inputs, outputs, performance, behaviour between versions, and internals, including for models used elsewhere whose prediction records are sent in.
- Health rules with limits worked out per model, which projects can change and add to.
- An assistant in the frontend that answers questions about which model to build, settings and parameters, and proposes actions for approval. It is a set of agents behind a router: one helps build models, one sets up and performs CI/CD, one answers questions about models and setup, one answers from the documentation, which is indexed and scored. It runs on models the team connects: self-hosted models behind an OpenAI-compatible endpoint, and hosted frontier models (Claude and OpenAI first), with a model chosen per assistant task and per agent.
- Cost: an estimate before anything that costs is started, spend so far while it runs, a forecast for the billing period, a billing dashboard by tool and service at any aggregate from hour to year, and budgets.
- Prices fetched from providers' APIs (Google Cloud, AWS, a node provider). Billed amounts brought in from cloud providers and hosted model providers and shown beside the estimate. Fixed costs, such as shared hardware, added by the team and spread as the team chooses.
- Billing settings: price list, price and billing sources, billing accounts, fixed costs, budgets.
- Secrets of every kind needed to build, train, store and monitor models, kept in the operating system's keychain on a single machine, and in an encrypted store or a secret manager on a shared server.
- A home screen where a user picks a model to work on from the repositories they have chosen, sees what has failed, and sees what is building.
- Source repositories connected to projects, with models found from a manifest file in each.
- Sign-in with Google or with a password, a second step by authenticator app or passkey, sessions a user can see and end, and verification again before sensitive actions.
- Roles and secrets when the server is shared.

## Out of scope

These are excluded on purpose. Each could be revisited later.

| Excluded | Reason |
|---|---|
| One run spread across several machines | A consistent pause and snapshot across machines is a separate, hard problem. Many runs across many machines is in scope. Several GPUs on one machine comes later. |
| Production serving at scale | Predictions and chat are for trying models, evaluating them and light integration. Autoscaling, traffic management and uptime guarantees belong to a serving platform. Pipelines deliver the promoted model to it. |
| A service hosted by us | The backend is self-hosted. |
| CI/CD for application source code | Pipelines here build, train, test and promote models. They take triggers from existing source control and CI tools; they do not replace them. |
| Broad automated architecture search | Search over a model's settings within ranges the user gives is in scope (TUN-10), and so is the tuner for a failing run. The automatic comparison (TUN-14) runs the catalogue's suggested models with a small search and goes no further. A general search over architectures is not. |
| Building simulators, and controlling real machines | The gym runs environments that follow the Gymnasium interface, and small ones built as tables. It does not provide physics, graphics or game engines, and it does not drive robots or other hardware. |
| Sampling methods built on Markov chains | Markov chains are built, stepped and analysed as models of a process. Using them to estimate a distribution by sampling is a different subject. |
| Networks on graph data, and linear programming | Considered and set aside for now. |
| Certifying that a model is fair or safe | The product measures differences between groups and runs safety checks, and records the results. Whether a model is fit to use is a decision for people. |
| Filtering or moderating live traffic | Safety checks are evaluations run on a model version. The product does not sit in front of a model in use and block requests or replies. |
| A full automatic machine learning system | No automatic feature invention, stacking of models or search over architectures. |
| Data labelling, cleaning tools and feature stores | Users bring prepared datasets. Reviewing the labels a model suggests are wrong is in scope (EVL-23); labelling from nothing is not. Augmentation and resampling of training rows are in scope (DAT-11, DAT-12), because they are part of training. Fitted preprocessing steps such as scaling and encoding are in scope (DAT-3), because they must travel with the model. |
| Serving or instrumenting a model that runs elsewhere | The product does not serve production traffic or collect records from another system. It does accept prediction records sent to it, and measures drift and health from those (DRF-2). |
| A general coding assistant | The assistant works through the product. It drafts model specs, pipeline definitions and rules inside the product. It does not edit source files on a user's machine or run shell commands. |
| Hosting or serving the assistant's models | The team serves its own models, or uses a provider. The product connects to them. |
| Hosting source code | The product reads connected repositories. It is not a source control service, and does not write to a repository except, later, as a proposed change (REP-9). |
| Being an identity provider | The product signs people in to itself. It does not sign them in to anything else. |
| Second step by text message | The weakest kind, and it needs a messaging service and a phone number per user. |
| Payments and invoicing | The product reports what the team's own accounts are charged. It does not take payments, hold card numbers, issue invoices, or charge anyone. |
| Being the provider's bill | Spend shown first is an estimate from metered usage and fetched prices. Billed amounts are brought in beside it when the provider reports them, usually a day or more later. The product does not replace the invoice. |
| Working out what owned hardware costs | The team adds shared hardware as a fixed cost and chooses how it is spread. The product does the arithmetic it is asked for and does not decide the method. |
| Replacing the underlying frameworks | EpochMirror wraps them. It does not reimplement tensors or autograd. |

## First release (MVP)

The first release proves the core loop through both applications on one machine: run, pause, inspect, snapshot, rewind, continue, predict.

**Included**

- Backend server in single-machine mode, with runners as local processes.
- Frontend workspace: model graph, step controls, inspector, timeline, prediction panel.
- Build linear regression, logistic regression and MLP from templates; import an existing PyTorch model.
- Train from scratch on tabular or tensor data.
- Recorded data splits, and standard measures on held-out data.
- Start, pause, resume and stop. Step by iteration and by layer, with the family's default detail profile.
- Inspect weights, activations, gradients and loss while paused.
- Manual snapshot, rewind and resume.
- Metadata for projects, models, runs, snapshots and per-step metrics.
- Predictions from a trained or paused model.

**Not included**

- Containers, virtual machines and cloud targets.
- Pipelines, triggers and gates.
- Sign-in and roles. Connected repositories and the home screen; the first release opens on the list of runs.
- LLMs, chat, tokens and classic machine learning models.
- Breakpoints, watches, branching.
- Diagnostic charts, dashboards, cross-validation and search.
- Surgery, fine-tuning, chains, online learning and tuning.
- The gym: environments, Markov chains and agents.
- The assistant.
- Cost estimates, the billing dashboard and budgets. Nothing in the first release costs money: it runs on one machine.

This first release is larger than a library-only one would be, because three pieces must work together from the start: frontend, server and runner. The reward is that remote compute and pipelines can then be added without changing how runs are controlled.

The path from the first release to the full scope is in [05 — Roadmap](05-roadmap.md).

## Assumptions

- The first LLM targets are small, on the order of 100 million to 1 billion parameters. Larger models depend on snapshot storage design.
- Users accept some slowdown when stepping and probing, in exchange for visibility.
- A step on a remote run is slower than a local one by the network round trip. The target is that it still feels interactive.
- Bit-exact replay is achievable on CPU. On GPU it depends on the operations used and will be documented as a tolerance.
- Models that interact at the level of weights or activations (chains trained end to end, grafts, lockstep comparison) run together in one runner.

## Constraints

- No code is written until the scope documents are reviewed and the blocking assumptions are confirmed.
- Technology choices in [03 — Architecture](03-architecture.md) are proposals until recorded as decisions in [docs/adr](../adr/README.md), apart from React for the frontend, which is decided.

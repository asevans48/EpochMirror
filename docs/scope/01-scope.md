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
| Build | Create models from templates, specs or existing code, including LLMs from scratch | BLD |
| Run control | Start, pause, resume, stop and step runs | RUN |
| Inspect | Read and record internal state | INS |
| Timeline | Snapshot, rewind, branch and compare | TML |
| Surgery | Change a model's structure in place, including replacing its head | SRG |
| Train | Train from scratch, pretrain and fine-tune | TRN |
| Evaluate | Measures, diagnostic charts, cross-validation, explanations, leaderboard | EVL |
| Data | Splits, dataset profiles, drift, fitted preprocessing | DAT |
| Drift | How a model's inputs, outputs, performance, behaviour and internals change over time | DRF |
| Cross-model | Compare models and move state between them | XMD |
| Chains | Connect models so one feeds the next | CHN |
| Online learning | A layer that keeps learning from feedback while the model is in use | ONL |
| Tuning | Reinforcement learning that searches for parameters when training fails | TUN |
| Predict and chat | Use a model directly: predictions for predictive models, chat for language models | INF |
| Assistant | A chat assistant made of agents (model building, CI/CD, models and setup, documentation) behind a router, on language models the team chooses. It answers from the project and from indexed documentation, and proposes actions for approval. | AST |
| Compute | Run jobs on local, container, virtual machine and cloud resources | CMP |
| Pipelines | Reproducible builds and model CI/CD | PIP |
| Registry | Metadata, provenance and artifacts | REG |
| Dashboard | Health, build statuses, charts and key measures at a glance; health rules that projects can change and define | DSH |
| Security | Sign-in, roles, secrets, isolation | SEC |
| Interfaces | Backend API, frontend, and later a Python client and CLI | INT |

## Model families and their level of detail

Each family has a **detail profile**: the step unit a run opens at, and what the user sees at each step. The user can drill in to a finer unit or out to a coarser one at any pause.

| Family | Examples | Default step | What each step shows | Finer units available |
|---|---|---|---|---|
| Linear models | Linear regression, logistic regression | Iteration | Coefficients, loss, fit against data | None needed |
| Classic machine learning | Decision trees, random forests, gradient boosting, k-means, regularised linear models, Gaussian mixtures | The algorithm's own iteration: boosting round, tree, split, cluster update, solver pass | The new tree or split, error after this round, cluster positions | Individual split |
| Classic models fitted in one go | Support vector machines, naive Bayes, nearest neighbours, principal components | One step, stated as such | Measures and diagnostic charts once fitted | None |
| Forecasting | Time-series models | Timestamp, during walk-forward evaluation | Forecast against actual, error so far | Window |
| Neural networks | MLP, CNN | Iteration (one training step) | Loss, a summary per layer of weights, activations and gradients | Phase, layer, operation |
| Recurrent networks | RNN, LSTM, GRU | Iteration when training; timestep when running a sequence | Hidden state at each timestep | Layer, phase |
| LLM, generating or chatting | Decoder-only transformers | Token | The token chosen and the top candidates | Block, layer inside a block, attention head |
| LLM, training or fine-tuning | Pretraining, head replacement, adapters | Iteration | Loss, a summary per block | Phase, block, layer |
| Chain | Any models connected in sequence | Stage (one model in the chain) | What was passed from one stage to the next | Any unit of the model at that stage |
| Online learning layer | A layer attached to a trained model | Update (one example or small batch of feedback) | What the layer changed and the effect on the output | Layer, phase |
| Bandit layer | A neural linear bandit reading an LLM layer | Decision, then update when the reward arrives | Each action's expected reward and uncertainty, the action chosen, what the reward changed | Any unit of the model underneath |
| Tuning study | Reinforcement learning tuner | Trial | The adjustment tried and the reward | Any unit of the run inside the trial |

"Layer by layer" remains available for every gradient-trained model. It is the default only where it is the natural unit.

Linear regression solved in closed form has a single step. It is supported, but stepping applies to the iterative form.

## Step units

All supported step units, on four axes.

**Structural: where in the model**

- Whole forward pass
- Block (for example one transformer block)
- Layer
- Individual operation (later)

**Sequential: where in the sequence**

- Token, for generation and chat
- Sequence timestep, for recurrent models

**Training: where in the optimisation**

- Phase within one iteration: forward, loss, backward, optimiser update
- Iteration (one training step on one batch), or the algorithm's own iteration for classic models
- Interval: N iterations, N epochs, a wall-clock duration, or until a condition holds
- Epoch

**Composite: where in a larger structure**

- Stage of a chain
- Update of an online learning layer, or decision of a bandit layer
- Trial of a tuning study

We read "timestamp by timestamp" in the original brief as the sequential axis. Wall-clock time is covered by intervals. It may also have meant stepping a forecasting model through time, which is RUN-16. See [assumption A1](06-open-questions.md).

## Primary workflows

These eight workflows define the product. Each must work end to end.

### 1. Train a machine learning model

Register a dataset and read its profile. Split it into training, validation and test sets. Pick a template or import a model, add any preprocessing steps, choose a compute target, start the job. Watch iterations in the frontend, pause and inspect when something looks wrong, snapshot, rewind, adjust, continue. Evaluate with the measures and charts that fit the task, check which features matter, and compare against other models on the leaderboard. Search over settings or cross-validate where it helps. Register the version, set the threshold if it is a classifier, try predictions.

What traditional models need beyond stepping is set out in [Traditional machine learning models](../design/traditional-ml.md).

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
- Predictions and chat inside the product, including a stepped mode.
- Model CI/CD: reproducible builds, pipelines, triggers, gates, promotion, delivery of the promoted model to a configured destination.
- Metadata for projects, models, versions, datasets, runs, snapshots, pipelines and tuning studies, with provenance and an audit log.
- Evaluation that fits the task, cross-validation, feature importance and explanations, and ordinary hyperparameter search.
- Dataset profiles, drift checks and fitted preprocessing.
- Dashboards for projects, model health and runs, with health statuses and alerts.
- Model drift: inputs, outputs, performance, behaviour between versions, and internals, including for models used elsewhere whose prediction records are sent in.
- Health rules with limits worked out per model, which projects can change and add to.
- An assistant in the frontend that answers questions about which model to build, settings and parameters, and proposes actions for approval. It is a set of agents behind a router: one helps build models, one sets up and performs CI/CD, one answers questions about models and setup, one answers from the documentation, which is indexed and scored. It runs on models the team connects: self-hosted models behind an OpenAI-compatible endpoint, and hosted frontier models (Claude and OpenAI first), with a model chosen per assistant task and per agent.
- Sign-in, roles and secrets when the server is shared.

## Out of scope

These are excluded on purpose. Each could be revisited later.

| Excluded | Reason |
|---|---|
| One run spread across several machines | A consistent pause and snapshot across machines is a separate, hard problem. Many runs across many machines is in scope. Several GPUs on one machine comes later. |
| Production serving at scale | Predictions and chat are for trying models, evaluating them and light integration. Autoscaling, traffic management and uptime guarantees belong to a serving platform. Pipelines deliver the promoted model to it. |
| A service hosted by us | The backend is self-hosted. |
| CI/CD for application source code | Pipelines here build, train, test and promote models. They take triggers from existing source control and CI tools; they do not replace them. |
| Broad automated architecture search | Search over a model's settings within ranges the user gives is in scope (TUN-10), and so is the tuner for a failing run. A general search over architectures is not. |
| Reinforcement learning as a product area of its own | Reinforcement learning is used to tune and to train from a reward signal. Simulated environments, games and robotics are not goals for early releases. |
| Data labelling, cleaning tools and feature stores | Users bring prepared datasets. Fitted preprocessing steps such as scaling and encoding are in scope (DAT-3), because they must travel with the model. |
| Serving or instrumenting a model that runs elsewhere | The product does not serve production traffic or collect records from another system. It does accept prediction records sent to it, and measures drift and health from those (DRF-2). |
| A general coding assistant | The assistant works through the product. It drafts model specs, pipeline definitions and rules inside the product. It does not edit source files on a user's machine or run shell commands. |
| Hosting or serving the assistant's models | The team serves its own models, or uses a provider. The product connects to them. |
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
- Sign-in and roles.
- LLMs, chat, tokens and classic machine learning models.
- Breakpoints, watches, branching.
- Diagnostic charts, dashboards, cross-validation and search.
- Surgery, fine-tuning, chains, online learning and tuning.
- The assistant.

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

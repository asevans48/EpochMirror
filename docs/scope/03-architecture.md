# 03 — Architecture

Status: Draft for review
Last updated: 2026-12-12

This document describes the shape of the system: its parts, what each owns, and how they talk to one another. It contains no implementation. Technology choices here are proposals until recorded in [docs/adr](../adr/README.md), apart from React for the frontend, which is decided.

## The parts

EpochMirror is two applications. The backend has two parts of its own.

```mermaid
flowchart LR
    User((User))
    subgraph FE[Frontend]
        React[React application]
    end
    subgraph BE[Backend]
        Server[Server]
        subgraph Targets[Compute targets]
            R1[Runner: local process]
            R2[Runner: container]
            R3[Runner: virtual machine]
            R4[Runner: cloud]
        end
        DB[(Metadata database)]
        Store[(Artifact store)]
    end
    Models[Assistant models: local rack or hosted provider]
    User --> React
    React -->|API and live events| Server
    Server -->|commands| R1 & R2 & R3 & R4
    R1 & R2 & R3 & R4 -->|events and summaries| Server
    Server --> DB
    Server -->|questions and tool definitions| Models
    Server --> Store
    R1 & R2 & R3 & R4 -->|snapshots| Store
```

| Part | Role | Runs where |
|---|---|---|
| Frontend | Everything the user sees. Holds no model logic. | The user's browser |
| Server | Coordinates and keeps records: API, metadata, job placement, pipelines, relaying control to runners | One long-lived process, on a laptop or a shared machine |
| Runner | Executes models. Holds the kernel that steps and pauses, the probes, the timeline and everything else that must be next to the model | One per job, wherever the job was sent |

**Why the runner is separate from the server.** A model that trains in a container or on a cloud machine cannot be paused between two layers by a server somewhere else. The component that steps the model has to be in the same process as the model. So the stepping machinery lives in the runner, and the server sends it commands. This also keeps user model code out of the server process (SEC-2).

The user sees two applications. The backend codebase produces two things to deploy: the server, and the runner image the server launches.

## How the parts talk

| From | To | Carries | Notes |
|---|---|---|---|
| Frontend | Server | Control requests (start, step, snapshot, rewind, edit) | Request and response |
| Server | Frontend | Run events, cursor updates, watch values, chat tokens | Live stream |
| Server | Runner | Commands | Over a connection the runner opens to the server, so runners behind firewalls work without inbound access |
| Runner | Server | Events, summaries, measures | Summaries by default. Full tensors only when the user asks for them. |
| Runner | Artifact store | Snapshots, exports, evaluation outputs | Directly, so large data does not pass through the server |
| Runner | Data storage | Reads training data | Directly (CMP-12) |
| Frontend | Server | Questions to the assistant, approvals | The browser never calls a model itself |
| Server | Assistant models | The question, what was read, and tool definitions | To an OpenAI-compatible endpoint or a hosted provider. Keys stay on the server. What may go to an external model is set per project (AST-21). |
| Server | Models under evaluation | The cases and passages of a prompt run, when the run uses an external connection | Under the same project setting (AST-21). A model the product hosts is reached through its runner instead. |
| Server | Frontend | Assistant replies, proposed actions | Live stream |

The contract between server and runner (commands, events, the cursor, addresses, capability declarations) is defined once, in a shared module, and versioned.

## Server components

| Component | Owns | Requirement groups |
|---|---|---|
| `api` | The public API: control requests and the live event stream | INT-1, INT-4 |
| `auth` | Sign-in with Google or a password, the second step, sessions and their policy, verification again for sensitive actions, roles, API tokens, secrets by kind, and the stores they are kept in (keychain, encrypted store, secret manager); the assistant acting on a user's behalf | SEC-1, SEC-3, SEC-4, SEC-6 to SEC-13, SGN, AST-20 |
| `registry` | Metadata: projects, models, versions, datasets, splits and each use of a test set, environments, Markov chains, runs, snapshots, lineage, measures, audit log; leaderboards; saved sets of cases and marks on labels; the compressed variants of a model side by side | REG, EVL-8, EVL-23, EVL-25, DSH-2, GYM-2, GYM-40, DAT-8, DAT-9, CPR-7, INT-7 |
| `artifacts` | The artifact store: snapshots, exports, evaluation outputs, logs, retention | REG-6, CMP-8 |
| `orchestrator` | Job lifecycle: queueing, placement, parking, recovery; reporting what each job holds and for how long; carrying out a budget's action | CMP-2, CMP-9, CMP-10, CMP-11 |
| `compute` | Compute providers: local, container, virtual machine, cloud and node providers. For a provider that charges: its prices, its billed amounts, and labels on what it starts | CMP-1, CMP-3 to CMP-6, NFR-8, BIL-24 |
| `pipelines` | Builds, environment images, pipelines, triggers, gates (including data checks, drift, a prompt's score, a compressed version's margin from its parent, a complete card, group differences and safety checks), promotion, delivery | PIP, DAT-4, DRF-7, PRM-15, CPR-8, GOV-4 |
| `sessions` | The directory of live runs, and the relay of commands and events between frontend and runners | CMP-7, NFR-6, NFR-7 |
| `inference` | Routing predictions and chat to the right runner; batch prediction jobs; endpoints; prediction records and outcomes, including those sent in for models used elsewhere | INF-5, INF-7, INF-9, INF-10, DRF-2 |
| `tuner` | Failure rules and studies of related runs: the reinforcement learning tuner, grid and random search, stopping poor trials early, the automatic comparison of suggested models, a search that learns from its trials, importance of settings, quality against a second measure, cross-validation, and the sweeps that fill in a tuning view | TUN-1 to TUN-7, TUN-9 to TUN-21, EVL-4, EVL-13, EVL-17 |
| `assistant` | The chat assistant: the router agent and the specialist agents, connections to language models, the model for each assistant task and agent, the documentation index and relevance scoring, conversations, tools built from the published API, checking of tool calls, proposed actions and approvals, what may be sent to external models, use and budgets | AST-2 to AST-6, AST-8 to AST-45 |
| `prompts` | Prompt versions, evaluation sets of cases and their held-out part, graders and judge rubrics, a judge's measured agreement with people, runs of a prompt over cases, comparisons and sweeps, the attribution of failures. Calls external connections for prompt runs; models the product hosts are run by a runner | PRM-1 to PRM-7, PRM-11, PRM-14 to PRM-16, PRM-18 |
| `governance` | Model cards and their templates, experiment reports and the references behind their figures, group definitions and limits, safety suites and their results against the parent | GOV-1 to GOV-6, GOV-9 to GOV-13, GOV-15, GOV-16 |
| `repositories` | Connected source repositories: reading each one's manifest to find its models, re-reading on change, each user's choice of repositories and pinned models | REP |
| `billing` | Metering of everything that can cost money, prices fetched from providers' APIs, billed amounts brought in from providers, fixed costs and how they are spread, estimated spend, estimates before and during a job, forecasts, the billing dashboard's figures by tool and service at any aggregate, budgets, billing accounts; tokens used by prompt evaluations | BIL, CMP-13, PRM-14 |
| `monitoring` | The home screen's lists (errors, grouped; what is building and what finished). Health statuses and their rules, including rules that projects define; per-model limits; drift over time; dashboard summaries; alerts; system health | DSH-1, DSH-3 to DSH-7, DSH-11 to DSH-21, DRF-1, DRF-3, DRF-4, HOM-4 to HOM-8, GOV-9 |

## Runner components

| Component | Owns | Requirement groups |
|---|---|---|
| `agent` | The runner's connection to the server: receives commands, sends events, reconnects. The boundary that keeps user code out of the server. | SEC-2, SEC-5, NFR-7, XMD-1 |
| `kernel` | Run lifecycle, cursor, stepping, breakpoints, detail profiles; the denoising step of a diffusion model as a boundary | RUN |
| `probes` | Reading, summarising, watching and overwriting values; internal drift per layer; the views that fit each kind of model, such as feature maps, state through time, gradient size going backwards, coefficient paths, the sample at each denoising step | INS, DRF-6 |
| `timeline` | Snapshots, rewind, branches, lineage records, replay | TML |
| `surgery` | Structural edits and their validation, including head replacement | SRG |
| `training` | Training, pretraining and fine-tuning jobs, data sources, evaluation, export ; stopping at the best validation error; the learning-rate finder, schedules, gradient clipping and its record; distillation runs; the profiler, mixed precision, the batch-size finder, gradient accumulation | TRN, TUN-8, CMP-12, EVL-19, CPR-3 |
| `bridge` | Lockstep comparison, grafting, activation injection, training one model from another | XMD-2 to XMD-5 |
| `chains` | Chains of models: definition, stage-by-stage stepping, training across stages | CHN |
| `online` | Online learning layers | ONL |
| `compression` | Quantisation, pruning of weights, the student and teacher set-up for distillation, sensitivity by layer, the before and after on quality, size, memory and speed. Removing whole parts goes through `surgery` | CPR-1 to CPR-6, CPR-9, CPR-10 |
| `retrieval` | Dividing documents into chunks, embedding them, building and searching an index, reranking, the retrieval measures, a retrieval case with its passages and scores | PRM-9, PRM-10, PRM-12, PRM-13, PRM-17 |
| `interpretability` | Experiments on a model: concept probes by layer, steering along a direction, activation patching between two inputs, the loss between snapshots and on a slice around the weights. Reads and writes activations through `probes` | INS-22 to INS-26 |
| `environments` | Hosting what an agent acts in: environments that follow the Gymnasium interface, table-built environments, Markov chains and their exact analysis, wrappers, seeds, saving and restoring an environment's state, frames | GYM-1 to GYM-13, GYM-25, GYM-30, GYM-32, GYM-34 |
| `rl` | Agents: the loop between agent and environment, exact, tabular and approximated methods, replay buffers, exploration, the backward pass over an episode, evaluation episodes | GYM-14 to GYM-24, GYM-26 to GYM-29, GYM-31, GYM-33, GYM-35 to GYM-38 |
| `serving` | Executing predictions and chat on a loaded model, including stepped mode; an agent playing in its environment; running a prompt over cases on a hosted model, and a case in stepped mode | INF-1 to INF-4, INF-6, INF-8, GYM-39, PRM-3, PRM-8 |
| `evaluation` | Measures and diagnostic data by task, the noise in each measure, feature importance, per-prediction explanations, thresholds, behaviour change between versions; training against validation error, the figures behind the tuning view and the learning curve, the bias and variance reading, trivial baselines; the cases behind an evaluation ordered worst first, the search for the worst segments, candidates for wrong labels, two models' errors compared; measures by group; checks of a predictive model under small changes; the calibration step, the cost curve for a threshold, dependence curves and what-if | EVL-2, EVL-3, EVL-5 to EVL-7, EVL-9 to EVL-12, EVL-15, EVL-16, EVL-18, EVL-20 to EVL-24, DRF-5, DRF-9, GOV-7, GOV-8, GOV-14, EVL-26 to EVL-28 |
| `graph` | The model graph and addressing | BLD-3 |
| `frameworks` | Adapters between the runner and each framework | BLD-2, BLD-5, BLD-7, CMP-14, NFR-1 |
| `builders` | Model templates, the model spec, LLM architecture definition, tokeniser training; the model catalogue; diffusion model templates | BLD-1, BLD-4, BLD-6, BLD-8 to BLD-19 |
| `storage` | Local snapshot cache and transfer to the artifact store | TML-7, NFR-3, NFR-9 |
| `data` | Reading datasets and prediction records; making splits and folds by random, stratified, grouped and time-ordered methods, and checking them; dataset profiles, drift scores, fitted preprocessing; class weights and resampling of training rows, augmentation and its preview, the check for leaking features | EVL-1, DAT-1 to DAT-3, DAT-5 to DAT-7, DAT-10 to DAT-14, DRF-8 |

Inside the runner, components are layered. `graph`, `frameworks`, `builders`, `storage` and `data` are the foundation. `kernel`, `probes`, `timeline`, `surgery`, `training`, `evaluation`, `bridge`, `chains`, `online`, `compression`, `retrieval`, `interpretability` and `serving` are the core and depend on the foundation. `agent` is the only way in from outside.

## Shared components

| Component | Owns | Requirement groups |
|---|---|---|
| `common` | The server-runner contract and shared definitions: addresses, cursor, commands, events, capability declarations | — |
| `plugins` | Discovery and registration of third-party extensions | INT-6 |
| `client` | Python client and CLI as thin wrappers over the API | INT-5 |

## Frontend structure

The frontend is organised by feature. Each feature is one area of the product and maps to one group of API operations.

| Feature | Shows | Requirement groups |
|---|---|---|
| Home | The landing screen: models from the user's chosen repositories, errors, what is building | HOM, REP-4 |
| Account | Signing in, the second step, the user's sessions and sign-in history | SGN |
| Workspace | The main screen for one run: step controls, cursor, and the panels below | RUN, INT-2 |
| Graph | The model's structure, the current position, breakpoints; for neural networks the grouped overview with a health strip per layer | BLD-3, RUN-11, INS-18 |
| Inspector | Tensor summaries, histograms, attention, tree and cluster views; feature maps and filters, state through time, gradient going backwards, coefficient paths, the sample at each denoising step; concept probes, steering, activation patching, the loss landscape | INS |
| Timeline | Snapshots, branches, lineage; rewind and branch | TML |
| Playground | Predictions and chat, including stepped mode and side-by-side; watching an agent play and taking over | INF, GYM-39 |
| Runs | All runs with status, position and compute ; choosing a model from the catalogue | REG-5, CMP, BLD-13, BLD-18 |
| Compute | Compute targets, queue, usage and cost | CMP |
| Pipelines | Pipeline definitions, runs, gates, approvals, promotion | PIP |
| Registry | Projects, models, versions, datasets, provenance | REG |
| Surgery | Planning, validating and applying structural edits | SRG |
| Compare | Two states or two models side by side | INS-5, XMD |
| Chains | Building and stepping chains | CHN |
| Online | Online learning layers: feedback stream, updates, rollback | ONL |
| Tuning | Failure rules, studies, trials, including trials stopped early; the automatic comparison; the learning-rate finder, the schedule and gradient clipping; a search that learns, which settings mattered, quality against cost; the profiler, mixed precision and the batch-size finder | TUN, TRN-10 to TRN-17 |
| Gym | Environments, Markov chains and agents: the library, the builders, the timestep and episode views, values on states, the spread of outcomes | GYM |
| Prompts | Prompt versions, evaluation cases, graded runs, the comparison of two versions, a judge's agreement with people, retrieval set-ups and their measures, a case opened | PRM |
| Compression | Quantising, pruning and distilling a model: the plan, sensitivity by layer, the before and after, and the variants side by side | CPR |
| Governance | Model cards, experiment reports, results by group and their limits, safety checks against the parent | GOV |
| Settings | Users, roles, tokens, secrets; sign-in and session policy; connected repositories; assistant connections, the model for each assistant task and agent, the documentation index | SEC, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-35, AST-37 |
| Dashboard | Project state, health, build statuses, model health, system health, alerts | DSH |
| Evaluation | Measures, diagnostic charts, feature importance, explanations, threshold, leaderboard, cross-validation; the tuning view, the learning curve and the bias and variance reading; the error browser; calibration, a threshold from costs, dependence curves and what-if | EVL |
| Data | Dataset profiles, the split creator and its checks, test set use, drift; remedies for a rare class, the augmentation preview, leaking features | DAT |
| Drift | A model's inputs, outputs, performance, behaviour and internals over time | DRF |
| Billing | The billing dashboard: spend over time stacked by tool or service at a chosen aggregate, the breakdown table, budgets, forecast; billing settings | BIL |
| Assistant | The question box and chat panel on every screen: which agent is answering, answers, sources with scores, plans, proposed actions | AST |

## Key abstractions

### Model graph and addresses

Every model is described by a model graph: a framework-independent structure of nodes (layers, blocks, operations, trees) and the connections between them. Each node, parameter and activation point has an address.

Addresses are the common language of the system. Breakpoints, probes, surgery, chains and cross-model operations all refer to addresses. An address must stay stable while the model is unchanged, and must be remapped predictably when surgery changes the structure.

### Run, cursor and boundaries

A run is one model executing one job. It has a lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Starting
    Starting --> Running
    Running --> Paused
    Paused --> Running
    Paused --> Parked
    Parked --> Starting
    Running --> Completed
    Running --> Failed
    Running --> Lost
    Lost --> Starting
    Paused --> Stopped
    Running --> Stopped
    Completed --> [*]
    Failed --> [*]
    Stopped --> [*]
```

- **Queued**: waiting for compute.
- **Parked**: paused, snapshotted, and its compute released (CMP-9).
- **Lost**: its compute disappeared; restorable from the last snapshot (CMP-10).

The cursor is the run's position in every unit that applies. A step request is "advance the cursor by one of this unit, then pause". A boundary is a point where pausing is safe and state is consistent; the kernel pauses only at boundaries.

### Detail profiles

A detail profile belongs to a model family. It names the default step unit, the summary produced at each step, and the finer and coarser units the user can move to. The kernel uses it to decide where to pause by default; the frontend uses it to decide what to show. The profiles are listed in [01 — Scope](01-scope.md).

### Run state and snapshots

Run state is everything needed to continue a run exactly: weights and buffers, model structure, optimiser and schedule state, random number generator state, data position, counters, the cursor and the hyperparameters in effect.

A snapshot is a stored copy of run state. The runner writes it to its local cache and then to the artifact store. Because the snapshot lives in the artifact store and not on the runner, a run can be restored on any compute target. Parking, recovery after lost compute, moving a run between targets, and tuning trials on other machines all rest on this.

### Timeline and lineage

The timeline is a graph of snapshots. Each snapshot records its parent and what happened between the two: steps run, a branch, an intervention, a hyperparameter change, a surgery or a tuning trial. The runner produces lineage records; the registry on the server keeps them.

### Framework adapter contract

The runner's core never calls a framework directly. Each framework adapter provides a fixed set of capabilities: produce a model graph, execute and signal each boundary, read and write a value at an address, capture and restore run state, apply a structural change, and declare which step units and features it supports.

An adapter may support only part of the contract. The adapter for classic machine learning supports iteration-level stepping and inspection but not, for example, layer insertion. The core reads the declared capabilities and reports unsupported operations clearly.

### Compute provider contract

Each compute provider on the server provides: check that the target is reachable and has the resources asked for, start a runner there with a given environment image and build, report its status, stop it, and release the resources. A provider that charges also provides three things for billing: the prices of the items it can start, read from the provider's price API; labels on everything it starts, naming the project and run; and the billed amounts, read from the provider's billing export or cost report. Everything after the runner starts is the same for every provider, because the runner connects back to the server and takes commands over the same contract.

### Builds and environment images

A build pins everything a job depends on: code reference, model spec, dataset version, environment image, parameters and resource needs. The environment image holds the runner, the framework and the user's code. For the local target the image is optional and the runner starts as a plain process.

### Chains

A chain is a graph whose nodes are models. It has its own addresses, formed from the stage name followed by the address inside that stage's model, so every existing capability (breakpoints, probes, surgery) works inside a chain. All models in a chain run in one runner.

### Online learning layers

An online learning layer is a small trainable layer attached to a model whose own weights stay fixed. It lives in a long-lived run that serves predictions and applies updates as feedback arrives. Each update is a boundary, so the stream can be paused and stepped. The layer has its own timeline, separate from the model underneath.

Online learning layers come in kinds under one contract: say where the layer reads from and whether it writes back, produce an output or a decision, accept feedback and update, expose state a person can read, and capture and restore state exactly. Two kinds are built in. A gradient correction adjusts the model's output by small gradient steps. A neural linear bandit reads the features of any layer, chooses among actions with a Bayesian linear model, and learns from rewards by exact updates; its decisions and updates are both boundaries. See [Neural linear bandits on LLM layers](../design/neural-linear-bandits.md).

### Splits, and the trade-off between too simple and too flexible

A split is a record in the registry with a name and a version: the method, the proportions, the seed, the columns it grouped or ordered by, the results of its checks, and which rows fell in which set. The rows themselves are worked out in a runner, next to the data. The test set is a separate thing from the validation set all the way down: studies and sweeps are given the training and validation rows only, and an evaluation on the test set is its own operation, logged.

Every built-in model has a catalogue entry, kept in one place and read by three things: the screen where a model is chosen, the tuning view, and the assistant's index. The entry names the parameters that control flexibility and which direction is more flexible. That is how one view can draw error against a parameter the same way round for a lasso, a forest and a network.

The tuning view is assembled on the server from runs and study trials already recorded for a model on a split, and fills gaps by starting a sweep through the tuner. See [Bias, variance and tuning](../design/bias-variance-and-tuning.md) and [The model catalogue](../design/model-catalogue.md).

### Health

Health is a status with a reason: healthy, warning, failing or unknown. Runs, pipelines, model versions, data and the system each have one, derived from rules the user can change. The runner reports the signals; the server's `monitoring` component applies the rules, keeps the statuses, raises alerts and prepares what the dashboards show. The exception is a rule whose action is to pause a run: the runner's kernel evaluates it as a conditional breakpoint, so it acts at the next boundary even when the connection to the server is down. Every rule has the same form (signal, warning limit, failing limit, window, warm-up, action), and limits can be overridden by project, by model and by run. See [Dashboard design](../design/dashboard.md) and [Health rules and limits](../design/health-rules.md).

### Drift

Drift compares a current window with a reference. Six kinds are shown for a model version: input, output, performance, a reading of likely concept change, behaviour change between versions, and internal drift per layer. Drift scores and internal drift are computed in runners, next to the data and the model. The server's `monitoring` component keeps the results over time and turns them into statuses. Prediction records are kept by `inference`; for a model used elsewhere they are sent in through the API. See [Model drift](../design/model-drift.md).

### Limits that fit the model

A model version's limits are not fixed percentages. They are worked out from the noise in its key measure, which the runner's `evaluation` component estimates, and from the smallest change that matters for that model. Projects can change any limit and define new rules from any recorded signal. See [Health rules and limits](../design/health-rules.md).

### The assistant

The assistant is a server component and a frontend feature. The frontend holds the question box and the chat panel. The server's `assistant` component holds the conversation, calls the language models, and carries out what the user approves.

Three rules shape it.

- **Its tools are the published API.** The assistant reads and acts through the same operations the frontend uses, as the user who is asking. It has no private way in, so it cannot do what that user could not.
- **The server calls the models, not the browser.** Keys and the address of a local rack stay on the server. A model is reached as a connection: an OpenAI-compatible endpoint for models the team serves itself, or a hosted provider.
- **It is a set of agents.** A router agent reads each question and hands it to one specialist: model builder, pipelines, models and setup, or documentation. Each has its own instructions and is offered only its own tools, which keeps the list short enough for a small self-hosted model and limits what each agent can touch.
- **Documentation is indexed and scored.** Passages are indexed by words and by meaning. For a question, candidates are scored for relevance and only those above a set score are given to the agent.
- **Work is divided into assistant tasks**, each given to a connection in settings: route, answer, call tools, plan, advise, diagnose, draft, summarise, score documentation. An agent can be given a connection of its own instead. A tool call is checked against its definition before it runs.

Calling a language model over the network is not loading a machine learning framework, so SEC-2 holds. See [The assistant](../design/assistant.md).

### Repositories and home

A repository is a source repository connected to a project. The server's `repositories` component reads a manifest file in it to find the models it defines, and reads it again when it changes. Each user chooses which connected repositories they follow. The home screen is built from that choice: the models found, joined with what the registry knows of each (latest version, health), with an errors list and a list of what is in progress, both kept by `monitoring`. See [The home screen and repositories](../design/home.md).

### Sign-in and sessions

On a shared server every person signs in: with Google, or with a password, and with a second step where policy asks for one. A session is one sign-in on one browser, with an idle time and a longest life. `auth` keeps sessions, and checks on every request both that the session is still good and what the user's role is now, so that ending a session or changing a role takes effect at once. Sensitive operations are marked as such in the API and need a recent verification.

Three things are not sessions: API tokens for scripts, runner identities, and the assistant, which acts inside the signed-in user's session and cannot outlive it. A server that other machines can reach refuses to serve people until sign-in is set up; the opening for runners is separate. See [Sign-in and sessions](../design/sign-in-and-sessions.md).

### Cost

Every component that holds something chargeable reports usage to the server's `billing` component: the orchestrator for compute held by jobs, `artifacts` for storage, `assistant` for tokens. Each record carries a tool (the part of the product that caused it) and a service (who charges). Spend is usage multiplied by the price in force at the time. Prices are fetched from the providers' APIs (Google Cloud, AWS, a node provider) and entered by hand only where no API offers them. The result is an estimate and is labelled as one. Billed amounts are brought in from cloud providers and hosted model providers and shown beside it. Hardware the team owns is a fixed cost the team adds and spreads as it chooses.

From those records come the estimate shown before a job starts, the spend shown while it runs, the forecast for the billing period, the billing dashboard, and budgets. A budget is a health rule whose signal is spend; `billing` works out the figure, `monitoring` raises the alert, and the orchestrator carries out the action.

Credentials for the services that charge are secrets. `auth` keeps them in a secret store chosen for how the product is run: the operating system's keychain on a single machine, an encrypted store or a secret manager on a shared server. The browser never holds them. See [Cost and billing](../design/cost-and-billing.md).

### Studies

A study is a set of related runs treated together: the trials of a tuning study or a search, or the folds of a cross-validation. Studies are driven from the server through the ordinary control path, so every run in a study can be opened and stepped.

### The gym

An agent's run holds two things side by side in one runner: the environment and the agent. The runner's `rl` component owns the loop between them, which is why a run can pause between observing and acting, or between acting and learning. The loop's boundaries (phase, timestep, episode, update, iteration, sweep) are reported to the kernel like any other boundary.

The model inside an agent is an ordinary model with addresses, reached through the same framework adapter as any other. An agent may hold several.

A snapshot of an agent's run holds the agent's models and optimiser state, the replay buffer, every random source, and the environment's state where the environment can give it. Where it cannot, the snapshot holds the episode's seed and the actions taken so far, and rewind repeats them. What an environment can do is found by the checks made when it is registered, and decides what the timeline offers.

Environment code is user code and runs only in runners. The server keeps the environment's version record and the results of its checks. Markov chains and table-built environments are data, held in the registry and executed in a runner like the rest.

See [The gym](../design/gym.md).

### Stopping early, and the automatic comparison

A study that stops trials early is still a study. The tuner pauses each trial at the points the user chose, ranks the trials that reached a point, and resumes only those that continue. A stopped trial is a paused branch with a reason, which is why it can be resumed. The automatic comparison is a study of studies: one small search per model from the catalogue's suggested set, under one budget. Neither needs anything the kernel does not already do. See [Search and training set-up](../design/search-and-training-setup.md).

### Prompts, cases and retrieval

A prompt version, an evaluation set of cases, a grader and a retrieval set-up are records, versioned like model versions. A prompt run is a job: for each case, retrieve if there is a set-up, fill the template, call the model, grade. Each case is a boundary, so a run can be paused and a case opened. Where the model is one the product hosts, the call goes to a runner's `serving` component and the case can be stepped token by token. Where it is an external connection, the server makes the call, as it does for the assistant. Embedding and searching documents happen in a runner, next to the documents; the server never loads an embedding model. See [Prompt and retrieval tuning](../design/prompt-and-retrieval-tuning.md).

### Compression

Compressing a model produces a new model version whose parent is the original. Quantisation and the pruning of single weights change values and precision, not structure. Removing whole units, heads or layers is surgery and uses its checks. Distillation is a training run with a second, fixed model supplying the targets. A compressed model keeps the addresses of its parent wherever the structure is unchanged, which is what lets the two be compared in lockstep. See [Compression](../design/compression.md).

### Cards, reports and checks

A model card and an experiment report are assembled by the server from records it already keeps. A figure in either is a reference to a recorded value, not a copy typed in, so it can link to its source and can say when that source has changed. Results by group are an evaluation broken down by columns the project names, computed in a runner. Safety checks are prompt runs over suites of cases. All three feed ordinary pipeline gates and health rules. See [Governance](../design/governance.md).

### Experiments on a model

Concept probes, steering, activation patching and the loss landscape are jobs run by the runner's `interpretability` component. None changes the model's weights. A concept probe reads activations and trains a separate small classifier. Steering and patching write activations during a forward pass, through the same path as overwriting a value by hand, and are recorded on the timeline as interventions, so no output made under them can pass for the model's own. Each is priced before it runs, since the cost is counted in forward passes. See [Interpretability](../design/interpretability.md).

A profile, a learning-rate finder, a batch-size finder and a mixed-precision trial follow one pattern: a short trial on a branch, measured, with the run left as it was until the user accepts. See [Training performance](../design/training-performance.md).

### Tuning studies

A tuning study is driven from the server. The tuner observes a run's measures and issues the same commands a user could: branch from a snapshot, change a setting, run for a number of iterations, read the result. Each trial is a branch, possibly on a different compute target. Because the tuner uses the ordinary control path, everything it does is visible and steppable.

## How a step works on a remote run

1. The user clicks "step" in the frontend with the unit set to "layer".
2. The frontend sends the request to the server's API.
3. `sessions` finds the runner for that run and relays the command.
4. The runner's `agent` passes it to the `kernel`, which sets the target boundary and releases the framework adapter.
5. The adapter executes until it reaches the boundary, holds, and signals the kernel.
6. `probes` capture summaries at that address.
7. The kernel checks breakpoints, updates the cursor and emits an event.
8. The `agent` sends the event and summaries to the server.
9. `sessions` relays them on the live stream. The frontend updates.

A local run follows the same path; the runner is simply a process on the same machine.

## How a pipeline run works

1. A trigger fires: a source change, new data, a schedule, or a person.
2. `pipelines` resolves the build and, if needed, builds the environment image.
3. For each stage, `pipelines` asks the `orchestrator` for a job. The `orchestrator` picks a compute provider, which starts a runner.
4. A training stage is an ordinary run. It appears in the frontend and can be opened, paused and stepped.
5. Gates read measures and artifacts from the `registry` and pass or stop the pipeline.
6. On success, the model version is registered, labelled, and optionally delivered.

## Proposed technology

| Concern | Proposal | Status |
|---|---|---|
| Frontend | React with TypeScript | React decided; the rest proposed |
| Backend language | Python | Proposed |
| Primary framework | PyTorch | Proposed |
| Classic machine learning | scikit-learn and a gradient boosting library through a second adapter | Proposed |
| Stepping mechanism | To be decided: module hooks, a graph interpreter, or gated execution | Open, design question D1 |
| API | HTTP for requests, WebSocket for the live stream | Proposed |
| Server to runner | A streaming connection opened by the runner | Proposed, design question D3 |
| Metadata database | SQLite in single-machine mode, PostgreSQL on a shared server | Proposed |
| Artifact store | Local disk in single-machine mode, object storage otherwise | Proposed |
| Containers | Standard container images; a local container engine first, a container cluster after | Proposed |
| Cloud | One provider first, behind the compute provider contract | Open, design question D5 |
| Pretrained models | Hugging Face formats and hub | Proposed |
| Assistant models | The OpenAI-compatible chat interface for self-hosted models. Claude and OpenAI first as hosted providers. | Providers decided; how each is reached is proposed |
| Prices and billed amounts | The price APIs and the billing exports or cost reports of Google Cloud, AWS and a node provider; usage and cost reports from Claude and OpenAI | Sources decided; which is built first is open, design question D5 |
| Sign-in | Google through OpenID Connect, with a client the team registers; built-in accounts with passwords; authenticator-app codes and passkeys as the second step | Methods decided; the rest proposed, design questions D37 to D39 |
| Source repositories | Git, read with a project credential; a manifest file per repository | Proposed, design questions D35 and D36 |
| Environments for agents | The Gymnasium interface, as the one environments are brought in through; the product's own loop between agent and environment | The interface is decided; the loop is proposed, design question D40 |
| Secret store | The operating system's keychain in single-machine mode; an encrypted store kept by the server on a shared server; an external secret manager later | Proposed, design question D30 |
| Documentation index | An index by words and an index by meaning, kept by the server; the embedding model to be chosen | Indexing and scoring decided; the rest open, design question D28 |

## Architectural risks

| Risk | Why it matters | How we plan to reduce it |
|---|---|---|
| Environments that cannot be saved | Rewind is the product's central promise, and many environments brought in from packages cannot save and restore their state. | Check each environment when it is registered. Fall back to repeating recorded actions from a seed, then to episode starts. Say which applies before a run starts (GYM-32). |
| Owning the reinforcement learning loop | Stepping between observe, act and learn means the product runs the loop itself, so each method is ours to implement and get right. | Start with a short list of well-understood methods. Check each against published results on reference environments. Decide in an ADR (design question D40). |
| Pausing inside a forward pass without changing model code | The core of NFR-1 and RUN-3. Each candidate mechanism has gaps (control flow, compiled models, custom layers). | Prototype the candidates on real models before committing. Decide in an ADR. |
| Remote stepping feels slow | Every step is a network round trip, and tensors are large. | Send summaries, fetch tensors on request. Set the 300 ms target (NFR-6) and benchmark it early. Let the user step by coarser units when far away. |
| Paused runs on paid compute cost money | A paused GPU bills the same as a busy one. | Parking (CMP-9). Show cost while paused. |
| Complete capture of run state | One missed piece breaks replay, and also breaks parking and recovery. | A state checklist per framework adapter. Replay-equality tests for every model family. |
| Snapshot size and transfer time for large models | Parking and moving a multi-gigabyte model takes time and storage. | Deduplicate unchanged tensors. Upload in the background. Retention rules. |
| Runners execute user code | A runner can do anything the user's code does, with whatever credentials it holds. | User code never runs in the server. Runners get narrow, short-lived credentials. Decide the isolation level in an ADR. |
| Address stability under surgery | If addresses shift unpredictably, breakpoints, probes and lineage break. | Design addressing with surgery and chains in mind from the start. |
| Overhead when idle | If stepping support slows every run, users will turn it off. | The 5% target (NFR-5), benchmarked from the first phase. |
| One abstraction for very different model families | A contract shaped around neural networks may fit trees badly. | Partial, declared capabilities. Detail profiles per family. Check the contract against a classic model on paper in phase 0. |
| An online learning layer degrades a model in use | Feedback can be wrong or adversarial. | Fixed base model, separate timeline, rollback, guard rails (ONL-7). |
| A bandit's beliefs are too large at LLM widths | One table per action grows with the square of the feature width: about 134 MB per action at width 4,096. | Optional projection to a smaller width, or one shared model over input and action features. Decide in an ADR (design question D17). |
| A bandit explores where a wrong action is costly | Exploration deliberately takes actions that look worse. | Shadow mode (ONL-14), a default action, an exploration limit, freeze. |
| The spend shown is wrong | A fetched price is a list price, a hand-entered one can be stale, and the product cannot see credits or what was started outside it. A wrong figure shown with confidence is worse than none. | Labelled as an estimate with what it omits (BIL-4). Prices fetched from providers and flagged when a fetch is stale (BIL-2). Unpriced usage shown as unpriced. Billed amounts brought in and compared (BIL-20, BIL-23), with a rule on the difference. |
| A provider changes its price or billing interface | Fetching breaks, and estimates freeze at old prices. | The last price is kept and its age shown. A rule flags a stale fetch. Each provider's interface sits behind the compute provider contract, so a change touches one provider. |
| A session is taken over | Whoever holds a session can reach secrets, spend money and promote models. | A second step, idle time and longest life, verification again for sensitive actions (SGN-9), sessions listed and endable, notice of a new device, everything recorded. |
| An administrator is locked out, or a reset is abused | Recovery paths are the usual way round a second step. | Recovery codes at set-up, including for the first administrator. Resets only by an administrator, after verifying again, and recorded (SGN-8). |
| A repository is read wrongly | A model missing from home, or shown at the wrong commit, sends a user to the wrong thing. | A manifest the team controls, not a scan. The commit shown on every model. A failed read is an error, and the last good reading stays in use (REP-3). |
| A stored credential is exposed | The keys held are the ones that can spend the team's money. | A secret store suited to the mode (SEC-8 to SEC-10). Never shown after saving, never sent to the browser or to a model, never logged. Runners get narrow, short-lived credentials. |
| The tuner spends without limit | Parallel trials on cloud compute multiply cost. | Budgets in trials, time and cost are required to start a study (TUN-5). |
| A small model makes a wrong tool call | Local models produce malformed or mistaken calls more often than frontier models. | Every call is checked against its definition (AST-15). Changes need approval (AST-18). Check sets show how a model does before it is assigned (AST-14). |
| The router sends a question to the wrong agent | The user gets a narrower answer than they should, or is asked to approve something they did not want. | Each reply names its agent and the user can switch (AST-30, AST-31). A check set measures routing. The agents that only answer have no tools that change anything. |
| The index brings in the wrong passages | An answer is built on documentation that only looks related. | Relevance scoring with a set score to pass; "not covered" when nothing passes; passages and scores shown (AST-36). A check set measures retrieval. |
| Text the assistant reads steers it | Dataset rows, logs and model outputs can contain text written to look like instructions. | Tool results are treated as data (AST-22). The assistant has only the user's permissions. Costly and irreversible actions always ask. |
| Project data reaches an outside company | An external connection is sent whatever the assistant puts before the model. | External connections are off for a project by default (AST-21). Each reply shows its connection. Secrets are never sent to any model. |
| A judge model grades wrongly and is believed | Prompt and safety results rest on its grades, and a model's opinion looks like a measurement. | Its agreement with people is measured on a sample and shown (PRM-5). Unmeasured or low agreement is marked wherever the grades appear. Rules are preferred where a rule can decide. |
| Evaluation cases are tuned against until they mean nothing | A prompt, a threshold or a model fitted to its own evaluation cases reports a figure that will not hold. | A held-out part for prompts (PRM-18), the protected test set (DAT-8), and saved case sets marked once tuned against (EVL-25). |
| A card or a passed check is read as a certificate | "Fairness within limits" and "safety checks passed" invite more trust than a finite set of cases can support. | Wording that states cases passed in a named suite. Limits are the project's own. The product states what the checks do not show (GOV-9, GOV-13). |
| Speed figures for a compressed model do not hold elsewhere | Speed depends on hardware and software, and a sparse model may not be faster at all. | Every figure names its compute target (CPR-4). Measured, never estimated from size. |
| Stopping early discards the eventual winner | A trial that starts slowly is cut before it overtakes. | Stopped trials are kept and resumable; likely slow starters are marked (TUN-12). |
| Interpretability results are over-read | A probe that reads a concept, or a direction that steers an output, looks like an explanation of how the model works. | A control on every concept probe. A one-line caution on each view (INS-22 to INS-25). Steering is always marked as an intervention. |
| Profiling slows the run it measures | Timing every layer has a cost, and timing GPU work means waiting for it to finish. | Phase totals are cheap and always on; the detailed profile runs for a set number of iterations and reports its own overhead (TRN-14). |
| A remedy for imbalance or an augmentation leaks into validation | The result looks better than it is, and nothing on the screen shows why. | Resampling and augmentation are applied only to training rows, inside each fold, by the product and not by the user's own code (DAT-11, DAT-12). A test checks it. |
| Breadth | Twenty-nine capability areas across three deployable parts. | Hold to the phase order. Separate tracks after phase 2 so platform, model, refinement, assistant and gym work do not block each other. |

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
| Server | Frontend | Assistant replies, proposed actions | Live stream |

The contract between server and runner (commands, events, the cursor, addresses, capability declarations) is defined once, in a shared module, and versioned.

## Server components

| Component | Owns | Requirement groups |
|---|---|---|
| `api` | The public API: control requests and the live event stream | INT-1, INT-4 |
| `auth` | Sign-in, roles, API tokens, secrets; the assistant acting on a user's behalf | SEC-1, SEC-3, SEC-4, SEC-6, SEC-7, AST-20 |
| `registry` | Metadata: projects, models, versions, datasets, runs, snapshots, lineage, measures, audit log; leaderboards | REG, EVL-8, DSH-2 |
| `artifacts` | The artifact store: snapshots, exports, evaluation outputs, logs, retention | REG-6, CMP-8 |
| `orchestrator` | Job lifecycle: queueing, placement, parking, recovery, budgets | CMP-2, CMP-9, CMP-10, CMP-11, CMP-13 |
| `compute` | Compute providers: local, container, virtual machine, cloud | CMP-1, CMP-3 to CMP-6, NFR-8 |
| `pipelines` | Builds, environment images, pipelines, triggers, gates (including data checks and drift), promotion, delivery | PIP, DAT-4, DRF-7 |
| `sessions` | The directory of live runs, and the relay of commands and events between frontend and runners | CMP-7, NFR-6, NFR-7 |
| `inference` | Routing predictions and chat to the right runner; batch prediction jobs; endpoints; prediction records and outcomes, including those sent in for models used elsewhere | INF-5, INF-7, INF-9, INF-10, DRF-2 |
| `tuner` | Failure rules and studies of related runs: the reinforcement learning tuner, grid and random search, and cross-validation | TUN-1 to TUN-7, TUN-9, TUN-10, EVL-4 |
| `assistant` | The chat assistant: the router agent and the specialist agents, connections to language models, the model for each assistant task and agent, the documentation index and relevance scoring, conversations, tools built from the published API, checking of tool calls, proposed actions and approvals, what may be sent to external models, use and budgets | AST-2 to AST-6, AST-8 to AST-39 |
| `monitoring` | Health statuses and their rules, including rules that projects define; per-model limits; drift over time; dashboard summaries; alerts; system health | DSH-1, DSH-3 to DSH-7, DSH-11 to DSH-21, DRF-1, DRF-3, DRF-4 |

## Runner components

| Component | Owns | Requirement groups |
|---|---|---|
| `agent` | The runner's connection to the server: receives commands, sends events, reconnects. The boundary that keeps user code out of the server. | SEC-2, SEC-5, NFR-7, XMD-1 |
| `kernel` | Run lifecycle, cursor, stepping, breakpoints, detail profiles | RUN |
| `probes` | Reading, summarising, watching and overwriting values; internal drift per layer | INS, DRF-6 |
| `timeline` | Snapshots, rewind, branches, lineage records, replay | TML |
| `surgery` | Structural edits and their validation, including head replacement | SRG |
| `training` | Training, pretraining and fine-tuning jobs, data sources, evaluation, export | TRN, TUN-8, CMP-12 |
| `bridge` | Lockstep comparison, grafting, activation injection, training one model from another | XMD-2 to XMD-5 |
| `chains` | Chains of models: definition, stage-by-stage stepping, training across stages | CHN |
| `online` | Online learning layers | ONL |
| `serving` | Executing predictions and chat on a loaded model, including stepped mode | INF-1 to INF-4, INF-6, INF-8 |
| `evaluation` | Measures and diagnostic data by task, the noise in each measure, feature importance, per-prediction explanations, thresholds, behaviour change between versions | EVL-2, EVL-3, EVL-5 to EVL-7, EVL-9 to EVL-11, DRF-5, DRF-9 |
| `graph` | The model graph and addressing | BLD-3 |
| `frameworks` | Adapters between the runner and each framework | BLD-2, BLD-5, BLD-7, CMP-14, NFR-1 |
| `builders` | Model templates, the model spec, LLM architecture definition, tokeniser training | BLD-1, BLD-4, BLD-6, BLD-8 to BLD-12 |
| `storage` | Local snapshot cache and transfer to the artifact store | TML-7, NFR-3, NFR-9 |
| `data` | Reading datasets and prediction records, recorded splits, dataset profiles, drift scores, fitted preprocessing | EVL-1, DAT-1 to DAT-3, DRF-8 |

Inside the runner, components are layered. `graph`, `frameworks`, `builders`, `storage` and `data` are the foundation. `kernel`, `probes`, `timeline`, `surgery`, `training`, `evaluation`, `bridge`, `chains`, `online` and `serving` are the core and depend on the foundation. `agent` is the only way in from outside.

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
| Workspace | The main screen for one run: step controls, cursor, and the panels below | RUN, INT-2 |
| Graph | The model's structure, the current position, breakpoints | BLD-3, RUN-11 |
| Inspector | Tensor summaries, histograms, attention, tree and cluster views | INS |
| Timeline | Snapshots, branches, lineage; rewind and branch | TML |
| Playground | Predictions and chat, including stepped mode and side-by-side | INF |
| Runs | All runs with status, position and compute | REG-5, CMP |
| Compute | Compute targets, queue, usage and cost | CMP |
| Pipelines | Pipeline definitions, runs, gates, approvals, promotion | PIP |
| Registry | Projects, models, versions, datasets, provenance | REG |
| Surgery | Planning, validating and applying structural edits | SRG |
| Compare | Two states or two models side by side | INS-5, XMD |
| Chains | Building and stepping chains | CHN |
| Online | Online learning layers: feedback stream, updates, rollback | ONL |
| Tuning | Failure rules, studies, trials | TUN |
| Settings | Users, roles, tokens, secrets; assistant connections, the model for each assistant task and agent, the documentation index | SEC, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-35, AST-37 |
| Dashboard | Project state, health, build statuses, model health, system health, alerts | DSH |
| Evaluation | Measures, diagnostic charts, feature importance, explanations, threshold, leaderboard, cross-validation | EVL |
| Data | Dataset profiles, splits, drift | DAT |
| Drift | A model's inputs, outputs, performance, behaviour and internals over time | DRF |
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

Each compute provider on the server provides: check that the target is reachable and has the resources asked for, start a runner there with a given environment image and build, report its status, stop it, and release the resources. Everything after the runner starts is the same for every provider, because the runner connects back to the server and takes commands over the same contract.

### Builds and environment images

A build pins everything a job depends on: code reference, model spec, dataset version, environment image, parameters and resource needs. The environment image holds the runner, the framework and the user's code. For the local target the image is optional and the runner starts as a plain process.

### Chains

A chain is a graph whose nodes are models. It has its own addresses, formed from the stage name followed by the address inside that stage's model, so every existing capability (breakpoints, probes, surgery) works inside a chain. All models in a chain run in one runner.

### Online learning layers

An online learning layer is a small trainable layer attached to a model whose own weights stay fixed. It lives in a long-lived run that serves predictions and applies updates as feedback arrives. Each update is a boundary, so the stream can be paused and stepped. The layer has its own timeline, separate from the model underneath.

Online learning layers come in kinds under one contract: say where the layer reads from and whether it writes back, produce an output or a decision, accept feedback and update, expose state a person can read, and capture and restore state exactly. Two kinds are built in. A gradient correction adjusts the model's output by small gradient steps. A neural linear bandit reads the features of any layer, chooses among actions with a Bayesian linear model, and learns from rewards by exact updates; its decisions and updates are both boundaries. See [Neural linear bandits on LLM layers](../design/neural-linear-bandits.md).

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

### Studies

A study is a set of related runs treated together: the trials of a tuning study or a search, or the folds of a cross-validation. Studies are driven from the server through the ordinary control path, so every run in a study can be opened and stepped.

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
| Documentation index | An index by words and an index by meaning, kept by the server; the embedding model to be chosen | Indexing and scoring decided; the rest open, design question D28 |

## Architectural risks

| Risk | Why it matters | How we plan to reduce it |
|---|---|---|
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
| The tuner spends without limit | Parallel trials on cloud compute multiply cost. | Budgets in trials, time and cost are required to start a study (TUN-5). |
| A small model makes a wrong tool call | Local models produce malformed or mistaken calls more often than frontier models. | Every call is checked against its definition (AST-15). Changes need approval (AST-18). Check sets show how a model does before it is assigned (AST-14). |
| The router sends a question to the wrong agent | The user gets a narrower answer than they should, or is asked to approve something they did not want. | Each reply names its agent and the user can switch (AST-30, AST-31). A check set measures routing. The agents that only answer have no tools that change anything. |
| The index brings in the wrong passages | An answer is built on documentation that only looks related. | Relevance scoring with a set score to pass; "not covered" when nothing passes; passages and scores shown (AST-36). A check set measures retrieval. |
| Text the assistant reads steers it | Dataset rows, logs and model outputs can contain text written to look like instructions. | Tool results are treated as data (AST-22). The assistant has only the user's permissions. Costly and irreversible actions always ask. |
| Project data reaches an outside company | An external connection is sent whatever the assistant puts before the model. | External connections are off for a project by default (AST-21). Each reply shows its connection. Secrets are never sent to any model. |
| Breadth | Twenty-one capability areas across three deployable parts. | Hold to the phase order. Two tracks after phase 2 so platform and model work do not block each other. |

# 04 — Glossary

Status: Draft for review
Last updated: 2026-12-12

These terms have one meaning across all documents, module READMEs and, later, the code.

| Term | Meaning |
|---|---|
| Act mode | The assistant's mode in which it proposes actions, one at a time, for the user to approve. |
| Action | One of the choices available to a bandit layer. Also called an arm. |
| Adapter | A small trainable module attached to an existing model so that fine-tuning changes the adapter and leaves the original weights fixed. Not the same as a framework adapter. |
| Address | A stable name for one component of a model: a layer, a parameter, or an activation at a layer's input or output. Inside a chain, the stage name comes first. |
| Agent (assistant) | One part of the assistant with its own instructions and its own tools: the router, the model builder, the pipelines agent, the models and setup agent, the documentation agent. Not the runner's `agent` component, which is the runner's connection to the server. |
| Approval setting | A user's choice, for each class of tool, of whether the assistant must ask first. One class always asks. |
| Artifact | A stored file produced by a run or pipeline: a snapshot, an exported model, an evaluation output, a log. |
| Artifact store | Where artifacts are kept: local disk in single-machine mode, object storage otherwise. |
| Assistant | The chat helper reached from the question box on every screen. It is a set of agents that answer questions about the user's work and propose actions. Not the playground, where a user chats with their own model. |
| Assistant task | One kind of work an agent asks of a model, which can be given to its own model: route, answer, call tools, plan, advise, diagnose, draft, summarise, score documentation. |
| Backend | The server application together with the runners it launches. One of the two applications. |
| Bandit layer | An online learning layer that is a neural linear bandit. |
| Behaviour change | The share of predictions on a fixed reference set that differ between two versions of a model. |
| Block | One repeated unit of a transformer: an attention part and an MLP part, each adding its result to the residual stream. |
| Boundary | A point where a run can pause with consistent state, for example between two layers or between two iterations. |
| Branch | A new path on the timeline that starts from a snapshot and diverges from the original run. |
| Breakpoint | A rule that pauses a run when it reaches a location, when an event occurs, or when a condition holds. |
| Build | A complete, reproducible definition of a job: code reference, model spec, dataset version, environment image, parameters and resource needs. |
| Bypass | Letting the residual stream pass a layer unchanged, to compare the output with and without that layer. |
| Chain | Models connected so that the output of one feeds the next. |
| Check set | For one assistant task, a fixed list of requests with known good results, used to try a model before assigning it. |
| Compute provider | The server component that knows how to start and stop runners on one kind of compute target. |
| Compute target | A place a job can run: local, container, virtual machine or cloud. |
| Concept change | The relationship between inputs and outcome moving, so that a model is less right on inputs that look the same. Read from performance falling while inputs are steady. |
| Connection | One language model the assistant may use: an OpenAI-compatible endpoint for a self-hosted model, or a hosted provider. Marked local or external. |
| Contribution | What one layer added to the residual stream: its size, the outputs it pushed towards or away from, and its effect on the output chosen. |
| Cross-validation | Dividing data into k folds and making k runs, each holding out one fold, to measure a model more reliably. |
| Cursor | A run's exact current position, in every unit that applies: epoch, iteration, phase, layer, token, stage. |
| Dashboard | A screen that shows the state of many things at once: health, statuses, key measures and charts. |
| Dataset profile | A summary of a dataset computed when it is registered: per column, its type, share missing, range and distribution. |
| Decision | One choice made by a bandit layer for one input. A step unit. |
| Decision log | The stored record of a bandit layer's inputs, actions, drawn values and rewards. |
| Decoded prediction | The output the model would give if it stopped at a chosen layer, found by passing that layer's state through the head. Known in research as the logit lens. |
| Detail profile | For a model family: the default step unit, the summary shown at each step, and the finer and coarser units available. |
| Documentation index | The product's documentation split into passages and indexed by words and by meaning, so that the passages relevant to a question can be found. |
| Drift | A change over time against a reference. For data, in a distribution. For a model, in its inputs, its outputs, its performance, its behaviour between versions, or its internals. |
| Environment image | A container image holding the runner, the framework, the dependencies and the user's code. |
| Explanation | For one prediction, how much each input feature pushed the result up or down. |
| Exploration | Choosing an action to learn about it, when another action has the better current estimate. |
| External connection | A connection to a model outside the team's own network. What may be sent to one is set per project. |
| Failure rule | A health rule whose action is to pause the run, such as one for a diverging loss. It can start a tuning study. |
| Feature importance | How much a model relies on each input feature overall. |
| Fitted preprocessing | Steps such as scaling or encoding whose values are learned from the training data and must be applied identically at prediction. |
| Fold | One of the k parts in a cross-validation. |
| Framework adapter | The runner component that connects EpochMirror to a specific framework such as PyTorch or scikit-learn. |
| Frontend | The React web application. One of the two applications. |
| Gate | A pipeline check that must pass for the pipeline to continue. |
| Graft | Copying weights from an address in one model to a compatible address in another. |
| Hand-over | One agent passing the conversation to another, with a summary of what was done. |
| Head | The final layers of a model that turn its internal representation into its output. Replaced during typical LLM fine-tuning. |
| Health rule | A signal, a warning limit, a failing limit, a window, a warm-up and an action. A failure rule is a health rule whose action is to pause the run. |
| Health status | Healthy, warning, failing or unknown, always shown with a reason. Runs, pipelines, model versions, data and the system each have one. |
| Internal drift | How far a model's weights, and its activations on a fixed reference set, have moved from a reference snapshot, per layer. |
| Interval | A stretch of execution defined by a count of iterations or epochs, a wall-clock duration, or a stopping condition. |
| Intervention | Overwriting a value in a paused run, such as an activation or a weight. |
| Iteration | One training step: one batch through forward, loss, backward and optimiser update. For classic models, the algorithm's own unit, such as one boosting round. |
| Job | A request to execute a build on a compute target. A job produces a run. |
| Kernel | The runner component that advances runs and pauses them at boundaries. |
| Leaderboard | Model versions trained for the same task on the same dataset version, ranked by a chosen measure. |
| Lineage | The record of how each state on the timeline came from its parent: by running, by branching, by intervention, by surgery or by a tuning trial. |
| Lockstep | Advancing two or more runs together so they pause at matching boundaries. |
| Model graph | EpochMirror's own description of a model's structure, independent of framework, in which every component has an address. |
| Neural linear bandit | A learner in which a neural network supplies features and a Bayesian linear model per action estimates reward and uncertainty. It chooses among actions and learns from rewards by exact updates. |
| Noise | How much a measure moves by chance when nothing has changed. Estimated for every key measure and shown with it. |
| Observe mode | A health rule being evaluated and recorded without raising alerts or taking action. |
| Online learning layer | A small trainable layer attached to a trained model. It updates from feedback while the model is in use; the model underneath stays fixed. It comes in kinds: gradient correction and neural linear bandit are built in. |
| Outcome | What actually happened for a prediction, arriving later: whether the customer did churn. Needed for performance drift. |
| Parking | Snapshotting a paused run and releasing its compute, so it costs nothing while idle. Resuming restores it. |
| Phase | One part of an iteration: forward, loss, backward, or optimiser update. In the roadmap, "phase" means a stage of delivery. |
| Pipeline | A sequence of stages that builds, trains, checks and promotes a model automatically. |
| Plan mode | The assistant's mode in which it reads and writes a plan but proposes no actions. |
| Population stability index | A standard score for how far a distribution has moved. Below 0.1 is read as low drift, 0.1 to 0.25 as moderate, above 0.25 as high. |
| Prediction record | The stored input, output and model version for one prediction, and its outcome when known. |
| Probe | A reader attached to an address that captures a value when the run passes it. |
| Promotion | Moving a stage label, such as "production", to a model version. |
| Proposed action | Something the assistant wants to do, shown on a card with its values and cost, and run only when approved. |
| Push back | Returning a run to an earlier state (rewind). Across models, also moving state or gradients from one model to another. |
| Registry | The server's record of projects, models, versions, datasets, runs, snapshots, lineage and pipelines. |
| Relevance score | A number from 0 to 1 for how well a passage of documentation answers a question. Only passages above a set score are brought in. |
| Replay | Re-executing from a snapshot to reach a later state. |
| Residual stream | The channel that runs through a transformer's whole stack, holding one vector per token position. Each block reads from it and adds to it. |
| Reward | The signal a bandit layer or the tuner learns from: a number saying how good an outcome was. |
| Rewind | Restoring a run to a snapshot. |
| Router | The agent that reads each question and hands it to one specialist agent. It has no tools. |
| Run | One model, chain or online learning layer executing one job. The unit that the kernel controls. |
| Runner | The backend process that sits next to a model and executes it. The server starts one per job on the chosen compute target. |
| Server | The long-lived backend process that coordinates and keeps records. |
| Session | A user's live connection to a run, through the server. |
| Shadow mode | A bandit layer deciding and learning without its choice being used. |
| Single-machine mode | The server, a local runner and the frontend on one machine, with no sign-in and no cloud account. |
| Smallest change that matters | For a model's key measure, the size of drop worth acting on. A judgement, set per model, with a default by kind of measure. |
| Snapshot | A stored copy of a run's full state: weights, optimiser state, random number generator state, data position and counters. |
| Split | The division of a dataset into training, validation and test sets, recorded so it can be reproduced. |
| Stage | One model in a chain. In a pipeline, one step of the pipeline. |
| Step unit | The granularity of one step: layer, block, token, timestep, phase, iteration, interval, epoch, stage, update, decision or trial. |
| Study | A set of related runs treated together: the trials of a tuning study or search, or the folds of a cross-validation. |
| Surgery | A structural change to a model: replacing its head, or inserting, removing, replacing, resizing or freezing parts of it. |
| Tap | The point where an online learning layer reads features: a layer, and a rule for reducing token positions to one vector. |
| Threshold | The value above which a classifier's score becomes a positive decision. Saved with the model version. |
| Timeline | The stored history of a run and its branches, made of snapshots and lineage records. |
| Timestep | One position in a sequence as a model processes it. For generation this is one token. |
| Tool (assistant) | One operation of the published API, described to a model so that it can ask for it to be used. |
| Trial | One attempt in a tuning study: a branch in which one adjustment is tried and scored. |
| Tuner | The server component that runs tuning studies using reinforcement learning. |
| Tuning study | A search for settings that make a failing or underperforming run work, made of trials within a budget. |
| Update | One change to an online learning layer, from one example or small batch of feedback. |
| Update size | For one layer, the size of one iteration's change to its weights divided by the size of the weights. Comparable across layers and models. |
| Warm-up | The period at the start of a run during which a health rule does not apply. |
| Watch | A probe that records its value at every step without pausing the run. |

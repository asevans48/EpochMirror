# 00 — Vision

Status: Draft for review
Last updated: 2026-12-12

## What EpochMirror is

EpochMirror is a model operating system. It treats every model run, whether training, fine-tuning or answering a request, as a process the user controls. A run can be started, paused, stepped, inspected, rewound, branched, modified and resumed, at the level of detail that suits the model.

It is two applications:

- A **backend** server that builds models, runs them on whatever compute is chosen, runs model CI/CD, and keeps the metadata.
- A **frontend** web application, built in React, where users see and control everything.

The same controls apply to a linear regression, a classic machine learning model, a neural network and a large language model, whether it runs on a laptop, in a container, on a virtual machine or in the cloud.

## The problem

Model development today is mostly run-to-completion:

- **Runs are opaque.** A training loop or a forward pass executes end to end. Looking inside means adding hooks or print statements by hand, differently for each framework and model.
- **Checkpoints are coarse.** Going back to "just before the loss spiked" is usually impossible.
- **Structural change means restarting.** Replacing a model's head, adding layers or freezing part of it is done in a script, outside the run, with no record of what changed.
- **Remote runs are even more opaque.** Once a job is sent to a container or a cloud machine, the user gets logs and a final file. There is no pausing it to look inside.
- **Pipelines are black boxes.** Model CI/CD reports pass or fail. When a training stage fails, the user reruns it somewhere else to find out why.
- **Cross-model work is ad hoc.** Chaining models, comparing them or training one from another is custom code every time.
- **Tools are split by model family and by stage.** One tool for training, another for tracking, another for pipelines, another for trying the model out.

## What we want users to be able to do

1. **Build** models: classic machine learning models, neural networks, and LLMs, including LLMs defined and trained from the ground up.
2. **Train anywhere**: on local resources, in containers, on virtual machines, or on cloud resources, with the same job definition.
3. **Step** through a run at the right level of detail for the model: an LLM layer by layer and token by token, a neural network iteration by iteration, a boosted model round by round.
4. **Stop** a run at any boundary and look at everything inside it, wherever it is running.
5. **Push back**: rewind a run to an earlier state and continue from there, possibly on a different path.
6. **Fine-tune by changing structure**: strip the head from a pretrained LLM, add new layers, and train them. This is the usual way LLMs are fine-tuned, and it should be a recorded, reversible operation.
7. **Recover from failure**: when a new deep layer fails to train, let a reinforcement learning tuner search for parameters that work, with every attempt visible.
8. **Add an online learning layer** to a trained model, so its output keeps improving from feedback without retraining the model underneath.
9. **Chain models**, step through the chain, and train across it.
10. **Use the model**: get predictions from predictive models and chat with language models, with the same step controls available.
11. **Automate** all of this in pipelines with gates and promotion, where any stage can still be opened, paused and inspected.
12. **Ask**: put a question to an assistant from any screen, about which model to build, which settings and parameters to use, or why something failed, and let it carry out what the user approves. Behind the question box are agents that help build models, set up and perform CI/CD, and answer questions about models, setup and the documentation. They run on models the team chooses.
13. **Know the cost**: see an estimate before starting anything that costs money, what has been spent so far, and where the money went, by tool and by service.
14. **Start from home**: sign in, see the models in the repositories you follow, what has failed and what is building, and pick up where you left off.
15. **Learn by acting**: train an agent in an environment and step it like any other run. Pause at a timestep, follow a reward back through an episode, rewind and try a different action. Start from Markov chains and small environments that have exact answers, and reach agents whose values and policies are models like any other in the product.
16. **Refine**: find a learning rate, stop losing trials early, compare the usual models automatically inside a budget, read the cases a model gets wrong, tune a prompt and the passages retrieved for it, and make a model smaller, each time with what it cost in quality shown beside what it gained.
17. **Account for it**: have a model card drafted from the records, assemble a report of what was tried, see results by group, and run safety checks against the parent model, before a version is promoted.
18. **Understand**: ask questions of a model, not only look at it. Test whether an idea can be read from a layer, push the model along a direction and watch the output move, find which part carries a fact, see where the time of a run goes and which settings of a search mattered.

The aim is that anything should be possible. These building blocks (addressable models, recorded structural edits, chains, online layers, a tuner) are meant to combine freely.

## The operating system metaphor

The metaphor is a design guide. It tells us which component owns which concern.

| OS concept | EpochMirror concept |
|---|---|
| Process | A run: one model executing a training or inference job |
| Scheduler | Kernel: decides when a run advances and where it pauses |
| Instruction pointer | Cursor: the run's exact position (epoch, step, phase, layer, token) |
| Debugger breakpoints | Breakpoints on locations, events and conditions |
| Memory inspection | Probes: read weights, activations and gradients at an address |
| Address space | Model graph: every component has a stable address |
| Filesystem snapshots | Timeline: snapshots, rewind, branches, lineage |
| Device drivers | Framework adapters for PyTorch, scikit-learn and others |
| Hardware | Compute targets: local, container, virtual machine, cloud |
| Job control | Orchestrator: places jobs on compute targets and tracks them |
| Pipes | Chains: one model's output feeds the next |
| Live patching | Surgery: structural edits to a model during a run |
| System catalogue | Registry: metadata for models, versions, data, runs and lineage |
| Init and scheduled jobs | Pipelines: model builds and CI/CD |
| Desktop | The frontend |

## Design principles

1. **Every run is steppable.** If it executes, it can be paused at a defined boundary.
2. **The right level of detail by default.** Each model family opens at the step unit that makes sense for it. The user can always go finer or coarser.
3. **Everything has an address.** Any layer, parameter or activation can be named the same way everywhere.
4. **State is reversible.** Any state the user could inspect, they can return to.
5. **Changes are recorded.** Every edit, intervention, surgery and tuning attempt lands on the timeline with enough detail to undo or replay it.
6. **Same controls on every compute target.** A run in the cloud can be paused and inspected like a run on the laptop.
7. **Pipelines are not black boxes.** Anything automation runs, a person can open and step through.
8. **Observation is cheap when unused.** A run with no probes or breakpoints should cost close to a native run.
9. **Non-invasive.** Existing model code should work without being rewritten for EpochMirror.
10. **Your infrastructure.** The backend is self-hosted. Models and data stay on machines and accounts the user controls.

## Who it is for

| User | What they need |
|---|---|
| ML engineer | Find out why training diverged, go back to before it did, try a fix without restarting, on whatever compute the job needs |
| LLM builder | Fine-tune by replacing heads and adding layers, or build an LLM from scratch, with visibility into every block |
| Researcher | Inspect and intervene on internals; compare and chain models; test new ideas such as online learning layers |
| Data scientist | Train standard models with visibility into each iteration, then try predictions straight away |
| MLOps engineer | Reproducible builds, pipelines with gates, promotion, and full provenance |
| Student or educator | Watch a model learn one step at a time |

## What success looks like

- A user trains a model on a cloud machine, pauses it from the browser at a chosen layer on a chosen step, and reads the activations.
- A user whose training run diverges rewinds to an earlier snapshot, lowers the learning rate and continues on a new branch.
- A user loads a pretrained LLM, strips its head, adds new layers, fine-tunes only the new parts, and chats with the result.
- The new layers fail to train. The user starts a tuning study, watches the trials as branches on the timeline, and adopts the best one.
- A user attaches an online learning layer to a trained model and watches its output improve from feedback, one update at a time.
- A user chains an LLM into a classifier, steps through the chain stage by stage, and drills into either model.
- A pipeline retrains a model when new data arrives, stops at a failed gate, and the user opens the failed training stage and steps through it.

## Related documents

- [01 — Scope](01-scope.md)
- [02 — Requirements](02-requirements.md)
- [03 — Architecture](03-architecture.md)
- [04 — Glossary](04-glossary.md)
- [05 — Roadmap](05-roadmap.md)
- [06 — Open questions and risks](06-open-questions.md)

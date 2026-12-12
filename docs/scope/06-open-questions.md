# 06 — Open questions and risks

Status: Draft for review
Last updated: 2026-12-12

## Assumptions that need confirming

The scope documents are built on these readings of the brief. Each needs a yes or a correction from the product owner before sign-off.

| Id | Topic | Assumption used | If wrong, what changes |
|---|---|---|---|
| A1 | "Timestamp by timestamp" | Sequence position: one token for an LLM, one timestep for a recurrent model. Wall-clock time is handled by intervals. It may instead, or also, have meant stepping a forecasting model through time; that is covered at lower priority by BLD-12 and RUN-16. | Step units in [01 — Scope](01-scope.md), RUN-9, RUN-10; the priority of BLD-12 and RUN-16 |
| A2 | "Stop and push back across models" | Rewind a run; do so for several models; move weights, activations and gradients between models; chain models. | The XMD group, parts of CHN |
| A3 | "Create new concepts like deep neural layers in LLMs" | Structural edits to an existing model (head replacement, layer insertion) followed by fine-tuning. | The SRG group, TRN-5 |
| A4 | What "CI/CD" covers | Model pipelines: reproducible builds, training, evaluation, gates, promotion, and delivery of the promoted model to a destination. It does not cover CI/CD for application source code or running production serving. | The PIP group, the out-of-scope list |
| A5 | Reinforcement learning for a failing layer | Two things: a tuner that adjusts training settings and structure across trials (TUN-2 to TUN-7), and training a layer's weights directly against a reward signal (TUN-8). Both are included; the tuner comes first. | The TUN group, the `tuner` component |
| A6 | Online learning layer | A small trainable layer on a trained model that updates from feedback while the model is in use, with the model underneath fixed. It comes in kinds; neural linear bandits are one (confirmed), gradient correction is the other built in. | The ONL group, the `online` component |
| A7 | Predictions and chat | For trying, evaluating and lightly integrating models inside the product. Production serving at scale is left to a serving platform. | INF-10, the out-of-scope list |
| A8 | Who hosts the backend | The user or their organisation. We do not run a hosted service. | NFR-2, the SEC group |
| A9 | Single user or team first | The first release is single-machine and single-user. Sign-in and roles come in Platform 3. | SEC priorities, the roadmap order |
| A10 | Python client and CLI | Wanted, but after the frontend. Priority P2. | INT-5, the roadmap |
| A11 | "Anything should be possible" | Met by making the building blocks combine (addresses, surgery, chains, online layers, tuner), and by a plugin interface later. It does not mean every combination is tested in early phases. | Test scope, INT-6 |
| A12 | Neural linear bandits on LLM layers | The actions are a small set defined by the user (reply styles, labels, candidate answers, routes), not the whole vocabulary. The reward is supplied from outside. The main placement is a head beside the model that reads a layer; gating and routing come second. | ONL-9 to ONL-15, the [Neural linear bandits on LLM layers](../design/neural-linear-bandits.md) note |
| A13 | Where drift and health are measured | From evaluations, dataset versions, batch predictions and feedback inside the product, and from prediction records and outcomes sent in for models used elsewhere. The product does not itself serve or instrument a production system. The dashboard is for the team building models, not a report for other audiences. | The DRF and DSH groups, DAT-2 |
| A14 | "A chat tool like Cline" | An assistant inside the frontend with Cline's way of working: plan and act modes, every action shown and approved, a choice of models including self-hosted ones, and a record that allows undo. It works only through the product. It does not edit source files on a user's machine or run shell commands. | The AST group, the out-of-scope list |
| A15 | "Answers on the models that should be used, settings, and parameters" | Mainly: which kind of model to build for a problem, and which settings and parameters to train it with, answered from the project's own data. Also: what the product's settings mean, and which language model should do each of the assistant's own tasks. | AST-3, AST-4, AST-14 |
| A16 | The team's models | Qwen and Gemma 4 are both served on the local rack through an OpenAI-compatible interface, the backend server can reach the rack, and Gemma 4 supports tool calls through that interface. | AST-11; a further kind of connection if not |
| A17 | "The chat will work from the front end" | The chat is part of the frontend and is opened from the question box at the top right. The calls to language models are made by the backend server, so that keys and the rack's address are not in the browser. | The `assistant` server component, AST-6 |
| A18 | Who chooses the model for each task | An administrator adds connections and sets defaults; a project narrows them; each user then chooses for themselves from what is allowed. | AST-13 |
| A19 | The four specialist agents | "Help build models": choosing, setting up, training and rescuing models. "Perform and set up CI/CD": builds, pipelines, triggers, gates, running pipelines and promotion. "Questions regarding models and setup": the state and health of the project's models, and how compute, settings and the assistant are set up, answered without changing anything. "Questions on documentation": what terms mean and how to do things. A question about an unhealthy model goes to models and setup to explain, and is handed to the model builder to fix. | AST-29, AST-32 to AST-34 |
| A20 | "Perform" CI/CD | The pipelines agent may propose running a pipeline and promoting a version, and does so when the user approves. Both always ask, whatever the user's approval settings. It does not approve gates on a person's behalf. | AST-33, AST-19 |
| A21 | "Names and numbers are fine" | Names and numbers is an acceptable thing to send to external models, so the three settings stay. A new project still starts at "nothing" until someone switches external models on. | AST-21 |

## Design questions

These do not change the scope but must be answered, in an ADR, before the phase that depends on them.

| Id | Question | Options | Needed by |
|---|---|---|---|
| D1 | How does the kernel pause inside a forward pass without changes to model code? | Module hooks that hold execution; a graph interpreter that runs the model node by node; gated execution in a worker | Phase 1. The biggest technical risk. Needs a prototype. |
| D2 | What is the addressing scheme, and how do addresses change after surgery and inside chains? | Path-based names from the module tree; generated stable ids with a path alias | Phase 1 |
| D3 | How do runner and server connect? | Runner opens a streaming connection to the server; server calls the runner; a message queue between them | Phase 1, with Platform 1 in mind |
| D4 | What level of replay exactness do we promise on GPU? | Bit-exact with deterministic settings forced on; a numeric tolerance; best effort | Phase 1 |
| D5 | Which cloud provider and which container cluster system come first? | To be chosen from what the first users have | Platform 1 |
| D6 | How large a model must the first LLM milestone support? | About 100 million parameters; about 1 billion; larger | Model 2. Drives D7. |
| D7 | How are snapshots stored and moved at LLM scale? | Full copies with deduplication; stored differences; a mix by policy | Phase 2, revisited in Model 2 |
| D8 | How isolated must a runner be? | A process; a container; a sandboxed container with restricted network | Platform 1 |
| D9 | What is the pipeline definition format, and how do triggers arrive from source control? | Our own file format; adopting an existing one; webhooks; polling | Platform 2 |
| D10 | Do we build environment images ourselves or only accept images built elsewhere? | Build; accept; both | Platform 2 |
| D11 | How does sign-in work on a shared server? | Built-in accounts; delegated to an identity provider from the start | Platform 3 |
| D12 | Is linear regression implemented natively or through scikit-learn? | Native in the PyTorch adapter for phase 1; scikit-learn from Model 1 | Phase 1. The scope assumes the first. |
| D13 | Where does an online learning layer's long-lived run live, and how does feedback reach it? | A dedicated runner per layer; a shared serving runner | Model 4 |
| D14 | Which reinforcement learning method does the tuner use, and is a simpler search offered alongside it? | A neural linear bandit over the run's state, reusing the bandit layer; another method; to be chosen by experiment | Model 5 |
| D15 | Which frontend libraries render large model graphs and timelines? | To be chosen by prototype | Phase 1 |
| D16 | What licence will the project use, and is it open source? | To be decided by the product owner | Phase 0. Affects dependency choices. |
| D17 | How are a bandit layer's beliefs kept affordable at LLM widths? | A projection to a smaller width; one shared model over input and action features; per-action tables only for few actions and narrow layers | Model 4 |
| D18 | Which libraries compute evaluation measures and per-prediction explanations, and what do explanations cost on large models? | An existing explanation library; our own for the common cases | Model 1 |
| D19 | What are the default health rules and limits for runs, pipelines, model versions, data and the system? | Proposed in [Health rules and limits](../design/health-rules.md). The limits are judgement and must be validated in observe mode against reference runs, then with first users, before they alert. | Phase 2, extended in Platform 2 |
| D20 | How is the noise in a measure estimated cheaply, for large evaluation sets and for language models where one evaluation is expensive? | Resampling the evaluation set; a formula where one exists; fold spread; repeated runs | Phase 2 |
| D21 | How much of a prediction record is kept by default, given that inputs can hold personal data, and how are outcomes matched when the model's user keeps no prediction ids? | Keep everything; keep feature values only; match by id; match by key fields and time | Platform 2 |
| D22 | How is a question given to the right kind of help? | **Decided 2026-12-12:** by a router agent, which hands it to one of four specialist agents. See [The assistant](../design/assistant.md). | Decided |
| D23 | How many tools can one agent's model choose from reliably? | Each agent is offered only its own tools. Whether that list is short enough for the self-hosted models is to be measured with the check sets; if not, split an agent or narrow by screen. | Assistant 1 |
| D24 | How is the product documentation searched for the assistant? | **Decided 2026-12-12:** it is indexed, passages are scored for relevance, and those that score well are brought in as needed. What remains is D28. | Decided |
| D25 | Which hosted providers come first? | **Decided 2026-12-12:** Claude and OpenAI. Whether each is reached through its own interface or a compatible one is for the ADR. | Decided |
| D26 | Is "names and numbers" a safe middle setting for external models? | **Decided 2026-12-12:** yes. The three settings stay. | Decided |
| D27 | May two agents work on one request in turn without the user asking for each hand-over, and how much of the conversation does the next agent receive? | One agent per question, hand-over only when the user agrees; automatic hand-over with a summary; a shared plan that several agents carry out | Assistant 2 |
| D28 | Which model produces embeddings for the documentation index, where is it served, and what relevance score must a passage reach to be brought in? | A self-hosted embedding model on the rack; a hosted one (product documentation is not project data); words only until one is chosen. The score is set from the retrieval check set. | Assistant 1 |

## Product risks

Technical risks are listed in [03 — Architecture](03-architecture.md). These are the product-level ones.

| Risk | Effect | Response |
|---|---|---|
| The scope is very wide: twenty-one capability areas, every common model family, four kinds of compute, two applications. | The team spreads thin and nothing reaches a usable state. | Hold to the phase order. Phase 1 is one machine and two model families. Nothing from a later phase starts until the current exit criteria are met. |
| The first release needs frontend, server and runner all working. | A longer wait for the first usable version than a library alone would need. | Keep phase 1 narrow in model families and features. Prototype the three-part path in phase 0. |
| The assumptions A1 to A21 are wrong. | Parts of the requirements describe the wrong product. | Confirm before phase 0 ends. |
| The stepping mechanism cannot meet both "no code changes" and "low overhead" for all models. | NFR-1 or NFR-5 must be relaxed. | Prototype in phase 0. Decide any trade-off openly in an ADR. |
| The product overlaps with existing tools for experiment tracking, pipelines and model registries. | Users see a weaker copy of what they have. | Keep the focus on what is distinctive: stepping any run on any compute, exact rewind, recorded surgery, pipelines that can be opened. Consider integrating with existing registries and pipeline tools where that is cheaper than rebuilding. Review comparable tools in phase 0. |
| "Anything is possible" invites untested combinations. | Users hit failures in combinations nobody tried. | Declare capabilities per framework adapter and report unsupported operations clearly. Grow a tested set of combinations from the primary workflows. |
| Cloud costs surprise users. | Loss of trust. | Parking, cost shown on paused runs, budgets required for tuning studies. |
| The assistant gives confident, wrong advice. | Users train the wrong model or trust a figure that was made up. | Figures are read through tools, never recalled. Answers list their sources and point to the comparison that would test the advice. Check sets show how each model does before it is assigned. |
| The self-hosted models are not good enough for some assistant tasks. | The assistant is unreliable at planning or tool calls, and users stop using it. | A model per task, so a stronger model can take only the tasks that need it. Measure with check sets in Assistant 1 before building Assistant 2. |
| The documentation the assistant answers from does not exist yet, or is thin. | The documentation agent says "not covered" most of the time. | User documentation is written with each phase (NFR-10), in one-topic sections that index well. The retrieval check set shows the gaps. |
| The assistant becomes a second product. | It competes for effort with the stepping and timeline work that makes the product distinctive. | Keep it to what the published API already does. No tools of its own. A separate, small track. |

## Decisions already made

| Decision | Source |
|---|---|
| The project is named EpochMirror. | Repository |
| The product is two applications: a backend server and a React frontend. | Product owner, 2026-12-11 |
| The backend controls model builds, CI/CD and metadata. | Product owner, 2026-12-11 |
| Training can run in containers, on online virtual machines, on cloud resources, or on local resources. | Product owner, 2026-12-11 |
| Layer-by-layer stepping stays, with the level of detail matched to the model. | Product owner, 2026-12-11 |
| Head-replacement fine-tuning, training of machine learning models, and building LLMs from scratch are all in scope. | Product owner, 2026-12-11 |
| Chains, online learning layers and reinforcement learning tuning are in scope. | Product owner, 2026-12-11 |
| Predictions and chat are offered as fits each model. | Product owner, 2026-12-11 |
| Users can add neural linear bandits, and things like them, to the layers of an LLM. | Product owner, 2026-12-11 |
| The frontend has a dashboard with charts, health, build statuses and key measures. | Product owner, 2026-12-11 |
| Model-version limits must be reasonable for each model, not one fixed figure. | Product owner, 2026-12-12 |
| Users can look at model drift. | Product owner, 2026-12-12 |
| Projects can define their own health rules as well as change limits. | Product owner, 2026-12-12 |
| The frontend has a chat assistant in the manner of Cline, opened from a question box at the top right. | Product owner, 2026-12-12 |
| The assistant can use the team's Qwen model (OpenAI-compatible, on a local rack), Gemma 4 for tool calls, and frontier models. | Product owner, 2026-12-12 |
| Users choose in settings which model performs each assistant task. | Product owner, 2026-12-12 |
| Users can ask the assistant which models to use, and about settings and parameters. | Product owner, 2026-12-12 |
| A question is routed by an agent. | Product owner, 2026-12-12 |
| Agents help build models, perform and set up CI/CD, answer questions about models and setup, and answer questions on documentation. | Product owner, 2026-12-12 |
| Documentation is indexed and scored, and brought in as needed. | Product owner, 2026-12-12 |
| Claude and OpenAI come first as hosted providers. | Product owner, 2026-12-12 |
| Names and numbers may be sent to external models. | Product owner, 2026-12-12 |
| The first deliverables are scope documents and a development skeleton, with no code. | Original brief |

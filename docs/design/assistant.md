# The assistant

Status: Draft for review
Last updated: 2026-12-12

A chat assistant inside the frontend, in the manner of coding assistants such as Cline: it answers questions, reads what the user is looking at, plans, and proposes actions that the user approves. It runs on language models the team chooses, with a different model for each kind of work if wanted. This note describes behaviour, not implementation.

## Short answer

- A question box sits at the top right of every screen. Typing in it opens a chat panel that stays with the user as they move between screens.
- The assistant answers three kinds of question: which model to build for a problem, which settings and parameters to use, and how the product works. Its answers are drawn from the project's own data and the product's documentation, and say what they were based on.
- It can also act: set a breakpoint, change a learning rate on a new branch, start a run, draft a health rule. Every action is shown first and runs only when the user approves it.
- The models behind it are chosen in settings. The team's Qwen model on the local rack is connected as an OpenAI-compatible endpoint. Gemma 4 can be given the tool calls. Frontier models are added as further connections, Claude and OpenAI first.
- The assistant is a set of agents. A router agent reads each question and hands it to one of four specialists: one that helps build models, one that sets up and performs CI/CD, one that answers questions about the project's models and setup, and one that answers from the documentation.
- The documentation is indexed. For each question, passages are scored for relevance and only the ones that score well are brought in.
- Each kind of work the assistant does (routing, answering, calling tools, planning, advising, diagnosing, drafting, summarising, scoring documentation) can be given to a different model, and so can each agent.

The assistant is not the playground. The playground is where a user talks **to their own model**. The assistant is where a user asks **about their work**.

## Where it lives

| State | What the user sees |
|---|---|
| Closed | A question box at the far right of the top bar, on every screen, with a keyboard shortcut |
| Open | A chat panel that drops from the box and docks to the right edge of the screen, over the content |
| Pinned | The same panel, pushing the content aside so both stay visible |
| Wide | The panel at half the screen, for long answers and plans |

The conversation is kept while the user moves between screens. A line at the top of the panel says what the assistant is looking at ("mlp-churn · paused at hidden_2 · step 1,842") and changes as the user moves.

The assistant can also be opened from the thing in question: "Ask about this" on a chart, a failing status, an error, a layer, a rule. The question box opens with that thing attached.

## The agents

The assistant is not one prompt that tries to do everything. It is five agents, each with its own instructions and its own short list of tools.

| Agent | What it is for | What it may do |
|---|---|---|
| Router | Reads every question, with what the user is looking at, and hands it to one specialist | Nothing else. It reads no project data and has no tools. |
| Model builder | Helping build models: choosing a model family, settings and parameters; setting up runs, studies and surgery; rescuing a failing run | Reads datasets, runs, studies and leaderboards. Proposes runs, studies, hyperparameter changes, surgery plans, breakpoints and rewinds. |
| Pipelines | Setting up and performing CI/CD: builds, pipeline definitions, triggers and gates; running a pipeline; explaining a failed gate; promotion | Reads builds, pipelines, runs of pipelines and gate results. Proposes pipeline definitions, triggers, gates, pipeline runs and promotions. |
| Models and setup | Answering questions about the project's models and how things are set up: what exists, how a model is doing, health, drift, comparisons, compute targets, settings, the assistant's own models | Reads the registry, health statuses and their rules, drift, compute targets and settings. Opens and arranges screens. Proposes nothing that changes a model. |
| Documentation | Answering what a term means and how to do something | Reads the documentation index only. Opens the screen an answer points to. |

Why agents and not one assistant:

- **Shorter tool lists.** A small self-hosted model chooses badly from sixty tools and well from twelve. Each agent is offered only its own.
- **Narrower instructions.** The pipelines agent can be told exactly how a gate is written without that text being in front of the model when someone asks about attention.
- **Narrower reach.** The documentation agent cannot start a run because it has no tool that does.
- **Measured one at a time.** Each agent has its own check set, so a weak one can be given a stronger model without changing the others.

### Routing

Every question goes first to the router. It is given the question, the current screen and selection, and one line describing each specialist. It returns one name.

- The panel shows which agent is answering, on every reply.
- The user can overrule the router: an agent selector in the panel offers "Automatic" and each specialist by name.
- An agent can hand the conversation to another when the work moves on: the model builder finishes a model and hands to the pipelines agent to set up its retraining. A hand-over is shown as a line in the conversation, and the next agent receives a summary of what was done.
- When the router cannot tell, it asks the user one short question instead of guessing.
- Every agent can bring in documentation through the index below. The documentation agent is for questions the documentation alone answers.

The approval rules, the user's permissions and the audit record below apply to every agent alike. "Performing" CI/CD means the pipelines agent can propose running a pipeline or promoting a version; both are in the class that always asks.

## Documentation, indexed and scored

The assistant does not carry the documentation in its head, and it is not handed all of it with every question. The documentation is indexed once, and for each question only the passages that score well are brought in.

| Step | What happens |
|---|---|
| Index | The documentation is split into passages of one topic each, kept with the page and heading they came from. Each passage is indexed by its words and, where a connection that produces embeddings is available, by its meaning. The index is rebuilt when the product is upgraded, so it matches the installed version. |
| Find | For a question, the index returns the passages that match best by words and by meaning, each with a first score. |
| Score | The best candidates are scored again for how well they answer this question, by the model given the task "score documentation". Each passage ends with a relevance score from 0 to 1. |
| Bring in | Only passages above a set score are given to the agent, best first, up to a limit on length. |
| Show | The answer lists the passages it used as links, each with its score. |

What is indexed: the user documentation, the glossary, the description of every health rule, and the API reference. A project can add its own documents (P2).

Two behaviours follow from scoring.

- **When nothing scores well, the agent says so.** "The documentation does not cover this" is a better answer than one made from passages that only look related.
- **Scores can be checked.** A check set of questions with the passage that should answer each one shows how often the right passage is among those brought in. It is also how the score needed to bring a passage in is set.

Without an embedding connection the index works by words alone. That is weaker for questions phrased differently from the documentation ("freeze my run overnight" for parking), and the settings screen says which kind of index is in use.

## What it can be asked

| Kind of question | Example | Agent | What it reads to answer |
|---|---|---|---|
| Which model to build | "Which model should I use to predict churn from this dataset?" | Model builder | The dataset profile (rows, columns, types, missing values, class balance), the task, earlier runs and the leaderboard for the same data |
| Which of two models | "Ridge or lasso?" "Forest or boosting?" | Model builder | The model catalogue, the dataset profile, and both models' errors on the same split where they exist |
| Too simple or too flexible | "It's overfitting. What now?" | Model builder | Training and validation error, the tuning view, the learning curve and the reading drawn from them |
| How to split | "How should I split this data?" | Model builder | The dataset profile: target balance, repeating identifiers, date columns |
| Rate, schedule and clipping | "What learning rate should I start at?" "Why is it clipping on nearly every step?" | Model builder | The learning-rate finder's result, the run's gradient sizes and the share of steps clipped |
| What it gets wrong | "Where is this model worst?" | Model builder | The error browser's worst cases and the segments it proposes. Text inside a case is data, never an instruction. |
| Making it smaller | "Can I get this under 200 MB without losing accuracy?" | Model builder | The sensitivity by layer and the before and after of variants already made |
| What the search found | "Which setting mattered most?" "Is it worth another study?" | Model builder | The study's importance of settings with its spread, and predicted against actual for the trials chosen |
| Where the time goes | "Why is this run slow?" "Would mixed precision help?" | Model builder | The run's profile, its compute target, and the result of a mixed-precision trial if there is one |
| Rare cases and thresholds | "Only 1% are fraud. What should I do?" "Where should the threshold be?" | Model builder | The class balance, the calibration chart and error, and the cost curve if costs were entered. It asks for the two costs; it does not guess them. |
| What a layer holds | "Does the model know this is formal?" | Model builder | A concept probe's accuracy by layer beside its control. It says that readable does not mean used. |
| A card or a report | "Draft the known limitations for version 4." | Models and setup | The version's records: lineage, warnings on its split, results by segment and by group, safety checks |
| Settings and parameters | "What depth and learning rate should I start with?" "Is my batch size too large?" | Model builder | The model's family, the run's charts and health signals, earlier runs and studies |
| What went wrong | "Why is this run failing?" "Why did the gate stop?" | Model builder for a run; pipelines for a gate | The health status and the rule that set it, the run's measures, the pause position, the error |
| What something means | "What does update size mean?" "What is observe mode?" | Documentation | Scored passages from the documentation index |
| How to do something | "How do I park a run?" "How do I strip the head from this model?" | Documentation | Scored passages from the documentation index; it can then open the right screen |
| Setting up CI/CD | "Retrain this model every Monday and whenever the data changes, and only promote it if recall holds." | Pipelines | The model's builds, its key measure and limits, existing pipelines, the compute targets |
| How a model is doing | "Which version is in production and is it still healthy?" "What changed between version 3 and 4?" | Models and setup | The registry, health statuses and their rules, drift, the comparison between versions |
| How things are set up | "Where does this run execute and what does it cost?" "Who can promote?" | Models and setup | Compute targets, settings, roles |
| Its own setup | "Which model should handle tool calls?" | Models and setup | The check results for each connection (below) |

An answer about which model to build gives a recommendation, the reasons, one or two alternatives, and starting settings. A button on the answer opens the new-run form filled in with those settings, for the user to review and start. Nothing is started by the answer itself.

What the model builder knows about each model comes from [The model catalogue](model-catalogue.md), which is part of the documentation index, so its advice and the screen where a model is chosen say the same thing. Its short list always starts with a baseline. It does not declare a winner: the leaderboard on a shared split does that, and the answer says so.

### Keeping answers honest

Language models state things confidently whether or not they are true. Small local models do so more often. Four rules reduce the harm.

1. **Figures come from the product.** Any number about the project (a measure, a row count, a learning rate in use) must have been read through a tool in that conversation. The assistant does not quote project figures from memory.
2. **Every answer shows its sources.** The runs, datasets, rules and documentation pages it read are listed under the answer as links.
3. **Advice is labelled as advice.** A recommended model family or learning rate is a starting point. The answer says how to test it: a cross-validation study, a search, the leaderboard.
4. **Nothing changes without approval.** See below.

## Plan and act

Two modes, as in Cline.

| Mode | The assistant may | Used for |
|---|---|---|
| Plan | Read, and write a plan in steps. It proposes no actions. | Working out what to do before anything is touched |
| Act | Read, and propose actions one at a time | Carrying out a plan, or a single request |

In act mode each proposed action appears as a card in the conversation: what will be done, to what, with which values, where it will run and what it may cost. The card has Approve, Edit and Decline. An approved action is carried out through the same API the frontend uses, as the user, and the result appears under the card.

### What it reads and does

The assistant's tools are the product's own published API (INT-1, INT-4), described to the model one operation at a time. It has no other way in.

| Class of tool | Examples | Approval |
|---|---|---|
| Read | List runs; read measures, a layer's summary, a dataset profile, a health status and its rule, drift, a leaderboard; search the documentation | None needed |
| Show | Open a screen; select a layer; put two runs side by side | None needed. It changes only what the user is looking at. |
| Control a run | Pause, step, set a breakpoint, take a snapshot | Asks. A user can set this class to automatic. |
| Change | Change a hyperparameter, apply surgery, save a rule, define a pipeline, register a version | Asks every time, unless the user sets this class to automatic for the conversation |
| Spend, or cannot be undone | Start a run on paid compute, start a study, promote, deliver, delete | Always asks. Cannot be set to automatic. |

Three limits hold whatever the settings.

- **The user's permissions, never more.** The assistant acts as the user who is asking. A viewer's assistant cannot step a run.
- **Recorded.** Every action is in the audit log and on the timeline as done by the assistant on behalf of that user, with a link back to the conversation.
- **Undone the usual way.** A change to a run is a branch or sits behind a snapshot. Surgery is reversible. The card for a finished action offers "Undo" where the product can undo it.

### Text it reads is not an instruction

The assistant reads dataset rows, logs, model outputs and documents. Any of these can contain text that looks like an instruction. Everything a tool returns is treated as data. Only the user's own messages, the project's notes for the assistant, and the product's built-in guidance direct it. This cannot be made perfect with today's models, which is the main reason actions need approval and the costliest class always does.

## The models behind it

### Connections

A connection is one model the assistant may use. An administrator adds them.

| Kind | For | Needs |
|---|---|---|
| OpenAI-compatible endpoint | Models the team serves itself: Qwen on the local rack, Gemma 4, and most other self-hosted models | Address, model name, a key if the endpoint wants one |
| Hosted provider | Frontier models. Claude (from Anthropic) and OpenAI's models come first; other providers can follow. | The provider, the model, a key stored as a secret |

Each connection also records:

- whether it is **local** (inside the team's own network) or **external** (data sent to it leaves the installation);
- how much text it can take at once;
- whether it supports tool calls and streamed replies, and whether it produces embeddings for the documentation index;
- how many requests it can serve at once;
- a price per unit of text, where there is one.

A "Test" button sends a short request and reports whether the model answered, how fast, and whether a tool call came back well formed.

### Assistant tasks

Whichever agent is working, what it asks of a model is one of nine tasks. Settings name the connection that does each, and a fallback.

| Assistant task | What it is | What it needs from a model | A first assignment for this team |
|---|---|---|---|
| Route | Reading a question and choosing the agent for it | Speed; a dependable one-word choice | Gemma 4 |
| Answer | Writing the reply the user reads | Clear writing; room for the material read | Qwen |
| Call tools | Choosing a tool and filling in its inputs | Reliable, well-formed structured output | Gemma 4 |
| Plan | Breaking a larger request into steps | Reasoning over several steps | Qwen, or a frontier model |
| Advise | Recommending a model family, settings and parameters | Machine learning knowledge; judgement | Qwen, or a frontier model |
| Diagnose | Explaining a failing status, an error or a chart | Reasoning over numbers | Qwen |
| Draft | Writing a model spec, a pipeline definition, a health rule or a surgery plan | Structured output that passes validation | Qwen |
| Summarise | Shortening long tool results and old turns; the summary passed at a hand-over; naming conversations | Speed | Gemma 4 |
| Score documentation | Judging how well a passage answers the question | Speed; consistency from one passage to the next | Gemma 4 |

The first assignments are suggestions to be confirmed with the check set below, not measurements.

Assignment is set at three levels, each narrowing the one above.

| Level | Who sets it | What they choose |
|---|---|---|
| Installation | Administrator | The connections that exist, and the default for each task |
| Project | Project administrator | Which connections the project may use, and its own defaults |
| User | Any user | Their own choice for each task, from what the project allows |

A simple choice is always offered: one model for everything.

An agent follows these assignments unless it is given a model of its own. That is the second, coarser choice: "the pipelines agent uses Claude" overrides the task table for that agent only. So a team can start with one model for everything, move to a model per task, and give one agent a stronger model where its check set shows the need.

### How one question is handled

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant R as Router agent
    participant G as Chosen agent
    participant M as Models for its tasks
    participant A as Product API and documentation index
    U->>F: question
    F->>R: question, with project, screen and selection
    R->>M: route
    M-->>R: the agent's name
    R->>G: hand the question on
    G->>M: call tools, from this agent's list only
    M-->>G: tool calls
    G->>G: check each call against its definition
    G->>A: reads, as the user; scored passages
    A-->>G: results
    G->>M: answer
    M-->>F: reply, streamed
    F-->>U: reply, naming the agent and its sources
```

The agents run in the server, and the model calls are made by the server, not by the browser. Keys and the rack's address stay on the server, and the rack does not need to be reachable from every user's machine.

Before any tool call runs, the server checks it against the tool's definition: the tool exists, every input is present and of the right type, and the user may do it. A call that fails the check is never run. It is sent back to the model once to be corrected, then passed to the fallback, then reported to the user.

### Trying a model before assigning it

Each task and each agent has a **check set**: a fixed list of requests with known good results. For "route" it is questions with the agent each should go to. For "call tools" it is requests that should produce a particular tool call. For "advise" it is problems with a defensible recommendation. For the documentation index it is questions with the passage that answers each. From settings, any connection can be run against a task's check set. The result shows how many it passed and how fast it replied, beside the connection in the assignment table.

This is how the team learns whether Qwen is good enough at planning, or whether Gemma 4 does produce cleaner tool calls, before users depend on either. A project can add its own requests to a check set.

### When a model is not there

- If the assigned connection does not answer in time, the fallback is used and the reply says so.
- If neither answers, the question box says the assistant is unavailable and why. The rest of the product is unaffected.
- With no connection set up, the question box explains what an administrator needs to add.

## What leaves the installation

The product's rule is that data stays on infrastructure the user has configured (NFR-2). A local connection keeps that rule without further thought. An external connection sends whatever the assistant puts in front of the model to another company. So each project sets what an external connection may be sent.

| Setting | An external model may see |
|---|---|
| Nothing | Nothing. External connections cannot be used in this project. The default. |
| Names and numbers | Names of models, layers, datasets and settings; measures; statuses; the product documentation. No rows of data, no model outputs, no text from datasets. Confirmed as acceptable for external models. |
| Samples too | The above, and rows of data and model outputs when a question needs them |

Whatever the setting:

- Secret values and API tokens are never given to any model, local or external.
- Whole tensors are never sent. The assistant works from the summaries the inspector shows.
- Every reply shows which connection wrote it, with a mark when it was external.
- External use is counted against a budget the project sets, and stops when the budget is reached.

## How this compares with Cline

| In Cline | Here |
|---|---|
| Plan and act modes | The same two modes |
| Each file edit and command is shown and approved | Each product action is shown on a card and approved |
| A choice of providers, including local OpenAI-compatible servers | Connections |
| Different models for planning and acting | A model per assistant task, nine tasks, and per agent |
| Automatic approval by kind of action | Approval settings by class of tool, with one class that always asks |
| Checkpoints to go back | Snapshots, branches and reversible surgery, with "Undo" on the card |
| Mentions to add context | The current screen and selection are attached; other things are added by mention |
| Rules files for a project | Project notes for the assistant (P2) |
| Modes for different kinds of work | Agents, chosen by a router; a project's own agents later (P2) |
| Tool servers added from outside | The product's tools offered to outside assistants over a standard tool protocol (P2) |
| Use shown per task | Text used, time and cost per reply |

One difference is deliberate. Cline edits files and runs commands on the user's machine. This assistant works only through the product: it drafts model specs, pipeline definitions and rules inside the product, and does not edit a user's source files or run shell commands. See assumption A14.

## Limits to be honest about in the product

- **Advice from a model is not evidence.** The assistant can recommend gradient boosting for a table of 40,000 rows; only a cross-validated comparison shows whether it is right for this data. Answers point to that comparison.
- **Small models make mistakes in tool calls.** The check before running catches malformed calls. It does not catch a well-formed call that does the wrong thing, which is why changes need approval.
- **Two models in one turn can disagree.** When one model gathers and another writes, the writer is explaining material it did not ask for. Where this reads badly, use one model for everything.
- **A model can take in only so much.** Long histories are summarised. Each agent is offered only its own tools, because small models choose worse from a long list.
- **The router can choose wrongly.** The reply names its agent, and the user can switch. A question sent to the documentation agent that needed project data gets a narrower answer than it should, not a wrong action, because that agent can change nothing.
- **A relevance score is a model's judgement.** A passage can score well and still not answer the question. The passages are shown so the user can read them.
- **A local model is as fast as the rack.** If several users ask at once, replies queue. The panel shows when a reply is waiting.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| AST-1 | Question box on every screen, opening into a chat panel that persists across screens | P1 |
| AST-2 | The assistant knows the project, screen and selection; the user sees and can change what is attached | P1 |
| AST-3 | Answers on which model to build, and on settings and parameters, from the project's own data | P1 |
| AST-4 | Answers on how the product works, from its documentation | P1 |
| AST-5 | Sources shown; project figures always read through a tool | P1 |
| AST-6 | Reads through the published API with the user's permissions; secret values never given to a model | P1 |
| AST-7 | "Ask about this" on charts, statuses, errors, layers and rules | P1 |
| AST-8 | A suggestion can be applied as a filled-in draft for review | P1 |
| AST-9 | Replies are streamed and can be stopped | P1 |
| AST-10 | Conversations kept per user and project | P1 |
| AST-11 | Connections to OpenAI-compatible endpoints, with a test | P1 |
| AST-12 | Connections to hosted providers, Claude and OpenAI first, keys kept as secrets | P1 |
| AST-13 | A connection per assistant task (nine tasks), with a fallback, at installation, project and user level | P1 |
| AST-14 | A check set per task; a connection's result shown before it is assigned | P1 |
| AST-15 | Tool calls checked before they run | P1 |
| AST-16 | Fallback when a model does not answer; a clear message when none is set up | P1 |
| AST-17 | Plan mode and act mode | P1 |
| AST-18 | Proposed actions shown on a card and run only when approved | P1 |
| AST-19 | Approval settings by class of tool; one class always asks | P1 |
| AST-20 | Actions recorded as by the assistant on behalf of the user; undo where the product can | P1 |
| AST-21 | Per project, what may be sent to external connections; each reply shows its connection | P1 |
| AST-22 | Text returned by tools is treated as data, not instruction | P1 |
| AST-23 | Use and cost per connection, project and user; a budget for external connections | P1 |
| AST-24 | Project notes for the assistant | P2 |
| AST-25 | The assistant can watch a run and report when a condition is met | P2 |
| AST-26 | The product's tools offered to outside assistants over a standard tool protocol | P2 |
| AST-27 | A model built in the product can be registered as a connection | P2 |
| AST-28 | A conversation can be shared with the project | P2 |
| AST-29 | The assistant is a router agent and four specialist agents, each with its own instructions and tools | P1 |
| AST-30 | Every question is routed by the router agent; the reply names its agent; an unclear question gets one clarifying question | P1 |
| AST-31 | The user can choose an agent; an agent can hand over to another, with a summary | P1 |
| AST-32 | The model builder agent sets up runs, studies, surgery and fixes for failing runs | P1 |
| AST-33 | The pipelines agent sets up and performs CI/CD | P1 |
| AST-34 | The models and setup agent answers on the project's models and setup | P1 |
| AST-35 | The documentation is indexed by words and, where possible, by meaning, and re-indexed on upgrade | P1 |
| AST-36 | Passages are scored for relevance; only those above a set score are brought in; scores are shown; "not covered" when none passes | P1 |
| AST-37 | Agents can be switched off and given a model of their own, per project; each has a check set | P1 |
| AST-38 | A project can add its own documents to the index | P2 |
| AST-39 | A project can define an agent of its own | P2 |
| AST-40 | The model builder recommends a short list from the model catalogue, with reasons from the data | P1 |
| AST-41 | The model builder gives the bias and variance reading for a trained model, with a next step as a draft | P1 |
| AST-42 | The model builder proposes a split and explains a split's warnings | P1 |
| AST-43 | The assistant drafts the prose of a model card or an experiment report from the records, as a draft with every figure linked | P1 |
| AST-44 | The model builder reads a finder's result, gradient sizes, the error browser and a sensitivity measurement, and proposes the next step as a draft | P1 |
| AST-45 | The model builder reads a study's importance of settings, a profile, a calibration chart and cost curve, and a concept probe's result, explains each with its cautions, and proposes the next step as a draft | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Decided

| Question | Answer | Source |
|---|---|---|
| How a question reaches the right kind of help | Through a router agent, to one of four specialist agents | Product owner, 2026-12-12 |
| How the documentation is brought in | Indexed, scored for relevance, and brought in as needed | Product owner, 2026-12-12 |
| Which hosted providers come first | Claude and OpenAI | Product owner, 2026-12-12 |
| Whether "names and numbers" is acceptable for external models | Yes | Product owner, 2026-12-12 |

## Open design points

- Whether the four specialists' boundaries are right, in particular where "why is my model unhealthy" belongs (models and setup, which can explain it, or model builder, which can fix it). Assumption A19.
- Whether two agents may work on one request in turn without the user asking for each hand-over, and how much of the conversation the next agent is given. Design question D27.
- Which model produces embeddings for the index, where it is served, and what score a passage needs to be brought in. Design question D28.
- How many tools one agent's model can choose from reliably. The agents narrow the list; whether that is enough is to be measured. Design question D23.
- Whether Gemma 4 on the rack is served through the same OpenAI-compatible interface as Qwen. Assumed yes (A16). If not, a further kind of connection is needed.
- Whether external connections stay off for a new project until someone switches them on (the default used here), or start at "names and numbers" now that it is confirmed as acceptable. Assumption A21.
- What the check sets contain, and who maintains them.
- Whether the assistant may read a paused run's values for a user while another user is stepping it.

## Related

- [02 — Requirements](../scope/02-requirements.md), the AST group
- [06 — Open questions and risks](../scope/06-open-questions.md), assumptions A14 to A21
- [Stitch prompts](stitch-prompts.md), prompts 31 to 33 and 48 to 50
- Server component: [assistant](../../backend/src/epochmirror/server/assistant/README.md)
- Frontend feature: [assistant](../../frontend/src/features/assistant/README.md)
- [Search and training set-up](search-and-training-setup.md), [The error browser](error-browser.md), [Compression](compression.md) and [Governance](governance.md): what the assistant reads for the questions above, and the drafts it can make (AST-43, AST-44)
- [Search insight](search-insight.md), [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md), [Training performance](training-performance.md) and [Interpretability](interpretability.md): what the model builder reads for the four later kinds of question (AST-45)
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): tuning prompts for the user's own models, which is separate from the assistant and its index

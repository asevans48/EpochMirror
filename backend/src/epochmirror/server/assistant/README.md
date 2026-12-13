# server / assistant

## Purpose

The chat assistant's backend: it holds conversations, calls the language models the team has connected, and carries out what the user approves. The chat itself is shown by the frontend's [assistant](../../../../../frontend/src/features/assistant/README.md) feature.

## Agents

The assistant is five agents. Each has its own instructions and is offered only its own tools.

| Agent | For | Tools |
|---|---|---|
| Router | Reading each question and handing it to one specialist | None |
| Model builder | Choosing a model from the catalogue with reasons from the data; reading whether a model is too simple or too flexible; proposing a split; settings and parameters; setting up runs, studies and surgery; rescuing a failing run | Reads over datasets and their profiles, splits and their checks, the model catalogue, runs, studies, tuning views, learning curves and leaderboards; proposals for runs, studies, hyperparameter changes, surgery, breakpoints and rewinds |
| Pipelines | Setting up and performing CI/CD | Reads over builds, pipelines and gate results; proposals for pipeline definitions, triggers, gates, pipeline runs and promotion |
| Models and setup | Questions about the project's models and how things are set up | Reads over the registry, health, drift, compute targets and settings; showing screens. Nothing that changes a model. |
| Documentation | What a term means and how to do something | The documentation index; showing a screen |

These agents are not the runner's [agent](../../runner/agent/README.md) component, which is the runner's connection to the server.

## Responsibilities

- Routing: giving every question to the router agent with the screen, the selection and one line about each specialist; honouring the user's own choice of agent; asking one clarifying question when the router cannot tell.
- Hand-over between agents, with a summary of what was done, shown in the conversation.
- Per project: switching a specialist off, and giving an agent a connection of its own in place of the task assignment.
- The documentation index: splitting the documentation into one-topic passages kept with their page and heading; indexing by words and, where a connection produces embeddings, by meaning; rebuilding on upgrade so the index matches the installed version.
- Relevance scoring: for a question, taking the index's best candidates, scoring each from 0 to 1 with the model given the task "score documentation", and bringing in only those above the set score, best first, up to a limit on length. Reporting "not covered" when none passes. Returning the passages used, with their scores.
- Connections: OpenAI-compatible endpoints for models the team serves itself (Qwen and Gemma 4 on the local rack), and hosted providers for frontier models, Claude and OpenAI first. For each: address or provider, model name, local or external, how much text it takes, whether it supports tool calls, streaming and embeddings, how many requests at once, price where there is one. Testing a connection.
- Assistant tasks: route, answer, call tools, plan, advise, diagnose, draft, summarise, score documentation. Which connection performs each, with a fallback, resolved from the installation default, the project's choice and the user's choice.
- Check sets: a fixed list of requests per task and per agent with known good results, including routing (the agent each question should reach) and retrieval (the passage that answers each question); running a connection against one; keeping the pass rate and speed.
- Handling one question once it is routed: offering the model that agent's tools only; running what is read; passing the results to the model that writes; streaming the reply with its sources.
- Tools: built from the published API, one operation each, assigned to agents, and grouped into classes (read, show, control a run, change, spend or cannot be undone). No tool exists that is not an API operation.
- Checking every tool call before it runs: the tool exists, the inputs are present and of the right type, the user may do it. A call that fails is never run; it is retried once, passed to the fallback, then reported.
- Calling the API as the user who is asking, so that the assistant has that user's permissions and no more.
- Plan mode and act mode. Proposed actions: preparing what will be shown for approval, running an approved action, reporting its result, and offering undo where the product can undo it.
- Approval settings per user, by class of tool. The class that spends money or cannot be undone always asks.
- Treating everything a tool returns as data. Only the user's messages, the project's notes and the built-in guidance direct the assistant.
- What may be sent to an external connection, per project: nothing, names and numbers, or samples too. Removing what is not allowed before a request is sent. Never sending secret values or API tokens to any model. Never sending whole tensors.
- Conversations: kept per user and project; shortened when they grow past what a model can take.
- Use: text used and time per reply, reported to [billing](../billing/README.md), which prices it and holds the budget for external connections. For a hosted provider, reading its usage and cost report so that billing can show what was billed beside the estimate (BIL-23). The estimate on a proposed action that spends comes from billing.
- Later: a project's own documents in the index, a project's own agents, project notes, watching a run and reporting, offering the tools to outside assistants over a standard tool protocol, registering a model built in the product as a connection, sharing a conversation.
- Drafts for the refinement areas, through the same tools as everything else: the prose of a model card's person-owned fields or of an experiment report, with every figure linked; and, from a finder's result, a run's gradient sizes, the error browser or a sensitivity measurement, a proposed rate and schedule, clipping threshold, next thing to look at, or compression plan. All arrive as drafts. Text inside cases is data.
- For the model builder agent (AST-45): tools that read a study's importance of settings, a run's profile, a calibration chart and cost curve, and the result of a concept probe; explaining each with its cautions; proposing the next step as a draft, never applying it.

## Not responsible for

- Showing the chat. See the frontend feature.
- Serving the language models. The team runs its own, or uses a provider.
- Chat with a user's own model. See [inference](../inference/README.md) and the playground.
- Deciding what a user may do. See [auth](../auth/README.md).
- Doing anything the API cannot. The assistant has no private operations.

## Depends on

api, auth, registry

## Requirements

| Id | Phase |
|---|---|
| AST-2 to AST-6, AST-8 to AST-11, AST-13 to AST-16, AST-22, AST-29 to AST-31, AST-34 to AST-37, AST-40 to AST-42 | Assistant 1 |
| AST-12, AST-17 to AST-21, AST-23, AST-32, AST-43 to AST-45 | Assistant 2 |
| AST-33 | Assistant 3 |
| AST-24 to AST-28, AST-38, AST-39 | Reach |

Described in [The assistant](../../../../../docs/design/assistant.md).

## Open design points

- How many tools one agent's model can choose from reliably (design question D23).
- Whether two agents may work on one request in turn, and what the next agent is given (design question D27).
- The embedding model, where the index is kept, and the score a passage must reach (design question D28).
- How Claude and OpenAI are each reached: through their own interfaces or a compatible one.
- Where the documentation comes from at build time, and how passages are cut so that each holds one topic.
- How requests to the rack are queued when several users ask at once.
- How the model catalogue reaches the index: as part of the documentation, or read through a tool, so that the agent and the choosing screen never disagree (design question D48).
- Where each agent's instructions are kept, and how it is versioned and tested against the check sets.

## Status

Not started.

# frontend / features / settings

## Purpose

Administration of a shared server, and the choice of language models for the assistant.

## Shows

- Users and their role in each project
- API tokens
- Secrets for compute targets, data sources and delivery destinations, shown by name only
- Retention rules
- Assistant connections: name, kind (OpenAI-compatible endpoint or hosted provider), model, local or external, whether it supports tool calls, and its last test result
- Assistant agents: the router and the four specialists, each with whether it is on, its connection (the task defaults, or one of its own), how many tools it is offered, and its check-set result
- The documentation index: what is indexed, how many passages, when it was last built, whether it indexes by words only or also by meaning, the connection used for embeddings, and the score a passage must reach
- Assistant tasks: for each of route, answer, call tools, plan, advise, diagnose, draft, summarise and score documentation, the connection that performs it, its fallback, and each candidate's check-set result and speed
- The level being edited: installation defaults, this project, or the user's own choices
- For the project: what may be sent to external connections, and the budget and use for them
- For the user: approval settings by class of tool
- Project notes for the assistant

## User actions

- Invite a user and set a role
- Create and revoke tokens
- Add and replace secrets
- Add, test and remove an assistant connection
- Choose the connection and fallback for each assistant task, or one connection for everything
- Run a connection against a task's or an agent's check set
- Switch a specialist agent off for the project, or give it a connection of its own
- Rebuild the documentation index; set the score a passage must reach; try a question and see which passages would be brought in
- Set what may be sent to external connections, and a budget
- Set which classes of tool need approval

## Requirements

SEC-3, SEC-4, SEC-6, SEC-7, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-24, AST-35, AST-37 to AST-39

## Phase

Platform 3 for members, tokens and retention. The assistant section arrives with Assistant 1, and its external connections, approvals and budgets with Assistant 2. In single-machine mode, before roles exist, the one local user is the administrator.

## Status

Not started.

# frontend / features / settings

## Purpose

Administration of a shared server, and the choice of language models for the assistant.

## Shows

- Users and their role in each project, with each user's sign-in method, second-step status and last sign-in
- Sign-in and sessions: which ways to sign in are enabled; allowed Google domains; the second-step policy; session idle time and longest life; the time before sensitive actions ask again; every user's active sessions
- Repositories connected to the project: address, credential, branch, when last read, how many models were found, and any read error
- API tokens
- Secrets for compute targets, data sources and delivery destinations, shown by name only
- Retention rules
- Billing: the billing period and currency; the price list, with each price's source (fetched from the provider or entered by hand) and when it was last fetched or confirmed; for each provider, whether prices are fetched and billed amounts brought in, and when each last succeeded; adjustments for negotiated rates; fixed costs and how each is spread; billing accounts and the projects that charge to each; budgets; who is told; who may see spend
- For each secret: its kind, where it is kept (keychain, the server's encrypted store, a secret manager), what uses it and when it was last used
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
- Enable or switch off a way to sign in; set the allowed domains; set the second-step and session policy
- Reset a user's second step; end a user's sessions; disable an account
- Connect, test, re-read and disconnect a repository
- Create and revoke tokens
- Add and replace secrets; choose the secret store; move a secret between stores
- Refresh fetched prices; edit and confirm prices entered by hand; set an adjustment
- Add a fixed cost and choose how it is spread, with the arithmetic shown
- Connect a provider's billed amounts
- Add a billing account; set a budget and what happens at its limit
- Add a secret of a chosen kind and test it
- Add, test and remove an assistant connection
- Choose the connection and fallback for each assistant task, or one connection for everything
- Run a connection against a task's or an agent's check set
- Switch a specialist agent off for the project, or give it a connection of its own
- Rebuild the documentation index; set the score a passage must reach; try a question and see which passages would be brought in
- Set what may be sent to external connections, and a budget
- Set which classes of tool need approval

## Requirements

SEC-3, SEC-4, SEC-6, SEC-7, AST-11 to AST-14, AST-19, AST-21, AST-23, AST-24, AST-35, AST-37 to AST-39, BIL-2, BIL-15 to BIL-18, BIL-25, BIL-26, SEC-8 to SEC-13, SGN-7, SGN-10, SGN-12, REP-1 to REP-3, REP-6

## Phase

Platform 3 for members, tokens and retention. Secrets and the price list arrive with Platform 1, when credentials and paid compute first appear. The assistant section arrives with Assistant 1, and its external connections, approvals and budgets with Assistant 2. In single-machine mode, before roles exist, the one local user is the administrator.

## Status

Not started.

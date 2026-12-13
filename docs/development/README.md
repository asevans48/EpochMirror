# Development guide

Status: Draft. Tooling sections are placeholders until phase 0 decisions are made.

## Current state

The repository holds scope documents and a skeleton. The skeleton is a set of directories, each with a README that states what it will own. There is no source code yet.

## Repository layout

| Path | Contents |
|---|---|
| `backend/` | The backend application: server, runner, shared contract, client |
| `backend/src/epochmirror/server/` | The coordinating process |
| `backend/src/epochmirror/runner/` | The process that executes models |
| `backend/src/epochmirror/common/` | What server and runner share |
| `backend/deploy/` | Images and deployment descriptions |
| `backend/tests/`, `backend/benchmarks/` | Backend tests and performance measurements |
| `frontend/` | The React application |
| `frontend/src/features/` | One directory per area of the product |
| `docs/scope/` | Scope documents |
| `docs/adr/` | Architecture decision records |
| `docs/design/` | Design notes, and prompts for generating frontend designs |
| `examples/` | Worked examples for users |

## Boundaries to respect

1. The frontend talks to the backend only through the published API.
2. The server and the runner share only `common`. Neither imports the other.
3. The server never imports a machine learning framework and never loads user code.
4. In the runner, only `frameworks` imports a machine learning framework. Core modules depend on foundation modules, never the reverse.
5. In the frontend, only `api` talks to the backend, and features do not import each other.
6. The assistant reads and acts only through the published API, as the user who is asking. It gets no operations of its own, and the browser never calls a language model directly.
7. Credentials are handled only by the server's `auth` component and the frontend's `account` feature. No other code reads a password, a code, a session secret or a stored secret.
8. Environment packages and a team's environment code are imported only by the runner's `environments` component. Like all user code, they never load in the server.
9. Document collections are read, embedded and searched only in the runner's `retrieval` component. The server keeps prompt versions, cases and grades, and calls a model over the network for a prompt run; it never loads an embedding model or reads a team's documents.
10. A figure on a model card or in a report is a reference to a recorded value. No component writes a number into either by hand, and nothing in the product states that a model is safe or fair.

## From requirement to change

1. Every piece of work traces to a requirement id in [02 — Requirements](../scope/02-requirements.md). If none fits, propose a new requirement first.
2. If the work needs a decision that is hard to reverse or crosses components, write an ADR first.
3. Work in the component that owns the requirement. The owner is named in the component's README and in the tables in [03 — Architecture](../scope/03-architecture.md).
4. Most requirements touch three places: a runner component that does the work, a server component that exposes and records it, and a frontend feature that shows it. Plan all three together.
5. Update the README of each component when its responsibilities or status change.

## Definition of done

A requirement is done when:

- the behaviour works in the frontend, through the published API,
- backend and frontend tests cover it, including a replay-equality test where run state is involved,
- it works on every compute target delivered so far,
- it is documented in the user documentation, in sections of one topic each, because the assistant answers from the indexed documentation (AST-35),
- its API operations are described well enough for an agent's tool to be built from them, and are assigned to the agents that may use them, and
- the READMEs of the components involved mark it as delivered.

## Component README template

Backend component READMEs have the same sections:

- **Purpose**: one or two sentences.
- **Responsibilities**: what the component owns.
- **Not responsible for**: nearby concerns that belong elsewhere, with a pointer.
- **Depends on**: other components it may use.
- **Requirements**: ids it delivers, with phase.
- **Open design points**: undecided items, linked to assumptions (A) and design questions (D) in [06 — Open questions and risks](../scope/06-open-questions.md).
- **Status**.

Frontend feature READMEs list: purpose, what the feature shows, what the user can do there, requirements, phase and status.

## Tooling

To be decided in phase 0, for each application: packaging, dependency management, formatting and linting, type checking, test runner, continuous integration, commit and branch conventions.

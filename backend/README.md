# Backend

One of EpochMirror's two applications. The backend builds models, runs them on the chosen compute, runs model CI/CD, and keeps the metadata. The [frontend](../frontend/README.md) is the other application and talks to the backend only through its API.

There is no source code yet. Each directory holds a README stating what it will own.

## Two parts

| Part | Role | Deployed as |
|---|---|---|
| [Server](src/epochmirror/server/README.md) | Coordinates and keeps records | One long-lived process |
| [Runner](src/epochmirror/runner/README.md) | Sits next to a model and executes it | One per job, started by the server on the chosen compute target |

The stepping machinery is in the runner because it must be in the same process as the model. The server sends it commands. User model code never runs in the server. See [03 — Architecture](../docs/scope/03-architecture.md).

## Layout

| Path | Contents |
|---|---|
| [src/epochmirror/server/](src/epochmirror/server/README.md) | API, auth, registry, artifacts, orchestrator, compute providers, pipelines, sessions, inference, tuner, monitoring |
| [src/epochmirror/runner/](src/epochmirror/runner/README.md) | Agent, kernel, probes, timeline, surgery, training, evaluation, bridge, chains, online learning, serving, model graph, framework adapters, builders, storage, data |
| [src/epochmirror/common/](src/epochmirror/common/README.md) | The server-runner contract and shared definitions |
| [src/epochmirror/plugins/](src/epochmirror/plugins/README.md) | Third-party extension registration |
| [src/epochmirror/client/](src/epochmirror/client/README.md) | Python client and CLI over the API |
| [deploy/](deploy/README.md) | Runner environment images and server deployment descriptions |
| [tests/](tests/README.md) | Automated tests |
| [benchmarks/](benchmarks/README.md) | Performance measurements |

## Single-machine mode

One command starts the server, serves the frontend, and runs jobs as local processes, with no sign-in and no cloud account (NFR-4). This is the first release and stays supported.

## Status

Not started.

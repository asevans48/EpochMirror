# server

The long-lived backend process. It coordinates and keeps records. It does not execute models.

## Components

| Module | Owns |
|---|---|
| [api](api/README.md) | The public API: control requests and the live event stream |
| [auth](auth/README.md) | Sign-in, roles, API tokens, secrets |
| [registry](registry/README.md) | Metadata: projects, models, versions, datasets, runs, snapshots, lineage, measures, audit log |
| [artifacts](artifacts/README.md) | The artifact store and retention |
| [orchestrator](orchestrator/README.md) | Job lifecycle: queueing, placement, parking, recovery, budgets |
| [compute](compute/README.md) | Compute providers: local, container, virtual machine, cloud |
| [pipelines](pipelines/README.md) | Builds, environment images, pipelines, triggers, gates, promotion |
| [sessions](sessions/README.md) | Directory of live runs; relay between frontend and runners |
| [inference](inference/README.md) | Routing predictions and chat; batch prediction; endpoints |
| [tuner](tuner/README.md) | Failure rules and studies: tuning, search, cross-validation |
| [assistant](assistant/README.md) | The chat assistant: router and specialist agents, language model connections, the model for each task and agent, the documentation index, conversations, tools, approvals |
| [monitoring](monitoring/README.md) | Health statuses, alerts, dashboard summaries |

## Rules

- No machine learning framework is imported here, and no user code is loaded (SEC-2).
- Every state-changing operation goes through `api`, is checked by `auth`, and is recorded by `registry`.
- The assistant has no operations of its own. It reads and acts through `api`, as the user who is asking.
- The server calls language models over the network for the assistant. That is not loading a framework: no model weights are held in the server process.
- The server can restart without stopping runs (NFR-7). Anything it needs after a restart is in the metadata database or can be re-learned from reconnecting runners.

## Modes

| Mode | Metadata | Artifacts | Sign-in |
|---|---|---|---|
| Single-machine | Embedded database | Local disk | None; local connections only |
| Shared | Database server | Object storage | Required |

## Status

Not started.

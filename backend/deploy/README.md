# backend / deploy

## Purpose

Everything needed to run the backend somewhere other than a developer's shell. Descriptions only; no application code.

## Planned contents

| Directory | Contents | Phase |
|---|---|---|
| `images/runner/` | Definitions of the runner environment images: one per framework and device class (CPU, CUDA) | Platform 1 |
| `images/server/` | Definition of the server image | Platform 1 |
| `single-machine/` | What "one command" starts in single-machine mode | 1 |
| `shared/` | A reference deployment of the server with a database and object storage | Platform 3 |
| `cluster/` | Descriptions for running the server and runners in a container cluster | Platform 1 |
| `cloud/` | Per-provider setup: the permissions the backend needs in a user's cloud account, kept as narrow as possible | Platform 1 |

## Related requirements

NFR-4 (single-machine mode), CMP-3 to CMP-6 (compute targets), PIP-2 (environment images), SEC-5 and SEC-6 (runner identity and secrets).

## Open design points

- Base images and how user code and dependencies are layered on top (design question D10).
- Which cloud provider and cluster system come first (design question D5).

## Status

Not started.

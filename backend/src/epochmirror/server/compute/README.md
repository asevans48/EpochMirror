# server / compute

## Purpose

Starts and stops runners on each kind of compute target. One provider per kind, behind one contract.

## Provider contract

Every provider can:

- check that a target is reachable and has the resources asked for,
- start a runner there with a given environment image and build,
- report the runner's status,
- stop the runner, and
- release the resources.

After the runner starts, it connects back to the server and everything else is the same for every provider.

## Planned providers

| Provider | Target | Phase |
|---|---|---|
| Local | A process on the server's machine | 1 |
| Container | A container on a local engine or a container host | Platform 1 |
| Cluster | A container cluster | Platform 1 |
| Virtual machine | A remote machine the user has registered | Platform 1 |
| Cloud | Compute provisioned on demand in the user's cloud account | Platform 1, one provider first |
| Others | Through the plugin interface | Reach |

## Responsibilities

- The provider contract and the providers.
- Registering compute targets and checking them.
- Passing the runner what it needs to connect back and prove its identity.
- Making sure provisioned resources are released, including after failures.

## Not responsible for

- Choosing when to start or stop. See [orchestrator](../orchestrator/README.md).
- Building environment images. See [pipelines](../pipelines/README.md).
- Credentials storage. See [auth](../auth/README.md).

## Depends on

auth, registry

## Requirements

| Id | Phase |
|---|---|
| CMP-1 | 1 |
| CMP-3, CMP-4, CMP-5, CMP-6, NFR-8 | Platform 1 |

## Open design points

- Which cloud provider and which container cluster system come first (design question D5).
- How isolated a runner must be (design question D8).
- How a virtual machine is prepared: the user installs a container engine, or we do.
- How to detect and clean up provisioned resources that were orphaned by a crash.

## Status

Not started.

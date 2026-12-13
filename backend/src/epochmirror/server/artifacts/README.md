# server / artifacts

## Purpose

Manages the artifact store: where snapshots, exported models, evaluation outputs and logs are kept.

## Responsibilities

- One interface over local disk (single-machine mode) and object storage (shared mode).
- Giving runners a short-lived, narrow permission to write and read their own artifacts directly, so large data does not pass through the server.
- Retention rules: how long automatic snapshots, trial branches and logs are kept.
- Reclaiming storage no longer referenced by any snapshot.
- Reporting storage use per run and per project, and to [billing](../billing/README.md) at intervals so that storage can be costed. Giving billing the storage prices of the provider in use, and labelling what is stored so billed lines can be matched.

## Not responsible for

- What a snapshot contains. See the runner's [timeline](../../runner/timeline/README.md).
- The layout of tensors inside a snapshot and deduplication. See the runner's [storage](../../runner/storage/README.md).
- Metadata about artifacts. See [registry](../registry/README.md).

## Depends on

registry, auth

## Requirements

| Id | Phase |
|---|---|
| REG-6, CMP-8 | Platform 1 |

A local-disk form is needed in phase 1.

## Open design points

- Which object storage systems are supported first.
- How deduplicated tensors are shared across runs and branches safely when one of them is deleted.

## Status

Not started.

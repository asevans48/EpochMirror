# runner / storage

## Purpose

Writes snapshots safely on the runner and moves them to the artifact store.

## Responsibilities

- Local snapshot cache: writing and reading tensors on the runner's disk, with identical tensors stored once.
- Crash safety: an interrupted write never damages existing data.
- Upload to the artifact store, in the background where possible, and confirmation that a snapshot is fully stored before the runner is released.
- Download and restore: fetching a snapshot when a run is rewound, resumed from parking, recovered, or moved here from another compute target.
- Keeping the local cache within a size limit.

## Not responsible for

- Deciding what a snapshot contains or when to take one. See [timeline](../timeline/README.md).
- The artifact store itself, permissions and retention. See the server's [artifacts](../../server/artifacts/README.md).
- Exporting models for use outside EpochMirror. See [training](../training/README.md).

## Depends on

Nothing inside the runner.

## Requirements

| Id | Phase |
|---|---|
| NFR-3 | 1 |
| TML-7 | 2 |
| NFR-9 | Model 2 |

## Open design points

- On-disk format and deduplication method (design questions D6 and D7).
- Whether to store differences between snapshots in addition to deduplicating whole tensors.
- How long parking takes for a large model, and whether upload can start before the pause.

## Status

Not started.

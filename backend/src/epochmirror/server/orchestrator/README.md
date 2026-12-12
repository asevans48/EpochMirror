# server / orchestrator

## Purpose

Owns the life of every job: from submission, through placement on a compute target, to completion, parking or recovery.

## Responsibilities

- Accepting a job: a build plus a compute target.
- Queueing jobs until the resources they ask for are available.
- Asking the right [compute](../compute/README.md) provider to start a runner, and tracking it.
- Parking: when a run has been paused on paid compute beyond the idle time, have it snapshotted, release the compute, and mark it parked. On resume, start a new runner and restore.
- Recovery: when a runner disappears, mark the run lost and offer restoration from the last snapshot.
- Moving a run from one target to another through a snapshot.
- Usage and cost per run and project; budgets that pause or stop jobs.

## Not responsible for

- How a runner is started on a particular target. See [compute](../compute/README.md).
- Controlling the run once it is live. See [sessions](../sessions/README.md).
- Ordering jobs into pipelines. See [pipelines](../pipelines/README.md).

## Depends on

registry, compute, artifacts, sessions

## Requirements

| Id | Phase |
|---|---|
| CMP-2 | 1 |
| CMP-9, CMP-10, CMP-11 | Platform 1 |
| CMP-13 | Platform 3 |

## Open design points

- Whether the orchestrator has its own queue or hands queueing to the container cluster where one exists.
- The default idle time before parking, and how the user is warned.
- How cost is estimated across different providers.

## Status

Not started.

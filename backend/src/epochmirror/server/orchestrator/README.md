# server / orchestrator

## Purpose

Owns the life of every job: from submission, through placement on a compute target, to completion, parking or recovery.

## Responsibilities

- Accepting a job: a build plus a compute target. An agent's run is a job like any other; a seed group is several jobs submitted together, which may be placed on different targets.
- Queueing jobs until the resources they ask for are available.
- Asking the right [compute](../compute/README.md) provider to start a runner, and tracking it.
- Parking: when a run has been paused on paid compute beyond the idle time, have it snapshotted, release the compute, and mark it parked. On resume, start a new runner and restore.
- Recovery: when a runner disappears, mark the run lost and offer restoration from the last snapshot.
- Moving a run from one target to another through a snapshot.
- Reporting to [billing](../billing/README.md) what each job holds, on which target, and for how long, including while paused.
- Asking billing for an estimate when a job is submitted, and attaching it to the job.
- Carrying out a budget's action when billing reports the budget reached: refusing new starts, or pausing running jobs at the next boundary with a snapshot and parking them.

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
| BIL-1, BIL-5 (reporting usage and attaching estimates) | Platform 1 |
| CMP-13, BIL-15 (carrying out a budget's action) | Platform 3 |
| GYM-35, GYM-43 (seed groups; agents' runs as jobs) | Gym 2 |

## Open design points

- Whether the orchestrator has its own queue or hands queueing to the container cluster where one exists.
- The default idle time before parking, and how the user is warned.
- How a job's tool is decided when one job serves two purposes, such as a run started by a pipeline inside a study.

## Status

Not started.

# runner / timeline

## Purpose

Captures and restores run state so that any earlier point can be returned to, branched from and compared. This is the "push back" capability. It is also what makes parking, recovery and moving a run between compute targets possible.

## Responsibilities

- Snapshots: capturing full run state on request or by policy.
- Rewind: restoring a run to a snapshot, in this runner or a new one.
- Branches: starting an alternative path from a snapshot.
- Lineage records: what happened between one snapshot and the next (steps run, branch, intervention, hyperparameter change, surgery, tuning trial). Sent to the server's registry.
- Replay: re-executing from a snapshot to reach a later step.
- Snapshot policies: every N iterations, on a breakpoint, before surgery, before parking.
- Separate timelines for an online learning layer and the model underneath it.
- For an agent in the gym: a snapshot holds the agent's models, optimiser state, replay buffer and every random source, and the environment's state where [environments](../environments/README.md) can give it. Where it cannot, the snapshot holds the episode's seed and the actions so far, and rewind repeats them; failing that, rewind goes to the start of an episode. The timeline shows which applies.

## Not responsible for

- Writing bytes and uploading them. See [storage](../storage/README.md).
- Extracting or restoring state inside the framework. See [frameworks](../frameworks/README.md).
- Keeping the lineage permanently. See the server's [registry](../../server/registry/README.md).
- Applying the changes it records. Surgery, interventions and hyperparameter changes are applied by their own components, which then report here.

## Depends on

graph, frameworks, storage, kernel

## Requirements

| Id | Phase |
|---|---|
| TML-1, TML-2, TML-3 | 1 |
| TML-4, TML-5, TML-6 | 2 |
| GYM-30, GYM-32, GYM-33 (snapshots, rewind and branches for agents) | Gym 1, extended in Gym 2 |
| TML-8 | Reach |

The timeline also provides the recording half of SRG-9, TRN-7 and INS-8, and the restore half of CMP-8, CMP-9 and CMP-10.

## Open design points

- The definition of full run state and the replay guarantee per device (design question D4).
- How lineage records are structured so that a surgery or intervention can be replayed.
- How a snapshot taken on one class of hardware behaves when restored on another.

## Status

Not started.

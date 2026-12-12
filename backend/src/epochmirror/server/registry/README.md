# server / registry

## Purpose

The backend's record of everything: what exists, where it came from, and what happened to it.

## What it records

| Record | Holds |
|---|---|
| Project | A grouping of everything below, with its members |
| Model and model version | Name, family, spec, stage label, parent version |
| Chain | Its stages and connections, versioned like a model |
| Dataset | A reference to where the data lives, with a version |
| Build | Code reference, spec, dataset version, environment image, parameters, resource needs |
| Job and run | Compute target, status, cursor, timings |
| Measures | Loss and other values per step |
| Snapshot and lineage | Each snapshot, its parent, and what happened between them |
| Online learning layer | The model it is attached to, and its own timeline |
| Tuning study and trial | Actions allowed, reward, budget, each trial's branch and score |
| Pipeline and pipeline run | Definition, triggers, stage results, gate results, approvals |
| Prediction and chat records | Saved turns, evaluation sets |
| Audit entry | Who did what, and when |

## Responsibilities

- Storing and querying all of the above.
- Provenance: for any model version, the full chain back to code, data, image, parent, surgeries and trials.
- Search, filtering and side-by-side comparison of runs.
- Leaderboards: model versions for the same task and dataset version, ranked by a chosen measure.
- Serving recorded measures for run charts.
- The audit log. An action taken through the assistant is recorded as done by the assistant on behalf of the user, with a link to the conversation (AST-20).
- Export and import of project metadata.

## Not responsible for

- Storing large files. Those go to [artifacts](../artifacts/README.md); the registry keeps the reference.
- Producing lineage records. Runners produce them; the registry keeps them.

## Depends on

Nothing inside the server.

## Requirements

| Id | Phase |
|---|---|
| REG-1, REG-2 | 1 |
| REG-5, EVL-8, DSH-2 | 2 |
| REG-3, REG-4 | Platform 2 |
| REG-7 | Platform 3 |
| REG-8 | Reach |

## Open design points

- How per-step measures are stored when a run has millions of steps.
- Whether to integrate with an existing model registry in place of, or alongside, our own.
- How dataset versions are identified: by content, by a label the user gives, or both.

## Status

Not started.

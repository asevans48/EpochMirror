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
| Split | A name and version; the method, proportions, seed and the columns it grouped or ordered by; the results of its checks; the models that use it |
| Test set use | Each evaluation on a split's test set: who, when, which model |
| Build | Code reference, spec, dataset version, environment image, parameters, resource needs |
| Job and run | Compute target, status, cursor, timings |
| Measures | Loss and other values per step |
| Snapshot and lineage | Each snapshot, its parent, and what happened between them |
| Online learning layer | The model it is attached to, and its own timeline |
| Environment (gym) and its version | Id, package version, settings, wrappers, time limit, spaces, reward range, and the results of the checks made on registration |
| Markov chain and table-built environment | States, probabilities, rewards, actions, versioned like a model |
| Agent version | A model version that also records its environment version, wrappers, seeds, method settings and evaluation |
| Seed group | The runs it holds and their seeds |
| Tuning study and trial | Actions allowed, reward, budget, each trial's branch and score |
| Pipeline and pipeline run | Definition, triggers, stage results, gate results, approvals |
| Prediction and chat records | Saved turns, evaluation sets |
| Audit entry | Who did what, and when |

## Responsibilities

- Storing and querying all of the above.
- Provenance: for any model version, the full chain back to code, data, image, parent, surgeries and trials.
- Search, filtering and side-by-side comparison of runs.
- Leaderboards: model versions for the same task, dataset version and split, ranked by a chosen measure, with the task's trivial baseline among them.
- Gathering, for a model on a split, every run and study trial that differs in one parameter, or two, for the tuning view.
- Serving recorded measures for run charts.
- For a model found in a repository: the repository, path, branch and commit it came from. Models in no repository are marked as in the installation (REP-5, REP-7).
- For the home screen: each model with its latest version, stage and origin, and each user's most recently used runs, models and saved home layout.
- The audit log, including sign-in events (SGN-15). An action taken through the assistant is recorded as done by the assistant on behalf of the user, with a link to the conversation (AST-20).
- Export and import of project metadata.
- Saved sets of cases from the error browser, with the dataset version they came from and, for each later model version, how many of the cases are now right. Marks made on labels during review, with who and when.
- The compressed variants of a model version, each with its parent, method, plan and before-and-after figures, so that they can be shown side by side.
- Later: runs brought in from another experiment tracker (INT-7), with their settings and measures, read-only and marked as imported, so that they appear in comparisons, leaderboards and reports. An imported run has no snapshots and cannot be stepped or rewound.

## Not responsible for

- Storing large files. Those go to [artifacts](../artifacts/README.md); the registry keeps the reference.
- Producing lineage records. Runners produce them; the registry keeps them.

## Depends on

Nothing inside the server.

## Requirements

| Id | Phase |
|---|---|
| REG-1, REG-2 | 1 |
| REG-5, EVL-8, DSH-2, HOM-2, HOM-9, DAT-8, DAT-9, EVL-16 | 2 |
| EVL-13, EVL-14, EVL-17 (points for the tuning view) | Model 1 |
| EVL-23 (marks on labels), EVL-25 (saved sets of cases) | Refine 1 |
| CPR-7 (variants of one model side by side) | Refine 3 |
| REG-3, REG-4 | Platform 2 |
| REG-7 | Platform 3 |
| GYM-2, GYM-3, GYM-40 | Gym 1 for chains and table-built environments, Gym 2 for the rest |
| REG-8, INT-7 | Reach |

## Open design points

- How per-step measures are stored when a run has millions of steps.
- Whether to integrate with an existing model registry in place of, or alongside, our own.
- How dataset versions are identified: by content, by a label the user gives, or both.

## Status

Not started.

# server / pipelines

## Purpose

Model builds and model CI/CD: turning a change in code or data into a trained, checked and promoted model version, reproducibly.

## Responsibilities

- Builds: a complete definition of a job, with every input pinned.
- Environment images: building or accepting an image that holds the runner, the dependencies and the user's code, and recording its identity.
- Pipeline definitions: stages such as prepare, build, train, evaluate, gate, register, promote, kept in a file with the project.
- Source changes arrive from [repositories](../repositories/README.md), which also says where a model's code and pipeline definition are kept.
- Triggers: by hand, source change, schedule, new dataset version, new version of another model, a drift status, or a health rule whose action is to start a pipeline.
- Gates: a measure against a threshold, comparison with the promoted version, a replay check, a data check (columns, missing values, drift), a user-defined check, approval by a person.
- Promotion: moving stage labels and recording who, when and why. Promoting a previous version again.
- Delivery: sending a promoted model or image to a configured destination.
- Run history: logs, timings, artifacts and gate results for every pipeline run.
- Interactive stages: a training stage is an ordinary run that can be opened, paused and stepped. A pipeline can wait for a person when a breakpoint or failure rule trips.
- Further gate conditions: a prompt version's score on the held-out cases and the number of cases that got worse; a compressed version's margin from its parent; a complete model card; differences between groups within the project's limits; safety checks at or above their floors and not lower than the parent's beyond noise. The figures come from [prompts](../prompts/README.md), the registry and [governance](../governance/README.md); this component only applies the condition.

## Not responsible for

- Running a stage. Each stage is a job given to the [orchestrator](../orchestrator/README.md).
- CI/CD for application source code. Out of scope; we take triggers from the tools that do it.
- Serving a delivered model. Out of scope.

## Depends on

registry, artifacts, orchestrator, auth

## Requirements

| Id | Phase |
|---|---|
| PIP-1 to PIP-9, DAT-4, DRF-7 | Platform 2 |
| PIP-10, PIP-11 | Platform 3 |
| PRM-15, CPR-8, GOV-4 (the gates above) | Refine 4 |

A minimal build record (PIP-1 without images) is needed from phase 1 so that every run is reproducible.

## Open design points

- Pipeline definition format and how triggers arrive (design question D9).
- Building images ourselves or accepting images built elsewhere (design question D10).
- What happens to a pipeline that is waiting for a person and nobody comes: timeout, parking, failure.
- Whether to integrate with an existing pipeline tool for scheduling stages.

## Status

Not started.

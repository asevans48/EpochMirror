# server / prompts

## Purpose

Tuning what surrounds a language model: the prompt and the passages retrieved for it. Keeps prompts as versions, measures them on evaluation cases, and compares one version with another.

This is for the models and applications a user builds. The product's own helper is the [assistant](../assistant/README.md), which is a separate component with its own documentation index.

## Responsibilities

- Prompt versions: a template with named variables, system text, examples, generation options, the model it is for, who made it and why. Never edited in place. Two versions compared as text.
- Evaluation sets of cases, held as dataset versions in the [registry](../registry/README.md): values for a prompt's variables, expected answers or required facts, tags.
- The tuning part and the held-out part of a set. Comparisons and sweeps use the tuning part; each use of the held-out part is recorded.
- Graders: rules, overlap with the expected answer, a judge model with its rubric, a person's grade. A judge's rubric is itself a prompt version.
- A judge's agreement with people: the sample graded by both, how often they agreed, and which way the judge erred. Marking grades from a judge whose agreement is unmeasured or low.
- A prompt run: a job that, for each case, asks for retrieval if there is a set-up, fills the template, calls the model and grades the answer. Every output kept with tokens, time and cost.
- Where the model is called:
  - a model the product hosts: through [inference](../inference/README.md) to a runner's `serving` component, so a case can be stepped;
  - a model the team serves, or an external connection: called from here, over the network, as the assistant's models are.
- The project's setting for what may leave the installation, applied to every run and judge on an external connection, with a statement before the run of what will be sent.
- Comparing two versions, or two models, on the same cases: scores and difference with noise; cases that got better, got worse, did not change.
- Attributing each failing case of a retrieval run: not retrieved; retrieved and not used; used and still wrong; other.
- Sweeps over generation options, prompt variants and retrieval settings, asked of the [tuner](../tuner/README.md) as studies.
- Estimating a run's cost before it starts, and reporting tokens to [billing](../billing/README.md).
- Later: proposing prompt variants and searching among them.

## Not responsible for

- Chunking, embedding, indexing and searching documents. See the runner's [retrieval](../../runner/retrieval/README.md). The server never loads an embedding model.
- Running a hosted model. See the runner's [serving](../../runner/serving/README.md).
- Gates on a prompt's score. See [pipelines](../pipelines/README.md).
- Safety suites and their comparison with the parent. See [governance](../governance/README.md), which runs them through this component.
- The assistant's own prompts and index. See [assistant](../assistant/README.md).

## Depends on

registry, inference, tuner, billing, auth (for connection keys)

## Requirements

| Id | Phase |
|---|---|
| PRM-1 to PRM-7, PRM-11, PRM-14, PRM-18 | Refine 2 |
| PRM-15 (registered and promoted with a model version; the gate itself is in pipelines) | Refine 4 |
| PRM-16 | Reach |

Described in [Prompt and retrieval tuning](../../../../../docs/design/prompt-and-retrieval-tuning.md).

## Open design points

- How a judge's agreement is measured and what level is enough (design question D50).
- How many times a case is run to estimate the noise from random generation.
- How conversations of several turns are held as cases.
- Whether connections for prompt runs are the assistant's connections or a separate list.

## Status

Not started.

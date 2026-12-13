# frontend / features / prompts

## Purpose

Where a user tunes a prompt and the retrieval behind it for a language model. It has its own entry in the navigation rail, "Prompts".

It is not the assistant. The [assistant](../assistant/README.md) is the product's helper; this feature is for the models a user is building.

## Shows

- The library: prompts with their versions, evaluation sets of cases, graders, and retrieval set-ups
- A prompt version: the template with its variables marked, system text, examples, generation options, the model it is for; two versions as text with the changed words marked
- An evaluation set: its cases with tags, the tuning part and the held-out part, and how many times the held-out part has been used
- Setting up a run: the version, the model, the set, the graders, the estimated cost, and, for an external connection, what will be sent and where
- A graded run: the score with its noise, results by grader and by tag, and the list of cases with what the model answered and each grade
- A judge model: its rubric, the sample a person also graded, how often they agreed, and which way the judge erred. A mark on its grades until that has been measured.
- Two versions compared: both scores, the difference with its noise, and the cases that got better, got worse and did not change, each opening side by side
- A retrieval set-up: the collection, chunks, embedding model, kind of search, number retrieved, reranking, the state of its index, and which changes would need it built again
- Retrieval on its own: the share of cases with the right passage in the first k, for several values of k, and its rank
- Failures attributed: not retrieved, retrieved and not used, used and still wrong, other; each group opening as cases
- A case opened: the query, the passages with scores and ranks, which went into the prompt, the answer, the grades
- Sweeps: the score against a setting, and for retrieval the retrieval measure and the answer score as two charts with one vertical scale each

## User actions

- Write a prompt version; compare two as text
- Build an evaluation set; hold part of it out
- Run a version over a set; grade cases by hand
- Set up a judge model and measure its agreement
- Compare two versions or two models
- Define a retrieval set-up and build its index
- Mark the passage that should have been found
- Start a sweep
- Open a case in the playground in stepped mode
- Ask for the held-out figure, by name

## How it fits with other features

A case opened in stepped mode goes to the [playground](../playground/README.md) and the [inspector](../inspector/README.md). Sweeps are studies and appear in [tuning](../tuning/README.md). Safety suites are run and shown by [governance](../governance/README.md) using the same case and grade components, which live in the shared [components](../../components/README.md) so that neither feature imports the other.

## Requirements

PRM-1 to PRM-18

## Phase

Refine 2; PRM-15 in Refine 4; PRM-16 and PRM-17 in Reach

Described in [Prompt and retrieval tuning](../../../../docs/design/prompt-and-retrieval-tuning.md).

## Status

Not started.

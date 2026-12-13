# Prompt and retrieval tuning

Status: Draft for review
Last updated: 2026-12-12

Much of the work of making a language model useful changes no weights. It is the wording of the prompt, the examples in it, and the passages fetched and placed in front of the model. That work is usually done by eye: change the prompt, try three questions, decide it feels better. This note plans it as the product treats everything else: versions, a set to measure on, noise, and cases that can be opened. It describes behaviour, not implementation.

## Short answer

- **A prompt is a versioned object**, like a model version: a template, its variables, examples, generation options, and the model it is for.
- **A prompt is measured on an evaluation set of cases**, not on a few tries.
- **Answers are graded** by rules, by a judge model, or by a person. A judge model is checked against people before its grades are trusted.
- **Two versions are compared case by case**: which cases got better, which got worse, and whether the difference is beyond noise.
- **Retrieval is set up, versioned and measured on its own**, before the answer is looked at: did the right passage come back?
- **A failing answer is attributed**: the passage was not found, was found and not used, or was used and the answer is still wrong. Each has a different fix.
- **Part of the cases is held out**, as a test set is.

This is separate from [the assistant](assistant.md). The assistant is the product's own helper and has its own documentation index. Prompt and retrieval tuning is for the language models and applications the user is building.

## Prompts

### What a prompt version holds

| Part | Example |
|---|---|
| Template | The text, with named variables: `{question}`, `{passages}` |
| System text | Instructions that hold for every case |
| Examples | Worked cases placed in the prompt, in an order |
| Generation options | Temperature, length limit, stop text |
| For | The model or models it is meant for |
| Note | Who changed it, and why |

Two versions can be compared as text, with the changed words marked. A version is never edited in place.

### The evaluation set

An evaluation set for prompts is a dataset version whose rows are cases: values for the prompt's variables, and where there is one, an expected answer or the facts an answer must contain. Cases carry tags ("billing", "needs two passages", "should refuse").

The set is divided into a **tuning part** and a **held-out part**. Prompts are compared and swept on the tuning part. The held-out part gives the figure at the end, and each use of it is counted, by the same rule as a test set (DAT-8). A prompt tuned against 140 cases has been fitted to those 140 cases.

### Running a version

A prompt version runs over the cases as a job, on any model the project can reach:

- a model version in the registry, on a runner;
- a model the team serves itself;
- an external connection, where the project's setting allows the cases to leave (AST-21).

Every output is kept, with tokens in and out, time and cost. Cost is estimated before the run and metered after it, like any job.

On a model run by the product, any case can be opened in stepped mode: token by token and block by block, with the [layer views](llm-layer-view.md). That is where "why did it answer that?" stops being a guess.

### Grading

| Grader | Good for | Caution |
|---|---|---|
| **Rule** | Exact answers, required words, a pattern, valid structure, length | Blind to meaning |
| **Overlap with the expected answer** | Short factual answers | Penalises a right answer in other words |
| **Judge model** | "Is this answer supported by the passages?", "Does it answer the question?", against a written rubric | A model's opinion. See below. |
| **Person** | Anything | Slow; people disagree too |

A run can use several graders. Each grade says which grader gave it.

**A judge model is checked before it is trusted.** A sample of cases is graded by a person as well, and the product shows how often the judge agreed, and which way it erred. Grades from a judge whose agreement has not been measured, or is low, are marked on every screen that shows them. The judge's own prompt is a prompt version, and changing it means measuring again.

### Comparing two versions

On the same cases, with the same model and graders:

| Shown | Example |
|---|---|
| Each version's score, with noise | Version 3: 96 of 140. Version 4: 109 of 140. |
| The difference and its noise | Up 9.3 points, plus or minus 3.3 |
| Cases that got better | 18 |
| Cases that got worse | 5 |
| Unchanged | 117: 91 passing both, 26 failing both |

The five that got worse matter as much as the eighteen that got better. Each opens side by side: both prompts, both answers, both grades. The same comparison works for one prompt on two models.

### Sweeps

Generation options, the number of examples, and variants of a prompt can be swept as a study, with a budget, like any search. The result is score against each setting, with noise, on the tuning part.

## Retrieval

When a model answers from documents, most failures are retrieval failures. The answer cannot be right if the passage never arrived.

### A retrieval set-up

| Choice | Options |
|---|---|
| Collection | A set of documents, registered as a dataset version |
| Chunks | Size and overlap; split by length or by the document's own headings |
| Embedding model | A model in the registry, one the team serves, or an external connection where allowed |
| Search | By meaning, by words, or both combined |
| Number retrieved | How many passages come back |
| Reranking | Optional: a second model reorders the candidates |
| Into the prompt | How many of them are placed in the prompt, in what order |

A set-up is versioned. Building its index is a job, with a cost. A change to the collection, the chunks or the embedding model means building it again; the product says which changes do.

### Measuring retrieval on its own

For cases where the relevant passage is known:

| Measure | Meaning |
|---|---|
| Found in the top k | The share of cases where a relevant passage is among the first k retrieved |
| Rank | Where the first relevant passage came, on average |

No language model is involved, so this is fast and cheap, and it separates the two halves of the problem.

### Measuring end to end, and attributing failures

With the generator in place, each answer is graded on two questions: is it supported by the passages it was given, and does it answer the question? Each failing case is then placed in one group:

| Group | What happened | Where the fix is |
|---|---|---|
| Not retrieved | No relevant passage came back | Chunks, embedding model, number retrieved |
| Retrieved, not used | It was there and the answer ignored or contradicted it | The prompt, the order of passages, the model |
| Used, still wrong | The answer drew on the right passage and is wrong or incomplete | The prompt, the model |
| Other | Format, refusal, length | The prompt |

### A case, opened

The query; the passages retrieved, with their scores and ranks; which of them went into the prompt; the answer; the grades. The user can mark the passage that should have been found, which adds to what is known about that case.

### Sweeps

Chunk size, overlap, number retrieved, the embedding model and reranking can be swept as a study. Two figures are shown against each setting: retrieval found in the top k, and the answer score. They do not always move together. More passages find the right one more often and can still lower the answer score, because the model has more to be distracted by.

## In pipelines

A prompt version and a retrieval set-up are deployed together with a model version. A pipeline can evaluate a changed prompt and gate on its score, on the held-out part, and on the number of cases that got worse, as it does for a changed model.

## Where this is computed

Prompt versions, cases, graders and the records of runs belong to a server component, `prompts`. Calling a model over the network is done by the server, as for the assistant; keys stay there. Running a model the product hosts is done by a runner's `serving` component. Chunking, embedding, indexing and searching belong to a runner component, `retrieval`, next to the documents.

## What leaves the installation

Running a prompt on an external connection sends the cases and the passages to it. That is governed by the project's existing setting (AST-21), whose default is that nothing leaves. The run's set-up screen says, before starting, what will be sent and where. A judge model on an external connection is under the same rule.

## Limits to be honest about in the product

- **A score on the tuning part flatters the prompt.** The held-out figure is the one to quote.
- **A judge model is a model.** Its agreement with people is shown, never assumed.
- **Generation is random unless temperature is zero.** The same prompt can pass and fail the same case on two runs. Noise is estimated, and a case can be run several times.
- **Attribution of failures is itself partly a judge's reading.** It is marked as such.
- **A small case set cannot detect a small improvement.** The product says how big a difference the set can show.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| PRM-1 | A prompt is a versioned object; versions compared as text | P1 |
| PRM-2 | Evaluation sets of cases for prompts, with tags | P1 |
| PRM-3 | A prompt version run over a set as a job, on any model the project can reach | P1 |
| PRM-4 | Graders: rules, overlap, a judge model, a person | P1 |
| PRM-5 | A judge model's agreement with people is measured and shown | P1 |
| PRM-6 | Two versions, or two models, compared case by case with noise | P1 |
| PRM-7 | Sweeps over generation options and prompt variants, as studies | P1 |
| PRM-8 | A case opened in stepped mode on a model the product runs | P1 |
| PRM-9 | A retrieval set-up, versioned, with its index built as a job | P1 |
| PRM-10 | Retrieval measured on its own | P1 |
| PRM-11 | Answers graded end to end, and failures attributed | P1 |
| PRM-12 | A retrieval case opened: passages, scores, ranks, what went into the prompt | P1 |
| PRM-13 | Sweeps over retrieval settings, showing retrieval and answer scores | P1 |
| PRM-14 | External connections obey the project's setting; cost estimated and metered | P1 |
| PRM-15 | Prompt versions and retrieval set-ups in pipelines, with gates | P1 |
| PRM-16 | Prompt variants proposed and searched automatically | P2 |
| PRM-17 | An embedding model fine-tuned on the project's own cases | P2 |
| PRM-18 | A held-out part of the cases, protected like a test set | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- How a judge's agreement is measured, and what level is enough. Design question D50.
- Where indexes are kept and which index is used. Design question D51.
- How many times a case is run to estimate the noise from random generation, and what that costs.
- Whether retrieved text that contains instructions is flagged when a case is opened. The safety checks in [Governance](governance.md) test for it.
- How conversations of several turns are held as cases.

## Related

- [Seeing inside an LLM, layer by layer](llm-layer-view.md): stepping a case
- [The error browser](error-browser.md): the same reading of cases for predictive models
- [Governance](governance.md): safety checks use the same cases, runs and graders
- [The assistant](assistant.md): the setting for what may leave the installation
- [Cost and billing](cost-and-billing.md): metering tokens
- [Stitch prompts](stitch-prompts.md), prompts 88 to 90; on their own in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- Server component: [prompts](../../backend/src/epochmirror/server/prompts/README.md). Runner component: [retrieval](../../backend/src/epochmirror/runner/retrieval/README.md). Frontend feature: [prompts](../../frontend/src/features/prompts/README.md)

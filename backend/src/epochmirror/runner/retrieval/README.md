# runner / retrieval

## Purpose

Finds passages for a prompt. Divides documents into chunks, embeds them, builds an index, searches it, and measures how well the search did.

It runs in a runner because it reads the user's documents and loads an embedding model. The server does neither.

## Responsibilities

- Reading a document collection registered as a dataset version, through [data](../data/README.md).
- Dividing documents into chunks: by size and overlap, or by the document's own headings.
- Embedding chunks and queries with the set-up's embedding model: a model from the registry loaded through [frameworks](../frameworks/README.md), or one reached over the network where the project allows.
- Building an index as a job, with its cost reported, and storing it through [storage](../storage/README.md).
- Saying which changes to a set-up need the index built again: the collection, the chunks, the embedding model.
- Searching: by meaning, by words, or both combined. Optional reranking by a second model.
- Returning, for a query, the passages with their scores and ranks, and which were placed in the prompt.
- The retrieval measures, with no language model involved: the share of cases where a relevant passage is among the first k, and its rank.
- Recording the passage a user marks as the one that should have been found.
- Sweeps over chunk size, overlap, number retrieved, embedding model and reranking, when the server's tuner asks for them.
- Later: fine-tuning an embedding model on pairs from the project's own cases, as a training job.

## Not responsible for

- Prompt versions, cases, graders and the grading of answers. See the server's [prompts](../../server/prompts/README.md).
- Generating the answer. See [serving](../serving/README.md).
- The assistant's documentation index, which is a separate thing on the server.

## Depends on

data, storage, frameworks, kernel

## Requirements

| Id | Phase |
|---|---|
| PRM-9, PRM-10, PRM-12, PRM-13 | Refine 2 |
| PRM-17 | Reach |

Described in [Prompt and retrieval tuning](../../../../../docs/design/prompt-and-retrieval-tuning.md).

## Open design points

- Where indexes are kept and which index is used (design question D51).
- How large a collection one runner can index, and what happens beyond that.
- Whether the assistant's documentation index should later be rebuilt on this component.

## Status

Not started.

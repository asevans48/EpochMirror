# runner / builders

## Purpose

Creates models: from templates, from a declarative spec, from pretrained weights, or as a new LLM defined from the ground up.

## Responsibilities

- Templates for common model families, each taking sizes and options.
- The declarative model spec: a file that describes a model so it can be versioned and rebuilt identically. Builds refer to it.
- Loading pretrained models from local weights or a model hub.
- LLM architecture from scratch: number of blocks, width, attention heads, context length, vocabulary size, with untrained weights.
- Tokeniser training on a user's corpus, and attaching the tokeniser to a model.

## Planned templates

| Template | Phase |
|---|---|
| Linear regression, logistic regression, MLP | 1 |
| Decision tree, random forest, gradient boosting, k-means | Model 1 |
| Regularised linear models, support vector machine, naive Bayes, nearest neighbours, principal components, Gaussian mixture, isolation forest | Model 1 |
| Forecasting models | Model 1, priority P2 |
| CNN, RNN, LSTM, GRU | Model 1 |
| Decoder-only transformer (LLM) | Model 2 |
| Encoder-only and encoder-decoder transformers | Reach |

## Not responsible for

- Importing a user's existing model object. That goes straight to the [framework adapter](../frameworks/README.md).
- Training, including pretraining. See [training](../training/README.md).
- Changing a model after it is built. See [surgery](../surgery/README.md).

## Depends on

graph, frameworks

## Requirements

| Id | Phase |
|---|---|
| BLD-1 | 1 |
| BLD-4, BLD-6, BLD-11, BLD-12 | Model 1 |
| BLD-8, BLD-9 | Model 2 |
| BLD-10 | Reach |

## Open design points

- Spec file format and how it relates to the model graph.
- Whether linear models are native or use scikit-learn (design question D12).
- Which pretrained formats and which tokeniser methods to support first.

## Status

Not started.

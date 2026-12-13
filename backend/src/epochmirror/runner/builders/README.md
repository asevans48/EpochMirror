# runner / builders

## Purpose

Creates models: from templates, from a declarative spec, from pretrained weights, or as a new LLM defined from the ground up.

## Responsibilities

- Templates for common model families, each taking sizes and options.
- The declarative model spec: a file that describes a model so it can be versioned and rebuilt identically. Builds refer to it.
- Loading pretrained models from local weights or a model hub.
- LLM architecture from scratch: number of blocks, width, attention heads, context length, vocabulary size, with untrained weights.
- Tokeniser training on a user's corpus, and attaching the tokeniser to a model.
- The model catalogue: for every template, one entry in a fixed form. What the model does; the tasks and data it suits; its parameters with meanings, defaults and search ranges; which parameters control flexibility and which direction is more flexible; whether it needs scaled features; how it treats missing values and categories; how it is stepped; what can be seen inside it; what to watch for. Published through the API for the screen where a model is chosen, the tuning view and the assistant's index.
- Further classic models, each with a catalogue entry: quantile regression, polynomial and interaction terms as a preparation step, linear and quadratic discriminant analysis, hierarchical and density-based clustering, local outlier factor. Later: Gaussian process regression, generalised additive models, survival models, matrix factorisation.
- A diffusion model template: the denoising network, the noise schedule, the number of denoising steps; and loading a pretrained one. Later: templates for variational autoencoders, GANs, vision transformers and embedding models trained by contrast.
- The suggested set for a task and a dataset profile, which the automatic comparison runs.

## Planned templates

| Template | Phase |
|---|---|
| Linear regression, logistic regression, MLP | 1 |
| Decision tree, random forest, gradient boosting, k-means | Model 1 |
| Ridge, lasso and elastic net; support vector machine, naive Bayes, nearest neighbours, principal components, Gaussian mixture, isolation forest | Model 1 |
| Extremely randomised trees, AdaBoost, generalised linear models | Reach |
| Forecasting models | Model 1, priority P2 |
| CNN, RNN, LSTM, GRU | Model 1 |
| Residual networks, autoencoders, one-dimensional convolutional networks | Reach |
| Decoder-only transformer (LLM) | Model 2 |
| For the gym: a table; a linear model on tile-coded, polynomial or radial-basis features | Gym 1 |
| For the gym: value and policy heads on an MLP, CNN or recurrent body, or on a body brought in from the registry | Gym 2 |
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
| BLD-4, BLD-6, BLD-11, BLD-12, BLD-13 | Model 1 |
| BLD-8, BLD-9, BLD-18 | Model 2 |
| BLD-16 | Refine 1 |
| GYM-19 (approximator templates) | Gym 1, Gym 2 |
| BLD-10, BLD-14, BLD-15, BLD-17, BLD-19 | Reach |

## Open design points

- Spec file format and how it relates to the model graph.
- Whether linear models are native or use scikit-learn (design question D12).
- Which pretrained formats and which tokeniser methods to support first.
- Where catalogue entries are kept so that one source serves every reader, and whether a team can add its own (design question D48).

## Status

Not started.

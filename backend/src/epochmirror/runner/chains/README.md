# runner / chains

## Purpose

Connects models so that the output of one feeds the next, and makes the result steppable, inspectable and trainable as a whole.

## Responsibilities

- Chain definition: stages, the connections between them, and an optional transform on each connection (for example turning an LLM's text into a classifier's input).
- Mixed families in one chain, for example an LLM feeding a classifier feeding a regression.
- Chain addresses: the stage name followed by the address inside that stage's model, so breakpoints, probes and surgery work inside a chain.
- Stage-by-stage stepping, and drilling into any stage with that model's own step units.
- Inspecting the values passed between stages.
- Training across a chain: end to end with gradients crossing stage boundaries, or with chosen stages held fixed.
- Chains that branch and merge.
- Presenting a chain to [serving](../serving/README.md) as if it were one model.

## Not responsible for

- Registering and versioning the chain. See the server's [registry](../../server/registry/README.md).
- Comparing or grafting between models. See [bridge](../bridge/README.md).

## Depends on

graph, frameworks, kernel, probes, timeline, training

## Requirements

| Id | Phase |
|---|---|
| CHN-1 to CHN-7 | Model 4 |

CHN-6 and CHN-7 are priority P2 and may follow the rest.

## Open design points

- What happens at a boundary between a differentiable stage and one that is not (for example a tree model): end-to-end training stops there, and the user needs to be told.
- How transforms between stages are defined without the user writing code, and with it.
- Whether a chain's stages can ever be in different runners, for chains used only for predictions.
- How a snapshot of a chain relates to the snapshots of its stages.

## Status

Not started.

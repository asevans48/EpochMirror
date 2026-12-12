# runner / frameworks

## Purpose

Connects the runner's core to each machine learning framework. The core never calls a framework directly; it calls a framework adapter.

## Adapter contract

Every adapter can, as far as its framework allows:

- produce a model graph from a native model,
- execute a run and signal each boundary,
- read and write a value at an address,
- capture and restore full run state,
- apply a structural change, and
- declare which step units and features it supports.

## Planned adapters

| Adapter | Covers | Phase | Notes |
|---|---|---|---|
| PyTorch | Linear models, neural networks, LLMs | 1 | Full contract |
| Classic machine learning | Trees, forests, gradient boosting, clustering | Model 1 | Partial contract: iteration stepping and inspection. No layer surgery. |
| Others | For example JAX | Reach | Through the plugin interface |

## Responsibilities

- The adapter contract and the adapters, each in its own subdirectory.
- The run state checklist for each framework: everything that must be captured for exact replay.
- Device handling: CPU, CUDA, Apple silicon, and later several GPUs on one machine.

## Not responsible for

- Deciding when to pause. The kernel decides; the adapter holds execution at the boundary.
- Any framework-independent logic. If two adapters would share it, it belongs in the core.

## Depends on

graph

## Requirements

| Id | Phase |
|---|---|
| BLD-2, NFR-1 | 1 |
| BLD-7 | Model 1 |
| BLD-5 | Model 2 |
| CMP-14 | Reach |

## Open design points

- The stepping mechanism for PyTorch (design question D1).
- The full run state checklist for PyTorch, including data loader workers and device-specific generators (design question D4).
- How partial support is declared and reported.
- Which classic algorithms can be paused between iterations at all, and which run to completion in one call. The expected answer per family is tabled in [Traditional machine learning models](../../../../../docs/design/traditional-ml.md) and must be confirmed.

## Status

Not started.

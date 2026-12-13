# Frontend

One of EpochMirror's two applications: the React web application that users see. It talks only to the [backend](../backend/README.md) API and holds no model logic.

There is no source code yet. Each directory holds a README stating what it will own.

## What it must do

- Show a run as it executes, at the level of detail that suits the model, and let the user control it.
- Make remote runs feel the same as local ones.
- Stay responsive with large models: hundreds of layers, long timelines, large tensors shown as summaries.
- Cover every backend capability. A capability is not delivered until it works here (INT-3).

## Layout

| Path | Contents |
|---|---|
| [src/app/](src/app/README.md) | The application shell: navigation, layout, routing, sign-in |
| [src/api/](src/api/README.md) | The only code that talks to the backend: requests and the live stream |
| [src/state/](src/state/README.md) | Client-side state: what is cached from the backend and what is local to the screen |
| [src/components/](src/components/README.md) | Shared visual components and the design system |
| [src/features/](src/features/README.md) | One directory per area of the product |
| [tests/](tests/README.md) | Automated tests |

## Features

| Feature | Shows | Phase |
|---|---|---|
| [home](src/features/home/README.md) | The landing screen: models from chosen repositories, errors, what is building | 2, repositories in Platform 2 |
| [account](src/features/account/README.md) | Signing in, the second step, sessions | Platform 3 |
| [workspace](src/features/workspace/README.md) | The main screen for one run | 1 |
| [graph](src/features/graph/README.md) | The model's structure and current position | 1 |
| [inspector](src/features/inspector/README.md) | Values at an address; feature maps, state through time and other views by kind of layer; concept probes, steering, patching and the loss landscape | 1, views by kind in Model 1, experiments in Refine 6 |
| [timeline](src/features/timeline/README.md) | Snapshots, branches, lineage | 1 |
| [playground](src/features/playground/README.md) | Predictions and chat | 1 |
| [runs](src/features/runs/README.md) | All runs, search and comparison | 1 |
| [registry](src/features/registry/README.md) | Projects, models, versions, datasets, provenance | 1 |
| [compute](src/features/compute/README.md) | Compute targets, queue, cost | Platform 1 |
| [pipelines](src/features/pipelines/README.md) | Pipelines, gates, approvals, promotion | Platform 2 |
| [settings](src/features/settings/README.md) | Users, roles, tokens, secrets; the assistant's connections and the model for each task | Platform 3; assistant section from Assistant 1 |
| [surgery](src/features/surgery/README.md) | Structural edits | Model 3 |
| [compare](src/features/compare/README.md) | Two states or two models side by side | 2, extended in Model 4 |
| [chains](src/features/chains/README.md) | Building and stepping chains | Model 4 |
| [online](src/features/online/README.md) | Online learning layers | Model 4 |
| [tuning](src/features/tuning/README.md) | Failure rules, studies, trials; stopping early, the automatic comparison, the learning-rate finder, schedules and clipping; search insight, the profiler and mixed precision | Model 5; Refine 1; Refine 5 |
| [gym](src/features/gym/README.md) | Environments, Markov chains and agents | Gym 1, Gym 2 |
| [prompts](src/features/prompts/README.md) | Prompt and retrieval tuning for language models | Refine 2 |
| [compression](src/features/compression/README.md) | Quantisation, pruning and distillation, and what each cost | Refine 3 |
| [governance](src/features/governance/README.md) | Model cards, experiment reports, results by group, safety checks | Refine 4 |
| [dashboard](src/features/dashboard/README.md) | Health, build statuses, key measures and charts at a glance | 2, extended in Platform 1 and 2 |
| [evaluation](src/features/evaluation/README.md) | Measures, diagnostic charts, explanations, leaderboard, cross-validation and search; the tuning view and learning curve; calibration, a threshold from costs, dependence curves | 1, extended in 2, Model 1 and Refine 5 |
| [assistant](src/features/assistant/README.md) | The chat assistant opened from the question box on every screen | Assistant 1, acting in Assistant 2 |
| [billing](src/features/billing/README.md) | The billing dashboard, estimates and spend | Platform 1, extended in Platform 3 |
| [data](src/features/data/README.md) | Dataset profiles, the split creator, drift, preprocessing; rare-class remedies, augmentation, leaking features | 1, extended in 2, Model 1, Platform 2 and Refine 5 |

## Technology

React is decided. TypeScript is proposed. Libraries for drawing large graphs and timelines, state handling and the design system are open (design question D15) and will be chosen by prototype in phase 0.

First visual designs come from the [Stitch prompts](../docs/design/stitch-prompts.md).

## Requirements

INT-2 (phase 1), INT-3 (every phase), INT-4 (uses only the published API).

## Status

Not started.

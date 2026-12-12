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
| [workspace](src/features/workspace/README.md) | The main screen for one run | 1 |
| [graph](src/features/graph/README.md) | The model's structure and current position | 1 |
| [inspector](src/features/inspector/README.md) | Values at an address | 1 |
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
| [tuning](src/features/tuning/README.md) | Failure rules, studies, trials | Model 5 |
| [dashboard](src/features/dashboard/README.md) | Health, build statuses, key measures and charts at a glance | 2, extended in Platform 1 and 2 |
| [evaluation](src/features/evaluation/README.md) | Measures, diagnostic charts, explanations, leaderboard, cross-validation and search | 1, extended in 2 and Model 1 |
| [assistant](src/features/assistant/README.md) | The chat assistant opened from the question box on every screen | Assistant 1, acting in Assistant 2 |
| [data](src/features/data/README.md) | Dataset profiles, splits, drift, preprocessing | 1, extended in Model 1 and Platform 2 |

## Technology

React is decided. TypeScript is proposed. Libraries for drawing large graphs and timelines, state handling and the design system are open (design question D15) and will be chosen by prototype in phase 0.

First visual designs come from the [Stitch prompts](../docs/design/stitch-prompts.md).

## Requirements

INT-2 (phase 1), INT-3 (every phase), INT-4 (uses only the published API).

## Status

Not started.

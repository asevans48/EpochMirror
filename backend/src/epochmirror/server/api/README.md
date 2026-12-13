# server / api

## Purpose

The single public entrance to the backend. The frontend, the Python client, the CLI and automation all use it.

## Responsibilities

- Control requests for every capability: builds, jobs, run control, inspection, timeline, surgery, chains, online learning, tuning, predictions, chat, pipelines, registry, settings.
- The live stream: run events, cursor updates, watch values, chat tokens, pipeline progress, and the home screen's lists as they change.
- The home screen's requests: the models a user may see from their chosen repositories and the installation, what is building, the errors, and the user's most recent runs, models and conversations. Every list is cut to the user's projects here, on the server, not in the frontend.
- On a shared server: answering no request from another machine until sign-in is set up; carrying the session on every request and stream; ending a stream when its session ends; marking each operation that needs a recent verification, so that [auth](../auth/README.md) can require it and the frontend can ask in time.
- Serving tensor summaries, and full tensor data on request.
- The published API reference. Each operation is described well enough (purpose, inputs, what it changes, whether it can be undone, whether it costs money) for the assistant's tools to be built from it.
- Questions to the assistant, approvals, and the stream of its replies and proposed actions.
- Serving the built frontend in single-machine mode.

## Not responsible for

- Any logic beyond validating requests and calling the owning component.
- Deciding who may do what. See [auth](../auth/README.md).

## Depends on

All other server components.

## Requirements

| Id | Phase |
|---|---|
| INT-1 | 1, extended in every phase |
| INT-4, HOM-1, HOM-2, HOM-3, HOM-8 to HOM-11 | 2 |
| SGN-1, SGN-9, SGN-13 | Platform 3 |
| HOM-12 | Reach |
| AST-9 | Assistant 1 |
| AST-26 | Reach |

## Open design points

- How large tensors are sent to a browser without stalling it.
- Versioning of the API once the Python client and third parties depend on it.

## Status

Not started.

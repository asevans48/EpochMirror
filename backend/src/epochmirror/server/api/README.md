# server / api

## Purpose

The single public entrance to the backend. The frontend, the Python client, the CLI and automation all use it.

## Responsibilities

- Control requests for every capability: builds, jobs, run control, inspection, timeline, surgery, chains, online learning, tuning, predictions, chat, pipelines, registry, settings.
- The live stream: run events, cursor updates, watch values, chat tokens, pipeline progress.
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
| INT-4 | 2 |
| AST-9 | Assistant 1 |
| AST-26 | Reach |

## Open design points

- How large tensors are sent to a browser without stalling it.
- Versioning of the API once the Python client and third parties depend on it.

## Status

Not started.

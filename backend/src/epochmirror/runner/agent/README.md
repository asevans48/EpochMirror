# runner / agent

## Purpose

Not to be confused with the assistant's agents, which live in the server's [assistant](../../server/assistant/README.md) component.

The runner's link to the server. It receives commands, hands them to the core, and sends back events and summaries.

## Responsibilities

- Opening the connection to the server and proving the runner's identity.
- Receiving commands and passing each to the component that owns it.
- Sending events, summaries, measures and lineage records.
- Loading the build: the model, the user's code, the data references.
- Keeping the list of models and runs held in this runner.
- When the connection drops: pause at the next boundary, keep state, reconnect, and report where the run is.
- Responding to a parking request: snapshot, confirm the upload, shut down.

## Not responsible for

- Interpreting commands. Each core component does that.
- Deciding to park or stop. See the server's [orchestrator](../../server/orchestrator/README.md).

## Depends on

All runner core modules, and the contract in [common](../../common/README.md)

## Requirements

| Id | Phase |
|---|---|
| SEC-2 | 1 |
| SEC-5, NFR-7 | Platform 1 |
| XMD-1 | Model 4 |

## Open design points

- The connection between runner and server (design question D3).
- What a runner does when it cannot reach the server for a long time: wait, park itself, or stop.
- How user code is loaded safely, given that some model file formats can execute code when opened.

## Status

Not started.

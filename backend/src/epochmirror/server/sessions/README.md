# server / sessions

## Purpose

A session here is a user's live connection to a run. Sign-in sessions are a different thing and belong to [auth](../auth/README.md).

Connects users to live runs. It knows which runner holds which run, and relays commands one way and events the other.

## Responsibilities

- The directory of live runs: for each, its runner, status and cursor.
- Accepting connections from runners and confirming their identity.
- Relaying control commands from the API to the right runner, in order.
- Relaying events, summaries and watch values from runners to the live stream.
- Several users watching one run; one user controlling it at a time.
- Surviving a server restart: runners reconnect and the directory is rebuilt.
- Measuring the round trip of each step, for the responsiveness target.

## Not responsible for

- Starting or stopping runners. See [orchestrator](../orchestrator/README.md).
- Interpreting commands. The runner's [kernel](../../runner/kernel/README.md) does that.
- Storing events permanently. See [registry](../registry/README.md).

## Depends on

registry, auth, and the contract in [common](../../common/README.md)

## Requirements

| Id | Phase |
|---|---|
| CMP-7, NFR-6, NFR-7, SEC-5 | Platform 1 |

The relay itself is needed in phase 1, for the local runner.

## Open design points

- The connection between runner and server (design question D3).
- What happens to a command sent while a runner is reconnecting.
- How control of a run is handed from one user to another.

## Status

Not started.

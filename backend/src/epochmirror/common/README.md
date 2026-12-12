# common

## Purpose

The definitions that the server and the runner must agree on. This is the only module both of them use.

## Responsibilities

- The server-runner contract:
  - commands (start, step, pause, snapshot, rewind, branch, inspect, edit, predict and the rest),
  - events (started, paused, stepped, completed, failed, lost connection),
  - summaries and measures.
- Shared definitions: address, cursor, step unit, run status, detail profile, capability declaration.
- The description of a build as the runner receives it.
- Lineage record formats.
- Contract versioning, so a server can work with runners built from a slightly older or newer image.

## Not responsible for

- Any behaviour. This module defines shapes and meanings only.
- The public API seen by the frontend. See the server's [api](../server/api/README.md). The two are related but versioned separately.

## Depends on

Nothing.

## Requirements

None of its own. It underpins CMP-7 (the same controls on every compute target) and NFR-7 (reconnection).

## Open design points

- The connection and message format (design question D3).
- How far apart in version a server and a runner may be.

## Status

Not started.

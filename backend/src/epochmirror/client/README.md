# client

## Purpose

A Python client and a command-line tool over the backend API, for notebooks, scripts and automation.

## Responsibilities

- A Python client that offers the same verbs as the frontend: build, submit, step, pause, inspect, snapshot, rewind, branch, edit, predict, chat.
- Inline display of inspections in notebooks.
- A CLI for the same operations, with readable terminal output.
- Sign-in with an API token.

## Not responsible for

- Any logic. The client calls the published API and nothing else. It does not import the server or the runner.

## Depends on

The published API only.

## Requirements

| Id | Phase |
|---|---|
| INT-5 | Reach |

## Open design points

- Whether this is wanted earlier (assumption A10). A minimal CLI for starting the server and submitting a build may be needed in phase 1 regardless.
- Whether the client is distributed separately from the backend package.

## Status

Not started.

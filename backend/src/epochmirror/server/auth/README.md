# server / auth

## Purpose

Decides who may do what, and keeps secrets.

## Responsibilities

- Single-machine mode: local connections only, no sign-in.
- Shared mode: sign-in, and a role per project (viewer, editor, administrator).
- API tokens with limited scope for automation.
- Secrets: credentials for compute targets, data sources and delivery destinations. Stored encrypted, handed to the component that needs them, never returned by the API or written to logs.
- Issuing runner identities so a runner can prove itself to the server.
- Keys for the assistant's hosted model providers, held as secrets like any other.
- The assistant acting on a user's behalf: it carries that user's role and no more, and what it does is marked as done by the assistant for that user.
- Delegated sign-in through an organisation's identity provider.

## Not responsible for

- Recording what was done. See the audit log in [registry](../registry/README.md).
- Isolating runners. See [compute](../compute/README.md) and design question D8.

## Depends on

registry

## Requirements

| Id | Phase |
|---|---|
| SEC-1 | 1 |
| SEC-6 | Platform 1 |
| AST-20 | Assistant 2 |
| SEC-3, SEC-4 | Platform 3 |
| SEC-7 | Reach |

Runner identity (SEC-5) is shared with [sessions](../sessions/README.md) and the runner's [agent](../../runner/agent/README.md).

## Open design points

- Built-in accounts or an identity provider from the start (design question D11).
- Where secrets are stored, and whether an external secret manager is supported.
- Which actions each role may take, in particular who may step or edit someone else's run.

## Status

Not started.

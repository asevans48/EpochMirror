# server / repositories

## Purpose

Knows which source repositories a team has connected, finds the models each one defines, and keeps each user's choice of which repositories they follow.

## Responsibilities

- Connecting a source repository to a project: its address, and a credential that can read it, held by [auth](../auth/README.md). Testing the connection. One repository may be connected to several projects.
- Reading a repository: fetching the chosen branch and reading its manifest file, which lists each model with its spec or entry point, its data and its pipelines.
- Recording, for each model found, the repository, path, branch and commit it was read at, and passing it to the [registry](../registry/README.md).
- Reading again when the source service reports a change, on a schedule, and on request. When a read fails, keeping the last good reading and reporting an error.
- Telling [pipelines](../pipelines/README.md) about source changes, so that a pipeline triggered by a source change starts.
- Each user's choices: which connected repositories appear on their home screen, in what order, at which branch, and which models are pinned.
- Showing a repository's models only to members of a project it is connected to.
- Later: a hub of pretrained models as a repository; writing a model spec back as a proposed change.

## Not responsible for

- Holding the repository's credential. See [auth](../auth/README.md).
- Running anything from a repository. User code is fetched and run by runners, never here (SEC-2). This component reads the manifest and nothing it would have to execute.
- Building. See [pipelines](../pipelines/README.md).
- The lists of errors and of what is building. See [monitoring](../monitoring/README.md).
- Being a source control service.

## Depends on

auth, registry

## Requirements

| Id | Phase |
|---|---|
| REP-7 | 2 |
| REP-1 to REP-6 | Platform 2 |
| REP-8, REP-9 | Reach |

Described in [The home screen and repositories](../../../../../docs/design/home.md).

## Open design points

- The manifest's name and contents, and whether a scan is offered where there is none (design question D35).
- Which source services come first, and how change notices reach a private server (design question D36).
- How much of a repository is fetched to read a manifest, for very large repositories.
- Whether access needs to be finer than "members of its projects" when one repository holds many teams' models.

## Status

Not started.

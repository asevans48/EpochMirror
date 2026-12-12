# epochmirror package

The backend's Python package. One directory per component, each with a README. No source code yet.

## Top level

| Module | Owns |
|---|---|
| [server](server/README.md) | The coordinating process: API, records, job placement, pipelines |
| [runner](runner/README.md) | The executing process: stepping, inspection, snapshots, structural edits, training |
| [common](common/README.md) | The contract between server and runner, and shared definitions |
| [plugins](plugins/README.md) | Third-party extension registration |
| [client](client/README.md) | Python client and CLI over the API |

## Dependency rules

- `server` and `runner` never import each other. They share only `common`.
- `server` never imports a machine learning framework and never loads user code.
- `client` depends only on the published API.
- Inside `runner`, core modules depend on foundation modules, never the reverse. See the [runner README](runner/README.md).

## Package-wide requirements

- NFR-2: nothing leaves infrastructure the user has configured.
- NFR-10: every public operation is documented and tested.
- NFR-11: errors name the address, the cursor position and the reason.

# frontend / tests

## Purpose

Automated tests for the frontend.

## Planned structure

| Directory | Contents |
|---|---|
| `unit/` | Tests of components and state in isolation |
| `features/` | Tests of each feature against a stand-in backend |
| `end_to_end/` | The browser driving a real backend in single-machine mode |
| `visual/` | Checks that screens have not changed appearance by accident |

## Test types the scope calls for

- **Phase exit scenarios**: each exit criterion in [05 — Roadmap](../../docs/scope/05-roadmap.md) is performed in the browser.
- **Large models**: the graph, inspector and timeline stay responsive with hundreds of layers and long runs.
- **Live stream**: the screen recovers correctly when the stream drops and reconnects.
- **Roles**: a viewer cannot step or edit a run.
- **Assistant**: the question box is on every screen and reachable by keyboard; the conversation survives moving between screens; a proposed action cannot run without approval; an external reply carries its mark; the panel never covers a control the user needs to approve an action elsewhere.
- **Accessibility**: keyboard reach and contrast in both themes.

Backend tests are in [backend/tests](../../backend/tests/README.md).

## Status

Not started. Test tooling is chosen in phase 0.

# frontend / app

## Purpose

The application shell: what surrounds every screen.

## Responsibilities

- Navigation between features, and the project switcher.
- Page layout and routing. Every run, snapshot, model version and pipeline run has its own link that can be shared.
- Sign-in on a shared server; none in single-machine mode.
- Showing or hiding actions according to the user's role.
- The question box at the top right of the top bar, on every screen, with its keyboard shortcut. It opens the [assistant](../features/assistant/README.md) panel, which the shell docks to the right edge or pins beside the content.
- Global notices: a failure rule tripped, a gate waiting for approval, a run parked or lost.
- Light and dark themes.

## Not responsible for

- Anything specific to one area of the product. See [features](../features/README.md).

## Requirements

INT-2 (phase 1). AST-1 (Assistant 1). Sign-in and roles follow SEC-3 (Platform 3).

## Status

Not started.

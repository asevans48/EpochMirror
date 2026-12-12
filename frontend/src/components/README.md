# frontend / components

## Purpose

Visual building blocks shared by more than one feature, and the design system they follow.

## Planned components

| Component | Used for |
|---|---|
| Step controls | Resume, pause, step, stop, and the step unit selector |
| Cursor readout | The run's position in every unit that applies |
| Status pill | Running, paused, parked, queued, lost, completed, failed |
| Tensor summary | Shape, statistics, NaN and infinity counts |
| Histogram and heatmap | Distributions and two-dimensional views of tensors |
| Line chart | Loss and other measures over steps, with branches |
| Address label | An address, shown consistently and copyable |
| Graph node | One node of a model graph or chain |
| Diff bar | The size of a change or a difference at an address |
| Ask about this | A small control on charts, statuses, errors, layers and rules that opens the assistant with that thing attached (AST-7) |
| Action card | A proposed action with its values and cost, and approve, edit and decline |
| Source list | What an answer was based on, as links |
| Tables, forms, dialogs | Standard controls |

## Design system

- Colour meanings are fixed across the product: one colour for the current position, one for breakpoints and warnings, one for branches and trials.
- Numbers, shapes and addresses use a monospace face.
- Dense layouts suited to a tool people keep open all day.
- Both themes meet contrast requirements, and every control is reachable by keyboard.

The starting proposal is in the [Stitch prompts](../../../docs/design/stitch-prompts.md) and has not been through a design review.

## Status

Not started.

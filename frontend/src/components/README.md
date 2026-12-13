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
| Cost estimate | The estimate shown before something that costs is started: a range, the rate, and what it was worked out from (BIL-5) |
| Running spend | Spend so far and projected total for something running, labelled as estimated (BIL-6) |
| Stacked bar chart | Bars stacked by category over time, with a legend, hover amounts, an incomplete-period mark and a table view |
| Ask about this | A small control on charts, statuses, errors, layers and rules that opens the assistant with that thing attached (AST-7) |
| Action card | A proposed action with its values and cost, and approve, edit and decline |
| Source list | What an answer was based on, as links |
| Case list and case card | A list of cases with what the model produced, what was expected and how wrong; one case opened in full. Used by the error browser, prompt evaluations and safety checks. |
| Segment table | Groups or segments with size, a measure, its noise, and the gap to a reference. Used by the error browser and by results by group. |
| Before and after | Two versions of one thing on the same measures, with each difference stated as within or beyond noise. Used by compression, prompt comparison and safety checks. |
| Intervention mark | Shows that an output was made while the model was being changed from outside: steered, patched, or with a value overwritten. Names the intervention. Used by the inspector and the playground. |
| Filled-by mark | Shows whether a field was filled by the product or by a named person. Used on model cards and reports. |
| Tables, forms, dialogs | Standard controls |

## Design system

- Colour meanings are fixed across the product: one colour for the current position, one for breakpoints and warnings, one for branches and trials.
- Numbers, shapes and addresses use a monospace face.
- Dense layouts suited to a tool people keep open all day.
- Both themes meet contrast requirements, and every control is reachable by keyboard.

The starting proposal is in the [Stitch prompts](../../../docs/design/stitch-prompts.md) and has not been through a design review.

## Status

Not started.

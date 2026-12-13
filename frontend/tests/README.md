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
- **Sign-in in place** (SGN-14): with an unapplied surgery plan on screen, the session is ended; after signing in again the plan, selection and screen are unchanged; after a different user signs in, none of it is shown.
- **Sign-in screens**: reachable and usable by keyboard and screen reader; a failed sign-in gives the same message whatever the cause; nothing of the product loads before sign-in.
- **Tuning view**: training and validation error share one scale; the axis reads simpler to more flexible for a model whose parameter runs the other way; test error cannot be shown; every point opens its run.
- **Split creator**: the preview adds up to the dataset's rows; a failed check is visible on the split and on results that use it.
- **Network views**: feature maps and state grids stay responsive at their stated limits and say when they are sampled.
- **Gym**: a grid of values shows the number in every cell as well as the colour; return across seeds is one line with a band, and the table view holds the same figures; an episode that was cut short is never shown as ended; a run says how far it can be rewound before it starts.
- **Studies that stop early**: a stopped trial is never shown as failed; trials at different points are never ranked together; the compute saved adds up from the table.
- **Automatic comparison**: nothing starts before the plan is approved; test error cannot be shown; tied results are marked as tied; every row opens a run.
- **Finder, schedule and clipping**: the rate axis is logarithmic and says so; the planned and actual rates share one chart and one scale; gradient size and loss are never on one chart with two scales.
- **Error browser**: the summary line stays in view while cases are read; a click on any chart part opens exactly the cases it counted; test set cases cannot be opened without asking by name; a corrected label never changes an existing dataset version.
- **Prompts**: the counts of better, worse and unchanged add up to the cases; a judge's grades carry their mark until agreement is measured; a run on an external connection cannot start without the statement of what will be sent; the held-out figure is asked for by name.
- **Compression**: every speed figure shows its compute target; a fall within noise reads as within noise; quality against size and quality against speed are two charts.
- **Search insight**: importance bars and their remainder add up to the whole; a chosen trial shows its prediction beside its result; unbeaten models are marked by shape and word, not colour alone; quality and the second measure are the two axes of one scatter, never two scales on one axis.
- **Imbalance and calibration**: the remedy screen says validation and test sets are untouched; the cost curve has one scale, in money; the calibration chart shows before and after against the diagonal; the threshold cannot be saved without its costs.
- **Augmentation preview**: every variation shows a real example and its copy; a variation that is off is shown as off, not hidden.
- **Profiler**: the parts of an iteration add up to its total; the compute target and the profile's own overhead are on screen; time and memory are separate charts.
- **Interpretability**: a probe is never drawn without its control; every steered output carries its mark; the patching grid states its cost before it runs; each view shows its one-line caution.
- **Governance**: no screen says "safe" or "fair"; a small group is marked and not hidden; every figure in a report is a link; a card shows who filled each field; a frozen card cannot be edited.
- **Home**: lists update without a reload; empty sections keep their place; a viewer sees no actions that change things.
- **Billing dashboard**: changing the aggregate keeps the range and filters; the table always shows the same totals as the chart; a segment keeps its colour when a filter removes others; the incomplete period is marked; every figure carries "estimated".
- **Assistant**: the question box is on every screen and reachable by keyboard; the conversation survives moving between screens; a proposed action cannot run without approval; an external reply carries its mark; the panel never covers a control the user needs to approve an action elsewhere.
- **Accessibility**: keyboard reach and contrast in both themes.

Backend tests are in [backend/tests](../../backend/tests/README.md).

## Status

Not started. Test tooling is chosen in phase 0.

# frontend / features / governance

## Purpose

Model cards, experiment reports, results by group and safety checks. Reports have their own entry in the navigation rail, "Reports". A card, the results by group and the safety checks are tabs on a model version.

## Shows

- A model card: each section with a mark for who filled it, the product or a named person; the fields still needed; the state, draft, complete or frozen; later facts in a dated section
- The card template for the project, and which fields are required
- The list of reports, and a report: question, set-up, what was tried, results with noise and ties marked, charts with their table views, what was not tried, conclusion, appendix. Every figure is a link. A note beside any figure whose run has since changed.
- Results by group: the group columns the project has named; for each group its size and the measures with noise; gaps and ratios to the best-served group; small groups marked; two columns crossed
- Limits on differences, their state, and the statement that the common definitions of fairness cannot all be met at once
- Safety checks: each suite with its size and source, the share passed with noise, the same for the parent version, the change stated as within or beyond noise, and the failing cases
- For a predictive model: how often predictions change under small changes to the input

## User actions

- Fill in a card's person-owned fields; ask the assistant for a draft; save
- Export a card or a report
- Start a report from selected runs, a study or a comparison; write the question and the conclusion
- Name group columns; mark one as for evaluation only; set a limit on a difference
- Run safety checks; add a suite or a case; open a failing case
- Make any of these a pipeline gate

## Wording

Nothing in this feature says a model is safe or fair. A result reads "passed 188 of 200 cases in this suite" or "within the project's limit".

## How it fits with other features

The breakdown by group uses the same segment components as the error browser in [evaluation](../evaluation/README.md), from the shared [components](../../components/README.md). Failing safety cases use the case components shared with [prompts](../prompts/README.md). Gates are set in [pipelines](../pipelines/README.md). The model version's tabs are arranged by [registry](../registry/README.md); the shell in [app](../../app/README.md) holds the list of tabs so that neither feature imports the other.

## Requirements

GOV-1 to GOV-16

## Phase

Refine 4; GOV-15 and GOV-16 in Reach

Described in [Governance](../../../../docs/design/governance.md).

## Status

Not started.

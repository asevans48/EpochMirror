# server / governance

## Purpose

Presents what the product knows about a model so that people can decide whether to use it: model cards, experiment reports, results by group, and safety checks.

It measures and records. It does not certify.

## Responsibilities

- Model cards. Drafting a card when a version is registered, from the [registry](../registry/README.md): what the model is, lineage, training data and split with their warnings, results with noise and the trivial baseline, results by group, safety checks, limits and health, approvals.
- Marking each field as filled by the product or by a person, and by whom. Marking a card incomplete when a required field is empty.
- Versioning a card with its model version; freezing it on promotion; adding later facts in a dated section.
- Card templates and required fields per project. Export as a document and as a structured file.
- Experiment reports. Assembling a report from chosen runs, a study, an automatic comparison or a comparison of prompts. Holding each figure as a reference to a recorded value, with a link. Fixing a report at a moment, and saying beside a figure when the run behind it has since changed or gone. Sharing, comments, export.
- Group definitions: which columns define groups, which are for evaluation only, and who may see results by group.
- Limits on differences between groups, passed to [monitoring](../monitoring/README.md) as health rules. Stating, wherever limits are set, that the common definitions of fairness cannot all be met at once.
- Safety suites: built-in and project suites, each with its size and source. Running a suite as a prompt evaluation through [prompts](../prompts/README.md). Results per suite with noise and failing cases.
- Comparing a version's safety checks with its parent's, with each change stated as within or beyond noise.
- Warning when a training dataset overlaps a safety suite.
- Wording: a result states the cases passed in a named suite. Nothing here says a model is safe or fair.
- Later: remedies for group differences; named sign-offs; a register of versions in use.

## Not responsible for

- Computing measures by group, or checking a predictive model under small changes. See the runner's [evaluation](../../runner/evaluation/README.md).
- Running a model on a suite's cases. See [prompts](../prompts/README.md).
- The gates themselves. See [pipelines](../pipelines/README.md).
- Drafting prose. The [assistant](../assistant/README.md) can draft a person's fields on request; a person saves them.
- Filtering live traffic. Out of scope.

## Depends on

registry, prompts, monitoring, auth (roles)

## Requirements

| Id | Phase |
|---|---|
| GOV-1 to GOV-6, GOV-9 to GOV-13 | Refine 4 |
| GOV-15, GOV-16 | Reach |

GOV-4 is shared with pipelines, and GOV-9 with monitoring. Described in [Governance](../../../../../docs/design/governance.md).

## Open design points

- The default card template and its required fields (design question D53).
- Which safety suites are built in and where they come from (design question D54).
- How a frozen card and a version's later facts are shown together.
- Whether a report can cite runs from more than one project.

## Status

Not started.

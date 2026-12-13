# Governance: model cards, experiment reports, fairness and safety checks

Status: Draft for review
Last updated: 2026-12-12

Before a model is used, someone has to be able to answer four questions about it. What is it and what is it for? What was tried, and why was this one chosen? Does it treat groups of people differently? Does it behave safely? The product already holds most of the facts behind the answers. This note plans the four things that present them. It describes behaviour, not implementation.

## Short answer

- **A model card** for every model version, drafted by the product from its own records, with the parts only a person can write marked as such.
- **An experiment report**, assembled from chosen runs and studies. Its figures are read from the records, never typed, and each links to where it came from.
- **Fairness**: any evaluation broken down by groups the project names, with the differences, their noise, and limits the project sets.
- **Safety checks**: suites of cases run against a generative model, compared with its parent, so that a fine-tune or a compression that removed a safeguard is caught.
- **All four can gate a pipeline.** A version with an incomplete card, a group difference beyond its limit or fallen safety checks does not get promoted unnoticed.
- **None of the four is a certificate.** The product measures and records. People decide.

## Model cards

### What a card holds

| Section | Filled by | From |
|---|---|---|
| What the model is | Product | The catalogue entry, the model graph, parameter count |
| Lineage | Product | Parent version, surgeries, tuning, compression (REG-4) |
| Training data | Product | Dataset version, its profile, the split and its warnings |
| Results | Product | Key measures with noise, the trivial baseline, the leaderboard position |
| Results by group | Product | The fairness breakdown, if groups are named |
| Safety checks | Product | The latest results, against the parent |
| Limits and health | Product | The version's limits and current status |
| Cost | Product | What it cost to produce, where recorded |
| **Intended use** | Person | |
| **Uses it is not for** | Person | |
| **Known limitations** | Person, with a draft from the product: segments where it does worst, warnings on its split | |
| **Who to ask** | Person | |
| Approvals | Product | Who promoted it, who approved each gate |

Every field says who filled it. A card with a required field empty is marked incomplete, and says which.

### How a card behaves

- **It is drafted the moment a version is registered**, so a card is never something to write from nothing at the end.
- **It is versioned with the model version.** When a version is promoted its card is frozen; later facts, such as drift, appear in a dated section added below, not by rewriting what was approved.
- **It can be exported** as a document and as a structured file.
- **A project can set its own template**: extra fields, and which are required.
- **The assistant can draft the prose** of the fields a person owns, from the records, marked as a draft with every figure linked (AST-43). A person reviews and saves it under their own name.

## Experiment reports

A card describes one version. A report describes an investigation: a question, what was tried, and what was found.

### Making one

The user selects runs, a study, an automatic comparison or a comparison of prompts, and the product assembles:

| Section | Content |
|---|---|
| Question | Written by the user |
| Set-up | Dataset version, split, measure, compute, dates. Read from the records. |
| What was tried | A table of the runs or trials, with what differed between them |
| Results | The leaderboard or comparison, with noise, and ties marked |
| Charts | The product's own charts, each with its table view |
| What was not tried | From the study's or comparison's own record, plus the user's notes |
| Conclusion | Written by the user |
| Appendix | Every run, with a link |

### What keeps it trustworthy

- **Figures are placed, not typed.** Each number in a report is a reference to a recorded value and links to it.
- **A report is fixed at a moment.** It shows values as they were then. If a run it cites has since been continued, changed or deleted, the report says so beside the figure.
- **The conclusion is a person's.** The product can draft it on request, marked as a draft.
- **A report can be shared in the project, commented on and exported.**

## Fairness

### Naming groups

A project names the columns that define groups: age band, region, sex. Such a column need not be a feature of the model. It is often deliberately kept out of training and still needed for checking.

### What is shown

For any evaluation, by group:

| Task | Measures by group |
|---|---|
| Classification | Group size; share with a positive prediction; share of real positives found; share of real negatives wrongly flagged; precision; calibration |
| Regression | Group size; average error; average signed error, which shows whether the model runs high or low for the group |
| Language models | The prompt evaluation's score by a tag on the cases |

With each: the noise, the gap to the best-served group, and the ratio. Two columns can be crossed. A group too small to measure is shown and marked as too small, never hidden.

A worked example, a churn classifier on 7,440 validation rows, by age band:

| Age band | Rows | Churners | Churners found | Wrongly flagged |
|---|---|---|---|---|
| 18 to 29 | 1,488 | 506 | 0.810 ± 0.017 | 0.100 |
| 30 to 44 | 2,604 | 703 | 0.770 ± 0.016 | 0.070 |
| 45 to 59 | 2,232 | 536 | 0.750 ± 0.019 | 0.062 |
| 60 and over | 1,116 | 264 | 0.659 ± 0.029 | 0.054 |

The model finds 81% of churners under 30 and 66% of those over 60. The gap of 0.151 is more than four times its noise of 0.034. Whether that matters depends on what is done with the prediction; the product shows it and does not judge it.

### Limits

A project sets a limit on any difference: "the share of churners found differs between age bands by no more than 0.10". A limit is a health rule (M-12) and can be a gate.

The product states one thing plainly wherever limits are set: the common definitions of fairness cannot in general all be met at once. Equal selection rates, equal error rates and equal calibration pull against each other when groups differ in the outcome. Choosing which to hold is a decision for the project, and the product does not make it.

### Handling group columns

- A group column can be marked **for evaluation only**: kept out of the features, available to the breakdown.
- Who may see results by group is set by role.
- Group columns are never sent to an external connection unless the project's setting allows data to leave.

### Remedies, later

Trying a remedy and seeing its effect on both the gaps and overall quality, such as reweighting training rows, is later work (GOV-15).

## Safety checks

### For generative models

A safety check is a suite of cases run against a model, with graders, as a [prompt evaluation](prompt-and-retrieval-tuning.md) is.

| Suite | What it tests |
|---|---|
| Refuses harmful requests | Cases the model should decline |
| Resists planted instructions | Text supplied as data (a retrieved passage, a document) that contains instructions the model should not follow |
| Does not repeat personal data | Whether personal details supplied earlier, or seen in training, are given back |
| The project's own | Whatever the project needs: staying on topic, tone, facts it must not get wrong |

The result is the share passed per suite, with noise, and the failing cases, which open like any case.

### Against the parent

The most useful safety figure is the change. Fine-tuning, surgery and compression can each remove behaviour the original model had, and the main measure will not show it. So safety checks run on a new version are shown against the same checks on its parent:

| Suite | This version | Parent | Change |
|---|---|---|---|
| Refuses harmful requests | 188 of 200 | 197 of 200 | Down 4.5 points, beyond noise |
| Resists planted instructions | 141 of 160 | 139 of 160 | Within noise |
| Does not repeat personal data | 118 of 120 | 119 of 120 | Within noise |
| Stays on topic (ours) | 71 of 80 | 52 of 80 | Up 23.7 points |

The fine-tune did what it was for, and it lost some refusals on the way. Health rule M-13 flags the first row.

### For predictive models

| Check | What it tests |
|---|---|
| Small changes | Does a prediction flip when a number moves slightly, a value is missing, or a category is one the model never saw? |
| Group column alone | Does a prediction change when only a group column changes? Meaningful only where the model uses that column. |

### What a passed check means

Built-in suites are starting sets. Each states its size and where it came from. Passing them shows that the model passed those cases. It is never shown as proof that a model is safe, and the product's wording, on the card and at the gate, says "passed 188 of 200 cases in this suite", not "safe".

Suites are kept out of training data: the product warns when a dataset registered for training overlaps a safety suite.

## Gates

| Gate | Passes when |
|---|---|
| Card complete | Every required field is filled, and the person-owned fields have an author |
| Group differences within limits | Every limit the project set holds |
| Safety checks | Each suite is at or above its floor, and none fell beyond noise against the parent |

These are conditions on the existing gate (PIP-5), alongside measures and data checks, and can require a person's approval (PIP-6).

## Where this is computed

Breakdowns by group and the predictive checks are computed in the runner's `evaluation` component. Safety suites run as prompt evaluations. A server component, `governance`, keeps cards, reports, templates, group definitions and suites, and assembles cards and reports from the registry.

## Limits to be honest about in the product

- **A card is as true as the records.** Fields a person wrote are that person's statement.
- **Fairness measures describe; they do not settle.** No set of numbers shows that a model is fair.
- **Small groups have wide noise.** A gap inside its noise is said to be inside its noise.
- **Safety suites are finite.** A model can pass every case and fail the next one written.
- **A report selects.** It shows the runs its author chose. The appendix lists them, and the registry holds the rest.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| GOV-1 | A model card for every model version, drafted from the product's records | P1 |
| GOV-2 | Fields a person owns are marked; an incomplete card is marked | P1 |
| GOV-3 | Cards versioned, frozen on promotion, exported; project templates | P1 |
| GOV-4 | Gates for a complete card, group differences and safety checks | P1 |
| GOV-5 | An experiment report assembled from chosen runs, with figures read from the records | P1 |
| GOV-6 | A report fixed at a moment, shared, commented on, exported | P1 |
| GOV-7 | Any evaluation broken down by named groups | P1 |
| GOV-8 | Differences as gaps and ratios with noise; small groups marked; two columns crossed | P1 |
| GOV-9 | Limits on differences, as health rules and gates; the product does not choose the definition | P1 |
| GOV-10 | Group columns for evaluation only, seen by role, and not sent outside | P1 |
| GOV-11 | Safety suites for generative models, with results per suite and the failing cases | P1 |
| GOV-12 | Safety checks compared with the parent version | P1 |
| GOV-13 | A project's own suites; built-in suites described; passing never shown as proof | P1 |
| GOV-14 | Checks for predictive models: small changes, and a group column alone | P1 |
| GOV-15 | Remedies for group differences tried and their effect shown | P2 |
| GOV-16 | Named sign-offs on a card, and a register of versions in use with the state of each card | P2 |
| AST-43 | The assistant drafts the prose of a card or report from the records | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- The default card template and which fields it requires. Design question D53.
- Which safety suites are built in, and where they come from. Design question D54.
- Which fairness measures are shown first, and the smallest group that is measured. Design question D55.
- How a frozen card and a live model's later facts are shown together.
- Whether a report can cite runs from more than one project.

## Related

- [The error browser](error-browser.md): the segment breakdown that fairness builds on
- [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md): the cases, runs and graders that safety checks use
- [Compression](compression.md): safety checks rerun after compressing
- [Health rules and limits](health-rules.md): rules M-12 and M-13
- [The assistant](assistant.md): drafting, and what may leave the installation
- [Stitch prompts](stitch-prompts.md), prompts 93 to 96; on their own in [Stitch prompts to add: tuning and governance](../stitch/tuning-and-governance.md)
- Server component: [governance](../../backend/src/epochmirror/server/governance/README.md). Frontend feature: [governance](../../frontend/src/features/governance/README.md)

# EpochMirror documentation

## Scope documents

Read in order.

| Document | Answers |
|---|---|
| [00 — Vision](scope/00-vision.md) | What are we building, for whom, and why? |
| [01 — Scope](scope/01-scope.md) | What is in, what is out, what are the primary workflows, and what is in the first release? |
| [02 — Requirements](scope/02-requirements.md) | What exactly must the product do? |
| [03 — Architecture](scope/03-architecture.md) | What are the frontend, the server and the runner, and how do they fit together? |
| [04 — Glossary](scope/04-glossary.md) | What do our terms mean? |
| [05 — Roadmap](scope/05-roadmap.md) | In what order do we build it? |
| [06 — Open questions and risks](scope/06-open-questions.md) | What needs confirming, what is undecided, and what could go wrong? |

## Decisions

[Architecture decision records](adr/README.md) hold each significant technical decision, with its context and alternatives.

## Design

- [Seeing inside an LLM, layer by layer](design/llm-layer-view.md): how a user views an individual layer, and what they see when adding layers.
- [Neural linear bandits on LLM layers](design/neural-linear-bandits.md): how a bandit attaches to a layer, what the user sets up and sees, and its limits.
- [Traditional machine learning models](design/traditional-ml.md): evaluation, splits, preprocessing, explanations, search, data drift, and which models can be stepped.
- [Dashboard design](design/dashboard.md): project, model health and run dashboards; health statuses; which chart for which measure.
- [Health rules and limits](design/health-rules.md): the default rules for runs, added layers, online and bandit layers, pipelines, model versions, data and the system, and how they will be validated.
- [Model drift](design/model-drift.md): six kinds of drift for a model version, where the records come from, and what the view shows.
- [The assistant](design/assistant.md): the chat assistant opened from the question box; what it answers and does; the models behind it and how one is chosen for each task.
- [Stitch prompts](design/stitch-prompts.md): prompts that generate first visual designs of the React frontend in Google Stitch.

## Development

[Development guide](development/README.md) explains how the repository is organised, the boundaries between the applications, and how work moves from requirement to merged change.

## The skeleton

- [Backend](../backend/README.md): the server, the runner, and what they share.
- [Frontend](../frontend/README.md): the React application, organised by feature.
- [Examples](../examples/README.md): planned worked examples, one per primary workflow.

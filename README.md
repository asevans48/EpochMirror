# EpochMirror

A model operating system. It treats every model run as a process you control: start it, pause it, step through it at the level of detail that suits the model, look inside, rewind, branch, change its structure, and continue. The same controls work for a linear regression, a boosted tree model, a neural network and a large language model, whether the run is on your laptop, in a container, on a virtual machine or in the cloud.

EpochMirror is two applications:

- **[Backend](backend/README.md)**: a self-hosted server that builds models, runs them on the chosen compute, runs model CI/CD, and keeps the metadata.
- **[Frontend](frontend/README.md)**: a React web application where users see and control everything.

## Status

Scoping. The repository holds scope documents and a development skeleton. There is no code yet.

## Start here

| Read | To learn |
|---|---|
| [Vision](docs/scope/00-vision.md) | What we are building and why |
| [Scope](docs/scope/01-scope.md) | What is in, what is out, the primary workflows, the first release |
| [Requirements](docs/scope/02-requirements.md) | What the product must do |
| [Architecture](docs/scope/03-architecture.md) | Frontend, server and runner, and how they fit |
| [Glossary](docs/scope/04-glossary.md) | What our terms mean |
| [Roadmap](docs/scope/05-roadmap.md) | The build order |
| [Open questions and risks](docs/scope/06-open-questions.md) | What needs confirming and deciding |

## Repository layout

```
EpochMirror/
├── backend/
│   ├── src/epochmirror/
│   │   ├── server/           The coordinating process
│   │   │   ├── api/              Public API and live stream
│   │   │   ├── auth/             Sign-in, sessions, roles, tokens, secrets
│   │   │   ├── registry/         Metadata, provenance, audit log
│   │   │   ├── artifacts/        Artifact store
│   │   │   ├── orchestrator/     Job lifecycle, parking, recovery
│   │   │   ├── compute/          Local, container, virtual machine, cloud
│   │   │   ├── pipelines/        Builds and model CI/CD
│   │   │   ├── sessions/         Relay between frontend and runners
│   │   │   ├── inference/        Routing predictions and chat
│   │   │   ├── tuner/            Failure rules and studies
│   │   │   ├── assistant/        Chat assistant and its language models
│   │   │   ├── prompts/          Prompt versions, cases, graders, prompt runs
│   │   │   ├── governance/       Model cards, reports, groups, safety suites
│   │   │   ├── billing/          Metering, prices, spend, budgets
│   │   │   ├── repositories/     Connected source repositories and their models
│   │   │   └── monitoring/       Health rules, drift, alerts, dashboard summaries
│   │   ├── runner/           The process next to the model
│   │   │   ├── agent/            Connection to the server
│   │   │   ├── kernel/           Stepping, cursor, breakpoints
│   │   │   ├── probes/           Inspection
│   │   │   ├── timeline/         Snapshots, rewind, branches
│   │   │   ├── surgery/          Structural edits, head replacement
│   │   │   ├── training/         Training, pretraining, fine-tuning
│   │   │   ├── bridge/           Comparing and grafting between models
│   │   │   ├── chains/           Chains of models
│   │   │   ├── online/           Online learning layers
│   │   │   ├── compression/      Quantisation, pruning, distillation
│   │   │   ├── retrieval/        Chunks, embeddings, index, search
│   │   │   ├── interpretability/ Probes for concepts, steering, patching
│   │   │   ├── environments/     Gym environments and Markov chains
│   │   │   ├── rl/               Agents: methods, replay buffers, evaluation
│   │   │   ├── serving/          Predictions and chat
│   │   │   ├── evaluation/       Measures, charts data, explanations
│   │   │   ├── graph/            Model graph and addressing
│   │   │   ├── frameworks/       Framework adapters
│   │   │   ├── builders/         Templates, specs, LLMs from scratch
│   │   │   ├── storage/          Snapshot cache and transfer
│   │   │   └── data/             Splits, profiles, drift, preprocessing
│   │   ├── common/           The server-runner contract
│   │   ├── plugins/          Extension registration
│   │   └── client/           Python client and CLI
│   ├── deploy/               Images and deployment descriptions
│   ├── tests/
│   └── benchmarks/
├── frontend/
│   ├── src/
│   │   ├── app/              Shell, navigation, sign-in
│   │   ├── api/              Backend requests and live stream
│   │   ├── state/            Client-side state
│   │   ├── components/       Shared components and design system
│   │   └── features/         workspace, graph, inspector, timeline,
│   │                         playground, runs, registry, compute,
│   │                         pipelines, settings, surgery, compare,
│   │                         chains, online, tuning, dashboard,
│   │                         evaluation, data, assistant, billing,
│   │                         home, account, gym, prompts,
│   │                         compression, governance
│   └── tests/
├── docs/
│   ├── scope/                Scope documents
│   ├── adr/                  Architecture decision records
│   ├── design/               Design notes and Stitch prompts
│   └── development/          Development guide
└── examples/
```

Each directory has a README that states what it will own, which requirements it delivers, and what is still undecided.

## Next steps

1. Review the scope documents.
2. Confirm the assumptions in [Open questions and risks](docs/scope/06-open-questions.md).
3. Write the pending [architecture decision records](docs/adr/README.md).

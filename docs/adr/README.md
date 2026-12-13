# Architecture decision records

An architecture decision record (ADR) captures one significant technical decision: the context, the options considered, the choice and its consequences.

## When to write one

Write an ADR when a decision:

- is hard to reverse,
- affects more than one component, or
- answers a design question from [06 — Open questions and risks](../scope/06-open-questions.md).

## How

1. Copy [0000-template.md](0000-template.md) to a new file named with the next number and a short title, for example `0001-stepping-mechanism.md`.
2. Fill it in with status "Proposed".
3. Open it for review. Once agreed, change the status to "Accepted".
4. Never edit an accepted ADR to reverse it. Write a new one that supersedes it.

## Pending decisions

None of these is decided yet.

**Needed before phase 1**

| Planned ADR | Decides | Design question |
|---|---|---|
| Backend language and primary framework | Python and PyTorch, or otherwise | — |
| Stepping mechanism | How the kernel pauses inside a forward pass | D1 |
| Addressing scheme | How addresses are formed, and how surgery and chains affect them | D2 |
| Server-runner contract | Connection direction, message format, versioning | D3 |
| Run state and determinism | What a snapshot must contain; what replay promises on each device | D4 |
| Snapshot storage | Format, deduplication, transfer to the artifact store | D7 |
| Framework adapter contract | The capabilities an adapter provides and how it declares partial support | — |
| Metadata database and artifact store | What is used in single-machine mode and on a shared server | — |
| API style | Protocols for requests and the live stream | — |
| Frontend stack | Language, state handling, libraries for large graphs and timelines | D15 |
| Linear model implementation | Native or through scikit-learn | D12 |
| Licence | Licence and contribution terms | D16 |

**Needed before the platform track**

| Planned ADR | Decides | Design question |
|---|---|---|
| Compute provider contract | What every provider does, and how resources are cleaned up | — |
| First cloud provider and cluster system | Which come first | D5 |
| Runner isolation | Process, container, or sandboxed container | D8 |
| Environment images | Build them, accept them, or both | D10 |
| Pipeline definition and triggers | File format; how source changes arrive | D9 |
| Sign-in and sessions | How Google sign-in and built-in accounts are implemented; where sessions are kept and how they are checked on each request; session defaults; what Google's second step can be taken to mean; how email is sent | D11 (decided), D37, D38, D39 |
| Repositories | The manifest; which source services first; how change notices arrive | D35, D36 |
| Reuse of existing tools | Whether to integrate with an existing model registry or pipeline tool | — |
| Secret store | The kinds of secret and their fields; which stores are supported in each mode, and how a secret moves between them | D30 (kinds decided) |
| Metering and prices | What is metered and how often; how each provider's price API is read and how often; how fixed costs are spread over time and over jobs | D29 and D32 (decided) |
| Billed amounts | How each provider's billed amounts are read and matched to runs; the billing credential | D31 (decided), D33, D34 |
| Health rules | Confirms or revises the defaults proposed in the health rules note, after validation; where alerts are sent | D19 |
| Noise and per-model limits | How the noise in a measure is estimated | D20 |
| Prediction records | What is kept, for how long, and how outcomes are matched | D21 |

**Needed before the assistant track**

| Planned ADR | Decides | Design question |
|---|---|---|
| Assistant model interface | What a connection must declare; how Claude and OpenAI are each reached (their own interface or a compatible one) | D25 (providers decided) |
| Assistant agents | How the router and the specialists are defined, what each is told and offered, and how a hand-over works | D22 (decided), D27 |
| Assistant tools | How tools are built from the published API, and how many one agent may be offered | D23 |
| Documentation index | How passages are cut, the index by words and by meaning, the embedding model, the score a passage must reach | D24 (decided), D28 |

**Needed before the model track**

| Planned ADR | Decides | Design question |
|---|---|---|
| LLM scale target | The model size the first LLM milestone must support | D6 |
| Second framework adapter | Which classic machine learning libraries, and which algorithms can be stepped | — |
| Evaluation and explanations | Which libraries compute measures and per-prediction explanations | D18 |
| Splits and the test set | How a split's rows are recorded; how the test set is kept out of studies; when repeated use is flagged | D46 |
| The model catalogue | Where entries are kept so that one source serves the choosing screen, the tuning view and the assistant; whether teams add their own | D48 |
| Network views | The methods for what mattered in an image; the projection for a layer in two dimensions; how blocks are recognised in an imported model | D47 |
| Stopping early and the automatic comparison | The default stopping rule and the spacing of its points; how the automatic comparison divides its budget | D49, D56 |
| Label review | How rows with likely wrong labels are found; how corrections become a dataset version | D57 |
| Diffusion models | The formulations and samplers supported first; how a denoising step is a boundary | D58 |
| Online learning layer design | The contract for kinds; where the layer's run lives; feedback path | D13 |
| Bandit layer design | How beliefs are stored at LLM widths; what the decision log keeps; how rebuild works | D17 |
| Tuner design | The reinforcement learning method; whether a simpler search is offered | D14 |
| The gym's loop and methods | Whether the product runs its own loop between agent and environment; which methods come first; the contract for a method added as a plugin; whether the tuner shares these parts | D40, D42, D45 |
| Environment state and rewind | How an environment's abilities are tested; rewind by saved state, by repeating actions, or to episode starts; frames from a runner with no display; the size limit for exact methods | D41, D43, D44 |

**Needed before the refinement track**

| Planned ADR | Decides | Design question |
|---|---|---|
| Graders and judge models | How a judge's agreement with people is measured and what level is enough; whether a judge may be an external connection | D50 |
| Retrieval indexes | Where an index is built and kept; which index is used; what forces a rebuild | D51 |
| Compression methods | Which quantisation and pruning methods come first; how a quantised model is represented in the model graph; where speed is measured | D52 |
| Model cards and reports | The default card template and required fields; how a figure in a report refers to a recorded value | D53 |
| Fairness measures | Which measures are shown first; the smallest group measured | D55 |
| Safety suites | Which suites are built in, their sources and licences; how they are kept out of training data | D54 |
| The learning search and importance of settings | The method the search uses and where its model is fitted; how importance and its spread are computed | D59, D60 |
| Augmentation | Which variations are built in first; how the random draws are recorded so that a rewound run sees the same batch | D61 |
| Profiling | How the detailed profile is taken; the overhead allowed when it is off and when it is on | D62 |
| Interpretability experiments | The controls a concept probe uses; how a steering made permanent is recorded; the size at which a patching grid or a landscape slice is sampled | D63, D64 |

## Accepted decisions

| Decision | Source |
|---|---|
| The frontend is a React application. | Product owner, 2026-12-11. To be written up as ADR 0001. |
| The product is two applications, a backend server and a frontend. | Product owner, 2026-12-11. To be written up as ADR 0002, together with the server and runner split that follows from it. |

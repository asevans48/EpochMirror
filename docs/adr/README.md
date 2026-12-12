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
| Sign-in | Built-in accounts or an identity provider | D11 |
| Reuse of existing tools | Whether to integrate with an existing model registry or pipeline tool | — |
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
| Online learning layer design | The contract for kinds; where the layer's run lives; feedback path | D13 |
| Bandit layer design | How beliefs are stored at LLM widths; what the decision log keeps; how rebuild works | D17 |
| Tuner design | The reinforcement learning method; whether a simpler search is offered | D14 |

## Accepted decisions

| Decision | Source |
|---|---|
| The frontend is a React application. | Product owner, 2026-12-11. To be written up as ADR 0001. |
| The product is two applications, a backend server and a frontend. | Product owner, 2026-12-11. To be written up as ADR 0002, together with the server and runner split that follows from it. |

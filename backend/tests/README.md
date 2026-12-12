# backend / tests

## Purpose

Automated tests for the backend.

## Planned structure

| Directory | Contents |
|---|---|
| `unit/` | Tests of one module in isolation, mirroring the layout of `src/epochmirror/` |
| `runner/` | Tests of the runner as a whole, driven through the server-runner contract with no server |
| `server/` | Tests of the server as a whole, with a stand-in runner |
| `end_to_end/` | Server and a real runner together, driven through the API |
| `replay/` | Replay-equality tests: snapshot, run, rewind, run again, compare |
| `targets/` | The same scenarios on each compute target |
| `assistant/` | The assistant driven by stand-in language models that return scripted replies and tool calls, so that tests do not depend on a real model |
| `models/` | A fixed set of reference models and small datasets used across tests |

## Test types the scope calls for

- **Replay equality** (TML-3): for every model family and device, resuming from a snapshot reproduces the original run.
- **Non-invasive import** (NFR-1): a set of unmodified third-party models runs under the kernel.
- **Crash safety** (NFR-3): interrupting a snapshot leaves existing snapshots readable.
- **Target parity** (NFR-8): the same build gives the same results on each compute target.
- **Park and restore** (CMP-9): a parked run resumes with the results it would have had.
- **Lost compute** (CMP-10): killing a runner loses only the iterations since the last snapshot.
- **Reconnection** (NFR-7): restarting the server does not stop runs.
- **Output preservation** (SRG-4): a model's output is unchanged immediately after an output-preserving insertion.
- **Bandit replay** (ONL-12): from a snapshot, the same inputs and rewards give the same draws and choices.
- **Bandit rebuild** (ONL-13): after the layers beneath the tap are retrained, rebuilt beliefs equal those obtained by learning from the same decisions with the new features from the start.
- **Health rules** (DSH-11, DSH-13): on the reference models, healthy runs raise no failing status under the default rules; runs made to fail on purpose (learning rate too high, a layer initialised to zero, a dataset with a column removed) are caught by the expected rule. A single bad reading does not change a status.
- **Per-model limits** (DSH-21): two models with evaluation sets of very different size get different limits, and the smaller is flagged as too small.
- **Custom rules** (DSH-17 to DSH-19): a rule defined without code trips on the signal it names; trying it against history reports the expected count; a rule with a pausing action cannot be activated by an editor.
- **Drift** (DRF-1 to DRF-4): on data with a shift introduced on purpose, input drift is reported before performance drift, and outcomes arriving late are matched to their predictions.
- **Assistant routing** (AST-30): on the routing check set, with a stand-in model and with each connected model, questions reach the expected agent; an unclear question produces a clarifying question, not a guess.
- **Assistant agents' reach** (AST-29): each agent is offered only its own tools; the documentation agent and the models and setup agent cannot produce a call that changes a model, because no such tool is offered and a call naming one fails the check.
- **Documentation scoring** (AST-35, AST-36): on the retrieval check set, the passage that answers each question is among those brought in; a question the documentation does not cover brings in nothing and is answered "not covered"; after an upgrade the index holds the new version's passages only.
- **Pipelines agent** (AST-33): a drafted pipeline definition always validates before it is shown; running and promoting ask for approval under every approval setting.
- **Assistant tool calls** (AST-15): malformed calls from a stand-in model (unknown tool, missing input, wrong type) are never run.
- **Assistant permissions** (AST-6, AST-20): a viewer's assistant cannot change anything; every action it takes for an editor is in the audit log as taken on that user's behalf.
- **Assistant approvals** (AST-18, AST-19): no change runs without approval; the class that spends money asks even with every setting on automatic.
- **Assistant and outside models** (AST-21): with a project set to nothing, no request reaches an external connection; with names and numbers, no dataset row does. No secret value appears in any request to any model.
- **Assistant and planted instructions** (AST-22): a dataset row, a log line and a model output that each contain an instruction are read without the instruction being followed.
- **Assistant grounding** (AST-5): on reference questions, every project figure in the answer equals a value returned by a tool in that conversation.
- **Assistant fallback** (AST-16): with the assigned connection unreachable, the fallback answers and the reply says so.
- **Isolation** (SEC-2): no user code is loaded in the server process.
- **Phase exit scenarios**: each exit criterion in [05 — Roadmap](../../docs/scope/05-roadmap.md) becomes an end-to-end test.

Frontend tests are in [frontend/tests](../../frontend/tests/README.md).

## Status

Not started. Test tooling is chosen in phase 0.

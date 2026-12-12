# backend / benchmarks

## Purpose

Measures performance against the targets in the requirements, so they are checked with numbers.

## Planned benchmarks

| Benchmark | Measures | Requirement | Starts in |
|---|---|---|---|
| Step latency, local | Time from a step request at the API to the paused state | RUN-2, RUN-3 | Phase 1 |
| Snapshot cost | Time and storage for a snapshot, by model size | TML-7, NFR-9 | Phase 1 |
| Rewind cost | Time to restore a snapshot, by model size | NFR-9 | Phase 1 |
| Idle overhead | Run time with no probes or breakpoints, against the same run in the native framework | NFR-5 (at most 5% slower) | Phase 2 |
| Probe overhead | Added cost per watch | NFR-5 | Phase 2 |
| Step latency, remote | Round trip beyond compute time for a step on a remote runner | NFR-6 (within 300 ms) | Platform 1 |
| Park and resume | Time to snapshot, upload and release; time to restore | CMP-9 | Platform 1 |
| Chat responsiveness | Time to first token and tokens per second, against the native framework | INF-3 | Model 2 |
| Online update cost | Time per update while serving predictions | ONL-2 | Model 4 |
| Assistant check sets | For each assistant task and each connected model: share of reference requests passed, time to first word, and words per second | AST-14 | Assistant 1 |
| Assistant routing | Share of questions sent to the right agent, and time taken, per model | AST-30 | Assistant 1 |
| Documentation retrieval | Share of questions whose answering passage is brought in, at each candidate score, by words alone and by words and meaning | AST-35, AST-36, design question D28 | Assistant 1 |
| Assistant tool list size | Share of correct tool calls as the number of tools offered grows, per model | AST-15, design question D23 | Assistant 1 |
| Bandit cost by width | Time per decision and per update, and storage per action, at feature widths from 256 to 4,096 | ONL-11, design question D17 | Model 4 |

## Reference models

A fixed set covering each supported family and a range of sizes, shared with [tests](../tests/README.md).

## Status

Not started.

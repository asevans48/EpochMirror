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
| Billing dashboard queries | Time to return a year of spend at each aggregate, by tool and by service, as usage records grow | BIL-9, BIL-10, BIL-12 | Platform 1 |
| Estimate accuracy | Share of reference jobs whose actual spend fell inside the estimated range | BIL-5 | Platform 1 |
| Assistant check sets | For each assistant task and each connected model: share of reference requests passed, time to first word, and words per second | AST-14 | Assistant 1 |
| Assistant routing | Share of questions sent to the right agent, and time taken, per model | AST-30 | Assistant 1 |
| Documentation retrieval | Share of questions whose answering passage is brought in, at each candidate score, by words alone and by words and meaning | AST-35, AST-36, design question D28 | Assistant 1 |
| Assistant tool list size | Share of correct tool calls as the number of tools offered grows, per model | AST-15, design question D23 | Assistant 1 |
| Feature maps and state grids | Time to produce and send the views for one input, by layer size and sequence length | INS-14, INS-16, NFR-6 | Model 1 |
| What mattered, by covering | Time for the slower method, by image size and patch size | INS-15, design question D47 | Model 1 |
| Agent loop overhead | Environment steps per second under the product's loop with no pauses, against a plain loop over the same environment and method | GYM-23, NFR-5 | Gym 2 |
| Rewind by repeating actions | Time to reach a timestep by repeating an episode from its seed, by episode length | GYM-32, design question D41 | Gym 2 |
| Exact analysis by size | Time for the exact results on a chain or table-built environment as states and actions grow | GYM-10, design question D44 | Gym 1 |
| Compute saved by stopping early | Iterations run by a search that stops early against the same search run to the end, and whether the same trial wins | TUN-11, TUN-12 | Refine 1 |
| Overhead of recording gradient size | Time per iteration with the size before clipping recorded at every step, against not recording it | TRN-12, NFR-5 | Refine 1 |
| Segment search by size | Time to propose the worst segments as rows and columns grow | EVL-22 | Refine 1 |
| Index build and search | Time to build an index, and time per query, by number of chunks | PRM-9, design question D51 | Refine 2 |
| Sensitivity by layer | Time to measure every layer of a model, by number of layers and size of the evaluation set | CPR-5 | Refine 3 |
| Overhead of the profiler | Time per iteration with the detailed profile off, and on, against a run with no recording | TRN-14, NFR-5, design question D62 | Refine 5 |
| Cost of choosing a trial | Time for the learning search to choose the next trial, by number of trials so far and number of settings | TUN-17, design question D59 | Refine 5 |
| Patching grid by size | Time for a patching grid by number of layers and positions, and the size at which sampling starts | INS-24, design question D64 | Refine 6 |
| Bandit cost by width | Time per decision and per update, and storage per action, at feature widths from 256 to 4,096 | ONL-11, design question D17 | Model 4 |

## Reference models

A fixed set covering each supported family and a range of sizes, shared with [tests](../tests/README.md).

## Status

Not started.

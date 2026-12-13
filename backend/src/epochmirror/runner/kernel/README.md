# runner / kernel

## Purpose

Advances runs and pauses them at boundaries. The kernel is the scheduler of the model operating system.

## Responsibilities

- Run lifecycle inside the runner: starting, running, paused, completed, stopped, failed.
- The cursor: the run's position in every applicable unit.
- Step requests: advance by one layer, block, phase, token, timestep, iteration, interval, epoch, stage, update, decision, trial, transition, episode or sweep, then pause. For an agent in the gym the boundaries come from [rl](../rl/README.md), and a timestep is one exchange with the environment, with its own phases.
- Detail profiles: for each model family, the default step unit and the summary produced at each step. Drilling in to a finer unit or out to a coarser one at a pause.
- Breakpoints on locations, events and conditions. Health rules whose action is to pause are evaluated here as conditional breakpoints, with their windows and warm-ups, so they act at the next boundary even when the server cannot be reached.
- Emitting run events for the agent to send.
- The denoising step of a diffusion model as a boundary and a step unit, forwards and back, with layer-level stepping available inside it. The case of a prompt evaluation as a boundary, so a prompt run can be paused and a case opened.

## Detail profiles

| Family | Default step | Finer units |
|---|---|---|
| Linear models | Iteration | None |
| Classic machine learning | The algorithm's own iteration | Individual split |
| Classic models fitted in one go | One step, stated as such | None |
| Forecasting | Timestamp, during walk-forward evaluation | Window |
| Neural networks | Iteration | Phase, layer, operation |
| Recurrent networks | Iteration; timestep when running a sequence | Layer, phase |
| LLM generating | Token | Block, layer, attention head |
| LLM training | Iteration | Phase, block, layer |
| Chain | Stage | Any unit of that stage's model |
| Online learning layer | Update | Layer, phase |
| Bandit layer | Decision, then update | Any unit of the model underneath |
| Markov chain | Transition | None |
| Agent, exact or tabular | Sweep for exact methods; timestep from experience | One state's update |
| Agent with function approximation | Episode when training; timestep when watching | Timestep, phase within a timestep, update, any layer of its model |

## Not responsible for

- Executing the model. The framework adapter does that and signals boundaries; see [frameworks](../frameworks/README.md).
- Reading values at a pause. See [probes](../probes/README.md).
- Saving and restoring state. See [timeline](../timeline/README.md).
- What an iteration consists of. See [training](../training/README.md).

## Depends on

graph, frameworks

## Requirements

| Id | Phase |
|---|---|
| RUN-1 to RUN-6 | 1 |
| RUN-7, RUN-8, RUN-10, RUN-11, RUN-12 | 2 |
| RUN-13, RUN-15, RUN-16 | Model 1 |
| RUN-9, RUN-17 | Model 2 |
| GYM-23, GYM-29 (boundaries and breakpoints for agents) | Gym 1, Gym 2 |
| RUN-14 | Reach |

## Open design points

- The stepping mechanism (design question D1).
- How conditional breakpoints are evaluated without slowing free-running execution.
- How lockstep stepping in [bridge](../bridge/README.md) and stage stepping in [chains](../chains/README.md) coordinate several runs through the kernel.
- Whether detail profiles are fixed per family or editable by the user.

## Status

Not started.

# runner / environments

## Purpose

Hosts what an agent acts in. An environment here is the world a reinforcement learning agent acts in, not an environment image. It also holds Markov chains, which are environments with no choices in them.

## Responsibilities

- Running an environment that follows the Gymnasium interface: resetting it with a seed, giving it an action, and returning the observation, the reward, and whether the episode ended or was cut short by a time limit.
- Loading an environment by its id from a package in the run's image, or from the team's own code.
- Table-built environments: executing a finite environment from its states, actions, probabilities and rewards. Grid layouts turned into tables.
- Markov chains: validating that each row of probabilities adds up to one; stepping; sampling paths; the distribution over states after each step.
- Exact analysis of a finite chain: the long-run distribution where one exists, states that cannot be left, expected steps to reach a state, which states reach which. Exact values once rewards and a discount are added. Each result is marked as exact.
- The checks made when an environment is registered: its spaces and reward range; whether the same seed and actions give the same result; whether its state can be saved and restored; whether it can draw a frame; time per step.
- Wrappers from the set list, applied in a recorded order.
- Seeding the environment, and holding its random source so that a snapshot can capture it.
- Saving and restoring an environment's state where it can; where it cannot, repeating an episode's recorded actions from its seed to reach a timestep; telling [timeline](../timeline/README.md) which of these applies.
- Frames: asking the environment to draw itself, on a machine with no display, and passing the picture on. For a table-built environment, the current state for the frontend to draw.
- From a saved state: the exact probabilities of the next states for a table-built environment, and repeated sampling of what follows for any environment that can be restored.
- Later: many copies side by side; a learned or supplied model of the world as an environment; a chain estimated from sequence data; hidden Markov models.

## What an environment can promise

| The environment | Replay | Rewind |
|---|---|---|
| Table-built | Exact | To any timestep |
| Saves its state, repeats exactly | Exact | To any timestep |
| Repeats exactly from a seed, cannot save its state | Exact | To any timestep, by repeating recorded actions |
| Neither | Not promised | To the start of an episode |

## Not responsible for

- The agent, its methods and its learning. See [rl](../rl/README.md).
- Deciding when to pause. See [kernel](../kernel/README.md).
- Keeping the environment's version record and the results of its checks. See the server's [registry](../../server/registry/README.md).
- Providing simulators. This component runs environments; it does not supply physics, graphics or game engines, and does not drive hardware.

## Depends on

storage, data

## Requirements

| Id | Phase |
|---|---|
| GYM-4, GYM-8 to GYM-11, GYM-25, GYM-30, GYM-32, GYM-34 | Gym 1 |
| GYM-1 to GYM-3, GYM-5 | Gym 2 |
| GYM-6, GYM-7, GYM-12, GYM-13, GYM-42 | Reach |

Described in [The gym](../../../../../docs/design/gym.md).

## Open design points

- How an environment's ability to save its state is tested, and the limit on repeating a long episode (design question D41).
- Frames on a runner with no display, and how many are kept (design question D43).
- The size limit for exact analysis (design question D44).
- How an environment written for an older form of the interface is brought in.
- Whether a table-built environment can be exported as code.

## Status

Not started.

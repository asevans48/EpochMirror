# runner / rl

## Purpose

Agents in the gym: learners that act in an environment and improve from the rewards they receive. "Agent" here is not the runner's [agent](../agent/README.md) component, which is the connection to the server.

## Responsibilities

- The loop between an agent and its environment, run by the product so that it can be paused. Its boundaries are reported to the [kernel](../kernel/README.md): the phases of a timestep (observe, act, environment step, store, learn), the timestep, the episode, the update, the iteration, and the sweep.
- Creating an agent from a template: a method, an environment version, a model to approximate with, how it explores, the discount, the seeds.
- The methods:

| Family | Methods | Phase |
|---|---|---|
| Exact, when the probabilities are known | Policy evaluation, policy iteration, value iteration | Gym 1 |
| Tabular, from experience | Monte Carlo, SARSA, Q-learning | Gym 1 |
| Value-based with function approximation | Deep Q-network | Gym 2 |
| Stochastic policies | REINFORCE, advantage actor-critic, proximal policy optimisation | Gym 2 |
| Deterministic policies, continuous actions | Deep deterministic policy gradient and its twin-critic refinement | Gym 2 |
| Further methods, and methods as plugins | Soft actor-critic, multi-step returns, prioritised replay | Reach |

- The approximator: holding the agent's models as ordinary models with addresses, reached through [frameworks](../frameworks/README.md). Tables, linear models on tile-coded, polynomial or radial-basis features, neural networks, and models brought in from the registry. An agent may hold several, such as a policy, a value function and their slowly updated copies.
- What is reported at a timestep: the observation; every action with its value, probability, or centre and spread; the action chosen and whether exploration chose it; the reward and running return; the value expected and its difference from what followed; ended or cut short.
- The backward pass over an episode: the return, advantage or target worked out from the last timestep back, available one timestep at a time.
- For tabular methods: the entry each update changed and by how much. For exact methods: the largest change in each sweep.
- The replay buffer: its contents, their age, and the experiences drawn at each update.
- Exploration, kept separate from the policy: running a stochastic policy greedily; the noise added to a deterministic policy, shown and switchable.
- A seeded random source for each of action choice, exploration, replay sampling and starting weights, held in every snapshot.
- Branching from a rewound timestep: with a different action, or with a new draw from the policy.
- Seed groups: the same run over several seeds, reported together.
- Evaluation episodes: separate from training, on fixed seeds, exploration off. The random baseline, and the best possible where an exact method can compute it.
- The approximation check: learned values beside exact values in a finite environment; predicted value beside the return then received in any environment.
- The signals behind the health rules for agents (group G).
- Later: learning from logged experience and by imitation; several agents in one environment; agents brought in as weights.

## Not responsible for

- Running the environment, its seed and its state. See [environments](../environments/README.md).
- The gradient step itself. A learn phase uses [training](../training/README.md)'s forward, loss, backward and update, so an agent's model is trained and inspected like any other.
- Snapshots. See [timeline](../timeline/README.md), which asks this component and [environments](../environments/README.md) for their state.
- An agent playing for a user to watch. See [serving](../serving/README.md).
- Bandit layers on a model in use. See [online](../online/README.md).
- The tuner for a failing run. See the server's [tuner](../../server/tuner/README.md).

## Depends on

environments, kernel, training, graph, frameworks, builders

## Requirements

| Id | Phase |
|---|---|
| GYM-14, GYM-15, GYM-23, GYM-24, GYM-26, GYM-27, GYM-31, GYM-33, GYM-37 | Gym 1 |
| GYM-16 to GYM-19, GYM-28, GYM-29, GYM-35, GYM-36, GYM-38 | Gym 2 |
| GYM-20 to GYM-22 | Reach |

Described in [The gym](../../../../../docs/design/gym.md).

## Open design points

- Whether the product runs its own loop, as proposed, or wraps a library (design question D40).
- Which methods come first, which variant of each is implemented, and the contract for a method added as a plugin (design question D42).
- How each method is checked against published results before release.
- Whether the tuner is rebuilt on these parts (design question D45).
- How a method that collects from many copies of an environment is stepped.

## Status

Not started.

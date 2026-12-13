# frontend / features / gym

## Purpose

The gym: where a user works with environments, Markov chains and agents. It has its own entry in the navigation rail.

## Shows

- The library: environments, Markov chains and agents, each with its version, what it was checked to promise, and its latest result
- Registering an environment: its id or code, its wrappers, and the results of the checks (spaces, reward range, repeats exactly, state can be saved, can draw a frame, time per step), with what each means for replay and rewind
- The Markov chain builder: states and probabilities as a table and as a diagram, the row that does not add up to one, sampled paths, the distribution over states at each step, and the exact results marked as exact
- The table and grid builder for a small environment: states, actions, probabilities, rewards, starts and endings
- The new-agent form: method, environment version, the model to approximate with (created from a template or brought in from the registry), exploration, discount, seeds, and whether the environment and the policy are deterministic or stochastic
- In the workspace, for an agent's run:
  - The environment: its frame, or its states with the current one marked
  - The timestep: the observation, every action rated, the one chosen and whether exploration chose it, the reward, the value expected, ended or cut short
  - The episode: reward and return at each timestep, and the backward pass one timestep at a time
  - Values and policy drawn on the states, with the entry each update changed; for exact methods the largest change in each sweep
  - The replay buffer and the experiences drawn at an update
  - What could happen from here: the spread of outcomes, or exact probabilities for a table-built environment
- Training across seeds: evaluation return as a middle line with its spread, against the random baseline and the best possible; episode length; exploration; loss; each on its own chart
- The approximation view: learned values beside exact values with the error, or predicted value beside the return received
- How far this run can be rewound, stated before it starts

## User actions

- Bring in and register an environment; apply wrappers
- Build a chain; add rewards; add actions
- Draw a grid; solve it exactly
- Create an agent; start it over several seeds
- Step by sweep, timestep, episode, update or iteration, and by phase within a timestep
- Set a breakpoint on a reward, an ending, a named state, a chosen action, or a surprise
- Rewind; choose a different action; draw again
- Open the agent's model in the graph and inspector, freeze layers, start a surgery
- Evaluate now; compare two agents; register an agent version

## How it fits with other features

The gym supplies the panels listed under "In the workspace"; the [workspace](../workspace/README.md) arranges them for an agent's run as it arranges others for other families, and the shell in [app](../../app/README.md) holds the list of panels so that neither feature imports the other. The agent's model is shown by [graph](../graph/README.md) and [inspector](../inspector/README.md) like any model. Rewinding and branching use the [timeline](../timeline/README.md). Watching an agent play is in the [playground](../playground/README.md). Charts follow the rules in [components](../../components/README.md).

## Requirements

GYM-1 to GYM-38, GYM-40 to GYM-43

## Phase

Gym 1 for chains, small environments, exact and tabular methods; Gym 2 for environments brought in, function approximation and seed groups

Described in [The gym](../../../../docs/design/gym.md).

## Status

Not started.

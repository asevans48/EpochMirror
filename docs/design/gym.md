# The gym: reinforcement learning, environments and Markov chains

Status: Draft for review
Last updated: 2026-12-12

Until now the product could use reinforcement learning (to tune a failing run, and in bandit layers) but had no place to do reinforcement learning: no environment, no agent acting in it, no episode to step through. This note adds that place. It describes behaviour, not implementation.

## Short answer

- **The gym is a new area of the product**, with its own entry in the navigation. It holds environments, Markov chains and agents.
- **Environments follow the Gymnasium interface**, the standard one for reinforcement learning. A team brings in an environment from an installed package or from its own code. Small environments can also be built in the product as a table, with no code.
- **Markov chains are the first rung.** A chain can be built, stepped state by state and analysed exactly. Add rewards and it has values. Add actions and it is an environment an agent can learn in.
- **An agent is stepped like any other run**, by timestep, by episode and by update. At each timestep the user sees what the agent observed, what it could do and how it rated each choice, what it did, and what it got.
- **The model inside an agent is an ordinary model.** The value function or policy is a table, a linear model or a neural network, created from a template or brought in from the registry. Everything the product already does to a model (inspect a layer, freeze it, operate on it) applies.
- **Deterministic and stochastic are both first-class.** Environments and policies are each marked as one or the other. Every source of randomness is seeded and recorded. From any saved point the user can ask what else could have happened.
- **Where an exact answer exists, it is shown.** For a small environment the best possible values can be computed, so what an agent has learned is compared with the truth and not only with its own past.

## Words that now have two meanings

Three words used here already mean something else in the product. The gym's meanings are marked wherever they could be confused.

| Word | In the gym | Elsewhere in the product |
|---|---|---|
| Agent | The learner that acts in an environment | The assistant's agents; the runner's `agent` component |
| Environment | The world an agent acts in | An environment image: the container a run executes in |
| Chain | A Markov chain: states and the probabilities of moving between them | A chain of models, one feeding the next |

## The ladder

The gym is arranged as four rungs. Each adds one thing to the one below, and each can be used on its own.

| Rung | What it is | What it adds | What the user can do |
|---|---|---|---|
| Markov chain | States, and the probability of moving from each to each | — | Step it; see where it tends to be; compute exactly where it settles and how long it takes to get somewhere |
| Markov reward process | A chain with a reward in each state | Reward, and a discount | See the value of each state, computed exactly |
| Markov decision process | A reward process with a choice of action in each state | Actions | Solve it exactly when it is small; use it as an environment |
| Agent in an environment | A learner that does not know the probabilities and must find out by acting | Learning from experience | Train, step, inspect, rewind |

A team that only wants Markov chains never needs the upper rungs. A team that only wants deep reinforcement learning starts on the fourth.

## Environments

An **environment** receives an action and returns an observation, a reward, and whether the episode has ended.

| How an environment arrives | Detail |
|---|---|
| Brought in from a package | Named by its Gymnasium id, such as the cart-and-pole or lunar lander tasks. The package is part of the run's environment image. |
| Brought in as the team's own code | A class in a connected repository that follows the Gymnasium interface. |
| Built as a table | States, actions, the probability of each next state, rewards, start states and end states, entered in the product. A grid layout is offered as a quicker way to draw one. No code. |
| Learned or supplied (later) | A model of how the world moves, used as the environment. |

An environment's code is user code. It runs on a runner, next to the agent, and never in the server (SEC-2).

### Checked when it is registered

An environment is registered with a version, and tested once so that the product knows what it can promise:

| Check | Why it matters |
|---|---|
| Its observation and action spaces | Decide which agents and which models fit |
| Its reward range, where it declares one | Gives values a ceiling they cannot honestly exceed |
| The same seed and the same actions give the same result | Decides whether a run can be replayed exactly |
| Its state can be saved and put back | Decides how far a run can be rewound |
| It can draw itself as a picture | Decides whether there is a frame to show |
| Time for one step | Feeds the time and cost estimate |

The results are shown on the environment's page and travel with every run that uses it.

### Ended, or cut short

Gymnasium distinguishes an episode that **ended** (the pole fell, the goal was reached) from one that was **cut short** by a time limit. They look alike and mean different things: an agent that treats a time limit as a true ending learns the wrong values. The product shows which happened at every episode's end, and has a health rule for the mistake.

### Wrappers

Changes applied around an environment, chosen from a set list: a time limit, scaled or clipped rewards, normalised observations, stacked frames, repeated actions, recording. Each is part of the environment's version, so two runs can only be compared when they used the same ones.

## Markov chains

| The user can | Detail |
|---|---|
| Build a chain | Name the states. Enter the probability of moving from each to each, as a table or by drawing arrows. The product checks that every row adds up to one before it will run. |
| Step it | One transition at a time, from a chosen start, with the draw shown. Or many paths at once. |
| See where it is likely to be | The share of probability in each state after each step, from a chosen start. |
| Analyse it exactly | Where it settles in the long run, when it does. Which states can never be left. The expected number of steps to reach a state. Which states can reach which. |
| Add rewards | It becomes a reward process, and each state has a value, computed exactly. |
| Add actions | It becomes a decision process, and so an environment. |
| Estimate one from data (later) | Count the moves in recorded sequences and estimate the probabilities, with how sure each is. |

**A worked example.** A team models its customers as a chain with three states. Each month an Active customer stays Active with probability 0.90, becomes At risk with 0.08, and has Churned with 0.02. An At risk customer returns to Active with 0.30, stays At risk with 0.50, and has Churned with 0.20. Churned is never left.

- After 12 months, a customer who starts Active is Active with probability 0.50, At risk with 0.09, and Churned with 0.41.
- The expected time until churn is 22.3 months from Active and 15.4 months from At risk.
- Give each month a reward of 40 when Active and 15 when At risk, with a discount of 0.95 a month, and the value of an Active customer is 406.5 and of an At risk customer 249.2.

These are exact figures, not samples, and the product says so. Sampled paths are drawn beside them so the user sees individual customers as well as the average.

Not included: hidden Markov models are a later addition (P2). Sampling methods that use Markov chains to estimate a distribution are a different subject and are not planned.

## Agents

An **agent** is created from a template: an algorithm, an environment version, a model to do the approximating, how it explores, the discount, and its seeds.

| Family of method | Methods planned first | Needs | Policy |
|---|---|---|---|
| Exact, when the probabilities are known | Policy evaluation, policy iteration, value iteration | A table-built environment | Deterministic |
| Tabular, learning from experience | Monte Carlo, SARSA, Q-learning | A finite environment | Either |
| Value-based, with function approximation | Deep Q-network | Discrete actions | Deterministic, with exploration added |
| Policy gradient and actor-critic | REINFORCE, advantage actor-critic, proximal policy optimisation | Any | Stochastic |
| Deterministic policy gradient | Deep deterministic policy gradient, and its twin-critic refinement | Continuous actions | Deterministic, with noise added to explore |

Further methods (soft actor-critic, multi-step returns, prioritised replay) and methods added by a plugin are later (P2). So are learning from a fixed log of past experience, learning by imitation, and environments with several agents.

The product runs the loop between agent and environment itself. That is what lets it pause between observing and acting, or between acting and learning. An agent trained elsewhere can be brought in as weights (later); a training loop from another library cannot be stepped from the outside.

### Function approximation

A table has one entry per state, which stops working when there are too many states to list. **Function approximation** replaces the table with a model that generalises from the states it has seen to the ones it has not.

In the gym, that model is an ordinary model in the product:

| Approximator | Created from | Suits |
|---|---|---|
| Table | A template | Small finite environments; the exact baseline |
| Linear, on features | A template, with a choice of features: tile coding, polynomial, radial basis | When the user wants to see exactly what is being learned |
| Neural network | A template (MLP, CNN, recurrent), or any network in the registry whose inputs and outputs fit | Large or continuous observations |
| Any registered model | The registry | Starting from something already trained; reusing a body across tasks |

What follows from "an ordinary model":

- It has addresses, so any layer can be inspected at any pause.
- The pass that chooses an action can be stepped layer by layer, exactly like a prediction.
- Layers can be frozen. A pretrained body can be brought in, frozen, and given a new head for values or for a policy. That is the same head replacement the product already does for language models.
- Surgery, comparison between two snapshots, and tuning studies apply to it.

An agent may hold more than one model: a policy and a value function, or two value functions and their slowly updated copies. Each is shown and addressed separately.

### Is the approximation any good?

The honest question about function approximation is whether the learned values are right. The gym answers it two ways.

- **Where the truth can be computed**, in a small environment: the learned value of every state is shown beside the exact value, with the error. The user sees where the model generalises well and where it does not.
- **Everywhere else**: the value the agent predicted at each timestep is compared with the return it actually went on to get. A model that predicts 80 and receives 30, episode after episode, is overestimating, and the chart shows it.

## Stepping an agent

| Step unit | One step is | Opens by default for |
|---|---|---|
| Sweep | One pass over every state | Exact methods |
| Timestep | One exchange: observe, act, receive | Tabular learning; debugging any agent |
| Episode | From a start to an ending or a time limit | Training with function approximation |
| Update | One change to the model: a gradient step or a table entry | — |
| Iteration | A round of collecting experience and then learning from it | Methods that collect before they learn |

Within a timestep there are phases, and a run can pause between any two:

1. **Observe.** The observation arrives.
2. **Act.** The model is run, and an action is chosen from its output. This is a forward pass, and can be stepped by layer.
3. **Environment step.** The environment returns the reward, the next observation, and whether the episode ended or was cut short.
4. **Store.** The experience is kept, in a replay buffer where the method has one.
5. **Learn.** The model is updated, where the method learns at this point. This has the usual phases: forward, loss, backward, update.

### What a timestep shows

| Shown | Detail |
|---|---|
| The environment | The rendered frame, where the environment can draw one. For a table-built environment, the states as a grid or diagram with the current one marked. |
| The observation | The numbers, named where the environment names them. |
| Every action the agent could take | For a value-based agent: the value of each. For a stochastic policy: the probability of each, or for continuous actions the centre and spread. The one chosen is marked, and whether it was chosen by the policy or by exploration. |
| The reward | And the running return for the episode. |
| The value | What the agent expected from here, and the difference from what the next step implied. |
| Ended or cut short | Shown as different things. |

### An episode, and pushing reward back

An agent learns by passing credit backwards: a reward at the end of an episode has to change what the agent thinks of the steps that led there. The episode view shows this as it is computed.

- Reward at each timestep, and the return from each timestep onward.
- The return, the advantage or the target, worked out from the last timestep back to the first. The user can step through that backward pass one timestep at a time and see each number arrive.
- For a tabular agent, the table entry each step changed, and by how much.

This is the gym's form of the product's first idea: stop, look, and push back.

### Tables and policies on the states

For a finite environment the values and the policy are drawn on the states themselves: a number and an arrow in each cell of a grid. Each update highlights the cell it changed. Exact methods are stepped a sweep at a time, with the largest change in that sweep shown so the user can watch it converge.

**A worked example.** A four-by-four grid of ice with four holes and a goal, where the agent moves in the direction it chose only one time in three and slips sideways the other two. With a discount of 0.99, value iteration gives the start state a value of 0.542, and the best policy reaches the goal 82% of the time. On the same grid without slipping, the start is worth 0.951 and the goal is always reached, in six moves. The two side by side show what stochasticity costs, and why the best policy on ice walks away from holes instead of towards the goal.

### The replay buffer

Where a method keeps past experience to learn from, the buffer can be opened: how full it is, how old its contents are, and at any update exactly which experiences were drawn.

### Breakpoints

As well as the usual ones: reward above or below a value; an episode ending, or being cut short; a named state reached; a chosen action taken; the difference between expected and received above a limit; return below a value at the end of an episode.

## Deterministic and stochastic

"Deterministic" is said of three different things, and the product keeps them apart.

| | Deterministic | Stochastic |
|---|---|---|
| **The environment** | The same state and action always lead to the same next state and reward | The next state or reward is drawn from a distribution |
| **The policy** | One action for each observation | A distribution over actions, sampled |
| **The run** | Replayed with the same seeds, it does exactly the same again | — |

The third row is the one the product can promise or not. A stochastic environment with a stochastic policy is still an exactly repeatable run, provided every draw comes from a seeded source that is recorded.

### Seeds

Every source of randomness has its own seed, and each is recorded with the run and held in every snapshot: the environment, the choice of action, exploration, sampling from the replay buffer, and the model's starting weights. Changing one and holding the rest shows how much of a result came from that source.

### Exploring is separate from the policy

- A **stochastic policy** can be run as it is, or **greedily**: always its most likely action, or its centre. Evaluation says which was used.
- A **deterministic policy** explores by having noise added. The noise is shown as its own quantity and is switched off for evaluation.

### Rewind

Rewinding an agent means restoring the environment as well as the model. How far that can go depends on the environment, and the product says which applies:

| The environment | Rewind |
|---|---|
| Can save and restore its state | To any snapshot, at any timestep |
| Cannot, but repeats exactly from a seed | To any timestep, by starting the episode again and repeating the recorded actions. Slower for long episodes. |
| Neither | To the start of an episode only. The model can still be rewound to any snapshot. |

Table-built environments are always in the first row.

### What else could have happened

From a rewound timestep the user can branch in two ways:

- **Choose a different action**, and see where it leads.
- **Draw again**: keep the action and let the environment's dice fall differently, or keep the state and let the policy sample again.

And without branching: **from here, play it out many times** and show the spread of what follows. For a table-built environment the exact probabilities of the next states are shown instead of samples.

### Several seeds, always

One training run of an agent is one draw. Two agents cannot be compared on one run each. A run can be started as a group over several seeds, and results for the group are shown as a middle line with the spread around it. A comparison between agents made on fewer than three seeds each is marked as not enough to tell.

## Evaluation and use

- **Evaluation episodes** are separate from training: at a set interval, on fixed seeds, with exploration off. They report average return and its spread, episode length, and the share of successes where the environment defines success.
- **Baselines give return a scale.** A random policy is always run. Where the best possible can be computed, it is shown too. "Return 180" means nothing alone; "random gets 22, the best possible is 500" makes it readable.
- **Play.** In the playground the user watches a trained agent act, continuously or a step at a time, and can take over and choose actions themselves. This is the gym's counterpart to predictions and chat.
- **Registering.** An agent version records the environment version, the wrappers, the seeds and the evaluation it was judged on.
- **Everything a run has, an agent's run has:** a timeline with snapshots and branches, comparison, search and studies, pipelines with a gate on evaluation return, any compute target, and metered cost.

## Charts

The rules in [Dashboard design](dashboard.md) apply. Those that matter most here:

- **Return across seeds** is one line for the middle with a band for the spread, not a line per seed. Individual seeds are available on request, up to eight, then "others".
- **Return and episode length are two charts.** They have different scales and are never drawn on one chart with two axes.
- **The horizontal axis is environment steps** by default, since that is what experience costs. Episodes and time are alternatives.
- **Probabilities over actions** are bars from a common baseline.
- **Values on a grid** use one colour from light to dark. The number is always written in the cell as well.
- Baselines are drawn as labelled reference lines.
- Every chart has a table view.

## Health rules

Ten rules for agents are added to [Health rules and limits](health-rules.md), as group G. In brief: not learning, return collapsed, values that are impossible, exploration ended early, updates too large, a time limit treated as an ending, invalid observations or rewards, actions clipped, an environment that does not replay, and seeds that disagree.

## How it relates to what was already planned

| Already planned | Relation |
|---|---|
| Bandit layers | A bandit is the smallest case: one state, a choice, a reward. Bandit layers stay where they are, on a model in use. The gym can hold a bandit task as an environment for learning the idea. |
| The tuner for a failing run | The tuner is an agent whose environment is a training run. It keeps its own screens. Whether it is rebuilt on the gym's parts is an open point. |
| Training against a reward signal (TUN-8) | Unchanged. The gym is where a reward comes from an environment; TUN-8 is where it comes from outside. |
| Forecasting, stepped through time | Unchanged. A timestep there is a point in a series; here it is one exchange with an environment. |

## Limits to be honest about in the product

- **Rewind depends on the environment**, as set out above. Many environments brought in from packages cannot save their state.
- **Exact answers exist only for small environments.** The product computes them up to a size limit and says when an environment is past it.
- **Results vary a great deal with the seed.** The product shows the spread and will not rank two agents on one run each. It cannot make the variation go away.
- **Stepping slows collection.** Environments are often run in many copies at once for speed. Stepped, they run one exchange at a time.
- **A frame is only what the environment draws.** Some draw nothing. Those show numbers alone.
- **The product is not a simulator.** It runs environments. It does not provide physics, graphics or game engines, and it does not control real machines.
- **The method list is a starting set.** A method missing from it is added as a plugin, later.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| GYM-1 | Bring in an environment that follows the Gymnasium interface | P1 |
| GYM-2 | Environments are registered with a version | P1 |
| GYM-3 | An environment is checked when registered | P1 |
| GYM-4 | Build a finite environment as a table, without code | P1 |
| GYM-5 | Wrappers from a set list, as part of the version | P1 |
| GYM-6 | Many copies of an environment run side by side | P2 |
| GYM-7 | A learned or supplied model of the world used as an environment | P2 |
| GYM-8 | Build a Markov chain, checked before it runs | P1 |
| GYM-9 | Step a chain; sample paths; the distribution over states at each step | P1 |
| GYM-10 | Exact analysis of a finite chain | P1 |
| GYM-11 | Rewards make a reward process with exact values; actions make an environment | P1 |
| GYM-12 | A chain estimated from sequence data | P2 |
| GYM-13 | Hidden Markov models | P2 |
| GYM-14 | Create an agent from a template | P1 |
| GYM-15 | Exact and tabular methods | P1 |
| GYM-16 | Value-based learning with function approximation | P1 |
| GYM-17 | Stochastic policies: policy gradient and actor-critic | P1 |
| GYM-18 | Deterministic policies for continuous actions | P1 |
| GYM-19 | The approximator is an ordinary model, created or brought in | P1 |
| GYM-20 | Further methods, and methods as plugins | P2 |
| GYM-21 | Learning from logged experience, and by imitation | P2 |
| GYM-22 | Environments with several agents | P2 |
| GYM-23 | Step by sweep, timestep, episode, update and iteration, and by phase within a timestep | P1 |
| GYM-24 | At a timestep: observation, every action rated, the choice, reward, value, ended or cut short | P1 |
| GYM-25 | The environment shown: a frame, or the states with the current one marked | P1 |
| GYM-26 | The episode view, with the backward pass over timesteps | P1 |
| GYM-27 | Values and policy drawn on the states; each update shown | P1 |
| GYM-28 | The replay buffer can be opened | P1 |
| GYM-29 | Breakpoints on gym conditions; the acting pass stepped by layer | P1 |
| GYM-30 | Every source of randomness seeded and recorded; exact replay | P1 |
| GYM-31 | Environment and policy each marked deterministic or stochastic; exploring kept separate | P1 |
| GYM-32 | Rewind as far as the environment allows, stated | P1 |
| GYM-33 | Branch with a different action, or with a new draw | P1 |
| GYM-34 | From a saved point, the spread of what could follow | P1 |
| GYM-35 | Runs over several seeds as one group, shown with spread | P1 |
| GYM-36 | Evaluation episodes, separate from training | P1 |
| GYM-37 | Baselines: random always, the best possible where computable | P1 |
| GYM-38 | Learned values checked against exact values, or against returns received | P1 |
| GYM-39 | Play: watch an agent and take over | P1 |
| GYM-40 | Agent versions record environment version, seeds and evaluation | P1 |
| GYM-41 | Health rules for agents | P1 |
| GYM-42 | Episodes recorded and exported | P2 |
| GYM-43 | An agent's run has everything a run has | P1 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- Whether the product runs its own loop between agent and environment, as proposed, or wraps an existing reinforcement learning library. Design question D40.
- How an environment's ability to save its state is detected, and what rewind by repeating actions costs on long episodes. Design question D41.
- Which methods come first, and what a method added by a plugin must provide. Design question D42.
- How frames are drawn on a runner with no display, sent to the browser, and how many are kept. Design question D43.
- The size limit for exact methods and for drawing values on states. Design question D44.
- Whether the tuner for a failing run is rebuilt on the gym's parts.
- Whether a table-built environment can be exported as code that follows the Gymnasium interface.

## Related

- [Neural linear bandits on LLM layers](neural-linear-bandits.md): the one-state case, on a model in use
- [Health rules and limits](health-rules.md): group G
- [Dashboard design](dashboard.md): the chart rules followed here
- [Traditional machine learning models](traditional-ml.md): search and studies, which apply to agents too
- [Stitch prompts](stitch-prompts.md), prompts 63 to 73; on their own in [Stitch prompts to add: the gym](../stitch/gym.md)
- Runner components: [environments](../../backend/src/epochmirror/runner/environments/README.md), [rl](../../backend/src/epochmirror/runner/rl/README.md)
- Frontend feature: [gym](../../frontend/src/features/gym/README.md)

# Neural linear bandits on LLM layers

Status: Draft for review
Last updated: 2026-12-11

The product owner wants to be able to do things like add neural linear bandits to the layers of an LLM. This note says how that fits the product, what the user would set up and see, and what it adds to the scope. It describes behaviour, not implementation.

## Short answer

It fits as a kind of online learning layer. The LLM supplies the features, read from any layer the user chooses. A small Bayesian model on top of those features chooses among actions and learns from rewards, one exact update at a time. The LLM underneath can stay frozen.

Every decision and every update is a step the user can pause on, and the bandit's beliefs are something the user can read directly: for each action, what reward it expects and how sure it is.

"Things like" matters too. The bandit is one kind of online learning layer under a common contract, so other kinds can be added the same way.

## What a neural linear bandit is

A bandit is a learner that repeatedly chooses one action from a set, sees a reward for the action it chose, and tries to choose better next time. It has to balance using what it knows against trying actions it is unsure about.

A neural linear bandit splits the job in two:

- A **neural network** turns the input into features. Here the network is the LLM, and the features are the state of one of its layers.
- A **Bayesian linear model** per action sits on those features. It estimates the reward for that action and, importantly, how uncertain that estimate is.

To choose, the usual method (Thompson sampling) draws one plausible value per action from its current beliefs and picks the highest. Actions the model is unsure about sometimes draw high and get tried. As evidence comes in, the uncertainty shrinks and the choices settle.

The update when a reward arrives is exact arithmetic on a small table. There are no gradient steps and no learning rate.

## Why it suits this product

| Property | Why it matters here |
|---|---|
| Features come from an existing layer | The base LLM does not change, which is the online learning layer's rule |
| Updates are exact and small | Each one is a natural step unit, and cheap to snapshot and roll back |
| Beliefs are explicit | Expected reward and uncertainty per action can be shown as they are, with no interpretation needed |
| Exploration is visible | The user can see when the bandit chose an action to learn about it, not because it looked best |
| It has a slow loop too | Retraining the layers that supply the features is ordinary fine-tuning, which the product already steps and records |

## Where a bandit can attach

There are three placements. The scope treats the first as the main one.

| Placement | What the bandit chooses | Example | Requirement |
|---|---|---|---|
| Head on a layer | An action defined by the user, from the features at that layer | Which of four reply styles to use; which label to assign; which candidate answer to return | ONL-9 to ONL-13 |
| Gate or router | Which path is taken inside a model or chain | Whether a newly added block is active for this input; which stage of a chain handles this request | ONL-15 |
| Tuner | Which adjustment to try next in a tuning study | Which learning rate and initialisation to try for a failing layer | Design question D14 |

In the first placement the bandit sits beside the model. It reads a layer and does not write to it. In the second it controls the model's path, so it goes through surgery like any structural change.

Choosing the next token from the whole vocabulary is not a target: tens of thousands of actions is far outside what this method handles well. Choosing among a few candidate continuations is possible.

## Anatomy

```mermaid
flowchart LR
    I[Input] --> M[LLM, frozen]
    M -->|state of chosen layer| T[Tap]
    T --> P[Projection, optional]
    P --> B[Bayesian linear model per action]
    B --> X[Exploration rule]
    X --> A[Action]
    A --> W((World))
    W -->|reward| B
    A --> L[(Decision log)]
    W --> L
```

| Part | What it is | What the user chooses |
|---|---|---|
| Tap | Where features are read | The layer, and how token positions are reduced to one vector: last token, average, or a named position |
| Projection | An optional step that shrinks the features | Whether to use one, and the width |
| Bayesian linear model | Per action: an expected weight for each feature, and how uncertain it is | The actions; how strongly it starts out assuming "no effect"; how noisy rewards are expected to be |
| Exploration rule | How beliefs become a choice | Thompson sampling, upper confidence bound, or none (always the best estimate) |
| Reward | The signal to learn from | Where it comes from: the API, a stream, or ratings in the playground. How long to wait for it. |
| Decision log | Every input, action, drawn value and reward | Retention |

The decoded-prediction view in [Seeing inside an LLM, layer by layer](llm-layer-view.md) helps pick the tap: it shows at which depth the model already holds the information the decision needs.

## Two speeds

**Fast: every reward.** The belief for the chosen action is updated exactly. This happens while the model is in use.

**Slow: now and then.** The linear model can only be as good as the features it is given. If rewards depend on something the tapped layer does not express well, the layers that supply the features can be fine-tuned to predict reward better. This is an ordinary training run on added layers or adapters, with the base model still frozen if the user wishes.

After the slow loop the old beliefs no longer match the new features. They are rebuilt by running the stored decisions through the changed layers. The rebuild is recorded on the timeline, with a snapshot before it, so it can be undone.

If nothing beneath the tap is ever retrained, the slow loop never runs and the bandit is purely a head on a frozen model. That is the simplest and safest setup, and the default.

## What the user sees

**At each decision**

| Per action | Meaning |
|---|---|
| Expected reward | The current best estimate |
| Uncertainty | How wide the plausible range is |
| Value drawn | What this action drew this time |
| Chosen | Which action won |
| Explored | Marked when the winner was not the action with the best estimate |

**At each update**

- The reward that arrived, and for which decision.
- How the chosen action's expected reward and uncertainty moved.
- Which features moved it most.

**Over time**

- Reward per decision, and its running average.
- How often each action is chosen.
- Uncertainty per action, shrinking as evidence builds.
- Share of decisions that were exploration.
- Estimated reward lost to exploration. This is an estimate: on live use, the reward of the actions not taken is never observed.

## Stepping

A bandit layer has two step units.

- **Decision**: one input arrives, features are read, values are drawn, an action is chosen.
- **Update**: one reward arrives and the beliefs change.

The two are not always adjacent. Rewards can be late, out of order or missing. Each decision carries an id and the reward is matched to it. Decisions still waiting for a reward are shown as pending, and expire after a time the user sets.

From a paused decision the user can drill into the LLM underneath with its own step units, as with any online learning layer.

## Snapshots, rollback and replay

The bandit's state is its beliefs for every action, its counts, the state of the random source used for drawing, and the decision log. All of it is part of the snapshot.

- Rolling back restores the beliefs to an earlier point without touching the model underneath.
- Replaying from a snapshot with the same inputs and rewards gives the same draws and the same choices. Without the random source in the snapshot this would not hold, which is why it is listed explicitly.

## Safety

| Control | Effect |
|---|---|
| Shadow mode | The bandit decides and learns, but its choice is not used. Its recommendations are compared with what was done. For trying a bandit before trusting it. |
| Default action | One action is always available as the fallback, and is used when the bandit is paused or suspended. |
| Exploration limit | A cap on the share of decisions that may be exploration. |
| Freeze | The bandit keeps choosing from its current beliefs but stops updating. |
| Forgetting | Older evidence counts for less, for conditions that change over time. Off by default. |
| Suspension | Learning stops, with an alert, when average reward falls by a set amount. |

## Size and cost

The belief for one action needs a square table as wide as the features. LLM layers are wide, so this is the number to watch.

| Feature width | Storage per action |
|---|---|
| 256 (after projection) | 0.5 MB |
| 768 | 4.7 MB |
| 2,048 | 34 MB |
| 4,096 | 134 MB |

These figures are for one table per action at double precision. Each update costs time in proportion to the same square.

So: with a small LLM and a handful of actions, the layer can be tapped directly. With a wide LLM or many actions, use a projection, or one shared model over features of both input and action. Which is offered first is design question D17.

## Limits to be honest about in the product

- **It assumes reward is close to linear in the features.** When that is false, the estimates and the uncertainty are both wrong. This is what the choice of tap and the slow loop are for.
- **Exploration means sometimes taking an action that looks worse.** Users must opt in knowingly, and shadow mode exists for when that is not acceptable.
- **It learns from one-step rewards.** A bandit does not work out which of several earlier choices earned a later reward. It is not reinforcement learning over a whole conversation. Learning over many steps, in an environment, is in [the gym](gym.md).
- **Beliefs go stale when features change.** After any retraining beneath the tap, a rebuild is required, and the product should refuse to keep using the old beliefs.
- **Missing rewards bias the result** if they are missing more often for some actions than others.
- **Reward lost to exploration can only be estimated.**

## Other kinds of online learning layer

The bandit is one kind. The contract every kind meets:

- say where it reads from and whether it writes back,
- produce an output or a decision,
- accept feedback and update,
- expose its state for inspection in a form a person can read, and
- capture and restore its state exactly.

Kinds planned under this contract:

| Kind | Learns by | Output |
|---|---|---|
| Gradient correction | Small gradient steps on feedback | An adjusted version of the model's output |
| Neural linear bandit | Exact Bayesian updates on rewards | A choice among actions |
| Others | Through the plugin interface | — |

## Requirements added by this note

Added to [02 — Requirements](../scope/02-requirements.md). ONL-8 (attach at any address) moves from P2 to P1, because tapping LLM layers depends on it.

| Id | Requirement | Priority |
|---|---|---|
| ONL-9 | Online learning layers come in kinds under one contract; gradient correction and neural linear bandit are built in | P1 |
| ONL-10 | Setting up a bandit: actions, tap, reward source, exploration rule | P1 |
| ONL-11 | Decision and update as steps, with per-action estimate, uncertainty, drawn value, choice and exploration mark | P1 |
| ONL-12 | Bandit state, including the random source and decision log, is in the snapshot; replay reproduces the choices | P1 |
| ONL-13 | Rebuild of beliefs after the layers beneath the tap are retrained, recorded on the timeline | P1 |
| ONL-14 | Shadow mode | P2 |
| ONL-15 | A bandit as a gate or router inside a model or chain | P2 |

## To confirm with the product owner

Recorded as assumption A12 in [06 — Open questions and risks](../scope/06-open-questions.md):

- **What the actions are.** Assumed: a small set defined by the user, such as reply styles, labels, candidate answers or routes. Not the whole vocabulary.
- **Where the reward comes from.** Assumed: supplied from outside, through the API, a stream, or ratings in the playground.
- **The main placement.** Assumed: a head beside the model that reads a layer. Gating and routing come second; the tuner is a design choice for later.

## Open design points

- How beliefs are kept affordable at LLM widths (design question D17).
- Whether reward noise is fixed by the user or learned.
- How the slow loop is triggered: by the user, on a schedule, or when the estimates stop improving.
- Whether stored decisions keep the features or only the inputs. Features are cheaper to rebuild from but are invalid after retraining; inputs are always valid but cost a pass through the LLM each.
- How to evaluate a different exploration rule or tap against the decision log without running it live.
- Whether several bandits can read the same tap and share the cost of the pass through the LLM.

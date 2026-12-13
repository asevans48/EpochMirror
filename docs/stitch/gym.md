# Stitch prompts to add: the gym

Status: Draft
Last updated: 2026-12-12

The prompts added for the gym (reinforcement learning, environments and Markov chains), on their own, for pasting into a Stitch project that already holds the earlier screens.

Nothing has been taken out of [the main Stitch prompts](../design/stitch-prompts.md). That file holds every prompt, including these. The new screens and the refinement prompts below are exact copies; if one is edited, edit it there and copy it here again. The three updates in part 1 exist only in this file, because only a project made before the change needs them.

Each prompt is under 5,000 characters. Paste one at a time.

## Order

Paste [home, repositories, sign-in and sessions](home-and-sign-in.md) first if that has not been done. Its first update rewrites the navigation rail without the Gym, so it must come before update A here, not after.

| Step | What to paste | Why |
|---|---|---|
| 1 | Update A | The new screens say "keep the navigation rail, with Gym selected". The existing project has no Gym entry yet. |
| 2 | Prompts 63 to 73 | The eleven new screens. Any order works; the order in the table below follows the workflow. |
| 3 | Updates B and C | A rule group and a count on existing screens. Small; can be left until last or skipped. |
| 4 | The six refinement prompts, as wanted | Other states of the new screens |

Do not paste prompt 1 again into the existing project. It has changed in the main file (Gym in the rail), but pasting it again would produce a second workspace screen. Update A makes the same change to the screen that is already there.

Prompts 64, 69, 70 and 71 are workspace screens for an agent. They describe their own top bar, so they do not depend on which workspace screen is selected when they are pasted.

## Part 1 — Updates to screens already in the project

Stitch may change only the screen that is selected when a prompt is pasted. If the rail is still the old one on some screen afterwards, select that screen and paste update A again.

### Update A — Navigation rail: the Gym

```
On the main workspace of EpochMirror, update the slim navigation rail at the far left. Add a Gym icon after Playground, so the rail reads from the top: Home, Dashboard, Runs, Workspace, Playground, Gym, Evaluation, Data, Registry, Compute, Pipelines, Billing, Settings. Keep Workspace selected and keep the user's avatar at the foot of the rail. Use this rail on every screen of the app from now on. Change nothing else.
```

### Update B — Health rules: a new group of rules

```
On the Health rules and limits screen, in the left list of rule groups, add a new entry "Agents in environments 10" between "Bandit layers 7" and "Pipelines 8". Change nothing else.
```

### Update C — Assistant settings: the count of health rules indexed

```
On Settings, Assistant, the tab "Agents and documentation", in the card "What is indexed", change the Health rules row so that it reads "Health rules, 99, 1.4". Change nothing else.
```

## Part 2 — New screens

In the order of the workflow "Train an agent in an environment": start small, then bring in an environment, then train and look inside.

| Prompt | Screen | Shows |
|---|---|---|
| 63 | Gym: environments, Markov chains and agents | The library, and what each environment can promise |
| 65 | Markov chain: build, step, exact results | Markov chains |
| 66 | Grid world: values and policy on the states | Exact answers, and a learned table against them; stochastic against deterministic |
| 72 | Register an environment and its checks | Bringing in an environment through the Gymnasium interface |
| 67 | New agent | Method, the model to approximate with (created or brought in), seeds |
| 68 | Training an agent across seeds | Return with its spread, against baselines |
| 64 | An agent paused at a timestep | Observation, every action rated, the choice, the reward |
| 70 | An episode, and reward pushed back through it | The backward pass, one timestep at a time |
| 71 | What else could have happened | Rewind, a different action, a new draw, the spread of outcomes |
| 69 | The model inside an agent | Function approximation: an ordinary model, with a frozen body brought in |
| 73 | Play: watch an agent and take over | The gym's counterpart to predictions and chat |

The numbers are the same as in the main file. The prompts follow in number order.

### Prompt 63 — Gym: environments, Markov chains and agents

```
Add a new screen to EpochMirror in the same style: the Gym, where a team works on reinforcement learning. It holds environments (the worlds an agent acts in), Markov chains, and agents (learners that act and improve from reward). Keep the navigation rail, with Gym selected, and the top bar with the bell and the question box. Status is always an icon and a word, never colour alone.

Header: the title "Gym", tabs "All" (selected), "Environments 6", "Markov chains 1", "Agents 4", a search field, and on the right three buttons: "New agent" (primary), "Bring in an environment", "New chain or grid".

Four stat tiles: "Environments 6", with the small line "4 brought in, 2 built as tables"; "Markov chains 1"; "Agents 4"; "Running now 2".

Section "Environments": a table with columns Name, Kind, Observations, Actions, Outcome, Replay, Rewind, Used by.
- "CartPole-v1 · version 2" · Brought in · "4 numbers" · "2 choices" · tag "Deterministic" · green tick "Exact" · "Any timestep" · "2 agents"
- "Pendulum-v1 · version 1" · Brought in · "3 numbers" · "1 number, −2 to 2" · "Deterministic" · "Exact" · "Any timestep" · "1 agent"
- "LunarLander-v3 · version 1" · Brought in · "8 numbers" · "4 choices" · "Deterministic" · "Exact" · "Any timestep, by repeating actions" · "none yet"
- "warehouse-sim · version 4" · Our own code · "12 numbers" · "5 choices" · tag "Stochastic" · amber icon "Not promised" · amber icon "Episode starts only" · "none yet"
- "ice-grid-4x4, slippery · version 3" · Built as a table · "16 states" · "4 choices" · "Stochastic" · "Exact" · "Any timestep" · "1 agent"
- "ice-grid-4x4, no slip · version 3" · Built as a table · "16 states" · "4 choices" · "Deterministic" · "Exact" · "Any timestep" · "none yet"
The fourth row is hovered, with a tooltip: "This environment gave different results from the same seed and cannot save its state. Runs in it can be rewound to the start of an episode only."

Section "Markov chains": one row. "customer-states · version 2" · "3 states" · "1 cannot be left" · a tag "has rewards" · "Open".

Section "Agents": a table with columns Name, Method, Environment, Model inside, Policy, Seeds, Evaluation return, Against, Health.
- "dqn-cartpole" · Deep Q-network · CartPole-v1 · "MLP 4→64→64→2" · "Deterministic, explores by chance" · "5" · "412 ± 63" · "random 22 · best possible 500" · green tick "Healthy"
- "ppo-cartpole" · Proximal policy optimisation · CartPole-v1 · "MLP, policy and value" · "Stochastic" · "5" · "487 ± 14" · "random 22 · best possible 500" · "Healthy"
- "td3-pendulum" · Deterministic policy gradient, twin critic · Pendulum-v1 · "MLP, policy and 2 values" · "Deterministic, explores by noise" · "5" · "−152 ± 23" · "random −1,220" · a small spinner and "Training, seed 4 of 5"
- "q-ice-grid" · Q-learning · ice-grid-4x4, slippery · "Table, 16 by 4" · "Deterministic, explores by chance" · "3" · "reaches the goal 74%" · "random 1% · best possible 82%" · amber icon "Warning: stopped exploring early"
Monospace for every number. Each row has "Open", "Play" and "New run".

A grey footer line: "Evaluation return is the average over evaluation episodes with exploration off, shown with its spread across seeds."
```

### Prompt 64 — An agent paused at a timestep

```
Add a new screen to EpochMirror in the same style: the workspace for a reinforcement learning agent, paused at one timestep. The agent is dqn-cartpole, learning to balance a pole on a cart. Keep the navigation rail, with Workspace selected, and the same top bar layout as the main workspace.

Top bar: run selector "dqn-cartpole · training · seed 3 of 5" with an amber pill "Paused" and a chip "local · cpu". Transport controls Resume, Pause, Step, Stop. A "Step by" control with Phase, Timestep (selected), Episode, Update, Iteration. Position readout in monospace: "Step 31,400 · Episode 214 · Timestep 87 · Act". Buttons "Snapshot" and "Rewind", and beside them a grey chip "Rewind: any timestep". Then the bell and the question box.

Left panel, 240px:
- "Seeds": five rows, "seed 1 · completed", "seed 2 · completed", "seed 3 · paused" (selected), "seed 4 · queued", "seed 5 · queued".
- "Breakpoints": "episode cut short by the time limit", "pole angle beyond 0.15", "surprise above 5", and an "Add breakpoint" link.

Centre panel, with tabs "Environment" (selected) and "Model inside".
- A large frame showing the environment: a simple side view of a cart on a track with a pole leaning slightly left. Under it the caption "CartPole-v1 · version 2 · deterministic".
- Under the frame, a strip of five phases joined by arrows: Observe (done, filled), Act (current, teal outline, tag "paused here"), Environment step, Store, Learn (dimmed).
- Under that, "This episode": a thin horizontal strip of 87 small ticks, one per timestep, each with a reward of +1, the last one teal.

Right panel, 360px, titled "Timestep 87":
- "Observation": four rows in monospace. "cart position 0.21", "cart velocity 0.48", "pole angle −0.037", "pole angular velocity −0.31".
- "Actions, as the agent rates them": two horizontal bars from a common baseline. "push left 41.2", "push right 43.8". Push right is marked with a teal tick and the words "chosen · the agent's best". A grey line: "Exploration: 5% chance of a random action. Not used this time."
- "Value expected from here: 43.8", and in grey "the most possible is 100.0".
- "Reward so far this episode: 86".
- "Ended: no · Cut short: no", as two separate lines.
- Buttons: "Try the other action" and "Draw again". "Draw again" is disabled with the tooltip "This environment is deterministic. Only the exploration draw can change."

Bottom panel, 200px, "Timeline":
- A horizontal track of environment steps from 0 to 50,000 with a thin curve of evaluation return along it and two dashed reference lines labelled "random 22" and "best possible 500".
- A teal playhead at 31,400.
- Diamond snapshot markers at 10,000, 20,000 and 30,000.
- At 30,000 a violet branch forks off, labelled "branch: pushed left at timestep 87".
```

### Prompt 65 — Markov chain: build, step, exact results

```
Add a new screen to EpochMirror in the same style: a Markov chain, built by hand, stepped, and analysed. The chain models customers month by month. Keep the navigation rail, with Gym selected. Status is always an icon and a word.

Breadcrumb "Gym / Markov chains / customer-states". Header: "customer-states · version 2", a green tick and the words "Every row adds up to 1", and tabs "Chain" (selected), "Rewards", "Make it an environment". Buttons "Step", "Sample 100 paths", "Save version".

Left, 38%: "States and moves", shown two ways.
- A diagram of three round nodes, "Active", "At risk" and "Churned", with curved arrows between them, each arrow labelled with its probability in monospace. Active has a loop 0.90, an arrow to At risk 0.08 and to Churned 0.02. At risk has an arrow to Active 0.30, a loop 0.50, and an arrow to Churned 0.20. Churned has only a loop 1.00 and a small lock icon with the words "cannot be left". Active is the current state, with a teal outline.
- Under it, the same as an editable table, rows "from" and columns "to": Active 0.90, 0.08, 0.02; At risk 0.30, 0.50, 0.20; Churned 0, 0, 1.00. A last column "Row total" reads 1.00 on each row with a green tick.

Centre, 34%: "Stepping from Active".
- A control: "Start in: Active", "Step 12 of 24", with Step and Back buttons.
- "Probability of being in each state after 12 months": three horizontal bars from a common baseline with values in monospace: "Active 0.50", "At risk 0.09", "Churned 0.41".
- A chart "Over 24 months": three lines on one vertical scale from 0 to 1, months 0 to 24 across. Active falls from 1.00 to 0.28, Churned rises from 0 to 0.67, At risk stays low and ends at 0.05. Each line is labelled at its right end. A vertical marker at month 12. A small "table" toggle in the corner.
- "One sampled customer": a strip of 12 small squares lettered A A A R A A A A R R C C, with the grey caption "one draw, seed 7. Sample 100 to see the spread."

Right, 28%: a card "Exact results" with a small tag "Exact, not sampled".
- "Cannot be left: Churned"
- "In the long run: every customer is in Churned"
- "Expected months until Churned: from Active 22.3 · from At risk 15.4"
- "Which states reach which": a tiny three by three grid of ticks.
Under it a card "With rewards", greyed until the Rewards tab is used, showing: "Reward each month: Active 40 · At risk 15 · Churned 0", "Discount 0.95", and "Value: Active 406.5 · At risk 249.2 · Churned 0".

Also design, as a second frame, the table being edited with a mistake: the At risk row reads 0.30, 0.50, 0.15, its row total reads 0.95 with a red icon and the words "Does not add up to 1", the Step and Sample buttons are disabled, and a notice reads "Fix the At risk row before this chain can run."
```

### Prompt 66 — Grid world: values and policy on the states

```
Add a new screen to EpochMirror in the same style: a small grid world in the Gym, solved exactly and then learned by an agent. The grid is four by four squares of ice with four holes and a goal. On the slippery version the agent moves the way it chose only one time in three, and slips sideways otherwise. Keep the navigation rail, with Gym selected. Status is always an icon and a word.

Breadcrumb "Gym / Environments / ice-grid-4x4, slippery". Header: "ice-grid-4x4, slippery · version 3", tags "Built as a table", "Stochastic", "Rewind: any timestep". A segmented control "Slippery" (selected) / "No slip". Tabs "Solve exactly" (selected), "Learn from experience", "Edit grid".

Frame 1, "Solve exactly".

Top strip: "Method: value iteration", "Discount 0.99", transport buttons, a "Step by" control with "Sweep" selected, and the readout "Converged after 438 sweeps · largest change in the last sweep below 0.00000001".

Left, 55%: the grid, drawn large, four by four. Each ordinary square shows a value in monospace and an arrow for the best action. Squares are shaded in one colour from light for low to dark for high, and the number is always written. Holes are dark with the word "hole". The goal is marked "goal".
Row 1: 0.542 left (marked "start") · 0.499 up · 0.471 up · 0.457 up
Row 2: 0.558 left · hole · 0.358 left · hole
Row 3: 0.592 up · 0.643 down · 0.615 left · hole
Row 4: hole · 0.742 right · 0.863 down · goal
A grey caption: "On ice the best move is often away from a hole, not towards the goal."

Right, 45%:
- A card "What this means": "Value of the start: 0.542", "The best policy reaches the goal 82% of the time", "A random policy reaches it 1% of the time".
- A chart "Largest change by sweep": one line falling steeply and then flattening, sweeps 1 to 438 across, with a "table" toggle.
- A card "Without slipping", small: "Value of the start 0.951 · goal always reached, in 6 moves", with a link "Compare the two grids".

Frame 2, "Learn from experience". The same grid, now showing the table of an agent, q-ice-grid, paused at a timestep.
Top strip: "Method: Q-learning", "Seed 2 of 3", "Step by: Timestep", readout "Episode 1,840 · Timestep 6".
The grid shows learned values and arrows. One square, row 3 column 2, is highlighted in teal with a small label "changed this step: down 0.612 → 0.618". A small marker shows the agent in that square.
Right: a table "Learned against exact", columns State, Learned, Exact, Error, six rows, the first "start · 0.497 · 0.542 · −0.045" and the highlighted one "row 3, column 2 · 0.618 · 0.643 · −0.025". Under it: "Reaches the goal in 74% of evaluation episodes · best possible 82% · random 1%". And an amber icon with the words "Warning: stopped exploring early".
```

### Prompt 67 — New agent

```
Add a new screen to EpochMirror in the same style: the "New agent" form in the Gym, shown as one page with five numbered sections and a summary on the right. Keep the navigation rail, with Gym selected. Status is always an icon and a word.

Breadcrumb "Gym / New agent". Title "New agent", name field "dqn-cartpole".

Section 1, "Environment": a selected card "CartPole-v1 · version 2 · brought in" with chips "4 numbers in", "2 choices out", "Deterministic", "Replay: exact", "Rewind: any timestep", and a "Change" link.

Section 2, "Method": a list in four groups, each row with a name and small tags.
- "When the probabilities are known": Policy iteration, Value iteration. Greyed, with the note "needs an environment built as a table".
- "Values": "Q-learning" (greyed, "needs a finite environment"), "Deep Q-network" (selected), tags "discrete actions", "replay buffer".
- "Stochastic policies": REINFORCE, Advantage actor-critic, Proximal policy optimisation.
- "Deterministic policies": "Deterministic policy gradient" and "its twin-critic refinement", greyed, "need continuous actions".

Section 3, "Model to approximate with", two tabs: "Create" (selected) and "Bring in from the registry".
Create: three option cards. "Table", greyed, "observations are continuous". "Linear, on features", with a dropdown "tile coding". "Neural network" (selected), with fields "MLP", "hidden layers 64, 64", and a small diagram "4 → 64 → 64 → 2". A grey line: "This is an ordinary model. You can inspect, freeze and operate on it like any other."
Also show the second tab's content beneath as a collapsed preview: two rows, "cartpole-body version 1 · fits · body will be frozen, a new value head added" with a green tick, and "mlp-churn version 2 · does not fit: expects 32 inputs, this environment gives 4" with a red icon.

Section 4, "Exploring and learning": fields "Exploration: random action with chance 1.0 falling to 0.05 over 10,000 steps", "Discount 0.99", "Replay buffer 50,000", "Learning rate 0.0005", "Update the copy every 500 steps".

Section 5, "How long and how often": "Train for 50,000 environment steps", "Evaluate every 2,500 steps, on 10 episodes, exploration off", "Seeds: 5" with the seed numbers 1 to 5 as chips, and a grey line "Fewer than 3 seeds cannot be compared with another agent."

Right column, 340px, a sticky card "What you will get":
- "Environment: deterministic"
- "Policy: deterministic, explores by chance"
- "The run: repeats exactly from its seeds", with a green tick
- "Rewind: to any timestep"
- "Opens stepping by: episode"
- "Baselines: random policy, run automatically"
- "Where: local · cpu"
- "Estimate: about 6 min a seed · no charge"
A primary button "Start 5 runs" and a secondary "Save without starting".
```

### Prompt 68 — Training an agent across seeds

```
Add a new screen to EpochMirror in the same style: the training results of one agent, dqn-cartpole, across five seeds. Keep the navigation rail, with Gym selected. Chart rules: one vertical scale per chart, no pies or dials, status as an icon and a word, and a small "table" toggle on every chart.

Breadcrumb "Gym / Agents / dqn-cartpole". Header: "dqn-cartpole · Deep Q-network · CartPole-v1 version 2", a green tick and the word "Healthy". Controls on the right: "Across: environment steps" (selected), "episodes", "time"; "Show: middle and spread" (selected), "each seed"; buttons "Evaluate now", "Play", "Register version".

Five stat tiles: "Evaluation return 412 ± 63", with the small line "5 seeds, exploration off"; "Random policy 22"; "Best possible 500"; "Steps 50,000 of 50,000, each seed"; "Value expected against received +1.5%", with the small line "slightly high".

Row 1, two charts.
- Left, 60%: "Evaluation return". Environment steps 0 to 50,000 across, return 0 to 500 up. One teal line for the middle of the five seeds, rising from about 22 to 412, with a lighter band around it for the spread, wide in the middle of training and narrower at the end. Two dashed horizontal reference lines, labelled at the right: "random 22" and "best possible 500". Diamond markers on the horizontal axis at each evaluation.
- Right, 40%: "Exploration". The same horizontal axis. One line: the chance of a random action, falling straight from 1.0 at step 0 to 0.05 at step 10,000, then flat.

Row 2, two charts.
- Left: "Value expected against return received", on one vertical scale from 0 to 100. Two lines labelled at their ends: "expected" and "received". They start far apart and come together, ending at 96.2 and 94.8. A dashed line at 100.0 labelled "the most possible".
- Right: "Loss", one line, noisy, falling then level.

Below, a table "Seeds" with columns Seed, Final evaluation return, Best, Steps, Status:
- 1 · 500 · 500 · 50,000 · green tick "Completed"
- 2 · 441 · 478 · 50,000 · "Completed"
- 3 · 330 · 402 · 50,000 · "Completed"
- 4 · 402 · 431 · 50,000 · "Completed"
- 5 · 387 · 440 · 50,000 · "Completed"
A footer row: "Middle 412 · spread 63". Each row has an "Open" link.

Under it, a card "Against another agent": "ppo-cartpole · 487 ± 14 · 5 seeds", and the line, with a green tick, "The difference is larger than the spread of either. Enough to tell." A grey note: "A comparison on fewer than 3 seeds each is marked as not enough to tell."
```

### Prompt 69 — The model inside an agent

```
Add a new screen to EpochMirror in the same style: the workspace for the agent dqn-cartpole with the centre tab "Model inside" selected. It shows that the function approximator inside an agent is an ordinary model: it has layers, they can be inspected, frozen and replaced. Keep the navigation rail, with Workspace selected, and the top bar of the agent workspace, paused at "Step 31,400 · Episode 214 · Timestep 87 · Act · Layer 2 of 3".

Centre panel, tabs "Environment" and "Model inside" (selected). A vertical model graph, top to bottom:
observation (4 numbers) → body_1 Linear 4→64 → relu_1 → body_2 Linear 64→64 → relu_2 → value_head Linear 64→2 → "choose the largest".
Each node is a compact card with its name, type, output shape and parameter count. body_1 and body_2 carry a small lock icon and a grey tag "brought in from cartpole-body version 1 · frozen". value_head has a violet "new" tag. body_2 is the current position: teal outline and "paused here". The last node, "choose the largest", shows two small numbers, 41.2 and 43.8, with 43.8 ticked.
Above the graph a grey line: "Acting is a forward pass. Step it by layer like any prediction."

To the left of the graph, a narrow card "Models in this agent": "q-network" (selected), and "q-network, slow copy · updated 400 steps ago", with a link "Compare the two".

Right panel, 360px, tabs "Inspect" (selected) and "Approximation".
Inspect shows the selected node: the address "dqn-cartpole/q-network/body_2" in monospace; tabs Activations (selected), Weights, Gradients; a stats grid "shape [64], mean 0.31, std 0.42, norm 4.2, zero 38%, NaN 0"; a histogram; and buttons "Add watch", "Set breakpoint", "Unfreeze", "Replace head".

Also design, as a second frame, the right panel with "Approximation" selected. Title "Is the approximation any good?"
- A chart "Value expected against return received, last 10 evaluation episodes": timesteps across, one vertical scale from 0 to 100, two lines labelled at their ends, "expected" and "received", close together through most of the episode and separating near the end. A dashed line at 100.0 labelled "the most possible".
- Three lines of figures in monospace: "Expected, on average 96.2", "Received, on average 94.8", "Overestimates by 1.5%".
- A green tick and the words "Healthy: no value beyond the most possible".
- A grey note: "This environment is too large to compute exact values. In a small environment the learned value of every state is shown beside the exact one."
- A "table" toggle.
```

### Prompt 70 — An episode, and reward pushed back through it

```
Add a new screen to EpochMirror in the same style: one episode of an agent, opened, showing how a reward at the end is passed back to the steps that led to it. The environment is ice-grid-4x4, slippery: the agent moves the way it chose one time in three and slips sideways otherwise. Keep the navigation rail, with Workspace selected. Status is always an icon and a word.

Top bar: run selector "mc-ice-grid · training · seed 1 of 3" with an amber pill "Paused". "Step by" control with Timestep, Episode, "Backward pass" (selected). Readout: "Episode 312 · ended at the goal · backward pass at timestep 6 of 9".

Left, 30%: the four by four grid, drawn small, with the path of this episode as a line through the squares, numbered 1 to 9, ending on the goal. Where the agent slipped, the segment is dashed. Under it: "Ended: yes, at the goal · Cut short: no", "Reward 1 · Discount 0.99", and "Slipped on 5 of 9 moves".

Centre, 45%: a table "Episode 312", one row per timestep, with columns Timestep, Square, Chose, Moved, Reward, Return from here. The Return column is being filled in from the bottom up: rows 9, 8, 7 and 6 show a number, rows 5 to 1 show a grey dash. Row 6 is highlighted in teal with the tag "computing now".
1 · row 1, column 1 · left · left, into the wall · 0 · —
2 · row 1, column 1 · left · slipped up, into the wall · 0 · —
3 · row 1, column 1 · left · slipped down · 0 · —
4 · row 2, column 1 · left · left, into the wall · 0 · —
5 · row 2, column 1 · left · slipped down · 0 · —
6 · row 3, column 1 · up · slipped right · 0 · 0.970
7 · row 3, column 2 · down · down · 0 · 0.980
8 · row 4, column 2 · right · right · 0 · 0.990
9 · row 4, column 3 · down · slipped right, to the goal · 1 · 1.000
Slipped moves carry a small amber icon and the word "slipped". An arrow runs up the right edge of the Return column labelled "reward pushed back, one timestep at a time".

Under the table, a small chart "Reward and return by timestep", as two separate small panels on a shared horizontal axis, not one chart with two scales: bars for reward (one bar, at timestep 9), and a line for return, drawn only from timestep 6 to 9.

Right, 25%: a card "What this step changes".
- "Square: row 3, column 1"
- "Return from here: 0.970"
- "Value before: 0.561"
- "Value after: 0.565"
- "Change: +0.004"
- A grey line: "The agent now thinks slightly better of this square."
Buttons "Step back one timestep" (primary), "Run the pass to the start", "Open this timestep".
```

### Prompt 71 — What else could have happened

```
Add a new screen to EpochMirror in the same style: the workspace for an agent rewound to one timestep, with a panel that shows what else could have happened from there. The environment is ice-grid-4x4, slippery, built as a table, so exact probabilities are known. Keep the navigation rail, with Workspace selected. Status is always an icon and a word.

Top bar: run selector "q-ice-grid · training · seed 2 of 3" with an amber pill "Paused" and a violet chip "rewound to timestep 7". Readout: "Episode 1,840 · Timestep 7 · Act". A grey chip "Rewind: any timestep".

Left, 34%: the four by four grid with the agent in the square at row 3, column 2. Three neighbouring squares are outlined, each with a label: below, "0.33 · value 0.742"; left, "0.33 · value 0.592"; right, "0.33 · value 0.615". An arrow from the agent points down with the label "chose down". A caption: "Exact: this environment was built as a table."

Centre, 36%: a card "From here", with three tabs: "A different action" (selected), "Draw again", "Play it out".

A different action: a table with columns Action, Value, Lands on, Reaches the goal.
- "down" with a teal tick "chosen" · 0.643 · "below, left or right" · "82%"
- "left" · 0.440 · "left, below, or the hole above" · "57%"
- "right" · 0.448 · "right, below, or the hole above" · "55%"
- "up" · 0.398 · "left, right, or the hole above" · "53%"
Each row has a button "Branch here". A grey line: "Reaches the goal: this action now, then the best policy."

Under the table, show the other two tabs' content as two small collapsed previews:
- "Draw again": "Keep the action down. Let the ice decide again." with a button "Draw", and a strip of the last three draws: "below", "left", "below".
- "Play it out": "1,000 play-outs from this square, following the agent's policy", a bar reading "reached the goal 811 · fell in a hole 189", and in grey "exact figure 82%".

Right, 30%: "Branches from this timestep", a small tree on the timeline in violet.
- "main · chose down · landed below · reached the goal in 3 more moves", with a green tick.
- "branch: chose right · landed on the hole above · episode ended", with a red icon and the word "Fell".
- "branch: chose down, drew again · landed left · reached the goal in 6 more moves", with a green tick.
Each has "Open" and "Compare with main". Under the tree: "All three share the same seeds up to timestep 7."

Bottom panel, 160px, "Timeline": a track of this episode's timesteps 1 to 10 with the playhead at 7, and the two branches forking off below it in violet.
```

### Prompt 72 — Register an environment and its checks

```
Add a new screen to EpochMirror in the same style: bringing an environment into the Gym and seeing what it can promise. Keep the navigation rail, with Gym selected. Status is always an icon and a word.

Breadcrumb "Gym / Bring in an environment". Title "Bring in an environment". A grey line: "An environment's code runs on a runner, never on the server."

Left column, 45%: the form.
- "Where it comes from": three option cards, "By id, from an installed package" (selected), "Our own code, from a repository", "Build as a table instead".
- A field "Id" reading "LunarLander-v3", with a green tick and the words "Found in the image env-gym-1".
- "Settings": two rows, "continuous: false", "gravity: −10.0".
- "Wrappers", an ordered list with drag handles and switches: "Time limit · 1,000 steps" (on, with a lock: "set by the environment"), "Scale rewards · divide by 100" (on), "Normalise observations" (off), "Stack frames" (off), "Repeat actions" (off), "Record episodes" (off). A grey line: "Wrappers are part of the version. Two runs compare only if they used the same ones."
- A field "Name in the Gym: LunarLander-v3" and "Project: control".
- Buttons "Run the checks again" and "Register version 1" (primary).

Right column, 55%: a card "Checks", each row with an icon, a word and a detail.
- "Observations" · green tick "Read" · "8 numbers"
- "Actions" · green tick "Read" · "4 choices: nothing, left engine, main engine, right engine"
- "Reward range" · grey icon "Not declared" · "values cannot be checked against a ceiling"
- "Same seed, same actions, same result" · green tick "Yes" · "3 runs of 1,000 steps matched exactly"
- "State can be saved and put back" · amber icon "No" · "the environment offers no way to copy its state"
- "Draws a frame" · green tick "Yes" · "600 by 400"
- "Time for one step" · green tick "Measured" · "0.4 ms on local · cpu"

Under it, a card "What this means for your runs", with larger text:
- "Outcome: deterministic"
- "Replay: exact", with a green tick
- "Rewind: to any timestep, by repeating the episode's actions from its seed. About 0.4 seconds for a full episode.", with an amber icon and the words "slower than a saved state"
- "Frames: shown at every timestep"
- "Agents that fit: methods for discrete actions"

A grey note at the foot: "These results are kept with the version and shown on every run that uses it. If the environment later behaves differently, the run is flagged."

Also design, as a second frame, the checks card for an environment that fails two checks, "warehouse-sim": "Same seed, same actions, same result" with a red icon and "No: differed at step 212", "State can be saved and put back" with an amber icon "No", and the meaning card reading "Replay: not promised" and "Rewind: to the start of an episode only".
```

### Prompt 73 — Play: watch an agent and take over

```
Add a new screen to EpochMirror in the same style: the Playground showing an agent from the Gym playing in its environment. The user can watch, step, and take over. Keep the navigation rail, with Playground selected, and the top bar with the bell and the question box. Status is always an icon and a word.

Header: a selector "ppo-cartpole · version 2 · seed 1", a chip "CartPole-v1 · version 2", and tabs "Predict", "Chat" (both greyed, not available for an agent) and "Play" (selected).

Centre, 55%: a large frame showing the cart and pole, nearly upright. Under the frame, a control bar: Play (shown as Pause, since it is playing), "Step one timestep", "Restart episode", a speed control "1×", and a segmented control "Actions: Most likely" / "Sampled" with "Sampled" selected. To the right, a prominent button "Take over" with the hint "then use the left and right arrow keys".
Under the control bar, a thin strip of this episode's timesteps so far, 163 ticks, with three ticks marked amber and a legend "sampled the less likely action".

Right, 45%, three stacked cards.

Card "Now · timestep 163":
- "Observation": four numbers in monospace.
- "Actions, as the policy rates them": two bars from a common baseline, "push left 0.34" and "push right 0.66". Push right has a teal tick and the word "taken".
- "Value expected from here 97.1".
- "Return so far 162".
- A grey line: "This policy is stochastic. With Most likely, it always takes the higher bar."

Card "Episodes this session": a table with columns Episode, Who played, Actions, Return, How it stopped.
- 1 · Agent · Most likely · 500 · "Cut short at the time limit", with a grey clock icon
- 2 · Agent · Sampled · 500 · "Cut short at the time limit"
- 3 · Agent, then you from timestep 240 · Sampled · 287 · "Ended: the pole fell", with a red icon
- 4 · Agent · Sampled · "162 so far" · "Playing"
A grey line: "Cut short is not the same as ended. 500 is this environment's time limit."

Card "Compare": a link "Play two agents side by side" and a row "dqn-cartpole · version 1 · seed 1" with a button "Add".

Also design, as a second frame, the same screen after "Take over": the frame has a teal border and the label "You are playing", the Actions control is replaced by two large buttons "Push left" and "Push right" with arrow-key hints, the policy's two bars are still shown with the caption "what the agent would do", and a button "Hand back to the agent".
```

## Part 3 — Refinement prompts

Use one at a time, after the screens in part 2 exist.

```
On the agent workspace, show an agent with a stochastic policy at a timestep: in the right panel the two bars read "push left 0.34" and "push right 0.66" and are labelled "probability", push left is marked "chosen · sampled, not the most likely" with an amber dot, and both buttons "Try the other action" and "Draw again" are enabled.
```

```
On the agent workspace, show an agent with a deterministic policy and continuous actions, td3-pendulum: in place of the action bars, one horizontal scale from −2 to 2 with three markers, "the policy's action −0.82", "exploration noise +0.11" and "applied −0.71", and a switch "Exploration noise" turned on. The frame shows a pendulum.
```

```
On the agent workspace, show a run in an environment that can be rewound only to the start of an episode: the chip beside Rewind reads "Rewind: episode starts only" with an amber icon, the timeline's snapshot markers sit only at episode boundaries, and a tooltip reads "This environment cannot save its state and does not repeat from a seed. The agent's model can still be rewound to any snapshot."
```

```
On the training results of an agent, show a seed group whose seeds disagree: the band around the middle line is very wide, the header status reads "Warning: seeds disagree" with an amber icon, the seeds table shows final returns 500, 96, 441, 58 and 402, and the comparison card reads "Not enough to tell" with a grey icon.
```

```
On the grid world screen, switch the control to "No slip": the same grid with values rising steadily towards the goal, the start reading 0.951, every arrow pointing along a shortest safe path, the tag "Deterministic", and the card reading "The goal is always reached, in 6 moves".
```

```
On the Markov chain screen, show the "Rewards" tab: beside each state in the diagram a small field for its reward (40, 15, 0), a discount field reading 0.95, and each node now showing its value in monospace under its name (406.5, 249.2, 0), with the tag "Exact, not sampled".
```

## What to check in the results

- **"Agent" here is a learner in an environment.** If Stitch draws the assistant's sparkle icon on one, or mixes the two, correct it.
- **Status is an icon and a word**, never colour alone. A grid of values has the number written in every square as well as the shading.
- **One vertical scale per chart.** Return and episode length, or reward and return, are separate charts (prompts 68 and 70).
- **Return across seeds is one line with a band**, not five lines (prompt 68).
- **"Ended" and "cut short" stay separate** wherever an episode's ending is shown (prompts 64, 70, 73).
- **The calculated figures agree.** Prompts 65, 66, 70 and 71 use the worked examples in [The gym](../design/gym.md): the chain's 0.50, 0.09 and 0.41 after 12 months; the grid's start value of 0.542 and 82% to the goal; the returns 1.000, 0.990, 0.980, 0.970 down the episode; the values 0.742, 0.592 and 0.615 around one square. Prompts 66 and 71 show the same grid.
- **The sample figures agree.** The five seeds in prompt 68 average to its 412, and prompt 63 shows the same agents and returns. The largest possible value is 100.0 in prompts 64, 68 and 69.
- The frames of the cart and pole are placeholders for what the environment itself draws.

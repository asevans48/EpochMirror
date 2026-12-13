# Stitch prompts for the EpochMirror frontend

Status: Draft
Last updated: 2026-12-12

Prompts for generating the first visual designs of the React frontend in Google Stitch. The screens follow the features in [frontend/README.md](../../frontend/README.md) and the terms in [04 — Glossary](../scope/04-glossary.md).

## How to use

1. Start a new Stitch project in web (desktop) mode.
2. Paste prompt 1 on its own. It sets the product, the visual style and the main screen.
3. Paste prompts 2 to 107 one at a time, in the same project, so each new screen inherits the style. The order does not matter after prompt 1. The coverage table below says which screen each prompt produces.
4. Use the refinement prompts at the end to adjust one thing at a time.

Stitch tends to drop components from long prompts, so each prompt covers one screen and stays under 5,000 characters. If a region comes out wrong, fix it with a short follow-up that names the region, and leave the rest of the screen alone.

The sample content (model names, numbers, layer names) is deliberate. Realistic content gives a more useful design than placeholders. Keep it when editing.

Prompt numbers are stable. New prompts are added at the end, so a number already pasted into Stitch keeps its meaning.

## Coverage

Every frontend feature and every primary workflow in [01 — Scope](../scope/01-scope.md) has at least one prompt.

| Prompt | Screen | Frontend feature | Roadmap phase |
|---|---|---|---|
| 1 | Main workspace, neural network paused at a layer | workspace, graph, inspector, timeline | 1 and 2 |
| 2 | Timeline and lineage | timeline | 2 |
| 3 | LLM stepped token by token | workspace, graph, inspector | Model 2 |
| 4 | Two models in lockstep | compare | Model 4 |
| 5 | Surgery: insert new blocks | surgery | Model 3 |
| 6 | Runs home | runs | 1 |
| 7 | Playground: chat and predictions | playground | 1 for predictions, Model 2 for chat |
| 8 | Compute targets, queue and cost | compute | Platform 1 and 3 |
| 9 | Pipeline run stopped at a gate | pipelines | Platform 2 |
| 10 | Chain builder | chains | Model 4 |
| 11 | Online learning layer, gradient correction | online | Model 4 |
| 12 | Tuning study | tuning | Model 5 |
| 13 | Layer view: decoded prediction, new layers on and off | inspector, surgery | Model 2 and 3 |
| 14 | Bandit layer on an LLM | online | Model 4 |
| 15 | Surgery: replace the head | surgery | Model 3 |
| 16 | New language model from scratch | runs, graph | Model 2 |
| 17 | Pretraining run, iteration by iteration | workspace, inspector, playground | Model 2 |
| 18 | Gradient boosting, round by round | workspace, graph, inspector | Model 1 |
| 19 | Registry: versions and provenance | registry | Platform 2 |
| 20 | Start a run: choose where it executes | runs, compute | 1, extended in Platform 1 |
| 21 | Settings: members and secrets | settings | Platform 3 |
| 22 | Project dashboard: health, builds, key measures | dashboard | 2, extended in Platform 1 and 2 |
| 23 | Model health dashboard | dashboard, evaluation | Platform 2 |
| 24 | Evaluation of a classifier | evaluation | 2, explanations in Model 1 |
| 25 | Dataset profile and drift | data | Platform 2 |
| 26 | Study: cross-validation and search | evaluation, tuning | Model 1 |
| 27 | Run charts: comparing runs | dashboard, runs | 2 |
| 28 | Health rules and limits | dashboard | 2, extended in Platform 2 |
| 29 | Model drift | dashboard, evaluation, data | Platform 2, internal drift in Model 4 |
| 30 | New health rule, tried on the past | dashboard | 2 |
| 31 | Assistant: the model builder agent asked which model to use | assistant | Assistant 1 |
| 32 | Assistant: the model builder agent plans, proposes, and waits for approval | assistant, workspace | Assistant 2 |
| 33 | Settings: the assistant's models | settings | Assistant 1, external connections in Assistant 2 |
| 34 | Register a dataset version | data | Platform 2 |
| 35 | Data: preprocessing, split and checks | data | 1 for the split, Model 1 for preprocessing, Platform 2 for checks |
| 36 | Evaluation of a regression model | evaluation | 2 |
| 37 | Evaluation of a forecasting model, stepped through time | evaluation | Model 1 |
| 38 | Evaluation of a clustering model | evaluation | Model 1 |
| 39 | Define a pipeline and its triggers | pipelines | Platform 2 |
| 40 | Training a chain end to end | chains, workspace | Model 4 |
| 41 | Two states of one model, address by address | compare | 2 |
| 42 | Batch prediction results | playground | Platform 2 |
| 43 | Audit log | settings | Platform 3 |
| 44 | Alerts | dashboard, app | Platform 2 |
| 45 | Model drift for a language model | dashboard | Reach |
| 46 | Limits for one model | dashboard | Platform 2 |
| 47 | Prediction records for a model used elsewhere | registry, dashboard | Platform 2 |
| 48 | Settings: agents and the documentation index | settings | Assistant 1 |
| 49 | Pipelines agent: setting up CI/CD | assistant, pipelines | Assistant 3 |
| 50 | Documentation agent: scored passages | assistant | Assistant 1 |
| 51 | Billing dashboard: spend by tool and service | billing | Platform 1, budgets and comparison in Platform 3 |
| 52 | Settings: billing accounts, fetched prices and budgets | settings | Platform 1, budgets in Platform 3 |
| 53 | Billing: one part of the spend opened, by hour | billing | Platform 3 |
| 54 | Billing: estimated against billed | billing | Platform 3, hosted model providers in Assistant 2 |
| 55 | Settings: fixed costs and how they are spread | settings | Platform 1 |
| 56 | Home: models from chosen repositories, building now, errors | home | 2, repositories in Platform 2 |
| 57 | Sign in | account | Platform 3 |
| 58 | The second step, and setting one up | account | Platform 3 |
| 59 | Account: sessions and security | account | Platform 3 |
| 60 | Repositories: choose for home, connect in settings | home, settings | Platform 2 |
| 61 | An error opened | home | 2 |
| 62 | Settings: sign-in and session policy | settings | Platform 3 |
| 63 | Gym: environments, Markov chains and agents | gym | Gym 1, environments brought in from Gym 2 |
| 64 | An agent paused at a timestep | gym, workspace | Gym 2 |
| 65 | Markov chain: build, step, exact results | gym | Gym 1 |
| 66 | Grid world: values and policy on the states, exact and learned | gym | Gym 1 |
| 67 | New agent: method, approximator, seeds | gym | Gym 2 |
| 68 | Training an agent across seeds | gym | Gym 2 |
| 69 | The model inside an agent: function approximation | gym, graph, inspector | Gym 2 |
| 70 | An episode, and reward pushed back through it | gym | Gym 1 |
| 71 | What else could have happened | gym, timeline | Gym 1 |
| 72 | Register an environment and its checks | gym | Gym 2 |
| 73 | Play: watch an agent and take over | playground | Gym 2 |
| 74 | Tuning view: error against a parameter | evaluation | Model 1 |
| 75 | Split creator: training, validation and test sets | data | 2, folds in Model 1 |
| 76 | Learning curve, and the bias and variance reading | evaluation | Model 1 |
| 77 | Choosing a model from the catalogue | runs | Model 1 |
| 78 | Ridge and lasso: coefficients against the penalty | inspector | Model 1 |
| 79 | Convolutional network: feature maps and filters | inspector | Model 1 |
| 80 | Recurrent network: unrolled through time | inspector | Model 1 |
| 81 | Network overview: health strip per layer | graph, inspector | Model 1 |
| 82 | Assistant: too flexible, and what to try next | assistant | Assistant 1 |
| 83 | A search that stops trials early | tuning | Refine 1 |
| 84 | Automatic comparison, and its plan | tuning | Refine 1 |
| 85 | Learning-rate finder | tuning | Refine 1 |
| 86 | Training set-up: schedule and gradient clipping | tuning, workspace | Refine 1 |
| 87 | Error browser: what a model gets wrong | evaluation | Refine 1 |
| 88 | Prompts: a version and a graded run | prompts | Refine 2 |
| 89 | Two prompt versions compared, and the judge checked | prompts | Refine 2 |
| 90 | Retrieval set-up, measured on its own | prompts | Refine 2 |
| 91 | Compress: quantise, with sensitivity by layer | compression | Refine 3 |
| 92 | Compress: distil a student | compression | Refine 3 |
| 93 | Model card | governance | Refine 4 |
| 94 | Experiment report | governance | Refine 4 |
| 95 | Results by group | governance | Refine 4 |
| 96 | Safety checks against the parent | governance | Refine 4 |
| 97 | Diffusion model, stepped by denoising step | workspace, inspector | Model 2 |
| 98 | Study insight: a search that learns, and what mattered | tuning | Refine 5 |
| 99 | Quality against cost: the models nothing beats | tuning, evaluation | Refine 5 |
| 100 | A rare class: calibration, and a threshold from costs | evaluation, data | Refine 5 |
| 101 | Augmentation preview | data | Refine 5 |
| 102 | Profile of a run: where the time goes | tuning, workspace | Refine 5 |
| 103 | Concept probe: where a concept can be read | inspector | Refine 6 |
| 104 | Steering: push a model along a direction | inspector, playground | Refine 6 |
| 105 | Activation patching: which layers and positions carry it | inspector | Refine 6 |
| 106 | Loss landscape: between two runs, and around one | inspector | Refine 6 |
| 107 | Dependence curve, and what-if for one row | evaluation | Refine 5 |

| Primary workflow | Prompts |
|---|---|
| 1. Train a machine learning model | 6, 25, 75, 77, 101, 20, 1, 18, 27, 24, 100, 107, 74, 76, 78, 26, 2, 7 |
| 2. Fine-tune an LLM by replacing its head | 15, 13, 7 |
| 3. Build an LLM from the ground up | 16, 17, 3, 7 |
| 4. Add an online learning layer | 11, 14 |
| 5. Chain models | 10, 7 |
| 6. Rescue a failing layer | 13, 12 |
| 7. Automate with a pipeline | 9, 19, 22, 23 |
| 8. Ask the assistant | 31, 32, 49, 50 |
| 9. Train an agent in an environment | 65, 66, 72, 67, 68, 64, 70, 71, 69, 73 |
| 10. Tune a prompt and its retrieval | 88, 90, 89, 7 |
| 11. Refine a model and prepare it for use | 84, 83, 98, 99, 85, 86, 102, 87, 91, 92, 95, 96, 93, 94, 9 |

On a shared server every workflow starts by signing in (57, 58) and arriving at home (56).

Prompts 103 to 106 are experiments on a model (a concept probe, steering, activation patching, the loss landscape). They belong to no one workflow: they are opened from a paused run in workflows 1 to 3.

## Prompt 1 — Main workspace

```
Design a desktop web app called EpochMirror. It is a workbench for building, training and inspecting machine learning models, from linear regression to large language models. Its core idea: any model run can be paused, stepped through, inspected and rewound, like code in a debugger. An ML engineer uses it to pause a model while it trains, step through it one layer at a time, look at the numbers inside, and go back to an earlier point. Think of a code debugger combined with a video editing timeline, applied to a model.

Design the main workspace screen at 1440px wide. The run shown is paused partway through a training step.

Style: dark theme, dense, calm, professional developer tool. Near-black slate background with slightly lighter panels and thin 1px borders. Teal accent for the current position. Amber for breakpoints and warnings. Violet for branches. Sans-serif for labels at 13px. Monospace for all numbers, tensor shapes and layer names. Small radius corners. No gradients, no illustrations.

Far left, a slim 56px navigation rail of icons with tooltips: Home, Dashboard, Runs, Workspace (selected), Playground, Gym, Prompts, Evaluation, Data, Registry, Reports, Compute, Pipelines, Billing, Settings. At the foot of the rail, the user's round avatar with initials; it opens a small menu with "Account" and "Sign out".

Top bar, full width:
- Left: "EpochMirror" wordmark, then a run selector reading "mlp-churn · training" with an amber status pill "Paused" and a small grey chip "local · cpu" showing where the run executes.
- Centre: transport controls as icon buttons: Resume, Pause, Step, Stop. Next to them a segmented control labelled "Step by" with options Layer, Phase, Iteration, Epoch, Interval. "Layer" is selected.
- Right of centre: a monospace position readout "Epoch 3 · Step 1,842 · Forward · Layer 4 of 6".
- Right: buttons "Snapshot" and "Rewind".
- Far right, and the same on every screen of the app: a bell icon for alerts with a small count, then a question box 280px wide with a small sparkle icon, the grey text "Ask about your models…" and the shortcut hint "Ctrl K". It opens the assistant.

Left panel, 240px, two stacked sections:
- "Runs": a list of three runs, each with a name, a job type and a status dot. "mlp-churn, training, paused" (selected), "linreg-housing, training, completed", "gpt2-small, chat, running".
- "Breakpoints": a checklist with three items: "loss is NaN", "hidden_2 output", "end of epoch". Plus an "Add breakpoint" link.

Centre panel, the largest: "Model graph". A vertical flow of connected nodes, top to bottom:
input (32 features) → hidden_1 Linear 32→128 → relu_1 → hidden_2 Linear 128→64 → relu_2 → output Linear 64→1 → loss BCE.
Each node is a compact card showing layer name, layer type, output shape and parameter count. Nodes already executed in this pass are filled. The node hidden_2 is the current position: teal outline and a small "paused here" tag. Nodes not yet run are outlined and dimmed. hidden_2 has an amber breakpoint dot on its left edge. hidden_1 shows a small lock icon meaning frozen.

Right panel, 360px, with two top-level tabs: "Inspect" (selected) and "Predict". The Inspect tab shows the selected node.
- Header: the address "mlp-churn/hidden_2" in monospace.
- Tabs: Activations (selected), Weights, Gradients.
- A stats grid: shape [64, 64], mean 0.042, std 0.318, norm 20.6, min -1.21, max 1.87, NaN 0, Inf 0.
- A histogram of the values.
- A small heatmap of the tensor.
- Buttons: "Add watch" and "Set breakpoint".

Bottom panel, 200px tall, full width: "Timeline".
- A horizontal track of training steps from 0 to 3,000, with a thin loss curve drawn along it.
- A teal vertical playhead at step 1,842.
- Diamond snapshot markers at steps 500, 1,000, 1,200 and 1,500, with small labels.
- At step 1,200 a second track forks off below in violet, labelled "branch: lr 0.001 → 0.0003", with its own loss curve.
```

## Prompt 2 — Timeline and lineage

```
Add a new screen to EpochMirror in the same style: the full Timeline view. It shows the whole history of one training run and lets the user go back to any saved point.

Keep the navigation rail and the same top bar. Replace the rest of the screen with two regions.

Main region: a lineage graph that reads left to right, like a git history graph. The horizontal axis is training step, 0 to 3,000. There are three lanes:
- "main" in teal, running from step 0 to step 1,842.
- "lower-lr" in violet, forking from main at step 1,200 and running to step 2,600.
- "wider-hidden" in violet, forking from main at step 1,500 and running to step 2,100.
Diamond markers on each lane are snapshots. Small square markers are recorded changes, each with a short label: "lr 0.001 → 0.0003" at the first fork, "surgery: widen hidden_2 64 → 128" at the second fork, "intervention: zeroed unit 17" on main at step 1,700. Above the lanes, a loss chart shares the same horizontal axis and draws one line per lane in the lane's colour. The snapshot at step 1,200 on main is selected.

Right panel, 360px: details for the selected snapshot.
- Title "Snapshot at step 1,200", with the time taken and "automatic, every 100 steps".
- A stats list: loss 0.412, learning rate 0.001, size on disk 4.1 MB, 2 branches start here.
- "What changed since the previous snapshot": a short list of layers with the size of their weight change shown as small horizontal bars.
- Buttons: "Rewind to here" (primary), "Branch from here", "Compare with current", "Delete".
```

## Prompt 3 — Stepping an LLM token by token

```
Add a new screen to EpochMirror in the same style: the workspace when the selected run is a language model generating text. The run is "gpt2-small · chat", paused.

Keep the navigation rail. Top bar as before, but "Step by" has options Token, Block, Layer, and "Block" is selected. The position readout reads "Token 9 of 40 · Block 7 of 12 · Attention".

Top strip under the top bar: "Sequence". The prompt and generated text shown as a row of token chips: "The", " quick", " brown", " fox", " jumps", " over", " the", " lazy", then the token being generated shown as an empty teal-outlined chip, then dimmed placeholder chips for tokens not yet generated.

Centre panel: "Model graph" as a vertical stack of 12 transformer blocks. Blocks 1 to 6 are collapsed, filled rows. Block 7 is expanded and shows its internals as connected nodes: layer norm → attention (12 heads) → add → layer norm → MLP → add. The attention node is the current position with a teal outline and "paused here" tag. Blocks 8 to 12 are collapsed, outlined and dimmed. A thin vertical line down the left side of the stack is labelled "residual stream".

Right panel, 400px: "Inspector" for "gpt2-small/block_7/attention".
- Tabs: Summary, Decoded, Contribution, Attention (selected), With and without.
- A row of 12 small square thumbnails, one per attention head, with head 4 selected.
- A large attention heatmap for head 4: rows and columns are the tokens of the sequence, cell brightness is attention weight.
- Under it, "If the model stopped at this block": a ranked list of five tokens with probability bars: " dog" 41%, " cat" 12%, " fence" 8%, " river" 5%, " moon" 3%, and a small grey note "middle layer, fair guide".

Bottom panel: the timeline, where the horizontal axis is now token position, 0 to 40, with the playhead at 9.
```

## Prompt 4 — Compare two models in lockstep

```
Add a new screen to EpochMirror in the same style: the Compare view. Two models are stepped together on the same input so the user can find where they differ.

Keep the navigation rail. Top bar as before, with the run selector reading "gpt2-small ⇄ gpt2-small-finetuned" and a small "Lockstep" tag next to the transport controls. Position readout: "Token 9 · Block 7 of 12".

Main area split into three columns.

Left column: the model graph for "gpt2-small" as a vertical stack of 12 blocks, block 7 current.
Right column: the same for "gpt2-small-finetuned", block 7 current.
Centre column, narrower, between them: a "Difference" gutter with one horizontal bar per block, aligned to the blocks on either side. Bar length shows how different the two models' activations are at that block. Blocks 1 to 4 have very short bars, blocks 5 to 7 grow steadily, and block 7 is the longest so far, in amber. Blocks 8 to 12 are empty because they have not run yet.

Bottom panel, 280px: "Block 7 output, side by side". Two stats grids next to each other (shape, mean, std, norm), then a third grid titled "Difference" with cosine similarity 0.71 and max absolute difference 2.34. Under them two small histograms overlaid in teal and violet.

Top right of the main area: a toggle "Compare: Activations / Weights" and a button "Graft block →" that copies the selected block from the left model into the right one.
```

## Prompt 5 — Surgery: insert new layers

```
Add a new screen to EpochMirror in the same style: the Surgery view, where the user adds new layers to an existing pretrained language model before fine-tuning it. The run "gpt2-small · fine-tuning" is paused.

Keep the navigation rail and the top bar as before.

Left side, 55% width: "Model graph" as a vertical stack of 12 transformer blocks, all collapsed. Between block 8 and block 9, two new blocks are shown as proposed insertions: dashed violet outline, labelled "new_block_1" and "new_block_2", with a "+" badge. Blocks 1 to 12 show lock icons, meaning frozen. The two new blocks show "trainable" tags.

Right side, 45% width: a "Plan surgery" panel laid out as a form.
- "Operation": a segmented control with Replace head, Insert (selected), Remove, Replace, Resize, Freeze.
- "What to insert": a dropdown reading "Transformer block", and a number field "Count: 2".
- "Position": a dropdown reading "After block 8".
- "Initialisation": radio options "Preserve current output (recommended)" selected, and "Random".
- "After insertion": checkboxes "Freeze all existing layers" checked, "Train new layers only" checked.
- A "Validation" box with three green check rows: "Shapes compatible: 768 → 768", "Output unchanged after insertion: max difference 0.0 on 50 sample prompts", "Snapshot will be taken first".
- A summary row: "Parameters: 124.4M → 138.6M. Trainable: 14.2M".
- Buttons at the bottom: "Apply surgery" (primary) and "Cancel". Small helper text under them: "Recorded on the timeline. Undo by rewinding."
```

## Prompt 6 — Runs home and new model

```
Add a new screen to EpochMirror in the same style: the Runs home. This is what the user sees on opening the app, before selecting a run. Keep the navigation rail, with Runs selected.

A simpler top bar: the wordmark on the left and a "New run" primary button on the right. No transport controls.

Main area, two sections.

Section "Live models and runs": a table with columns Name, Model type, Job, Status, Position, Compute, Memory, Last snapshot. Four rows:
- mlp-churn, MLP, training, Paused, "Epoch 3 · Step 1,842", local · cpu, 12 MB, 2 min ago
- linreg-housing, Linear regression, training, Completed, "Epoch 50 · Step 5,000", container · cpu, 1 MB, 1 hour ago
- gpt2-small, Transformer, chat, Running, "Token 9 of 40", local · gpu, 510 MB, none
- gpt2-small-finetuned, Transformer, fine-tuning, Parked, "Epoch 1 · Step 320", cloud · 1 GPU, 1.4 GB, 5 min ago
Status is shown as a coloured pill. Each row has an "Open" button.

Section "Start something new": a row of six cards, each with a simple line icon, a title and one line of description.
- "Linear regression": fit a line, watch every step.
- "Classic model": trees, boosting or clustering, round by round.
- "Neural network": build an MLP from layer sizes.
- "Language model": load a pretrained LLM, or define one from scratch.
- "Import your own": bring an existing PyTorch model.
- "From a spec file": rebuild a saved model definition.
```

## Prompt 7 — Playground: predictions and chat

```
Add a new screen to EpochMirror in the same style: the Playground, where the user tries a model. Keep the navigation rail, with Playground selected. Show the chat variant, for a language model.

Top bar: the wordmark, a model selector reading "gpt2-small-finetuned · version 4", a second selector "Snapshot: step 320", and a toggle "Compare with another version" switched on. On the right, a toggle "Stepped mode" switched off.

Main area, two equal columns, because compare is on. Left column header: "version 4 · step 320". Right column header: "version 3 · production". Each column is a chat transcript with the same user messages and different model replies. User messages are right-aligned bubbles; model replies are left-aligned and in a slightly lighter panel. The latest reply in the left column is still streaming, with a teal cursor at the end. Under each model reply, small icon buttons: thumbs up, thumbs down, "Correct this", "Save to evaluation set".

At the bottom, one shared message box spanning both columns, with a Send button.

Right panel, 300px: "Generation options". Sliders for Temperature 0.7 and Max length 256, a text area "System prompt", and a note "Running on: local · gpu". Below, a section "Feedback" with the line "Ratings are sent to online layer: tone-corrector" and a small switch, on.

Also design, as a second frame, the prediction variant for a tabular classifier "mlp-churn · version 2": a form on the left with six labelled input fields (tenure, monthly charge, contract type, and three more) and a "Predict" button; on the right, the result as two horizontal probability bars, "Will churn 78%" and "Will stay 22%", with a "Step through this prediction" link under them.
```

## Prompt 8 — Compute

```
Add a new screen to EpochMirror in the same style: Compute, which shows where runs execute and what they cost. Keep the navigation rail, with Compute selected.

Top: four summary tiles in a row: "Running 3", "Queued 2", "Parked 1", "This month $512 estimated, of $1,500 budget" with a thin progress bar and a link "Open billing".

Section "Compute targets": a table with columns Name, Kind, Status, Resources, Running now, Cost per hour. Five rows:
- this-machine, Local, Ready, 10 CPU · 32 GB, 1 run, none
- docker-local, Container, Ready, 10 CPU · 32 GB, 1 run, none
- team-cluster, Container cluster, Ready, 4 GPU free of 8, 1 run, none
- gpu-box-2, Virtual machine, Unreachable (amber), 1 GPU · 64 GB, 0 runs, none
- cloud-gpu, Cloud, Ready, provisions on demand, 0 runs, $1.20
The Cost per hour column is headed with a small note "fetched from the provider". Targets on the team's own hardware show "fixed cost" in grey instead of a price.
Each row has "Check" and "Edit" buttons. A primary button "Add compute target" above the table.

Section "Queue and activity": a list of five jobs, each with run name, compute target, requested resources, a status pill and a timing. Include these states: Running, Paused (with an amber note "paused 14 min, parks in 16 min, $0.28 so far"), Queued ("waiting for 1 GPU"), Parked ("snapshot stored, no compute held", with a "Resume" button), and Lost ("machine reclaimed, 40 iterations since last snapshot", with a "Restore" button).

Right panel, 320px: "Settings for paid compute": a field "Park paused runs after 30 minutes", a line "Project budget: $1,500 per month · at the limit: pause jobs with a snapshot", and a link "Change in Billing settings".
```

## Prompt 9 — Pipelines

```
Add a new screen to EpochMirror in the same style: one pipeline run. Pipelines retrain, check and promote models automatically. Keep the navigation rail, with Pipelines selected.

Header: "churn-model · pipeline run 42", a red status pill "Stopped at gate", and the line "Triggered by: new dataset version customers v18 · 26 minutes ago".

Main area, top: the pipeline drawn as a horizontal row of seven connected stage cards: Prepare, Build, Train, Evaluate, Gate, Register, Promote. Prepare, Build, Train and Evaluate have green check marks and durations (0:40, 2:10, 18:32, 1:05). Gate has a red cross. Register and Promote are dimmed. The Train card has a small button "Open in workspace".

Main area, bottom: details of the selected stage, Gate. A table of three checks:
- "Accuracy at least 0.90": 0.93, passed, green.
- "Not worse than production version 3": recall 0.71 against 0.78, failed, red.
- "Replay check": identical, passed, green.
Under the table, a message: "Pipeline stopped. Open the Train stage to step through it, or approve manually." with buttons "Open Train stage", "Approve anyway" and "Rerun".

Right panel, 340px: "This build". A list: Code "commit 4f2a9c1", Model spec "mlp-churn.yaml", Dataset "customers v18", Image "runner-torch-cpu 1.4", Compute "team-cluster · 4 CPU". Below, "Versions": three rows showing version 4 "candidate", version 3 "production", version 2 "archived", with a "Promote" button on each that is disabled for version 4.
```

## Prompt 10 — Chain builder

```
Add a new screen to EpochMirror in the same style: the Chain view, where several models are connected so the output of one feeds the next. The chain is paused partway through.

Top bar as in the main workspace. Run selector reads "support-triage · chain". "Step by" has options Stage, and then the units of the current stage: Layer, Iteration. "Stage" is selected. Position readout: "Stage 2 of 3 · sentiment-classifier".

Main area: the chain drawn left to right as three large stage cards joined by arrows.
- Stage 1: "gpt2-small-finetuned", type LLM, with the caption "summarises the ticket". Filled, already run.
- Stage 2: "sentiment-classifier", type MLP, caption "scores urgency". Teal outline and a "paused here" tag. It has a "Drill in" button.
- Stage 3: "wait-time-regression", type Linear regression, caption "predicts hours to resolve". Outlined and dimmed.
On each arrow sits a small pill showing what is passed: on the first arrow "text → embedding [1, 768]" and on the second "class probabilities [1, 3]". The first pill is selected.
A "+ Add stage" button at the right end. Each stage card has a small lock or "trainable" tag: stage 1 locked, stages 2 and 3 trainable.

Bottom panel, 260px: "Passed between stage 1 and stage 2". On the left, the text produced by stage 1, three lines of a ticket summary. On the right, the transform "Embed with stage 1 final layer, mean over tokens", then a tensor summary: shape [1, 768], mean 0.01, std 0.42, and a histogram.

Right panel, 320px: "Chain". Fields: name, version 2, a toggle "Train end to end" switched off, and buttons "Try in playground" and "Register version".
```

## Prompt 11 — Online learning layer

```
Add a new screen to EpochMirror in the same style: the Online learning view. A small trainable layer sits on the output of a trained model and keeps learning from feedback while the model is in use. The model underneath never changes.

Header: "price-corrector · online layer on wait-time-regression version 5", a grey chip "kind: gradient correction", a green status pill "Learning", and buttons "Pause stream", "Apply one update" and "Roll back".

Left column, 35% width: "Feedback stream". A live list of the eight most recent feedback items, newest at the top. Each row shows a time, the model's prediction, the correct answer that arrived, the error, and a small bar for the size of the update it caused. One row is highlighted in teal as "current update". One row is marked amber: "update clipped by guard rail".

Centre column: two stacked charts sharing a time axis over the last 2,000 updates.
- Top chart "Error over time": two lines, "base model only" in grey staying flat around 4.1 hours, and "with online layer" in teal falling from 4.1 to 2.6.
- Bottom chart "Update size": small bars, with one tall amber bar where the guard rail clipped.
Diamond snapshot markers along the time axis every 500 updates, as on the timeline.

Right column, 320px: three stacked panels.
- "This update": the input, prediction before 6.2 hours, prediction after 5.8 hours, correct answer 5.5 hours, and a small bar chart of which of the layer's weights moved most.
- "With and without": for one sample input, base model 6.2 hours, with layer 5.8 hours.
- "Guard rails": "Largest update allowed 0.05", "Suspend learning if error rises 10% over 200 updates", both with edit links, and a green line "No alerts".
```

## Prompt 12 — Tuning study

```
Add a new screen to EpochMirror in the same style: a Tuning study. Two new layers were added to a language model and they are failing to train. An automated tuner tries adjustments, each one as a separate trial branching from the same saved point.

Header: "gpt2-small-finetuned · tuning study 3", a teal status pill "Running, trial 9 of 20", and buttons "Pause study", "Step one trial" and "Stop".

A banner under the header in amber: "Started because failure rule tripped: loss not improving over 300 iterations after surgery 'insert 2 blocks after block 8'".

Left column, 30% width: "Study setup", read-only. Starting point "snapshot at step 1,200". Tuner may change: learning rate, initialisation scale, which blocks are trainable, warm-up length (shown as four chips). Reward "validation loss after 200 iterations, lower is better". Budget shown as three progress bars: Trials 9 of 20, Time 41 min of 2 h, Cost $6.10 of $25.

Centre column: on top, a chart "Reward by trial": a dot per trial, trials 1 to 9, generally improving, with the best trial (number 7) ringed in teal. Below it, a table of trials with columns Trial, What was changed, Reward, Status, Compute. Example rows: trial 7 "learning rate 3e-4 → 5e-5, initialisation scale 1.0 → 0.1", 2.31, Done, cloud-gpu; trial 8 "unfreeze block 8", 2.58, Done, cloud-gpu; trial 9 "warm-up 0 → 100 iterations", a spinner, Running, team-cluster. Each row has an "Open in workspace" link. Trial 7 is selected.

Right column, 320px: "Trial 7". A small loss curve comparing this trial in violet against the failing original in grey. A list of the settings changed. Buttons "Adopt into main line" (primary) and "Open in workspace".
```

## Prompt 13 — Layer view: what each block thinks, and new layers on and off

```
Add a new screen to EpochMirror in the same style: the Layer view for a language model that has had two new blocks added and is being fine-tuned. It answers two questions: what does each layer think the next word is, and what are the new layers adding? The run "gpt2-small-finetuned · fine-tuning" is paused.

Top bar as in the main workspace. Position readout: "Step 640 · sample prompt 1 · Token 6". Under it, a strip of token chips for the prompt: "The", " capital", " of", " France", " is", then an empty teal-outlined chip for the token being predicted.

Main area, one wide table titled "Through the stack", one row per block, top to bottom: blocks 1 to 8, then "new_block_1" and "new_block_2" with a violet left border and a "new" tag, then blocks 9 to 12, then "Head". Columns:
- Block name, with a lock icon for frozen blocks and "trainable" for the two new ones.
- "If the model stopped here": the top three candidate tokens as small chips with percentages. Early rows show vague words such as " the" and " a" and carry a small grey note "early layer, rough guide". Later rows show " Paris" rising to the top.
- "Contribution": a horizontal bar, positive to the right in teal and negative to the left in grey, showing how much the block pushed towards the final answer. The two new blocks have clearly visible bars.
- "Change to stream": a small number, for example 0.12.
- A bypass switch at the end of each row. The switches on the two new blocks are on.
The row for new_block_1 is selected.

Right panel, 380px, three stacked sections.
- "With and without new blocks": two cards side by side. "With": " Paris" 71%. "Without (original model)": " Paris" 54%. Under them the line "At insertion these were identical. Largest difference then: 0.0".
- "new_block_1 over training": a small line chart of contribution rising from zero at step 0 to its current value at step 640.
- "Training health": four rows with green or amber dots: "Gradient reaching layer: healthy", "Update size against weights: 0.003, healthy", "Inactive units: 2%", "Helping or hurting: helping on 41 of 50 sample prompts".

Bottom of the main area: a link "Open both versions in the playground".
```

## Prompt 14 — Bandit layer on an LLM

```
Add a new screen to EpochMirror in the same style: the Bandit layer view. A small learner is attached to one layer of a language model. For each incoming message it reads that layer, chooses one of four reply styles, and learns from a reward that arrives afterwards. The language model itself never changes. The screen is paused on one decision.

Header: "style-picker · neural linear bandit on gpt2-small-finetuned", an amber status pill "Paused at decision 1,204", and buttons "Step one decision", "Step one update", "Resume", "Freeze learning" and "Roll back". A small switch "Shadow mode", off.

Under the header, a thin strip showing the wiring left to right as five small connected boxes: "Input" → "LLM (frozen)" → "Tap: block 9, last token, 768 → 128" → "Bandit: 4 actions" → "Action". The Tap box is clickable.

Main area, top: "This decision". A table with one row per action: Concise, Friendly, Detailed, Formal. Columns:
- "Expected reward": a number, for example 0.62, 0.58, 0.41, 0.33.
- "Uncertainty": a horizontal range bar centred on the expected reward. Friendly has a noticeably wider bar than Concise.
- "Value drawn": a dot placed on the same range bar, with its number. Friendly drew 0.71, the highest.
- "Chosen": a teal check on Friendly.
- A violet tag "explored" on Friendly, with the tooltip text "Chosen to learn more. Concise had the best estimate."
- "Times chosen": 512, 301, 240, 151.

Main area, bottom, two charts side by side over the last 1,200 decisions:
- "Reward": a noisy line with a smoother running average rising from 0.38 to 0.57.
- "How often each action is chosen": four stacked bands whose shares shift over time, Concise growing.

Left column, 280px: "Decisions". A live list, newest at the top. Each row: decision number, action chosen, a small "explored" dot where it applies, and the reward as a number, or a grey "pending" tag where the reward has not arrived. The paused decision is highlighted in teal. Two rows show "pending" and one shows "expired".

Right column, 320px, three stacked panels:
- "Last update": "Decision 1,201, action Friendly, reward 1.0". Expected reward 0.55 → 0.58. Uncertainty shown as a bar shrinking slightly.
- "Exploration": "Rule: Thompson sampling". "Explored 14% of the last 200 decisions". "Limit: 25%".
- "Safety": "Default action: Concise", "Suspend learning if average reward falls 15%", and a green line "No alerts".
```

## Prompt 15 — Surgery: replace the head

```
Add a new screen to EpochMirror in the same style: the Surgery view set to "Replace head". This is the usual way to fine-tune a language model for a new task: remove its output head, add new layers and a new head, and train only those. The run "gpt2-small · fine-tuning" is paused. Keep the navigation rail and the top bar.

Left side, 55% width: "Model graph" as a vertical stack of 12 transformer blocks, all collapsed, each with a lock icon meaning frozen. Below block 12, the old head "lm_head · 768 → 50,257" is drawn struck through with a red dashed outline and a tag "removed, kept aside". Under it, three proposed nodes with dashed violet outlines, "+" badges and "trainable" tags: "new_dense_1 · Linear 768 → 256", "new_dense_2 · Linear 256 → 64", and "new_head · Linear 64 → 3 · classes: billing, technical, other".

Right side, 45% width: a "Plan surgery" panel laid out as a form.
- "Operation": a segmented control with Replace head (selected), Insert, Remove, Replace, Resize, Freeze.
- "Task": a dropdown reading "Classification" and a field "Classes: 3".
- "Read from": a dropdown reading "Last token of block 12".
- "Layers before the new head": two editable rows, "width 256" and "width 64", and an "Add layer" link.
- A checkbox "Keep the old head for comparison", checked.
- "After the change": checkboxes "Freeze all original blocks" checked, "Train new layers and head" checked.
- A "Validation" box with four rows: green check "Shapes compatible: 768 → 256 → 64 → 3"; green check "Values finite on 50 sample inputs"; grey info icon "Output is not comparable with before: the new head is untrained and starts as noise"; green check "Snapshot will be taken first".
- "Preview on sample inputs": a small table of three short support-ticket texts, each with three nearly equal probability bars of about 33%, captioned "Before training".
- A summary row: "Parameters: 124.4M → 124.6M. Trainable: 0.2M".
- Buttons: "Apply surgery" (primary) and "Cancel". Helper text: "Recorded on the timeline. Undo by rewinding."
```

## Prompt 16 — New language model from scratch

```
Add a new screen to EpochMirror in the same style: "New language model", a setup page for defining a small language model from nothing and preparing to train it. Keep the navigation rail, with Runs selected.

At the top, a horizontal stepper with four steps: 1 Corpus, 2 Tokeniser, 3 Architecture, 4 Pretraining. Steps 1 and 2 are complete, with check marks and one-line summaries under them: "tiny-stories · version 3 · 2.1 GB" and "Byte-pair · vocabulary 8,000". Step 3 is current. Step 4 is dimmed.

Left column, 40% width: an "Architecture" form.
- "Start from a preset": a dropdown with Tiny, Small (selected), Medium.
- Number fields: Blocks 6, Width 384, Attention heads 6, Context length 512, Dropout 0.1.
- "Vocabulary 8,000" shown locked with a small note "from the tokeniser".

Centre column, 32% width: a live diagram of the model being defined, as a vertical stack: "Embedding 8,000 × 384", then six identical blocks, the first expanded to show "Attention · 6 heads" and "MLP · 384 → 1,536 → 384", then "Head 384 → 8,000". Every node is outlined, not filled, with one tag at the top: "untrained weights". Changing a number in the form would redraw this.

Right column, 28% width, two stacked panels.
- "What this costs": Parameters 13.9M. Snapshot size about 56 MB. Memory to train at batch 32: about 2 GB. Then "Fits on": two rows, "this-machine · cpu · slow" with a grey dot and "cloud-gpu · 1 GPU · recommended" with a green dot.
- "Tokeniser check": a sample sentence "Once upon a time there was a tiny robot." shown split into coloured token chips, with the line "11 tokens".

Bottom right: buttons "Back" and "Next: Pretraining" (primary).
```

## Prompt 17 — Pretraining run, iteration by iteration

```
Add a new screen to EpochMirror in the same style: the workspace for a language model being trained from scratch. The run is "tiny-lm · pretraining", running on cloud compute. For this kind of run the default step is one training iteration, with one summary line per block. Keep the navigation rail.

Top bar as in the main workspace. Status pill green "Running". Compute chip "cloud-gpu · 1 GPU · $1.20/h". "Step by" has options Iteration (selected), Phase, Block, Layer. Position readout: "Epoch 1 · Step 1,640 of 20,000".

Centre panel, top: a large loss chart over steps 0 to 1,640, falling from 9.0 to 3.4, with diamond snapshot markers at 500, 1,000 and 1,500.

Centre panel, bottom: a table "Blocks at this iteration", one row for Embedding, each of the six blocks, and Head. Columns: name; "Gradient" as a small bar; "Update size against weights" as a number such as 0.002 with a green dot; "Change since last snapshot" as a small bar. Block 5 has an amber dot and the note "updates small". Each row has a "Drill in" link.

Right panel, 380px: "Hear it improve". The same prompt, "Once upon a time", answered by the model at each snapshot, as a vertical list of three cards:
- "Step 500": a line of garbled word fragments.
- "Step 1,000": broken but recognisable words, such as "Once upon a time the the girl was a went".
- "Step 1,500": a short simple sentence that almost makes sense.
Under the list, a button "Chat with the current model" and a field to change the sample prompt.

Bottom panel: the timeline with the playhead at step 1,640 and the three snapshot markers.
```

## Prompt 18 — Gradient boosting, round by round

```
Add a new screen to EpochMirror in the same style: the workspace when the run is a gradient boosting model, not a neural network. For this kind of model each step adds one small decision tree. The run is "gbm-churn · training", paused. Keep the navigation rail.

Top bar as in the main workspace. Compute chip "docker-local · cpu". "Step by" has options Round (selected), Split, Interval. Position readout: "Round 37 of 200".

Left panel, 240px, two sections.
- "Rounds": a scrolling list of rounds 1 to 37. Each row has the round number and a tiny bar for the validation error after that round, shrinking as the rounds go on. Round 37 is selected.
- "Breakpoints": one item, "validation error rises 3 rounds running".

Centre panel: "Tree added in round 37". A decision tree diagram of depth 3, drawn top down. Each split node shows its rule, for example "tenure < 12", "monthly charge > 70", "contract = monthly". Each leaf shows a small value such as +0.08 or -0.05. The split added most recently has a teal outline and a "paused here" tag.

Right panel, 360px: "Inspector" with tabs Tree (selected), Feature importance, Residuals.
- A stats grid: training error 0.182, validation error 0.214, leaves 8, depth 3.
- "Feature importance so far": horizontal bars for tenure, monthly charge, contract type, support calls, in descending order.
- Buttons: "Add watch" and "Predict with rounds 1 to 37".

Bottom panel, 200px: the timeline, with rounds 0 to 200 on the horizontal axis and two curves, training error and validation error, both falling. Playhead at 37. Diamond snapshot markers every 10 rounds.
```

## Prompt 19 — Registry: versions and provenance

```
Add a new screen to EpochMirror in the same style: the Registry, which records every model and where it came from. Keep the navigation rail, with Registry selected.

Left panel, 260px: a project tree with two groups. "Models": churn-model (selected), gpt2-small-finetuned, support-triage with a small "chain" tag. "Datasets": customers, tickets, tiny-stories.

Main area, top: the header "churn-model" with tabs Versions (selected), Runs, Pipelines. A table with columns Version, Stage, Created, Accuracy, Recall, Produced by. Four rows: version 4 with a grey pill "candidate"; version 3 with a green pill "production" (selected row); versions 2 and 1 with dim pills "archived". "Produced by" reads "pipeline run 42", "pipeline run 39", and so on.

Main area, bottom: "Where version 3 came from", a provenance diagram reading left to right. Three input boxes, "Code · commit 9b1e77a", "Dataset · customers v17" and "Image · runner-torch-cpu 1.3", feed a box "Build 118". That feeds "Run 2231 · team-cluster · 18 min", which feeds "Version 3". A dashed arrow enters the run box from a box "Parent · version 2". Under the run box sits a miniature timeline with three labelled markers: "branch: lr 0.001 → 0.0003", "surgery: widen hidden_2 64 → 128", "tuning study 2, trial 5 adopted". Every box looks clickable.

Right panel, 320px: "Version 3".
- "Promoted to production 12 days ago by dana. Reason: passed all gates."
- Buttons: "Open in playground", "Open the run", "Export", and "Roll back to version 2".
- "Recent activity": three audit entries, each with a time, a person and an action, such as "promoted version 3", "approved gate on pipeline run 39", "registered dataset customers v17".
```

## Prompt 20 — Start a run: choose where it executes

```
Add a dialog to EpochMirror in the same style, shown over the Runs home: "Start a run". It is where the user chooses what to run and on which machine. The dialog is about 720px wide.

Section "What":
- "Model": a field reading "mlp-churn · spec mlp-churn.yaml".
- "Job": a segmented control with Train (selected), Fine-tune, Predict over a dataset.
- "Data": a dropdown reading "customers v18 · 48,210 rows".

Section "Where to run": five selectable cards in a row, each with an icon, a name, a kind and a status line.
- "this-machine", Local, "free · ready now".
- "docker-local", Container, "free · ready now".
- "team-cluster", Container cluster, "4 GPU free".
- "gpu-box-2", Virtual machine, "unreachable", shown disabled with an amber dot.
- "cloud-gpu", Cloud, "$1.20 per hour · starts in about 2 min". This card is selected, with a teal outline.

Section "Resources": three fields in a row: CPU 4, Memory 16 GB, GPU 1 with a type dropdown.

Section "While it runs":
- A checkbox "Start paused at iteration 0", checked.
- A field "Snapshot every 100 iterations".
- A field "Park after 30 minutes paused", with the helper text "Releases the machine and keeps your place. Shown because this target costs money."

A summary card above the buttons, headed "Estimate": "20 to 35 minutes · $0.40 to $0.70", and under it in grey "From 6 similar runs of this model, at $1.20 per hour, fetched from Google Cloud today. Paused time on this target costs the same." and "Project budget: $512 of $1,500 used this period."

Buttons: "Start" (primary) and "Cancel". Small footer text: "You can move this run to another target later."
```

## Prompt 21 — Settings: members and secrets

```
Add a new screen to EpochMirror in the same style: Settings, for a team sharing one server. Keep the navigation rail, with Settings selected.

Left sub-navigation, 200px: Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log. Members is selected.

Main area: "Members of project churn". A table with columns Name, Email, Role, Last active. Four rows with sample people and example.com addresses. The Role column is a dropdown pill: one Administrator, two Editors, one Viewer. An "Invite" primary button sits above the table.

Under the table, a three-column legend titled "What each role can do":
- Viewer: watch runs, read values, use the playground.
- Editor: start, step, pause and edit runs; take and restore snapshots; run pipelines.
- Administrator: manage members, secrets, compute targets and budgets.

Also design, as a second frame, the Secrets tab. At the top, a card "Where secrets are kept": "This machine · operating system keychain" with a green tick, and a "Change" menu shown open: "Operating system keychain", "Encrypted file", "Server's encrypted store", "Secret manager", "A command (for a password manager)". Under it, a table with columns Name, Kind (a small tag), Used by, Kept in, Last used. Seven rows: "cloud-gpu credentials", Cloud and compute, used by compute target cloud-gpu; "artifact bucket key", Model and artifact storage, used by the artifact store; "customers bucket read key", Data source, used by dataset customers; "claude key" and "openai key", Hosted model, used by connections claude and openai; "model-drop webhook", API, used by delivery; "cloud billing reader", Price and billing access, used by billing, with the grey note "read-only: cannot start anything". Kept in reads "OS keychain" on every row. Values are never shown: each row has a masked field of dots with no reveal button, and "Replace", "Move" and "Delete" buttons. An "Add secret" button sits above the table, and a grey note reads "Secret values cannot be viewed after saving. They are never sent to the browser or to a language model."
```

## Prompt 22 — Project dashboard

```
Add a new screen to EpochMirror in the same style: the project Dashboard. It answers "is anything wrong, and what is happening right now?" Keep the navigation rail, with Dashboard selected.

Chart rules for this and every dashboard screen: no pie charts, donuts or dials. Never two vertical scales on one chart. Green, amber and red are used only for health status, always with an icon and a word. Each chart card has a small "table" toggle in its corner.

Top row: filters in one line: a project selector "churn", a time range "Last 7 days", a compute target selector "All", and on the right a green dot with "Live".

Second row: six stat tiles, each with a large number, a small change against the previous period and a tiny trend line: "Running 3", "Needs attention 4" (amber), "Builds passing 5 of 6", "Models in production 3", "Compute in use 5 of 9 GPU", "Cost this month $412 of $1,000".

Main area, a grid of six cards in two columns.
- "Needs attention": a list of four items, most severe first. Each has a status icon with the word Failing or Warning, a name, the reason, how long ago and an "Open" link. Rows: Failing, pipeline churn-model, "Stopped at gate: recall 0.71 against 0.78", 26 min ago. Failing, run gpt2-small-finetuned, "Loss not improving for 300 iterations", 1 h ago. Warning, data customers v18, "Drift high on 2 of 14 features", 3 h ago. Warning, system, "Runner on cloud-gpu lost", 4 min ago.
- "Builds": a table with one row per pipeline: name, a status icon and word, the failing stage if any, a strip of ten small squares for the last ten runs (green, with one or two red), success rate, typical duration. Four rows.
- "Live runs": a table: name, model family, status pill, health icon and word, position, compute, and a small loss trend line per row. Four rows.
- "Model health": a table: model, production version, health icon and word, key measure with its change (for example "recall 0.78, down 0.01"), data drift status, last evaluated. Three rows.
- "Compute and system": a list of horizontal meters, one per compute target, showing in use against capacity, then meters for "Storage 212 GB of 500 GB" and "Queue 2 waiting", and a tile "Step delay 180 ms".
- "Recent activity": a list of six short entries with time and person: promoted, approved, parked, adopted trial, surgery applied, dataset registered.
```

## Prompt 23 — Model health dashboard

```
Add a new screen to EpochMirror in the same style: the Model health dashboard for one model. It answers "is this model still good, and is its data still the same?" Keep the navigation rail, with Dashboard selected. Follow the same chart rules as the project dashboard.

Header: "churn-model", "production: version 3", and a health badge with an amber icon and the words "Warning: data drift high on 2 features". Filters in one line under it: time range "Last 90 days", and "Compare with: version 2". On the right of the header, a link "Open drift view".

Row of five stat tiles for version 3, each with the change against version 2: "Accuracy 0.93 (+0.01)", "Recall 0.78 (+0.04)" with the small grey note "limits for this model: 2 and 5 points", "Precision 0.81 (-0.01)", "AUC 0.95 (+0.01)", "Last evaluated 2 days ago".

Main grid, three columns, two rows of cards.
- "Recall across versions": a line with one dot per version, 1 to 4. Version 3 is ringed and labelled "production". Version 4 is lower, labelled "candidate". A dashed horizontal reference line at 0.75 labelled "gate".
- "Recall over time, version 3": a line over the last 90 days, one dot per evaluation, drifting slightly down in the last two weeks.
- "Confusion matrix": a 2 by 2 grid shaded in one colour from light to dark, with a count printed in each cell and row and column labels "will churn" and "will stay".
- "Feature importance": horizontal bars ranked largest first in one colour: tenure, monthly charge, contract type, support calls, payment method. A thin grey tick on each bar marks the value for version 2.
- "Data drift by feature, customers v18 against v17": horizontal bars ranked largest first, with a dashed vertical line labelled "limit". The top two bars, tenure and monthly charge, cross the line and carry a small amber warning icon.
- "Calibration": a line of predicted probability against observed rate, with a dashed diagonal labelled "perfect".

Bottom strip: "Pipeline history": ten small squares for the last ten pipeline runs, the newest red, with the text "run 42 stopped at gate" and a link "Open".
```

## Prompt 24 — Evaluation of a classifier

```
Add a new screen to EpochMirror in the same style: Evaluation, for a classification model. It shows how good the model is and why it predicts what it does. Keep the navigation rail, with Evaluation selected.

Header: "gbm-churn · version 2", a selector "At: round 137 (best validation)", a selector "Split: validation · 9,642 rows", and buttons "Evaluate now" and "Compare with...".

Row of five stat tiles: Accuracy 0.91, Precision 0.79, Recall 0.74, F1 0.76, AUC 0.94.

Left column, 45%: "Threshold". A horizontal slider from 0 to 1 set at 0.42, with the note "saved with this version". Under it, a confusion matrix as a 2 by 2 grid shaded in one colour, with counts and the labels "will churn" and "will stay". Beside the matrix, two small numbers that follow the slider: "Precision 0.79" and "Recall 0.74". A button "Save threshold".

Centre column, 30%: two small charts stacked.
- "ROC curve": a line with a dashed diagonal baseline and a dot marking the current threshold.
- "Precision and recall by threshold": two lines on one chart sharing the same 0 to 1 scale, labelled at their ends, with a vertical marker at 0.42.

Right column, 25%: tabs "Importance" (selected) and "One prediction".
- Importance: horizontal bars ranked largest first in one colour: tenure, monthly charge, contract type, support calls, payment method. A toggle above: "Model's own measure / Shuffle test".
- A grey note under the bars: "Shows what the model relies on, not what causes churn."

Also design, as a second frame, the "One prediction" tab: a short table of one customer's feature values, the result "Will churn 78%", and under it a diverging horizontal bar chart around a zero line: bars to the right for features that pushed the prediction up (tenure 3 months, monthly contract) and bars to the left for features that pushed it down (no support calls), each labelled with the feature and its value.
```

## Prompt 25 — Dataset profile and drift

```
Add a new screen to EpochMirror in the same style: Data, showing one dataset. Keep the navigation rail, with Data selected.

Header: "customers", a version selector "v18 · 48,210 rows · 14 columns", a health badge with an amber icon and the words "Warning: drift high on 2 features", and tabs Profile (selected), Drift, Split, Preprocessing, Checks.

Profile tab. Top: four stat tiles: "Rows 48,210", "Columns 14", "Missing values 1.8%", "Target: will churn 27% yes".

Main: a table with one row per column of the dataset. Columns of the table: name, type (number, category, date), share missing as a small bar with the figure, range or number of categories, and a small histogram of the distribution drawn in one colour. Show eight rows: tenure, monthly charge, contract type, support calls, payment method, signup date, region, will churn (marked "target"). The "payment method" row has 9% missing and an amber warning icon.

Right panel, 320px: details for the selected column, "tenure": a larger histogram, the minimum, median and maximum, and a line "Used by: gbm-churn, mlp-churn, churn-model".

Also design, as a second frame, the Drift tab. A selector "Compare v18 with v17". On the left, horizontal bars ranked largest first, one per column, showing the drift score, with a dashed vertical line labelled "limit"; tenure and monthly charge cross it and carry amber warning icons. On the right, for the selected column tenure, two histograms overlaid, v17 in grey and v18 in the accent colour, with a legend, and the sentence "More short-tenure customers in v18". Under them a button "Add as a pipeline gate".
```

## Prompt 26 — Study: cross-validation and search

```
Add a new screen to EpochMirror in the same style: a search study with cross-validation, for a gradient boosting model. A study is a set of related runs. Here each trial tries different settings, and each trial is scored over five folds of the data. Keep the navigation rail, with Evaluation selected.

Header: "gbm-churn · study 5 · random search, 5-fold", a teal status pill "Running, trial 14 of 30", and buttons "Pause study", "Step one trial" and "Stop".

Left column, 26%: "Study setup", read-only. Method "Random search". Settings searched, as chips with ranges: "depth 2 to 8", "learning rate 0.01 to 0.3", "rounds 50 to 400". Scored by "AUC on validation, mean of 5 folds". Budget as three progress bars: Trials 14 of 30, Time 22 min of 1 h, Cost $0 (local).

Centre column: on top, a chart "Score by trial": one dot per trial for trials 1 to 14 with a thin vertical line through each dot showing the spread across the five folds, and the best trial (number 9) ringed in teal. Below it, a table of trials sorted by score: Trial, depth, learning rate, rounds, mean AUC, spread across folds, status. The top row is trial 9: 5, 0.08, 210, 0.944, plus or minus 0.006, Done. Each row has an "Open" link.

Right column, 30%: "Trial 9, by fold". A table of five rows, fold 1 to fold 5, each with its AUC and a small bar. Fold 4 is visibly lower (0.931) and has an amber icon with the note "lower than the others". Each row has an "Open in workspace" link. Under the table, buttons "Adopt trial 9" (primary) and "Evaluate on test set".

Bottom strip: "Leaderboard for churn on customers v18": three rows ranked by AUC: gbm-churn trial 9, 0.944; mlp-churn version 2, 0.931; logistic-churn version 1, 0.902.
```

## Prompt 27 — Run charts: comparing runs

```
Add a new screen to EpochMirror in the same style: Run charts, comparing several training runs of the same model. Keep the navigation rail, with Runs selected. Follow the dashboard chart rules: one vertical scale per chart, a table toggle on each chart card.

Header: "mlp-churn · 4 runs selected", a control "Smoothing: light", a toggle "Log scale" off, and a horizontal axis selector "Iteration" (alternatives: time, epoch).

Left panel, 260px: "Runs". A list of four runs with a colour swatch each, a checkbox, and a one-line description: "main", "branch: lr 0.0003", "branch: wider hidden_2", "trial 7 adopted". Each run keeps its colour in every chart. One run, "main", is marked as the baseline.

Main area: three chart cards stacked, sharing one horizontal axis from 0 to 3,000 iterations, with one vertical cursor line crossing all three at iteration 1,842.
- "Loss": one pair of lines per run, solid for training and dashed for validation, in the run's colour. A legend explains solid and dashed. The baseline run turns upward after iteration 1,500 while the others keep falling.
- "Validation accuracy": one line per run, each labelled at its right end with its name.
- "Gradient size, hidden_2": one line per run.
Along the shared horizontal axis sit small markers: diamonds for snapshots, squares for recorded changes labelled "lr change" and "surgery", and one amber triangle labelled "failure rule tripped" at iteration 1,700 on the baseline run.

A tooltip is shown at the cursor: iteration 1,842 and, for each run, its swatch, name and value.

Right panel, 300px: "At iteration 1,842": a small table of the four runs with loss, validation accuracy and health (an icon and a word: three Healthy, one Failing). Under it, buttons "Rewind main to nearest snapshot" and "Open selected run".
```

## Prompt 28 — Health rules and limits

```
Add a new screen to EpochMirror in the same style: Health rules, where a team sees and adjusts the rules that decide whether something is healthy. Keep the navigation rail, with Dashboard selected. Status is always shown with an icon and a word, never colour alone.

Header: "Health rules". A scope selector reading "Project: churn", with alternatives in its menu: "Built-in defaults", "Model: churn-model", "This run: mlp-churn". On the right, a link "Rule history" and a primary button "New rule".

Left sub-navigation, 220px, a list of rule groups with a count of rules in each: Training runs 13 (selected), LLM training 3, Added layers 5, Classic models 7, Online layers 4, Bandit layers 7, Agents in environments 10, Pipelines 8, Model versions 13, Data 15, System 14, Spend 8, and under a divider "Our own rules 2".

Main area: a table of the thirteen training-run rules. Columns: Rule, Warning when, Failing when, Window, Action, Mode, and "Tripped, last 30 days". Show these rows:
- "Values not finite", none, "loss is NaN or infinite", Immediate, Pause, Active, 2.
- "Diverging", "loss 25% above best", "loss double the best", Short, Pause when failing, Active, 1.
- "Not learning", "under 1% improvement by end of warm-up", "the same after a standard window", Standard, Notify, Active, 0.
- "Plateau", "under 1% improvement over a window", none, Standard, Notify, Observe (grey tag), 14.
- "Overfitting", "validation 5% above best, 3 evaluations", "15% above best, 5 evaluations", As stated, Notify, Active, 3.
- "Updates too small", "below 0.00001", "below 0.0000001", Standard, Notify, Active, 0.
- "Updates too large", "above 0.03", "above 0.1", Short, Notify, Active, 1.
The "Overfitting" row has a small violet dot and the note "changed for this project"; its failing limit shows "10% above best" with the default "15%" struck through beside it. The "Plateau" row is selected.

Right panel, 360px: the selected rule, "Plateau".
- A sentence: "Warns when the smoothed loss has improved less than 1% over a standard window."
- Editable fields: "Improvement less than 1%", "Window: 5% of planned run, at least 200 iterations", "Warm-up: 2% of planned run, at least 100 iterations".
- "Action": a dropdown reading "Notify".
- "Mode": a segmented control with Active, Observe (selected), Off, and the helper text "Observe: recorded, but no alerts and no action."
- A small card "Last 30 days": "Tripped 14 times. Acknowledged without action 13 times." and an amber note "This rule may be too sensitive."
- A small chart: the loss of one example run, with the stretch where the rule tripped shaded, and a "table" toggle.
- Buttons: "Save for project churn" (primary), "Reset to default".
```

## Prompt 29 — Model drift

```
Add a new screen to EpochMirror in the same style: Model drift for one model version. It answers "what has changed since this model was promoted: its inputs, its outputs, or how right it is?" Keep the navigation rail, with Dashboard selected. One vertical scale per chart, no pies or dials, status shown with an icon and a word, and a small "table" toggle on every chart.

Header: "churn-model · version 3 · production", and a badge with an amber icon and the words "Warning: input drift high on 2 features". Beside it a plain sentence: "Inputs have moved and recall has started to fall. Likely cause: the data has changed." Buttons on the right: "Re-evaluate now", "Start retraining" (primary), "New rule".

One line of filters: "Reference: training data, customers v17", "Current: last 7 days", "Period: daily", "Segment: all".

Row of four stat tiles: "Input drift: 2 of 32 features high", "Output drift 0.08 · low", "Recall 0.74 · down 4 points since promotion · limit for this model: 5", "Outcomes known for 62% of predictions".

Main block, full width: "Drift over time". Three line charts stacked one above another, each with its own vertical scale, sharing one horizontal time axis of the last 90 days and one vertical cursor line that crosses all three.
- "Input drift, worst three features": three lines, tenure, monthly charge and contract type, each named at its right end. A dashed horizontal line at 0.25 labelled "high". Tenure and monthly charge cross it three weeks ago.
- "Output drift": one line, low and nearly flat, rising slightly at the end. Dashed line at 0.25.
- "Recall": one line with a pale band around it labelled "noise", flat near 0.78, then falling to 0.74 over the last week. The last five days are drawn dashed with the note "outcomes still arriving". A dashed horizontal line at 0.73 labelled "failing limit".
Along the shared time axis, small markers: "v3 promoted", "customers v18", "rule changed". The cursor shows one tooltip listing the three values for that day.

Second row, three cards.
- "Drift by feature": horizontal bars ranked largest first with a dashed vertical line labelled "high". Beside each bar, a thin grey bar shows that feature's importance. The top two bars cross the line and carry a small amber icon. Tenure is selected.
- "Tenure: reference and current": two overlaid histograms, the reference in grey and the current in teal, the current shifted towards short tenures.
- "Where errors concentrate": horizontal bars of error rate by segment, largest first: "tenure under 6 months", "month-to-month contract", "fibre", "all others".

Third row, two cards.
- "Behaviour change from version 2": a large number "6.1% of predictions differ" on 2,000 reference rows, a line "4.3% now churn, 1.8% now stay", and a link "See the 122 cases".
- "Internal drift since promotion": one row per layer, hidden_1, hidden_2 and output, each with two short bars labelled "weights" and "activations". A grey note: "This model is not learning online, so its weights have not moved."
```

## Prompt 30 — New health rule

```
Add a new screen to EpochMirror in the same style: New health rule, where a team defines its own rule without writing code and tries it on the past before saving. Keep the navigation rail, with Dashboard selected. Status is shown with an icon and a word, never colour alone.

Header: a breadcrumb "Health rules / New rule", and an editable name field reading "Recall for new customers". On the right, a grey tag "Draft".

Left side, 48% width: "Define the rule", a form with one row per part. Each row has a label on the left and controls on the right.
- "Applies to": dropdown "Model versions", and a narrowing chip "model: churn-model" with a small "add filter" link.
- "Signal": a searchable dropdown reading "Recall", and a second control "Segment: tenure under 6 months". Under it, grey helper text: "Any measure, watch, drift score, system reading or cost that the product records."
- "Compared with": a segmented choice with "A fixed value" selected and the alternatives "Best so far", "Previous window", "Previous version", "A reference", "The model's own noise".
- "Condition": dropdown "Below".
- "Limits": two fields side by side, "Warning 0.65" with an amber icon and "Failing 0.60" with a red icon.
- "Window": "The last 3 evaluations".
- "Warm-up": "None".
- "Action": dropdown "Notify", with the alternatives visible in an open menu: "Pause the run", "Suspend learning", "Stop the pipeline", "Start a pipeline". The last four each carry a small lock icon and the note "needs an administrator or the owner".
- "Mode": a segmented control with Observe (selected), Active, Off, and helper text "New rules start in observe mode: recorded, but no alerts and no action."

Under the form, a grey card "In plain words": "On versions of churn-model, warn when recall for customers with tenure under 6 months is below 0.65 over the last 3 evaluations, and mark failing below 0.60. Notify the project."

Right side, 52% width: "Try it on the past".
- One line of controls: "History: last 90 days", and a button "Run again".
- Three stat tiles: "Would have warned 4 times", "Would have failed 1 time", "On 2 of 4 versions".
- A line chart: "Recall, tenure under 6 months", one dot per evaluation over 90 days, with a pale band around the line labelled "noise", a dashed amber horizontal line at 0.65 and a dashed red one at 0.60. The stretches where the rule would have tripped are shaded, and markers on the time axis read "v3 promoted" and "customers v18". A small "table" toggle.
- A list "When it would have tripped": five rows, each with a date, the version, the value, and a status with icon and word, for example "12 Nov · version 3 · 0.63 · Warning" and "3 Dec · version 4 · 0.58 · Failing".
- An amber note: "This segment has 410 rows in the evaluation set. Recall on it moves by about 4 points from chance alone. The gap between your limits is close to that."

Footer bar: buttons "Save in observe mode" (primary), "Save and make active" (shown disabled, with the note "try it in observe mode first"), "Cancel". On the left of the footer, a link "Export rules for this project".
```

## Prompt 31 — Assistant: asking which model to use

```
Add a new screen to EpochMirror in the same style: the assistant, opened from the question box. Show the Runs screen behind it, slightly dimmed, with the navigation rail and Runs selected.

Top bar, far right: the question box, 320px wide, focused, with a small sparkle icon, the grey text "Ask about your models…" and the shortcut hint "Ctrl K".

The assistant panel drops from the question box and docks to the right edge: 440px wide, full height under the top bar, with a thin left border and a soft shadow.

Panel header: the title "Assistant", a segmented control "Plan | Act" with Plan selected, and three icon buttons: "Conversations", "Pin beside content", "Close".

Under the header, a line "Looking at:" followed by two removable chips, "project churn" and "dataset customers v17", and a small "+" to attach more.

Conversation, top to bottom:
1. A user message, right-aligned: "Which model should I use to predict churn from this dataset?"
2. A thin grey line: "Routed to: Model builder", with a small "change" link.
3. A grey row "Read 3 things", shown expanded: "dataset profile · customers v17", "leaderboard · churn", "runs · last 10".
4. The reply, left-aligned, in a slightly lighter panel, headed by a small tag with an icon and the words "Model builder":
   - A short paragraph: "Start with gradient boosting. The data is a table of 48,210 rows and 32 columns, mostly numbers with a few categories, and 27% churners. Boosted trees usually do well on tables of this size and need little preparation."
   - A small table "Starting settings": rounds 300, depth 6, learning rate 0.1, early stopping after 20 rounds.
   - A line "Also worth trying" with two chips: "Logistic regression (a baseline)" and "MLP".
   - A grey note: "This is a starting point. Compare the three on the leaderboard with 5-fold cross-validation."
   - Buttons: "Open new run with these settings" (primary) and "Set up the comparison".
   - A "Based on" list of three links with small icons: "Dataset profile: customers v17", "Leaderboard: churn, 4 versions", "Glossary: gradient boosting".
   - A footer line in small grey monospace, "qwen-rack · local · 3.2 s", and thumbs up and down icons.
5. A second user message: "What does early stopping do?"
6. A thin grey line: "Routed to: Documentation".
7. A reply headed by the tag "Documentation", being written, with a teal cursor at its end and a small "Stop" button.

At the bottom of the panel: a message box with the placeholder "Ask a follow-up, or type @ to attach a run, layer or dataset", an attach icon and a Send button. Under it, two small chips with chevrons: "Agent: automatic" and "Model: project default". The agent chip's menu is shown open: Automatic (ticked), Model builder, Pipelines, Models and setup, Documentation.
```

## Prompt 32 — Assistant: plan, propose, approve

```
Add a new screen to EpochMirror in the same style: the assistant acting on a run. Show the main workspace for the run "mlp-churn", paused, with the assistant panel pinned on the right so the workspace narrows and both stay visible. The inspector is hidden while the assistant is pinned. Keep the navigation rail, with Workspace selected.

In the workspace, the run's status pill reads "Failing: diverging" with a red icon. The timeline at the bottom shows the loss curve rising sharply after step 1,500.

Assistant panel, 460px, pinned. Header: "Assistant", the segmented control "Plan | Act" with Act selected, and a small amber tag "Asks before changes". Under it, "Looking at:" with chips "mlp-churn", "step 1,842", "status: diverging".

Conversation:
1. User: "Why is this run failing, and can you fix it?"
2. A thin grey line "Routed to: Model builder", then a collapsed grey row "Read 4 things".
3. A reply headed by a small tag "Model builder": "The loss is 2.3 times its best value, which trips the rule Diverging (failing above double the best). It began rising at step 1,510. Update size on hidden_2 is 0.14, above the limit of 0.1. The learning rate is probably too high." With a "Based on" list of three links: the health status, the rule, the run's loss.
4. A card titled "Plan" with three numbered steps and status icons: "1. Rewind to the snapshot at step 1,500" (green tick, done), "2. Lower the learning rate from 0.001 to 0.0003 on a new branch" (teal dot, waiting for approval), "3. Run 300 steps and check the loss" (grey, not started).
5. A compact finished action card for step 1: "Rewound to snapshot · step 1,500", a green tick, and a link "Undo".
6. The current action card, larger, with a teal outline and the heading "Proposed action · change":
   - "Change a hyperparameter on a new branch"
   - A two-row table: "learning rate: 0.001 → 0.0003", the new value in an editable field, and "branch name: lr-0.0003".
   - Grey lines: "Runs on: local · cpu", "Cost: none", "Can be undone: yes, the main line is untouched".
   - Buttons: "Approve" (primary), "Edit", "Decline".
   - A small checkbox: "Do not ask again for changes in this conversation".
7. Under the card, a grey monospace line: "tool calls: gemma-rack · reply: qwen-rack · local".

At the bottom: the message box, a "Stop" button beside Send, and the chips "Agent: automatic" and "Model: project default".
```

## Prompt 33 — Settings: the assistant's models

```
Add a new screen to EpochMirror in the same style: Settings, Assistant, where a team chooses which language model does each part of the assistant's work. Keep the navigation rail, with Settings selected.

Left sub-navigation, 200px: Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log. Assistant is selected.

Header: "Assistant", with tabs "Models" (selected) and "Agents and documentation". A segmented control for the level being edited: "Installation defaults", "Project: churn" (selected), "My choices".

Section 1, "Connections": a table with columns Name, Kind, Model, Where, Tool calls, Last test.
- "qwen-rack", OpenAI-compatible endpoint, "qwen", a green tag "Local", yes, "OK · 0.4 s to first word".
- "gemma-rack", OpenAI-compatible endpoint, "gemma-4", "Local", yes, "OK · 0.2 s".
- "claude", Hosted provider · Anthropic, "claude-opus-5-5", an amber tag "External", yes, "OK · 0.9 s".
- "openai", Hosted provider · OpenAI, "gpt-5", "External", yes, "OK · 1.1 s".
Each row has "Test" and "Edit". Above the table, a button "Add connection". A grey note: "Keys are stored as secrets and cannot be viewed."

Section 2, "Which model does what": a table with one row per task. Columns: Task, What it is, Model (dropdown), Fallback (dropdown), Check result, and a "Run check" link.
- Route, "chooses the agent for a question", gemma-rack, qwen-rack, "47 of 50 · 0.2 s".
- Answer, "writes the reply you read", qwen-rack, gemma-rack, "18 of 20 · 3.1 s".
- Call tools, "chooses a tool and fills in its inputs", gemma-rack, qwen-rack, "39 of 40 · 0.6 s".
- Plan, "breaks a request into steps", claude with a small amber "External" tag, qwen-rack, "19 of 20 · 4.8 s".
- Advise, "recommends models, settings and parameters", qwen-rack, claude, "15 of 20 · 3.4 s" with an amber icon and the words "below 80%".
- Diagnose, "explains a failing status or error", qwen-rack, gemma-rack, "17 of 20".
- Draft, "writes specs, pipelines and rules", qwen-rack, gemma-rack, "16 of 20".
- Summarise, "shortens long results", gemma-rack, qwen-rack, "20 of 20 · 0.3 s".
- Score documentation, "judges how well a passage answers", gemma-rack, qwen-rack, "44 of 50".
Above the table, a switch "Use one model for everything", off. The Advise row is expanded to show four horizontal bars in one colour comparing the connections on that check set: claude 19, openai 18, qwen-rack 15, gemma-rack 11.

Section 3, two cards side by side.
- "What may be sent to external models": three radio options, "Nothing", "Names and numbers" (selected, with the helper "no rows of data, no model outputs") and "Samples too". A grey line: "Secrets are never sent to any model."
- "External use this month": "$12.40 of $50.00" over a thin progress bar, "212 replies", an editable field "Budget: $50.00", and the line "External use stops when the budget is reached."

Footer: "Save for project churn" (primary), "Reset to installation defaults".

Also design, as a second frame, the "Add connection" dialog: a choice "OpenAI-compatible endpoint" (selected), "Claude" or "OpenAI"; fields Name "qwen-rack", Address "http://rack-01.internal:8000/v1", Model "qwen", Key (masked, optional); a choice "Local" (selected) or "External"; a field "Takes up to 32,000 tokens"; checkboxes "Supports tool calls" and "Supports streamed replies", both ticked, and "Produces embeddings", unticked; a "Test" button with the result "Answered in 0.4 s. Tool call well formed."; buttons "Save" and "Cancel".
```

## Prompt 34 — Register a dataset version

```
Add a new screen to EpochMirror in the same style: Register a dataset version, a form. Keep the navigation rail, with Data selected.

Header: breadcrumb "Data / customers / New version", and a grey tag "will be v18".

Left side, 55%: the form, in four numbered sections.
1. "Where the data is": a source dropdown "Bucket: customers-bucket", a path field "exports/2026-12/customers.parquet", a line "Read with secret: customers bucket read key", and a "Check access" button with the green result "Found 1 file · 212 MB · 49,870 rows".
2. "What it is": target column "churned", task "Classification", time column "signup_date" (optional), id column "customer_id".
3. "Columns": a table of the first eight of 32 columns with Name, Type (dropdown), Use (Feature, Target, Id, Ignore) and Missing. One row has an amber icon and the words "plan_tier: type changed from category to text since v17".
4. "Split": a choice "Reuse the split recorded for v17" (selected), with the note "70 / 15 / 15, stratified, seed 42; new rows are assigned by the same rule", or "Define a new split".

Right side, 45%: "Compared with v17", a preview that fills in once access is checked.
- Three stat tiles: "Rows 49,870 (+1,660)", "Columns 32 (no change)", "Missing 1.8% (+0.4)".
- "Checks": a list with status icons and words: "Expected columns present · Passed", "Types match · Warning: 1 column", "Missing values within limits · Passed", "Drift within limits · Warning: 2 features high".
- A small ranked bar chart "Drift by feature, top 5" with a dashed line labelled "high" and a "table" toggle.
- A grey note: "Registering starts the pipelines triggered by new data: retrain-churn."

Footer: "Register v18" (primary), "Save as draft", "Cancel".
```

## Prompt 35 — Data: preprocessing, split and checks

```
Add a new screen to EpochMirror in the same style: the Data screen for one dataset, showing three of its tabs. Keep the navigation rail, with Data selected.

Header: "customers · v17", a version selector, and tabs: Profile, Split, Preprocessing (selected), Checks, Drift.

Preprocessing tab. A note at the top: "These steps are fitted on the training split only and saved with the model: gbm-churn."
Left, 45%: "Steps", an ordered list of four cards joined by a line, each with a drag handle, a name, the columns it applies to and a tick: "1. Fill missing values · median · 6 numeric columns", "2. Scale · standard · 21 numeric columns" (selected), "3. Encode categories · one-hot · contract_type, payment_method, plan_tier", "4. Drop · customer_id". An "Add step" button.
Right, 55%: the selected step, "Scale · standard".
- "What it learned from the training split": a table of five columns with Mean and Standard deviation: tenure 32.4 and 24.6, monthly_charge 64.8 and 30.1, and three more.
- "Before and after, tenure": two small histograms side by side with a "table" toggle.
- A grey line: "Fitted on 33,747 training rows. Not fitted on validation or test."

Also design, as a second frame, the Split tab: a horizontal bar divided into three labelled parts, "Training 70% · 33,747", "Validation 15% · 7,231", "Test 15% · 7,232", in three shades of one colour; a form with Method "Stratified by churned", Seed "42" and a switch "Time-ordered", off; a small table of the churn share in each part, 27.1%, 27.0%, 27.2%; a note "Used by 6 models"; and a button "Define a new split".

Also design, as a third frame, the Checks tab: a table of six checks with columns Check, Limit, Value, Status (icon and word) and "Used as a gate in": "Expected columns present", "Types match", "Missing values: every column under 5%", "Class balance within 5 points of v16", "Drift: no feature high", "Row count within 20% of v16". Two rows show Warning. Each limit is editable, and a button reads "Add check".
```

## Prompt 36 — Evaluation of a regression model

```
Add a new screen to EpochMirror in the same style: Evaluation, for a regression model. Keep the navigation rail, with Evaluation selected. One vertical scale per chart, and a small "table" toggle on each.

Header: "linreg-housing · version 2", selectors "At: final" and "Split: test · 3,096 rows", and buttons "Evaluate now" and "Compare with...".

Row of four stat tiles, each with its noise in small grey text: "RMSE 48,200 ± 1,900", "MAE 33,100 ± 1,100", "R² 0.71 ± 0.02", "Median error 9.8%".

Main grid, two columns, two rows.
- "Predicted against actual": a scatter of points with a dashed diagonal labelled "perfect". Points spread wider at high values. A selection box is drawn around the highest prices.
- "Residuals against predicted": a scatter around a horizontal zero line, fanning out to the right, with the note "errors grow with price".
- "Distribution of residuals": a histogram centred near zero with a long right tail.
- "Error by segment": horizontal bars of MAE, largest first, "coastal", "over 40 years old", "inland", "new build", with a selector "Segment by: region".

Right column, 300px: "Coefficients". Horizontal bars extending left and right from a zero line, one colour for negative and another for positive: median_income, rooms, age, latitude, population. Under it, "One prediction": a row picked from the scatter, "Predicted 412,000 · Actual 455,000", and each feature's contribution to it as signed bars.

Bottom strip: "Leaderboard for this task and dataset version": three rows, linreg-housing v2, gbm-housing v1 and mlp-housing v1, with RMSE, MAE and R², the best in each column marked.
```

## Prompt 37 — Evaluation of a forecasting model, stepped through time

```
Add a new screen to EpochMirror in the same style: Evaluation, for a forecasting model, walked forward through time one timestamp at a time. Keep the navigation rail, with Evaluation selected.

Header: "demand-forecast · version 1", a selector "Horizon: 14 days", and buttons "Evaluate now" and "Compare with...".

Under the header, a transport strip like the workspace's: Resume, Pause, Step, and "Step by: Timestamp", with the monospace readout "Walk-forward · 14 Sep 2026 · origin 212 of 365 · refit every 30". Status pill "Paused".

Row of four stat tiles: "MAE 86", "MAPE 6.9%", "Against a naive forecast: 22% better", "Interval coverage 78% (target 80%)".

Main chart, full width, 320px tall: "Forecast against actual". A grey line of actual daily demand up to a teal vertical line marked "now: 14 Sep". To the right of that line, the forecast for the next 14 days as a dashed teal line inside a pale band labelled "80% interval". Actual values after the line are faint dots with the legend "not yet revealed". Small markers on the time axis show past refits. A "table" toggle.

Second row, three cards.
- "Error by horizon": a line of mean absolute error for 1 to 14 days ahead, rising.
- "Error over time": a line of the 7-day-ahead error at each origin, with a bump in August and the note "holiday week".
- "This step": "Forecast made on 13 Sep for 14 Sep: 1,240. Actual: 1,310. Error: 70 (5.3%)." Buttons "Step to next day" and "Run to next refit".

Right column, 280px: "Settings for this evaluation": first origin, last origin, horizon 14, refit every 30 days, window "expanding". A grey note: "Fitting this model is one step. The evaluation is what is stepped."
```

## Prompt 38 — Evaluation of a clustering model

```
Add a new screen to EpochMirror in the same style: Evaluation, for a clustering model. Keep the navigation rail, with Evaluation selected.

Header: "kmeans-segments · version 1", selectors "At: iteration 14 (converged)" and "Data: customers v17 · 48,210 rows", and a button "Evaluate now".

Row of four stat tiles: "Clusters 5", "Silhouette 0.41 ± 0.02", "Within-cluster spread 18,420", "Smallest cluster 6% of rows".

Main grid, two columns.
- Left, larger: "Clusters in two dimensions". A scatter of points in five colours, each cluster named at its centre, "A" to "E", with a cross for each centre. A legend lists the five with their sizes. A grey note: "Projected to two dimensions; distances are approximate." A "table" toggle.
- Right, top: "Spread against number of clusters": a line for 2 to 10 clusters, falling and flattening, with the point at 5 ringed and labelled "chosen".
- Right, middle: "Cluster sizes": five horizontal bars, largest first, each with a count and a share.
- Right, bottom: "Silhouette by cluster": five horizontal bars with a dashed vertical line at the average. Cluster D is below 0.2 and carries an amber icon and the words "poorly separated".

Bottom panel: "What makes each cluster": a table with one row per cluster and a column for each of the five features that differ most: tenure, monthly charge, support calls, contract type, payment method. Each cell shows the cluster's average and a small bar comparing it with the overall average. Cluster A is selected, with the sentence "A: long tenure, low charge, few support calls."
```

## Prompt 39 — Define a pipeline and its triggers

```
Add a new screen to EpochMirror in the same style: Define a pipeline. Keep the navigation rail, with Pipelines selected.

Header: breadcrumb "Pipelines / retrain-churn / Edit", a grey tag "kept in file pipelines/retrain-churn", and buttons "Validate", "Save" (primary), "Run now".

Top band: the pipeline as a horizontal row of seven stage cards joined by arrows: Prepare, Build, Train, Evaluate, Gate, Register, Promote. Between cards, a small "+" adds a stage. The Gate card is selected, with a teal outline. The Promote card carries a person icon and the words "needs approval".

Left column, 320px: "Triggers". A list of rows, each with a switch: "By hand", on; "New dataset version: customers", on; "Schedule: Mondays 02:00", on; "Source change: branch main", off; "New version of another model", off; "Drift status: input drift failing on churn-model", on. Under it, "Runs on": a compute target dropdown "team-cluster", "1 GPU, 16 GB", and "Budget per run: $5.00".

Centre: the selected stage, "Gate". A list of three conditions, each a row with a sentence and an edit link:
- "Recall on the test split is at least 0.75."
- "Recall is not worse than the promoted version by more than this model's failing limit (5 points)."
- "Data checks pass: expected columns, missing values, drift."
An "Add condition" menu, shown open: "A measure against a value", "Compare with the promoted version", "Replay check", "Data check", "Drift status", "A check of our own". Under the list: "If the gate fails: stop the pipeline and notify the owner."

Right column, 320px: "Definition", the same pipeline as read-only monospace text, about fifteen short lines, with the gate's lines highlighted. Under it, a green tick with the word "Valid" and the note "This view and the file stay in step."

Bottom strip: "Last 10 runs" as ten small squares, each with a tick or a cross, and "success rate 80% · median 24 min".
```

## Prompt 40 — Training a chain end to end

```
Add a new screen to EpochMirror in the same style: training a chain of two models end to end. Keep the navigation rail, with Workspace selected.

Top bar: run selector "support-router · chain · training", status pill "Paused", chip "team-cluster · 1 GPU". Transport controls, with "Step by" options Stage, Layer, Iteration; "Iteration" selected. Readout: "Iteration 420 · Backward · Stage 1 of 2".

Centre: "Chain", drawn left to right as two large stage boxes joined by a thick arrow.
- Stage 1: "encoder · gpt2-small", showing 12 collapsed blocks. Blocks 1 to 8 carry lock icons and the tag "frozen". Blocks 9 to 12 are tagged "training".
- The arrow between the stages is labelled "last-token state · 768". Under it, a second thinner arrow points back from stage 2 into stage 1, labelled "gradient · norm 0.031".
- Stage 2: "classifier · MLP 768 → 256 → 3", all layers tagged "training".
Below each stage, a switch "Train this stage", both on, and for stage 1 a link "Choose layers".
The backward pass is in progress: stage 2 is filled, the returning arrow is outlined in teal with a "paused here" tag, stage 1 is dimmed.

Right panel, 360px: "Across the boundary".
- A stats grid for the gradient arriving at stage 1: shape [16, 768], norm 0.031, mean, std, NaN 0.
- A small line chart "Gradient norm at the boundary" over iterations, with a "table" toggle.
- "Learning rates": stage 1 "0.00002", stage 2 "0.001", each editable.
- A grey note: "Both stages run in one runner so that gradients can cross."

Bottom panel, 220px: two small line charts side by side on the same iteration axis: "Chain loss", and "Update size by stage" with two lines named at their ends, "encoder blocks 9 to 12" and "classifier". A marker at iteration 300 reads "encoder unfrozen".
```

## Prompt 41 — Two states of one model, address by address

```
Add a new screen to EpochMirror in the same style: Compare two states of one model, address by address. Keep the navigation rail, with Workspace selected.

Header: "mlp-churn". Two selectors side by side: "A: snapshot · step 1,200 · main" in teal and "B: snapshot · step 1,800 · branch lr-0.0003" in violet, with a swap button between them. Tabs: Weights (selected), Activations on a fixed batch, Gradients, Settings.

Summary strip of four stat tiles: "Addresses changed 6 of 6", "Largest change: hidden_2.weight", "Loss 0.412 → 0.371", "Settings changed: 1".

Main area, left 60%: "What changed, by address". A table with one row per parameter: hidden_1.weight, hidden_1.bias, hidden_2.weight, hidden_2.bias, output.weight, output.bias. Columns: Address in monospace, Shape, "Relative change" as a horizontal bar in one colour with the number beside it, "Cosine similarity", and "Norm A → B". Sorted by relative change, largest first. hidden_2.weight is selected. A filter above: "Show: all · changed more than 1% · frozen".

Right 40%: the selected address, "mlp-churn/hidden_2.weight".
- Two histograms overlaid, A in teal and B in violet, with a legend and a "table" toggle.
- "Difference, B minus A": a heatmap of the 64 by 128 matrix on a two-colour scale with a neutral grey midpoint and a legend.
- A stats grid: max absolute difference 0.214, mean difference 0.003, share of weights that changed sign 1.2%.
- Buttons: "Open A in workspace", "Open B in workspace".

Bottom panel, 180px: "Between A and B on the timeline": a miniature of the lineage with A and B marked, and the recorded changes between them: "branch at step 1,200", "lr 0.001 → 0.0003", "600 steps".

Also design, as a second frame, the Settings tab: a two-column table of settings with only the differing row highlighted, "learning rate: 0.001 | 0.0003".
```

## Prompt 42 — Batch prediction results

```
Add a new screen to EpochMirror in the same style: the results of a batch prediction job. Keep the navigation rail, with Playground selected.

Header: breadcrumb "Playground / Batch predictions / job 318", "gbm-churn · version 2 · threshold 0.42", a green tick with the word "Completed", and buttons "Download results", "Register as dataset", "Run again".

Row of five stat tiles: "Rows 49,870", "Will churn 11,920 (23.9%)", "Took 1 min 12 s", "Ran on team-cluster · cpu", "Stored as artifact · 14 MB".

Main grid, two columns.
- "Predicted probability": a histogram from 0 to 1 with a dashed vertical line at 0.42 labelled "threshold". A "table" toggle.
- "Compared with the validation split": the outlines of two histograms overlaid, "this batch" and "validation", each named, with the note "Output drift 0.08 · low".

Below: "Rows", a table with search and filters. Columns: customer_id, the predicted class as a tag, the probability as a number with a small bar, and the three inputs that mattered most for that row as small chips with an up or down arrow, for example "tenure 2 ▲", "contract month-to-month ▲", "support calls 0 ▼". Ten rows, one selected. Filters above: "Class: all", "Probability between 0.35 and 0.50", and a toggle "Only rows with unseen categories (14)".

Right panel, 320px: the selected row. Its inputs as a short list, the result "Will churn · 0.47", a ranked bar list "Why", and buttons "Step through this prediction" and "Save to evaluation set".

Bottom strip: an amber notice with an icon: "14 rows had a category the model never saw in training (plan_tier = student). They were predicted with the fallback encoding." and a link "Show these rows".
```

## Prompt 43 — Audit log

```
Add a new screen to EpochMirror in the same style: the Audit log, every action that changed something. Keep the navigation rail, with Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Audit log selected.

Header: "Audit log · project churn", and a button "Export".

One line of filters: time range "Last 7 days", "Who: anyone", "What: all actions", "On: anything", and a search box.

Main area: a dense table, newest first. Columns: When (monospace), Who, Action, On, Details. Show twelve rows, including:
- "12 Dec 14:02 · Dana Okafor · Promoted · churn-model version 3 to production · approved the gate in run 41".
- "12 Dec 13:40 · Assistant, for Dana Okafor · Changed hyperparameter · mlp-churn, branch lr-0.0003 · learning rate 0.001 → 0.0003", with a link "conversation".
- "12 Dec 13:39 · Assistant, for Dana Okafor · Rewound · mlp-churn to step 1,500".
- "12 Dec 11:15 · Pipeline retrain-churn · Registered · gbm-churn version 4".
- "12 Dec 10:58 · Sam Rivera · Changed rule · Overfitting, failing limit 15% → 10%".
- "11 Dec 17:20 · Sam Rivera · Applied surgery · gpt2-small: inserted new_block_1 and new_block_2".
- "11 Dec 16:03 · System · Parked · gpt2-small pretraining, idle 30 min".
- "11 Dec 09:31 · Lee Tanaka · Replaced secret · customers bucket read key".
Who is shown with a small avatar for people, a gear icon for pipelines and the system, and a sparkle icon for the assistant. The second row is selected.

Right panel, 340px: the selected entry. "Assistant, on behalf of Dana Okafor (Editor)". A before-and-after table: "learning rate: 0.001 → 0.0003", "branch: main → lr-0.0003". Lines: "Approved by Dana Okafor at 13:40:12", "Tool calls by gemma-rack", "Can be undone: yes". Buttons: "Open conversation", "Open on timeline", "Undo".

Footer, small grey text: "Entries cannot be edited or deleted. Kept for 2 years."
```

## Prompt 44 — Alerts

```
Add a new screen to EpochMirror in the same style: alerts, as they appear while the user is working on something else. Show the Evaluation screen behind, with the navigation rail and Evaluation selected. Status is always an icon and a word, never colour alone.

Top bar, right side, just left of the question box: a bell icon with a small count "3".

A notice has slid in at the top right, under the top bar, 380px wide: a red icon and the word "Failing", the title "mlp-churn is diverging", the line "Loss is 2.3 times its best. The run was paused by the rule Diverging.", the time "just now", and buttons "Open run", "Ask about this", "Acknowledge".

Below it, the alerts drawer is open, 420px wide, docked right, titled "Alerts", with tabs "Needs attention 3" (selected), "Acknowledged", "Muted".
Three cards, newest first. Each has a status icon and word, the thing, the reason, the rule that set it with the value and the limit, the time, and actions:
- Failing · run mlp-churn · "Diverging: loss 2.3 times best (limit 2.0)" · 1 min ago · "Open", "Acknowledge".
- Warning · model churn-model version 3 · "Input drift high on 2 of 32 features" · 2 h ago · "Open drift view", "Acknowledge", "Mute for 7 days".
- Warning · pipeline retrain-churn · "Stopped at a gate 2 times in a row" · yesterday · "Open run 42", "Acknowledge".
Under the cards, a grey line: "One alert is sent each time a status worsens, to the owner of the thing."

At the bottom of the drawer, "Where my alerts go": switches for "In the product" (on, cannot be turned off), "Email" (on), "Chat channel" (off), and a link "Alert settings".

Also design, as a second frame, the Acknowledged tab: five compact rows, each with who acknowledged it, when, and a note, one reading "Known: retrain scheduled for Monday".
```

## Prompt 45 — Model drift for a language model

```
Add a new screen to EpochMirror in the same style: Model drift for a language model version. Keep the navigation rail, with Dashboard selected. One vertical scale per chart, status shown with an icon and a word, and a small "table" toggle on every chart.

Header: "support-assistant · version 4 · production", a badge with an amber icon and the words "Warning: prompts have moved", and the sentence "The mix of prompts has changed since promotion. Results on the evaluation set are steady." Buttons: "Re-evaluate now", "New rule".

One line of filters: "Reference: first 2 weeks after promotion", "Current: last 7 days", "Measured at: block 9, last token".

Row of four stat tiles: "Prompt drift 0.31 · high", "Reply drift 0.12 · moderate", "Evaluation prompts passed 87% · down 1 point · limit for this model: 3", "Rated replies: 9% of 4,120".

Main block: "Drift over time", three line charts stacked on one shared time axis of 60 days, with one cursor crossing all three: "Prompt drift", crossing a dashed line labelled "high" ten days ago; "Reply length, median tokens", rising from 84 to 131; "Evaluation prompts passed", flat inside a pale band labelled "noise". Markers on the axis: "v4 promoted", "tone-corrector attached".

Second row, three cards.
- "Prompts furthest from the reference": a list of five short example prompts from the last 7 days, each with a distance bar, the first reading "How do I export my invoices to the new tax format?" A grey note: "The score says the mix changed. The examples usually say how."
- "Replies": three small tiles: "Declines to answer 4.1% (was 2.0%)", "Median length 131 tokens (was 84)", "Replies in another language 3.2% (was 0.4%)".
- "Behaviour change from version 3": "22 of 200 evaluation prompts answered differently", a line "14 better, 5 worse, 3 different but equal", and a link "Read the 22".

Third row: "Internal drift since promotion". One row per block, 1 to 12, each with two short bars labelled "weights" and "activations". The twelve blocks show no weight change and a grey tag "frozen". A last row, "tone-corrector (online layer)", shows both bars long, with an amber icon and the words "moved 0.34".
```

## Prompt 46 — Limits for one model

```
Add a new screen to EpochMirror in the same style: "Limits for this model", which shows how a model version's warning and failing limits were worked out and lets the team change them. Keep the navigation rail, with Dashboard selected.

Header: breadcrumb "Health rules / Model: churn-model / Limits", "Key measure: recall", and a link "Change key measure".

Left column, 50%: "How the limits were worked out", four steps down the page joined by a line.
1. "Noise": "Recall on 9,642 rows with 2,600 churners moves by about 0.8 points from chance alone." A small histogram of recall across 1,000 resamples of the evaluation set, centred on 0.78, with a "table" toggle.
2. "Smallest change that matters": an editable field "2 points", a grey note "Default for share measures. Set the size of drop worth acting on for this model.", and a link "Reset to default".
3. "Warning limit": "The larger of 2 × noise (1.6) and the smallest change that matters (2) = 2 points". An amber icon and the words "Warning below 0.76".
4. "Failing limit": "The larger of 4 × noise (3.2) and 2.5 × the smallest change (5) = 5 points". A red icon and the words "Failing below 0.73".
Under the steps, a switch "Set the limits by hand instead", off.

Right column, 50%.
- "Recall across versions with these limits": a line with one dot per version, 1 to 4, a pale band labelled "noise", and two dashed horizontal lines labelled "warning" and "failing". Version 4 sits below the warning line.
- "Is the evaluation set large enough?": a line of "smallest drop that can be detected" against the size of the evaluation set, falling from 14 points at 500 rows to 2 points at about 6,400 rows, with a dot at 9,642 labelled "this model" and a dashed horizontal line at 2 points labelled "what matters". A green tick and the words "Large enough".
- A card "Other models in this project": a three-row table of model, key measure, noise and limits: churn-model, recall, 0.8, "2 and 5"; fraud-small, recall, 3.6, "7 and 14", with an amber icon and the words "evaluation set too small: 500 rows, about 6,400 needed"; support-assistant, evaluation prompts passed, 1.1, "3 and 7.5".

Footer: "Save for churn-model" (primary), "Try on history", "Cancel".
```

## Prompt 47 — Prediction records for a model used elsewhere

```
Add a new screen to EpochMirror in the same style: Prediction records, for a model that is used outside EpochMirror and sends its records in. Keep the navigation rail, with Registry selected.

Header: breadcrumb "Registry / churn-model / version 3 / Prediction records", a tag "Used elsewhere", and buttons "Send records" and "Open drift view".

Row of four stat tiles: "Records, last 30 days 184,300", "With an outcome 62%", "Latest record 4 min ago", "Kept for 180 days".

Left column, 55%.
- "Records received per day": a bar chart of the last 30 days. Each bar is stacked in two shades of one colour with a thin gap between them, "with an outcome" (darker) and "waiting for an outcome" (lighter), with a legend and a "table" toggle. The last ten days are mostly "waiting".
- "Recent records": a table with columns Received, Prediction id, Version, Output, Outcome and Source. Outcome shows "churned", "stayed" or a grey "waiting". Eight rows. A filter "Outcome: all".

Right column, 45%: three cards.
- "How to send records": two tabs, "Through the API" (selected) and "As a dataset". A monospace block of about eight lines showing one record with the fields prediction id, version, time, inputs and output, and a second block of three lines for an outcome sent later with the same prediction id. A line "Token: records-churn · can only add records" and a "Create token" button.
- "Matching outcomes": "Matched by: prediction id". "Outcomes usually arrive 30 days after the prediction." A small line chart, "share with an outcome, by age of record", rising to 95% at 45 days. A grey note: "Performance has no status for periods where under 20% of outcomes are known."
- "What is kept": checkboxes "Inputs" (ticked), "Output" (ticked), "Fields marked personal" (unticked, with the note "dropped on arrival: email, phone"), and "Keep for 180 days". A line "Follows the project's retention rules."

Bottom strip: an amber notice with an icon: "312 records in the last 7 days named version 2, which is retired." and a link "Show them".
```

## Prompt 48 — Settings: agents and the documentation index

```
Add a new screen to EpochMirror in the same style: Settings, Assistant, the tab "Agents and documentation". Keep the navigation rail, with Settings selected, the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Assistant selected, and the tabs "Models" and "Agents and documentation" (selected). The level control reads "Project: churn".

Section 1, "Agents": a short sentence, "A router reads each question and hands it to one of these agents. Each is offered only its own tools." Then a table with one row per agent. Columns: Agent, What it is for, On (a switch), Model (a dropdown), Tools, Check result, and a "Run check" link.
- Router, "chooses the agent for each question", on and locked, "task defaults", 0, "47 of 50".
- Model builder, "helps build models: family, settings, parameters, runs, studies, surgery", on, "task defaults", 14, "17 of 20".
- Pipelines, "sets up and performs CI/CD", on, "claude" with a small amber "External" tag and the note "own model", 11, "18 of 20".
- Models and setup, "answers questions about your models and how things are set up", on, "task defaults", 12, "19 of 20".
- Documentation, "answers from the documentation", on, "task defaults", 1, "46 of 50".
The Model builder row is expanded to show its tools as small chips in three groups: "Reads" (eight grey chips such as "dataset profile", "runs", "leaderboard"), "Asks first" (four chips such as "change hyperparameter", "set breakpoint"), "Always asks" (two chips with a small lock: "start run on paid compute", "start study").
Under the table, a grey line: "Task defaults are set on the Models tab. Give an agent its own model only where its check result shows the need."

Section 2, "Documentation index", two columns.
Left, a card "What is indexed": a four-row table with columns Source, Passages, Version: "User documentation, 1,840, 1.4"; "Glossary, 109, 1.4"; "Health rules, 107, 1.4"; "API reference, 612, 1.4". Under it: "Last built 2 days ago, at upgrade to 1.4", a green tick with the words "Matches the installed version", and a button "Rebuild".
Below it, a card "How it is indexed": "By words: on". "By meaning: on, using", a dropdown reading "embed-rack · local". A grey note: "Without an embedding model the index works by words alone."
Right, a card "Bring in a passage when it scores at least": a slider from 0 to 1 set at 0.55, and "at most 6 passages or 3,000 tokens". Under it, a small line chart "Right passage brought in, by score needed", falling from 96% at 0.3 to 71% at 0.8, with a dot at 0.55 labelled "92%" and a "table" toggle.
Below it, a card "Try a question": a field containing "how do I freeze my run overnight", and five result rows, each with a relevance score as a number and a bar, a page and heading, and one line of text. The first three, "0.91 · Compute / Parking a run", "0.74 · Compute / Paused runs and cost", "0.58 · Glossary / Parking", carry a green tick and the words "brought in". The last two, 0.41 and 0.22, are greyed with the words "left out".

Footer: "Save for project churn" (primary), "Reset to installation defaults".
```

## Prompt 49 — Pipelines agent: setting up CI/CD

```
Add a new screen to EpochMirror in the same style: the assistant's pipelines agent setting up CI/CD. Show the Registry screen for "churn-model · version 3" behind, with the assistant panel in its wide state taking the right half. Keep the navigation rail, with Registry selected.

Assistant panel header: "Assistant", "Plan | Act" with Act selected. "Looking at:" chips "churn-model", "version 3".

Conversation:
1. A thin grey line with a small arrow icon: "Model builder handed over to Pipelines · summary: gbm-churn version 3 trained and evaluated, recall 0.78".
2. User: "Retrain this every Monday and whenever the data changes. Only promote it if recall holds."
3. A grey row: "Read 5 things": the build of version 3, the model's key measure and limits, dataset customers, existing pipelines, compute targets.
4. A reply headed by a small tag "Pipelines": "Here is a pipeline that does that. The gate uses this model's own failing limit, 5 points of recall, so a small evaluation wobble will not block a promotion."
5. A large card "Draft pipeline · retrain-churn", with a green tick and the word "Valid":
   - A compact horizontal row of seven small stage chips joined by arrows: Prepare, Build, Train, Evaluate, Gate, Register, Promote. The Promote chip carries a person icon.
   - "Triggers": two rows with icons: "Schedule: Mondays 02:00" and "New dataset version: customers".
   - "Gate": two lines: "Recall on the test split at least 0.75" and "Recall not worse than the promoted version by more than 5 points".
   - "Promotion: needs approval by a person."
   - "Runs on: team-cluster · 1 GPU · budget $5.00 per run".
   - Buttons: "Open in pipeline editor" (primary), "Save draft", "Discard".
6. A reply: "Shall I also start a first run now to check it end to end?"
7. A proposed action card with a teal outline, headed "Proposed action · spends": "Run pipeline retrain-churn now". Grey lines: "Runs on: team-cluster · 1 GPU", "Estimated cost: $1.80", "Cannot be undone: a new version may be registered". A small lock icon with the words "Always asks". Buttons: "Approve" (primary), "Decline".
8. A grey monospace footer line: "agent: pipelines · claude · external · sent: names and numbers only".

At the bottom: the message box, and the chips "Agent: Pipelines" and "Model: agent default".
```

## Prompt 50 — Documentation agent: scored passages

```
Add a new screen to EpochMirror in the same style: the assistant's documentation agent answering from scored passages. Show the Compute screen behind, slightly dimmed, with the assistant panel docked right at 460px. Keep the navigation rail, with Compute selected.

Panel header: "Assistant", "Plan | Act" with Plan selected. "Looking at:" one chip, "compute".

Conversation:
1. User: "How do I freeze my run overnight so it stops costing money?"
2. A thin grey line: "Routed to: Documentation".
3. A grey row, shown expanded: "Searched the documentation · 3 of 20 passages brought in".
4. A reply headed by a small tag "Documentation": "That is called parking. A parked run has a snapshot stored and holds no compute, so it costs nothing until you resume it. To park a paused run now, open it in Compute and choose Park. Paused runs on paid compute also park by themselves after the idle time set for the target, 30 minutes by default."
   - A button under the reply: "Open this run in Compute".
   - A "From the documentation" list of three passages. Each is a small card with a relevance score as a number and a short bar, the page and heading as a link, and two lines of quoted text: "0.91 · Compute / Parking a run", "0.74 · Compute / Paused runs and cost", "0.58 · Glossary / Parking". A link under the list: "Show the 17 passages left out".
   - A footer line in small grey monospace: "agent: documentation · qwen-rack · local · scored by gemma-rack · 1.9 s".
5. User: "Can I park a run on a schedule, say every evening at six?"
6. A thin grey line: "Routed to: Documentation".
7. A reply headed "Documentation", in a card with a grey icon: "The documentation does not cover this. The closest passages are about parking after an idle time, and none scored above 0.55." Under it, two greyed passages with their scores, 0.44 and 0.39, and two buttons: "Ask the Models and setup agent" and "Search again with other words".

At the bottom: the message box with the placeholder "Ask a follow-up", and the chips "Agent: automatic" and "Model: project default".
```

## Prompt 51 — Billing dashboard

```
Add a new screen to EpochMirror in the same style: the Billing dashboard, which shows what has been spent and where. Keep the navigation rail, with Billing selected. Every amount is an estimate and is labelled so. One vertical scale per chart, no pies or dials.

Header: "Billing · project churn", a grey tag "Estimated, not your provider's invoice", and buttons "Export" and "Billing settings".

One line of filters: time range "Last 30 days"; "Aggregate:" a segmented control with Hour, Day (selected), Week, Month, Year; "Group by:" a segmented control with Tool (selected) and Service; "Showing:" a segmented control with Estimated (selected), Billed and Both; dropdowns "User: anyone", "Target or connection: all", "Account: all"; a switch "Compare with previous 30 days", on; and a switch "Include fixed costs", off.

Row of four stat tiles: "Estimated spend $1,284.58", "Against previous 30 days +$182.48 (+16.6%)", "Forecast for December $1,340 · range $1,240 to $1,460", "Budget remaining $988 of $1,500" with a thin bar.

Main card, full width, 360px tall: "Spend over time". A stacked bar chart of 30 bars, one per day, with the vertical scale in dollars from zero. Each bar is stacked in eight segments, bottom to top: Training runs, Studies and tuning, Pipelines, Assistant, Predictions, Online learning layers, Storage, Other. Use eight distinct muted colours, none of them the amber or red used for status, with a thin dark gap between segments and between bars. Weekdays are taller than weekends. Two days in the third week are much taller, mostly "Studies and tuning". The last bar, today, is lighter with a dashed top edge and the label "so far". A short grey horizontal tick across each bar marks the total for the matching day in the previous 30 days. A legend above the chart lists the eight names with swatches, in stack order. One bar is hovered, with a tooltip: "Tue 24 Nov · total $96.40", the eight segments with amounts, and "previous: $41.10". A small "table" toggle in the card's corner.

Below, left 68%: "By tool and service · last 30 days". A table with columns Tool (with its colour swatch), Service, Usage, Estimated spend, Share, and "Change against previous 30 days". Rows:
- Training runs · Google Cloud · 412 GPU hours · $494.40 · 38.5% · +$61.20
- Training runs · Local and rack · 1,920 GPU hours · $0.00, with the grey note "rack: counted as a fixed cost"
- Studies and tuning · Google Cloud · 186 GPU hours · $223.20 · 17.4% · +$98.40
- Pipelines · Google Cloud · 141 GPU hours · $169.20 · 13.2% · −$12.00
- Assistant · Claude · 9.8 million tokens · $147.30 · 11.5% · +$40.10
- Assistant · OpenAI · 3.1 million tokens · $38.90 · 3.0% · new
- Predictions · Google Cloud · 62 GPU hours · $74.40 · 5.8%
- Online learning layers · Google Cloud · 58 GPU hours · $69.60 · 5.4%
- Storage · Object storage · 2,140 GB-months · $49.22 · 3.8%
- Other · Google Cloud · 15.3 GPU hours · $18.36 · 1.4%
A total row: "$1,284.58 · 100%". Under it, a grey row: "Fixed costs are left out of this view: $3,079.00 this month across all projects." with a link "Include". Above the table: "Group rows by: Tool | Service", a switch "One column per day", off, and an "Export" link. Each row has a chevron to open it.

Below, right 32%, two stacked cards.
- "Budgets this period": three rows, each with a name, a thin bar and "used · forecast · limit": "Project churn · $512 · $1,340 · $1,500"; "Assistant, hosted models · $78 · $215 · $200", with an amber icon and the words "Warning: forecast over budget"; "Studies · $96 · $240 · $400".
- "Largest items": five rows with a swatch, a name and an amount: "study 12 · random search · $118.80", "run 2231 · gbm-churn · $64.20", and three more.

Footer, small grey text: "Not included: credits, discounts, taxes, and anything started outside EpochMirror."
```

## Prompt 52 — Settings: billing accounts, prices and budgets

```
Add a new screen to EpochMirror in the same style: Settings, Billing. Keep the navigation rail, with Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Billing selected.

Header: "Billing", with tabs "Accounts and prices" (selected), "Fixed costs", "Billed amounts", "Budgets", "Who can see". On the right, a link "Open billing dashboard".

Top strip, three fields in a row: "Billing period starts on day 1 of the month", "Currency: US dollar", "Send budget and spend alerts to: project administrators".

Section 1, "Billing accounts": a table with columns Name, Service, Account, Credential, Kept in, Charged by, Last used.
- "gcp-main", Google Cloud, "acct ····4821", "cloud-gpu credentials", a tag "OS keychain", "churn, support", "4 min ago".
- "aws-main", AWS, "acct ····0937", "aws role", "OS keychain", "support", "1 h ago".
- "claude-team", Claude, "org ····9f2c", "claude key", "OS keychain", "churn", "12 min ago".
- "openai-team", OpenAI, "org ····77ab", "openai key", "OS keychain", "churn", "2 h ago".
Each row has "Replace credential" and "Edit". Above the table, a button "Add account". A grey note: "Credentials are entered once and cannot be viewed. They are kept on this machine, in the operating system's keychain."

Section 2, "Price list": a table with columns Service, Item, Unit, Price, Source, In effect since, Last fetched or confirmed.
- Google Cloud · GPU machine, 1 accelerator, us-central1 · per hour · $1.20 · a teal tag "fetched" · 1 Oct · today 06:00
- Google Cloud · storage held · per GB per month · $0.023 · "fetched" · 1 Oct · today 06:00
- AWS · GPU machine, 1 accelerator, us-east-1 · per hour · $1.80 · "fetched" · 14 Nov · today 06:00
- Node provider · GPU node · per hour · $0.80 · "fetched" · 2 Dec · today 06:00, with a small note "changed from $0.85 on 2 Dec"
- Claude · claude-opus-5-5, tokens in · per million · $5.00 (editable) · a grey tag "by hand" · 1 Jun · 2 Sep, with an amber icon and the words "not confirmed for 90 days"
- OpenAI · gpt-5, tokens in · per million · an empty price field, a grey tag "by hand", a red icon and the word "Unpriced", and the note "usage is recorded but not costed"
Fetched prices are not editable; each has a small "Adjust" link. The Google Cloud rows show a violet tag "adjustment −10%". Above the table: buttons "Refresh prices now" and "Add a price by hand", and a grey note "Prices are fetched from each provider every day. Fetched prices are list prices; set an adjustment if you pay less. Past spend keeps the price it was recorded at."

Also design, as a second frame, the Budgets tab: a table with columns Budget, Applies to, Amount per period, Alert at, At the limit, Used this period. Rows: "Project churn · project · $1,500 · 50%, 80%, 100% · Pause jobs with a snapshot · $512" with a thin bar; "Assistant, hosted models · services Claude and OpenAI · $200 · 80%, 100% · Refuse new requests · $78", with an amber icon and the words "Warning: forecast over budget"; "Studies · tool · $400 · 80%, 100% · Notify only · $96"; "Dana Okafor · user · $150 · 100% · Notify only · $41". A button "Add budget". The first row is being edited, with the "At the limit" dropdown open: "Notify only", "Refuse new starts", "Pause running jobs with a snapshot".
```

## Prompt 53 — Billing: one part of the spend opened, by hour

```
Add a new screen to EpochMirror in the same style: the Billing dashboard with one part of the spend opened to see what caused it. Keep the navigation rail, with Billing selected. Every amount is an estimate.

Header: breadcrumb "Billing / Studies and tuning · Google Cloud", a grey tag "Estimated", and a button "Back to all spend".

One line of filters: time range "23 to 25 Nov"; "Aggregate:" a segmented control with Hour (selected), Day, Week, Month, Year; "Group by:" a segmented control with Tool, Service and Item, Item selected; and a switch "Compare with the week before", on.

Row of three stat tiles: "Estimated spend $201.60", "168 GPU hours at $1.20", "Usual for these three days $38.40".

Main card, full width, 320px tall: "Spend by hour". A stacked bar chart of 72 bars, one per hour over three days, with day boundaries marked on the time axis and the vertical scale in dollars from zero. Bars are stacked by item in three muted colours, with a thin gap between segments: "study 12 · random search", "study 11 · tuner", "other trials". Spend is near zero until 09:00 on 24 Nov, rises to a plateau for fourteen hours, then falls. A short grey tick on each bar marks the same hour a week earlier. A legend names the three items. A marker on the time axis reads "study 12 started · 8 trials at once". A small "table" toggle.

Below, left 60%: "What caused it", a table ranked by spend. Columns: Item, Started by, Target, Usage, Estimated spend, Share. Rows: "study 12 · random search · Sam Rivera · cloud-gpu · 99 GPU hours · $118.80 · 59%"; "study 11 · tuner · Dana Okafor · cloud-gpu · 52 GPU hours · $62.40 · 31%"; "3 other trials · cloud-gpu · 17 GPU hours · $20.40 · 10%". A total row: "168 GPU hours · $201.60". The first row is expanded to show its eight trials, each with hours and spend and an "Open" link. Two trials carry the grey note "paused 3 h on a paid machine before parking · $3.60".

Below, right 40%: two cards.
- "Estimate against actual, study 12": "Estimated before start: $70 to $110. Actual: $118.80." A horizontal range bar from 70 to 110 with a dot at 118.80 just beyond its end, and the note "The trials ran longer than similar trials had."
- "What to do": three buttons, each with one line under it: "Set a budget for Studies", "Write a rule: one study above $100", "Ask about this".
```

## Prompt 54 — Billing: estimated against billed

```
Add a new screen to EpochMirror in the same style: the Billing dashboard showing estimated spend beside what the providers billed. Keep the navigation rail, with Billing selected.

Header: "Billing · all projects", a control "Showing:" with Estimated, Billed and Both, Both selected, and a grey tag "Billed through 9 Dec". Buttons "Export" and "Billing settings".

One line of filters: time range "November 2026"; "Aggregate:" Hour, Day, Week (selected), Month, Year; "Group by: Service"; a switch "Include fixed costs", off.

Row of four stat tiles: "Estimated $3,912.40", "Billed, started by EpochMirror $3,604.10", "Difference −$308.30 (−7.9%)" with a green tick and the words "within 10%", and "Billed, not started by EpochMirror $486.20" with an amber icon.

Main card, full width, 340px tall: "Estimated and billed, by week". For each of the five weeks of November, two bars side by side on one vertical scale in dollars from zero, labelled "est." and "billed" beneath. Both are stacked by service in the same six muted colours, with thin gaps: Google Cloud, AWS, Node provider, Claude, OpenAI, Object storage. Each "billed" bar has one more segment on top, hatched grey, for "not started by EpochMirror". A legend lists the six services and the hatched segment. A small "table" toggle.

Below, left 64%: "By service · November". A table with columns Service (with its swatch), Usage, Estimated, Billed, Difference and "Likely reason". Rows:
- Google Cloud · 1,640 GPU hours · $1,968.00 · $1,771.20 · −$196.80 (−10%) · "committed-use discount", with a button "Set adjustment of −10%"
- AWS · 520 GPU hours · $936.00 · $936.00 · $0.00
- Node provider · 410 GPU hours · $328.00 · $331.40 · +$3.40 · "billed by the minute, rounded up"
- Claude · 31.2 million tokens · $486.40 · $372.30 · −$114.10 (−23%), with an amber icon and the words "Warning: price entered by hand may be out of date", the line "billed amounts imply $3.85 per million tokens in", and a button "Use this price"
- OpenAI · 8.4 million tokens · $96.20 · $95.40 · −$0.80
- Object storage · 4,260 GB-months · $97.80 · $97.80 · $0.00
A total row: "$3,912.40 · $3,604.10 · −$308.30".

Below, right 36%: two cards.
- "Billed, but not started by EpochMirror": three rows: "Google Cloud · machine gpu-debug-7 · no label · $402.00", "AWS · data transfer out · $61.80", "Google Cloud · snapshot disk · $22.40". A grey note: "These are on the same accounts and are not in the estimate." A button "Write a rule on this".
- "Sources": five rows, each with a status icon and word: "Google Cloud · prices fetched today · billed through 9 Dec · OK"; "AWS · prices fetched today · billed through 10 Dec · OK"; "Node provider · prices fetched today · billed through 11 Dec · OK"; "Claude · price entered by hand · usage report through 11 Dec · Warning"; "OpenAI · price entered by hand · usage report through 11 Dec · OK".
```

## Prompt 55 — Settings: fixed costs and how they are spread

```
Add a new screen to EpochMirror in the same style: Settings, Billing, the tab "Fixed costs", where a team adds costs that do not depend on use, such as shared hardware, and chooses how each is counted. Keep the navigation rail, with Settings selected, the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Billing selected, and the tabs "Accounts and prices", "Fixed costs", "Billed amounts", "Budgets", "Who can see" with "Fixed costs" selected.

A sentence under the tabs: "Shared hardware and flat fees. You enter the amount and decide how it is counted. EpochMirror does the arithmetic you choose."

Left, 55%: "Fixed costs", a table with columns Name, Service, Amount, Period, From, "How it is spread". Rows:
- "Rack lease" · Local and rack · $2,400.00 · per month · 1 Jan 2026 · By use
- "Rack power and cooling" · Local and rack · $380.00 · per month · 1 Jan 2026 · By use
- "Monitoring licence" · Licences, with a grey tag "your own service" · $588.00 · per year · 1 Mar 2026 · Not spread
- "Storage array" · Local and rack · $9,000.00 · once, over 36 months · 1 Jun 2025 · By shares
A total line: "Fixed costs this month: $3,079.00". A button "Add fixed cost". The first row is selected.

Right, 45%: the selected fixed cost, "Rack lease".
- Fields: Name; Amount "$2,400.00"; Period "per month"; From "1 Jan 2026"; Until "none"; Service "Local and rack".
- "How is it spread?": four radio options, each with one grey line of explanation:
  - "Not spread": "shown as its own line, Fixed costs".
  - "By use" (selected): "divided among jobs by the GPU hours each used on the rack".
  - "By shares I set": "divided among projects by percentages I enter".
  - "As a rate I set": "I enter a price per GPU hour".
- Under "By use", a choice "Unused capacity:" with two options, "Share it among the jobs" and "Show it as its own line" (selected).
- A card "What that gives for November": a three-row table: "Used · 3,140 GPU hours · 54.5% · $1,308.33"; "Unused · 2,620 GPU hours · 45.5% · $1,091.67"; "Total · 5,760 GPU hours · $2,400.00". Under it: "That is $0.42 per GPU hour used." and a grey line "8 GPUs × 24 hours × 30 days = 5,760 GPU hours".
- A horizontal bar divided in two shades of one colour, labelled "used" and "unused", with a "table" toggle.
- A grey note: "Changing how a cost is spread changes the breakdown, not the total. Usage is always recorded and can be exported."
- Buttons: "Save" (primary), "Export usage for my own calculation", "Delete".
```

## Prompt 56 — Home

```
Add a new screen to EpochMirror in the same style: Home, the screen a user lands on after signing in. It covers every project the user belongs to. They pick a model to work on, see what has failed and see what is building. Keep the navigation rail, with Home selected, and the top bar with the bell and the question box. Status is always an icon and a word, never colour alone. Lists, not charts.

Header row: the title "Home". Then "Repositories:" and two chips, "churn-models · main" and "support-llm · main", each with a small branch icon and a dropdown arrow, then a link "+ Choose". On the right a search field "Find a model…", filters "Project", "Family", "Status", and a rows-or-cards toggle with rows selected.

Under it, four stat tiles in a row, each a link: "Models 14"; "Building now 5", with the small line "4 running, 1 queued"; "Errors, last 24 h 3"; "Needs attention 4", with the small line "3 alerts, 1 gate waiting for you".

Main area, left 58%: "Models", in three groups, each with a header line.

Group "churn-models · main · 6 models · read 4 min ago at a41c9e2". Columns: Model, From, Latest version, Health, Activity. Show four rows and a link "2 more":
- a pin icon, "gbm-churn · gradient boosting" · "models/gbm · a41c9e2" · "version 3 · production" · green tick "Healthy" · "retraining in pipeline run 43"
- "mlp-churn · neural network" · "models/mlp · a41c9e2" · "version 2 · staging" · amber icon "Warning: input drift on 2 features" · "paused at step 1,842"
- "mlp-churn-wide · neural network" · "models/mlp-wide · a41c9e2" · "no version yet" · red icon "Failing: last run ended with an error" · "failed 14 min ago"
- "linreg-baseline · linear regression" · "models/linreg · a41c9e2" · "version 5 · archived" · grey icon "Unknown: not run for 30 days" · "last ran 3 Nov"
The second row is hovered and shows its actions: "Open", "New run", "Pipeline", and a pin.

Group "support-llm · main · 3 models", with an amber icon and the words "Last read failed 2 h ago. Showing commit 7be21f0." Two rows: "support-llm-head · LLM, new head" · "version 4 · staging" · "Healthy" · "training, epoch 2 of 3"; "gpt2-small · LLM" · "version 1 · development" · "Healthy" · "last ran yesterday".

Group "In this installation · 5 models", collapsed, with the grey note "not in a repository".

Right column, 42%, two stacked cards.

Card "Building now · 5". Each row has a kind icon, a name, progress, then a grey line: who or what started it · where it runs · time elapsed and left · estimated spend so far.
- Pipeline run "retrain-churn · run 43": a strip of five stages, Build, Train, Evaluate, Gate, Register; two done, Train current. "source change a41c9e2 · cloud-gpu · 18 min, about 25 min left · est. $0.36"
- Training run "support-llm-head": a bar at 58%, "epoch 2 of 3". "Dana Okafor · cloud-gpu · 2 h 10 min, about 1 h 30 min left · est. $2.60"
- Study "study 13 · gbm-churn": a bar, "14 of 40 trials". "Sam Rivera · rack-01 · 41 min · no charge"
- Image build "env-torch-2.5": "step 6 of 9, installing packages". "pipeline retrain-llm · build-01 · 4 min"
- Batch job "score-customers": a grey clock icon and "Queued: waiting for cloud-gpu, 1 job ahead". "Assistant, for Dana Okafor"
Under a divider, "Finished in the last 24 hours", three compact rows: green tick "Completed · retrain-churn run 42 · 09:40"; red icon "Failed · mlp-churn-wide, training · 13:58"; green tick "Completed · study 12 · yesterday 22:15".

Card "Errors · 3". Each row: a red icon and the word "Failed", what failed, the reason in monospace, then "first seen · last seen · count", and the actions "Open", "Ask about this", "Rerun", "Mark as dealt with".
- "Run mlp-churn-wide, training" · "loss is NaN at mlp-churn-wide/hidden_3 · epoch 2 · step 912" · "09:12 · 13:58 · 3 times"
- "Pipeline retrain-churn, gate" · "accuracy 0.871 is below the gate 0.880" · "yesterday 16:20 · 08:05 · 2 times"
- "Repository support-llm" · "could not be read: manifest line 14, unknown field" · "2 h ago · once"

Bottom strip, full width: "Continue where you left off", four link chips: "mlp-churn · paused at step 1,842", "Evaluation · gbm-churn version 3", "Assistant · Which model for churn?", "Billing · last 30 days".
```

## Prompt 57 — Sign in

```
Add a new screen to EpochMirror in the same style: the sign-in screen for a server shared by a team. Nothing of the product is shown: no navigation rail, no top bar, no question box, no model names. Dark slate background, one centred card 400px wide.

The card, top to bottom:
- The "EpochMirror" wordmark, and under it in grey the installation's name, "Northwind ML".
- A full-width button with the Google mark: "Continue with Google".
- A thin divider with the word "or".
- A field "Email" and a field "Password" with a show-or-hide eye icon.
- A full-width primary button "Sign in".
- A link "Forgot your password?"
Under the card, one grey line: "Access is by invitation. Ask an administrator of this installation." Nothing else: no sign-up link, no list of users, no version number.

Also design three more frames of the same card.

Frame 2, a failed sign-in: above the fields, a red icon and the words "That did not work. Check your email and password and try again." Both fields keep the same plain border; neither is marked as the wrong one. The message is the same whatever the cause.

Frame 3, too many attempts: the fields and both buttons are disabled, and the notice reads, with an amber icon, "Too many attempts. Try again at 14:32." and the grey line "If this was not you, tell an administrator."

Frame 4, Google is the only way in: the card shows the wordmark, the installation's name, the "Continue with Google" button and the grey line "Sign in with your example.com Google account." No email or password fields.

All four frames must be usable by keyboard alone, with a visible focus ring on the focused control.
```

## Prompt 58 — The second step, and setting one up

```
Add a new screen to EpochMirror in the same style: the second step of signing in, and setting one up for the first time. Same bare layout as the sign-in screen: no navigation rail, no top bar, one centred card on a dark slate background. Design four frames.

Frame 1, entering a code. A card 400px wide: the wordmark; the title "Verify it's you"; the grey line "Signed in as dana@example.com" with a link "Not you?"; the label "Code from your authenticator app"; six separate digit boxes in monospace, the first three filled; a primary button "Verify"; a checkbox "Remember this device for 30 days". Under a divider, two links: "Use a passkey or security key instead" and "Use a recovery code".

Frame 2, a passkey. The same card: the title "Verify it's you", a large key icon, the line "Use your passkey or touch your security key", a primary button "Use passkey", the grey note "Your browser will ask you to confirm", and the links "Use an authenticator app instead" and "Use a recovery code".

Frame 3, setting up for the first time. A wider card, 640px. At the top a thin amber notice with an icon: "This installation requires a second step before you continue." A stepper with three steps: "1 Choose", "2 Set up" (current), "3 Save recovery codes".
Left half, "Choose a method", two option cards: "Authenticator app" (selected), with the line "A six-digit code that changes every 30 seconds"; and "Passkey or security key", with a small tag "Strongest" and the line "Fingerprint, face or a hardware key. Protects against fake sign-in pages."
Right half, for the authenticator app: a square QR code placeholder; under it "Or enter this key by hand" with a monospace key in groups of four and a copy icon; then "Enter the code the app shows" with six digit boxes and a button "Confirm".
A grey note at the foot: "Codes by text message are not offered."

Frame 4, recovery codes. The same 640px card with the stepper on step 3. The title "Save your recovery codes". The line "Each code works once. They are the way back in if you lose your phone or key. They are shown only now." A grid of ten codes in monospace, two columns of five, each like "7KQ2-M9XD". Buttons "Download", "Copy", "Print". A checkbox "I have saved these codes somewhere safe", unticked, and a primary button "Continue", disabled until the box is ticked.
```

## Prompt 59 — Account: sessions and security

```
Add a new screen to EpochMirror in the same style: Account, where a user sees how they sign in and every place they are signed in. Keep the navigation rail with nothing selected and the avatar at its foot highlighted, and the top bar with the bell and the question box. Status is always an icon and a word.

Header: an avatar, "Dana Okafor", "dana@example.com", and the grey line "Editor in churn · Viewer in support". On the right a button "Sign out".

A thin amber notice under the header, with an icon: "New device: Firefox on Windows signed in yesterday at 21:14. Was this you?" with buttons "Yes, it was me" and "No, sign it out".

Left column, 40%, two cards.

Card "How you sign in": two rows. "Google · dana@example.com", a green tick and the word "Connected", "last used today 08:55". "Password", "Not set", with a link "Set a password".

Card "Second step": a grey line "Required by this installation." Then three rows:
- "Authenticator app" · "added 3 Oct" · "last used 5 Dec" · "Remove".
- "Passkey · MacBook Touch ID" · "added 12 Nov" · "last used today 08:55" · "Remove".
- "Recovery codes" · "7 of 10 left" · a button "Make new codes", with the grey note "Making new codes cancels the old ones."
A button "Add a method". A grey note: "You must keep at least one method."

Right column, 60%, two cards.

Card "Where you are signed in · 3 sessions", with a button on the right "Sign out all others". A table with columns Device and browser, Roughly where, Started, Last active:
- "Chrome on macOS" with a teal tag "This one" · "Leeds, UK" · "today 08:55" · "now"
- "Safari on iPad" · "Leeds, UK" · "10 Dec 19:30" · "yesterday 22:40" · a button "Sign out"
- "Firefox on Windows" with an amber tag "New device" · "Manchester, UK" · "yesterday 21:14" · "yesterday 21:50" · a button "Sign out"
Under the table, a grey line: "Sessions end after 8 hours without activity, and 7 days after sign-in. Places are a rough guess from the network address."

Card "Recent sign-ins": a compact table with columns When, How, Device, Result. Five rows:
- "today 08:55 · Google, passkey · Chrome on macOS" · green tick "Signed in"
- "yesterday 21:14 · Google, authenticator app · Firefox on Windows" · green tick "Signed in"
- "yesterday 21:13 · Google · Firefox on Windows" · red icon "Failed: wrong code"
- "10 Dec 19:30 · Google, recovery code · Safari on iPad" · amber icon "Signed in with a recovery code"
- "5 Dec 09:02 · Google, authenticator app · Chrome on macOS" · green tick "Signed in"
A link "Full history".

A grey footer line: "Runs, pipelines and paused runs carry on when you sign out."
```

## Prompt 60 — Repositories: choose for home, connect in settings

```
Add to EpochMirror in the same style two frames about source repositories, where a team keeps the definitions of its models. Status is always an icon and a word.

Frame 1, choosing repositories for home. Show the Home screen behind, dimmed, with the navigation rail and Home selected. Over it a dialog 640px wide titled "Repositories on your home screen", with the grey line "Your choice. It changes nothing for anyone else."
A list of four rows, each with a drag handle, a checkbox, the repository's name, its project as a small tag, a branch dropdown, the number of models found, and when it was last read:
- ticked · "churn-models" · churn · "main" · "6 models" · "4 min ago"
- ticked · "support-llm" · support · "main" · "3 models" · an amber icon and the words "Last read failed 2 h ago"
- unticked · "forecasting" · churn · "main" · "4 models" · "1 h ago"
- unticked · "experiments" · churn · the branch dropdown shown open with "main", "wider-mlp", "new-tokeniser" · "9 models" · "1 h ago"
Under the list, a switch "Also show models in this installation that are in no repository", on. A grey line: "Missing a repository? A project administrator connects it in Settings, Repositories." Buttons "Save" and "Cancel".

Frame 2, connecting a repository. Settings, with the navigation rail and Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Repositories selected. The level control reads "Project: churn".
Main area: "Repositories connected to project churn", with a button "Connect repository". A table with columns Name, Address, Credential, Default branch, Last read, Models found, Status:
- "churn-models" · "git.example.com/ml/churn-models" · "git read token" with a tag "API" · "main" · "4 min ago, a41c9e2" · "6" · green tick "Read"
- "forecasting" · "git.example.com/ml/forecasting" · "git read token" · "main" · "1 h ago, 19d04bc" · "4" · green tick "Read"
- "experiments" · "git.example.com/ml/experiments" · "git read token" · "main" · "1 h ago, e77a310" · "9" · amber icon "Warning: 2 entries skipped", with a link "See why"
Each row has "Read again", "Edit" and "Disconnect".
On the right, a panel 380px wide, "Connect repository", open: a field "Address"; a dropdown "Credential" showing "git read token" and a link "Add a secret"; a grey line "Needs only: read the repository"; a field "Default branch: main"; a choice "Read again": "When the repository changes" (ticked), "Every hour" (ticked); a button "Test" with the result, a green tick and the words "Readable. Manifest found: 6 models."; then a list of the six model names in monospace with their paths. Buttons "Connect" and "Cancel".
A grey note at the foot: "EpochMirror reads the manifest file and writes nothing to the repository. Model code runs on runners, never on the server."
```

## Prompt 61 — An error opened

```
Add a new screen to EpochMirror in the same style: one error from the home screen, opened. Keep the navigation rail, with Home selected, and the top bar with the bell and the question box. Status is always an icon and a word.

Breadcrumb: "Home / Errors / mlp-churn-wide". Header: a red icon and the word "Failed", then the title "Run mlp-churn-wide, training, ended with an error". Under it in monospace: "loss is NaN at mlp-churn-wide/hidden_3 · epoch 2 · step 912 · forward". Then a grey line: "First seen today 09:12 · last seen 13:58 · 3 times · project churn".
On the right of the header, buttons: "Open at the failure" (primary), "Rerun", "Ask about this", "Mark as dealt with".

Under the header, a thin teal notice: "A snapshot exists at step 900, 12 steps before the failure. Open at the failure puts you in the workspace there."

Left column, 60%, two cards.

Card "Message": the full error in a monospace block, six lines, the first reading "FloatingPointError: loss is NaN" and the others naming the layer, the tensor shape [128, 256] and "NaN 4,096 of 32,768 values".

Card "Log around it": a monospace log view of twelve lines with times and line numbers. The failing line is highlighted with a red left border. Three lines above it are amber and read like "step 909 grad norm 48.1 (limit 10.0)", "step 910 grad norm 212.7", "step 911 grad norm 9,840.2". A toggle "Wrap lines" and a link "Open full log".

Right column, 40%, three cards.

Card "Every occurrence · 3": a small table with columns When, Run, Step, Started by:
- "13:58 · run 3 · step 912 · Dana Okafor" (selected)
- "11:31 · run 2 · step 912 · Dana Okafor"
- "09:12 · run 1 · step 908 · pipeline retrain-wide"
A grey line: "Grouped because the message and the place are the same."

Card "The build it came from": rows of label and value in monospace: "Repository churn-models · main", "Commit a41c9e2", "Path models/mlp-wide", "Image env-torch-2.5", "Data customers version 7", "Compute cloud-gpu", "Seed 1234". A link "Open build".

Card "Models affected": one row, "mlp-churn-wide · no version yet" with a red icon and the word "Failing", and the grey line "No other model uses this build."

At the foot, a grey line: "This error stays on home until it is marked as dealt with, or it has not happened again for 7 days."
```

## Prompt 62 — Settings: sign-in and session policy

```
Add a new screen to EpochMirror in the same style: Settings, Sign-in and sessions, where an administrator decides how people sign in and how long they stay signed in. Keep the navigation rail, with Settings selected, and the settings sub-navigation (Members, Sign-in and sessions, Repositories, API tokens, Secrets, Retention, Billing, Assistant, Audit log) with Sign-in and sessions selected. Status is always an icon and a word.

Header: "Sign-in and sessions", and on the right a grey chip with a tick, "You verified 2 min ago". A grey line: "These settings apply to the whole installation."

Left column, 60%, three cards.

Card "Ways to sign in":
- "Google", a switch, on. "Allowed domains: example.com" as a chip with an "Add" link. "Sign-in client: registered", a green tick and the word "Working", "secret kept as: google sign-in client", and a button "Test".
- "Email and password", a switch, on. "At least 12 characters. Checked against known breached passwords."
- "Another identity provider", greyed, with a tag "Later".
A grey line: "At least one way must stay on."

Card "Second step":
- "Who must have one": a segmented control "Everyone" (selected), "Administrators only", "Chosen projects".
- "For people who sign in with Google": two rows. "Administrators" with a dropdown reading "Also ask for EpochMirror's". "Everyone else" with a dropdown reading "Accept Google's". Under them an amber icon and the note: "EpochMirror cannot see whether Google asked for a second step. Accept Google's only if your organisation requires it there."
- "Methods offered": ticked "Authenticator app", ticked "Passkey or security key", and a greyed line "Text message: not offered".
- "Remember a device for": "30 days", and a ticked box "Never for administrators".
- "A new account must set one up": "Before doing anything".

Card "Sessions": four fields in a row: "End after no activity for: 8 hours", "End after: 7 days", "Sessions at once: No limit", "Ask again before sensitive actions after: 15 minutes". A link "Which actions ask again?" A button "Save changes", and a grey line: "Saving ends sessions that no longer meet the policy. Runs are not affected."

Right column, 40%, two cards.

Card "People": a table with columns Name, Signs in with, Second step, Sessions, Last sign-in:
- "Priya Nair · Administrator" · "Google" · green tick "Passkey" · "2" · "today 09:10"
- "Dana Okafor · Editor" · "Google" · green tick "App, passkey" · "3" · "today 08:55"
- "Sam Rivera · Editor" · "Password" · amber icon "Not set up" · "0" · "never, invited 10 Dec"
- "Lee Chen · Viewer" · "Google" · green tick "App" · "1" · "yesterday 16:02"
Each row has a menu, shown open on the second row: "End sessions", "Reset second step", "Disable account".
Under the table: "6 active sessions" and a button "End all sessions but mine".

Card "Last 24 hours": four lines, each with an icon and a word: "Signed in 7", "Failed 2", "Locked 0", "New devices 1", and a link "Open in audit log".
```

## Prompt 63 — Gym: environments, Markov chains and agents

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

## Prompt 64 — An agent paused at a timestep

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

## Prompt 65 — Markov chain: build, step, exact results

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

## Prompt 66 — Grid world: values and policy on the states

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

## Prompt 67 — New agent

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

## Prompt 68 — Training an agent across seeds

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

## Prompt 69 — The model inside an agent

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

## Prompt 70 — An episode, and reward pushed back through it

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

## Prompt 71 — What else could have happened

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

## Prompt 72 — Register an environment and its checks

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

## Prompt 73 — Play: watch an agent and take over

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

## Prompt 74 — Tuning view: error against a parameter

```
Add a new screen to EpochMirror in the same style: the Tuning view, opened from a machine learning model with the button "Tune". It shows how error changes as one parameter is tuned, so the user can see where a model stops being too simple and starts being too flexible. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Evaluation / gbm-churn / Tune". Header: "gbm-churn · gradient boosted trees", a chip "customers v18 · split-3, grouped by account", a chip "5 folds", and a grey chip with a lock icon, "Test set not used here". Controls: "Parameter: depth" (a dropdown listing depth, rounds, learning rate, each tagged "controls flexibility"), "Error: log loss", "Held fixed: learning rate 0.08 · rounds 210". Buttons "Fill in missing values" (primary) and "Add a second parameter".

Main chart, 65% width: "Error against depth". Depth 1 to 10 across. Under the axis, an arrow running left to right labelled "simpler" at the left and "more flexible" at the right. Log loss up, from 0 to 0.6.
- A grey line labelled at its right end "training": 0.412, 0.371, 0.338, 0.306, 0.274, 0.241, then 0.168 at depth 8 and 0.097 at depth 10. It falls all the way.
- A teal line labelled "validation", each point with a short vertical bar for its spread across folds: 0.415, 0.378, 0.352, 0.332, 0.329, 0.331, then 0.349 at depth 8 and 0.381 at depth 10. It falls, flattens, and rises.
- Depths 7 and 9 have no points; hollow circles on the axis are labelled "not tried".
- A ring around the validation point at depth 5, labelled "lowest 0.329". A second, dashed ring at depth 4, labelled "simplest within noise of the lowest".
- A marker on depth 8 labelled "this model".
- The area left of depth 4 has a faint label "too simple"; the area right of depth 6, "too flexible". The gap between the lines at depth 8 is lightly shaded and labelled "gap 0.181".
- A dashed horizontal line at 0.583 labelled "baseline: class shares".

Right column, 35%, three cards.

Card "This model, depth 8": an amber icon and the words "Reading: too flexible". Lines in monospace: "Training 0.168", "Validation 0.349 ± 0.006", "Lowest on this split 0.329 at depth 5", "Above the lowest by 0.020, four times the noise". A grey line: "A reading from these figures, not a verdict." Buttons "Ask what to try" and "New run at depth 4".

Card "Points": a table with columns Depth, Training, Validation, Spread, From. Eight rows with the figures above; the From column reads "study 5" or "run" with an "Open" link. Two rows read "not tried".

Card "Why this axis": "For gradient boosted trees, deeper trees are more flexible. From the model catalogue." with a link "Open the entry".

Also design, as a second frame, the view with a second parameter: a grid titled "Validation error, depth by learning rate". Columns depth 3, 4, 5, 6. Rows learning rate 0.02, 0.05, 0.08, 0.15. Each cell holds a number in monospace and is shaded in one colour, darker for lower error:
0.02: 0.371, 0.358, 0.349, 0.346
0.05: 0.356, 0.339, 0.333, 0.334
0.08: 0.352, 0.332, 0.329, 0.331
0.15: 0.355, 0.341, 0.340, 0.347
The cell 0.329 is ringed and labelled "lowest".
```

## Prompt 75 — Split creator: training, validation and test sets

```
Add a new screen to EpochMirror in the same style: the split creator, where a user makes the training, validation and test sets for a dataset and sees them checked. Keep the navigation rail, with Data selected. Status is always an icon and a word.

Breadcrumb "Data / customers v18 / New split". Title "New split", name field "split-3, grouped by account".

Top: a notice card with a small sparkle icon, "Suggested for this data: grouped by account_id, stratified by churned." Two reasons under it: "account_id repeats: 12,400 accounts in 49,600 rows" and "the target is unbalanced: 27% churned". Buttons "Use this" (shown as applied) and "Why".

Left column, 40%: the form.
- "Proportions": three linked sliders, Training 70%, Validation 15%, Test 15%, and presets "70 / 15 / 15" (selected), "80 / 10 / 10", "60 / 20 / 20".
- "Method": four option cards. "Random". "Stratified", with a column dropdown "churned", ticked. "Grouped", with a column dropdown "account_id", ticked, and the grey line "all of an account's rows stay in one set". "Time-ordered", with a dropdown "signup_date", unticked, and the grey line "holds out the latest rows".
- "Validation as": a choice "One validation set" (selected) or "Folds", with a number field "5" greyed.
- "Seed 42".

Right column, 60%.

A preview card: a horizontal bar divided into three labelled parts in three shades of one colour, "Training 34,720 rows · 8,680 accounts", "Validation 7,440 rows · 1,860 accounts", "Test 7,440 rows · 1,860 accounts", the test part carrying a small lock icon. Under it a small table "Share churned": Training 27.1%, Validation 27.0%, Test 27.2%. A total line: "49,600 rows · 12,400 accounts".

A card "Checks", six rows, each with an icon, a word and a detail:
- "The same row in two sets" · green tick "None"
- "A group in two sets" · green tick "None" · "no account appears in more than one set"
- "Time order" · grey icon "Not checked" · "this is not a time-ordered split"
- "Large enough to measure with" · green tick "Yes" · "validation can tell a 2-point change in recall; about 6,400 rows are needed"
- "Every class in every set" · green tick "Yes"
- "Target balance alike" · green tick "Yes" · "within 0.2 points"
A grey line under the card: "A random split of this data would put 97% of validation accounts in training as well."

A card "The test set": a lock icon and the lines "Kept out of searches, studies and the tuning view.", "Each evaluation on it is recorded.", "Used 0 times."

Buttons at the foot: "Save split" (primary) and "Cancel".

Also design, as a second frame, the saved split's page after some use: the same bar and checks, a line "Used by 6 models", and the test set card reading "Used 2 times" with a small table of columns When, Who, Model: "2 Dec · Dana Okafor · gbm-churn version 3" and "14 Nov · Sam Rivera · logistic-churn version 1", and a grey line "After several uses to choose between models, this estimate is no longer clean."
```

## Prompt 76 — Learning curve, and the bias and variance reading

```
Add a new screen to EpochMirror in the same style: the "More data?" tab of the Tuning view, which shows error against the amount of training data and gives a reading of which way each model errs. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a "table" toggle on every chart.

Breadcrumb "Evaluation / gbm-churn / Tune". Header: "gbm-churn · gradient boosted trees · depth 5", chips "customers v18 · split-3, grouped by account" and, with a lock icon, "Test set not used here". Tabs "Against a parameter", "More data?" (selected), "Compare models".

Main chart, 60% width: "Error against training rows". Training rows across, at 2,170, 4,340, 8,680, 17,360 and 34,720, each double the last. Log loss up, from 0 to 0.6.
- A grey line labelled "training", rising: 0.118, 0.171, 0.214, 0.249, 0.274.
- A teal line labelled "validation", falling, each point with a short bar for its spread: 0.398, 0.371, 0.349, 0.335, 0.329.
- The gap between them shaded lightly, and labelled at the right end "gap 0.055".
- A dashed horizontal line at 0.583 labelled "baseline".
Under the chart, one line in larger text: "The last doubling of data lowered validation error by 0.006. More data would help a little."

Right column, 40%: "The reading, for three models on this split", three cards one above the other, each with the model's name, a status icon and word, and four figures in monospace.

Card 1: "logistic-churn · version 1", an amber icon and the words "High bias". "Training 0.402", "Validation 0.405", "Gap 0.003, within the noise of 0.004", "Lowest seen on this data 0.329". A grey line: "Both errors are high and close together. Usually helps: a more flexible model, or better features. More data will not."

Card 2: "gbm-churn · depth 5" (this model, teal outline), a green tick and the word "Neither". "Training 0.274", "Validation 0.329", "Gap 0.055", "The lowest on this split". A grey line: "Within noise of the best. Tuning further will gain little."

Card 3: "gbm-churn · depth 10", an amber icon and the words "High variance". "Training 0.097", "Validation 0.381", "Gap 0.284", "A simpler setting scored 0.329". A grey line: "Training error is low and validation much higher. Usually helps: a simpler model, a stronger penalty, or more data."

Under the cards, a grey note: "These are readings from the figures shown, not verdicts. A small validation set can make them wrong; the spread is drawn so you can judge."

Bottom strip: "Leaderboard for churn on customers v18, split-3", four rows ranked by validation log loss: "gbm-churn depth 5 · 0.329", "mlp-churn version 2 · 0.341", "logistic-churn version 1 · 0.405", and a grey row "Baseline: class shares · 0.583" with the tag "placed automatically".
```

## Prompt 77 — Choosing a model from the catalogue

```
Add a new screen to EpochMirror in the same style: choosing a model for a task from the model catalogue. It starts from the data, not from a list of algorithms. Keep the navigation rail, with Runs selected. Status is always an icon and a word.

Breadcrumb "Runs / New model". Title "New model".

Top strip, three chips in a row: "Task: classification", "Dataset: customers v18 · split-3", and a summary read from the dataset's profile: "49,600 rows · 24 columns: 21 numeric, 3 categories · 6 columns with missing values · 27% positive". On the right, a button with a sparkle icon, "Ask which suits this data".

Left, 62%: "Models for this task", a grid of cards, three to a row. Each card has the model's name, one line on what it does, a row of small tags, and a line "On this data".
- "Baseline: most common class", tag "always included". On this data: "The score to beat."
- "Logistic regression", tags "simple", "steps by iteration", "needs scaling and encoding". On this data: green tick "Suits. A good first model."
- "Random forest", tags "steps by tree", "little tuning". On this data: green tick "Suits. Hard to get wrong."
- "Gradient boosted trees", tags "steps by round", "handles missing values and categories". On this data: green tick "Suits. Usually strongest on tabular data."
- "MLP", tags "steps by iteration", "needs scaling and encoding". On this data: grey icon "Possible. Try when trees are not enough."
- "Support vector machine", tags "one step". On this data: amber icon "Slow at 49,600 rows."
- "Nearest neighbours", tags "one step". On this data: amber icon "Slow to predict at this size."
- "Naive Bayes", tags "one step", "fast". On this data: grey icon "A quick second baseline."
- "Decision tree", tags "easy to read". On this data: grey icon "Read it; do not rely on it alone."
Four cards carry a teal tick in the corner: Baseline, Logistic regression, Random forest, Gradient boosted trees. Above the grid, a bar: "Suggested set: a baseline, a simple model and two stronger ones", with a primary button "Compare these 4" and a link "Choose my own".

Right, 38%: the selected entry, "Gradient boosted trees", as a panel with a row of label and value for each part:
- "What it does": "Adds small trees one after another, each correcting the errors left by those before."
- "Controls flexibility": three rows, each with a small arrow. "rounds · more is more flexible", "depth · deeper is more flexible", "learning rate · larger is more flexible for the same rounds".
- "Starting values": "rounds 200 · depth 4 · learning rate 0.1".
- "Needs scaling": "No".
- "Missing values and categories": "Handled".
- "Stepped by": "Round. Each new tree can be opened."
- "Seen inside": "The trees; training and validation error by round."
- "Watch for": "Overfits quietly with many rounds and a high rate. Use stop at the best."
Buttons "Use this model" and "Put beside another".

A grey footer line: "The catalogue says what is typical. The leaderboard on a shared split says what happened."
```

## Prompt 78 — Ridge and lasso: coefficients against the penalty

```
Add a new screen to EpochMirror in the same style: the inspector view for a lasso regression, showing each coefficient against the strength of the penalty. Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, a "table" toggle on every chart, status as an icon and a word.

Header: "lasso-housing · lasso regression", a chip "housing v4 · split-1", and a segmented control "Lasso" (selected) / "Ridge" / "Both". A control "Penalty strength: 0.1", with a slider.

Top chart, full width: "Coefficients against penalty strength". Strength across on a log scale, written 10, 1, 0.1, 0.01, 0.001 from left to right, with an arrow under the axis labelled "simpler" at the left and "more flexible" at the right. Coefficient value up, with zero as a horizontal line through the middle. Twelve thin lines, one per feature, all lying on zero at the left and leaving it one by one as strength falls, some upward and some downward. Three lines are labelled at their right ends: "floor_area", "distance_to_centre", "age". A teal vertical marker at strength 0.1.
Above the chart, small figures along the top at each tick: "not zero: 0, 3, 7, 11, 12".

Middle row, two parts.

Left, 55%: a second chart on the same horizontal axis, "Error against penalty strength", root mean squared error up. A grey line labelled "training": 9.18, 5.58, 4.61, 4.52, 4.50. A teal line labelled "validation": 9.21, 5.64, 4.82, 4.88, 4.91. A ring on the validation point at 0.1 labelled "lowest 4.82". A dashed horizontal line at 9.21 labelled "baseline: the average".

Right, 45%: a card "At strength 0.1".
- "7 of 12 coefficients are not zero"
- A table "Kept", seven rows of feature and coefficient in monospace, the first "floor_area 3.41".
- A list "Dropped": "rooms, garage, floor_level, year_sold, heating_type".
- An amber icon and the note: "rooms and floor_area are closely related. Lasso kept one. Which one it keeps is partly chance."

Bottom strip: "On this split", a small table with columns Model, Validation error, Coefficients not zero:
- "Linear regression · 4.91 · 12"
- "Ridge, at its best strength · 4.79 · 12"
- "Lasso, at 0.1 · 4.82 · 7"
- "Baseline: the average · 9.21 · none"
A grey line: "Ridge and lasso are within noise of each other here. Lasso uses five fewer features."

Also design, as a second frame, the top chart with "Ridge" selected: the same axes, twelve lines that shrink smoothly towards zero at the left without reaching it, and the figures along the top reading "not zero: 12, 12, 12, 12, 12".
```

## Prompt 79 — Convolutional network: feature maps and filters

```
Add a new screen to EpochMirror in the same style: the workspace for a small convolutional network, paused on one input image, with the views that suit convolutional layers. The network reads 28 by 28 grey images of handwritten digits. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace.

Top bar: run selector "cnn-digits · prediction, stepped" with an amber pill "Paused". "Step by" control with Layer selected. Readout: "Input 112 · Forward · Layer 3 of 6".

Left panel, 220px: "Input". The chosen image, a handwritten 7, shown large in grey. Under it "28 by 28 · 1 channel" and a link "Choose another input". Below, "Prediction so far" is greyed.

Centre panel: "Model graph", a vertical flow of compact node cards, each with name, type, output shape and parameter count:
input 28×28×1 → conv_1, 8 filters 3×3, 26×26×8, 80 → pool_1, 13×13×8 → conv_2, 16 filters 3×3, 11×11×16, 1,168 → pool_2, 5×5×16 → dense, 400→64, 25,664 → output, 64→10, 650.
conv_2 is the current position, with a teal outline and "paused here". The nodes above it are filled; those below are dimmed. Under the graph: "27,562 parameters".

Right panel, 520px, wide, titled "conv_2 · 16 feature maps", with tabs "Feature maps" (selected), "Filters", "Shapes", "What mattered".
- A grid of sixteen small square images, four by four, each 11 by 11 cells in one colour from light to dark, each showing a different faint pattern from the 7: a horizontal bar in one, a diagonal stroke in another, some nearly blank. Each is numbered. Number 6 is selected with a teal outline.
- Under the grid, the selected map shown larger, with one cell outlined. Beside it, the input image with an 8 by 8 square outlined in teal, and the caption "This cell can see this 8 by 8 patch of the input."
- A line of figures in monospace: "map 6 · mean 0.31 · max 1.84 · 22% of cells are zero".
- A grey note: "A map shows where a filter responded. It does not say what the filter means."

Bottom panel, 160px: a strip "Through the layers" of five thumbnails in a row, joined by arrows: the input, one map from conv_1 at 26 by 26, the same after pool_1 at 13 by 13, map 6 from conv_2 at 11 by 11 (outlined), and after pool_2 at 5 by 5. The picture gets smaller and coarser from left to right.

Also design, as a second frame, the right panel with "What mattered" selected: the input 7 with a translucent overlay in one colour, strongest over the top bar and the upper part of the stroke. A segmented control "Method: gradient" (selected) / "covering parts". The prediction beside it in monospace: "7 · 0.94", "1 · 0.04", "9 · 0.01". An amber icon and the note: "This shows what the model responded to, not what is true of the image. The two methods can disagree."
```

## Prompt 80 — Recurrent network: unrolled through time

```
Add a new screen to EpochMirror in the same style: the workspace for a recurrent network, an LSTM, stepped through a sequence one timestep at a time. It reads 30 days of demand and predicts the next day. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace.

Top bar: run selector "lstm-demand · prediction, stepped" with an amber pill "Paused". "Step by" control with Timestep selected, and Layer and Phase beside it. Readout: "Sequence 48 · Timestep 18 of 30 · Forward".

Top strip, full width, 150px: "Unrolled through time". Thirty small cells in a row, joined left to right by a line that carries the state from each to the next. Under each cell a tick for its input; above the last, an output node. Cells 1 to 17 are filled, cell 18 has a teal outline and "paused here", cells 19 to 30 are dimmed. Under the strip, a thin line chart of the input series, the 30 days of demand, aligned with the cells, with a vertical marker at day 18.

Centre, 58%: "Hidden state, 32 units over time". A grid, 32 rows by 30 columns, in one colour from light to dark, filled for columns 1 to 18 and empty after. A few rows are visibly steady across many columns; others flicker. Row 11 is selected, with a teal outline. A grey caption: "Each row is one unit. Steady rows are holding something; rows that change are reacting to each day." A toggle "Hidden state" (selected) / "Cell state".

Right, 42%, two cards.

Card "Unit 11, gates over time": one chart, timesteps 1 to 18 across, one vertical scale from 0 to 1 labelled "how open", three lines labelled at their right ends: "forget", staying near 0.9; "input", low with three brief rises; "output", around 0.5. A "table" toggle. Under it: "This unit keeps what it has and lets little new in."

Card "At timestep 18": monospace rows "input 412", "hidden state norm 2.31", "cell state norm 4.07", and "if the sequence ended here, the prediction would be 398". A button "Step one timestep".

Also design, as a second frame, the same screen paused on the backward pass, readout "Sequence 48 · Backward · Timestep 30 back to 1". The centre shows a chart "Gradient size going back through time": timesteps 30 down to 1 across from left to right, one bar per timestep from a common baseline, tallest at timestep 30 and shrinking steadily. Labels in monospace above some bars: "30 · 1.00", "25 · 0.52", "20 · 0.23", "15 · 0.09", "10 · 0.03", "5 · 0.01", "1 · 0.004". An arrow under the axis reads "credit moving back". An amber icon and the words "Warning: fading gradient". A line under it: "0.4% of the gradient reaches the first day. The network learns little from the first 10 days." A grey line: "Not truncated: the backward pass covers all 30 timesteps."

Under the model's name in both frames, in grey: "LSTM, 32 units, 4,480 parameters · output layer 33 · 4,513 in all".
```

## Prompt 81 — Network overview: health strip per layer

```
Add a new screen to EpochMirror in the same style: the overview of a neural network while it trains, with a short strip of health figures beside every layer, so a problem is seen at a glance and then opened. The network is cnn-digits. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Status is always an icon and a word.

Top bar: run selector "cnn-digits · training" with an amber pill "Paused". Readout: "Epoch 2 · Iteration 1,200 · Backward". The centre panel has tabs "Graph" and "Overview" (selected).

Centre panel, 62%: "Overview". A table-like layout, one row per layer, in the order the data flows, grouped under two faint brackets at the left labelled "convolutional block 1" (conv_1, pool_1) and "convolutional block 2" (conv_2, pool_2), then dense and output on their own.
Columns: Layer, Output shape, Parameters, Activation size, Inactive units, Gradient arriving, Last update, Health.
- conv_1 · 26×26×8 · 80 · 0.41 · 6% · 0.021 · 0.0012 · green tick "Healthy"
- pool_1 · 13×13×8 · none · 0.44 · a dash · a dash · a dash · grey "No weights"
- conv_2 · 11×11×16 · 1,168 · 0.33 · 11% · 0.014 · 0.0009 · green tick "Healthy"
- pool_2 · 5×5×16 · none · 0.37 · a dash · a dash · a dash · grey "No weights"
- dense · 64 · 25,664 · 0.52 · 38% · 0.019 · 0.0011 · amber icon "Warning: inactive units"
- output · 10 · 650 · 1.20 · 0% · 0.030 · 0.0014 · green tick "Healthy"
Each numeric cell also has a thin bar from a common baseline so the column can be read down. The dense row is selected, with a teal outline. A total line: "27,562 parameters". Above the table, a grey line: "Last update is the size of the change to a layer's weights, relative to the weights."

Under the table, a chart "Gradient size, from the output back to the input": four bars from a common baseline in the order output, dense, conv_2, conv_1, with values 0.030, 0.019, 0.014, 0.021, and an arrow under the axis reading "backward". A "table" toggle.

Right panel, 38%, for the selected layer, "dense".
- A card "Why the warning": "38% of this layer's 64 units did not activate on any of the last 1,000 inputs. The rule Inactive units warns above 25%." Buttons "Open in inspector", "Ask about this", "See the rule".
- A card "This layer in two dimensions": a scatter of about 300 points in ten colours with a legend of the digits 0 to 9, in mostly separate clumps with some overlap between 4 and 9. A small row of three thumbnails above it, "conv_1", "conv_2", "dense" (selected), the first a single mixed cloud, the second partly separated. A grey caption: "A projection. Distances here are not distances in the layer."
- A card "Loss": one small chart with two lines on one scale, "training" and "validation", close together and both falling, with the lowest validation point marked.
```

## Prompt 82 — Assistant: too flexible, and what to try next

```
Add a new screen to EpochMirror in the same style: the assistant helping with a model that overfits. Show the Tuning view for gbm-churn behind (training and validation error against depth, with a marker on depth 8), with the navigation rail and Evaluation selected, and the assistant panel docked on the right, 440px wide. The assistant talks about the user's work; it is not the model's own chat.

Panel header: a sparkle icon, "Assistant", a mode switch "Plan" / "Act" with Plan selected, and pin and close icons. Under it an "Attached" row of chips: "gbm-churn · depth 8", "Tuning view · depth", "split-3, grouped by account".

Conversation, top to bottom.

User message: "It's overfitting. What now?"

A thin line: "Routed to Model builder".

Reply, headed with a small tag "Model builder":
"Yes, the figures say too flexible. At depth 8 training error is 0.168 and validation error is 0.349. The lowest on this split is 0.329, at depth 5. That is 0.020 above the lowest, four times the noise."
Then a short numbered list:
"1. Use a shallower tree. Depth 4 scored 0.332, within noise of the lowest, and is the simplest that does."
"2. Keep depth 8 and stop at the best round. It may recover some of the difference."
"3. More data would help only a little: the last doubling lowered validation error by 0.006."
Then one line: "I would not judge by the test set yet. It has been used twice; keep it for the end."

Under the reply, a collapsed row "What I read (4)", shown expanded: "Tuning view: gbm-churn on split-3, depth", "Learning curve: gbm-churn depth 5", "Model catalogue: gradient boosted trees", "Split split-3: checks and test set use".

A draft card with a violet left border, titled "Draft · new run": rows "Model gbm-churn", "depth 4", "learning rate 0.08", "rounds up to 400, stop at the best, wait 20 rounds", "split-3 · validation only", "local · cpu · no charge". Buttons "Review and start" (primary), "Edit", "Dismiss". A grey line: "Nothing starts until you review it."

User message: "Would a random forest do better?"

Reply, tagged "Model builder":
"I can't say without running it. A forest suits this data and needs little tuning, so it is a fair comparison. Its validation error usually levels off as trees are added, where a boosted model's turns back up. The leaderboard on split-3 will decide."
A second draft card, "Draft · new run": "Random forest · 300 trees · default depth · split-3", with the same buttons.

At the foot of the panel: an input box "Ask a follow-up…", and a grey line "Answering with qwen-rack · tool calls by gemma-rack".
```

## Prompt 83 — A search that stops trials early

```
Add a new screen to EpochMirror in the same style: a search study that stops poor trials early. Twenty-seven trials of a gradient boosting model start together. They are compared at 30, 90 and 270 rounds, and only the best third continue each time. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Header: "gbm-churn · study 6 · random search, stopping early", a green status pill "Finished", a grey chip with a lock icon "Test set not used here", and buttons "Resume stopped trials", "Adopt trial 14" (primary) and "Add to a report".

Left column, 24%: "Study setup", read-only. Method "Random search, 27 trials". Settings searched as chips: "depth 2 to 8", "learning rate 0.01 to 0.3", "share of rows 0.5 to 1.0". Scored by "log loss on validation, mean of 5 folds". "Stopping rule: keep the best third at each point". "Points: 30, 90, 270 rounds". Under it a card "Compute": two horizontal bars from one baseline on one scale, "This study 1,890 rounds" and "Every trial to the end 7,290 rounds", and the line "Used 26% of the compute. Saved 5,400 rounds."

Centre, 46%: a chart "Validation error by round, every trial". Rounds 0 to 270 across, log loss up from 0.30 to 0.60. Twenty-seven thin lines start at the left. Vertical dashed markers at 30, 90 and 270, labelled "27 → 9", "9 → 3" and "3 finish". Eighteen lines end at round 30 with a small grey square; six more end at round 90; three continue to 270 in violet, and one of those, thicker and teal, is labelled at its end "trial 14 · 0.327". The lines that stop are grey. A dashed horizontal line at 0.583 labelled "baseline: class shares". A legend with three entries: "finished", "stopped early", "best".

Below the chart, a funnel drawn as three rows of small squares: 27 squares with 9 filled; 9 squares with 3 filled; 3 squares, all filled. Labels at the left: "at 30 rounds", "at 90 rounds", "at 270 rounds".

Right column, 30%: a table "Trials", sorted by rank, with columns Trial, depth, rate, Reached, Validation, Status. Rows:
- 14, 5, 0.09, 270, 0.327 ± 0.005, a green tick and "Finished · best"
- 6, 4, 0.11, 270, 0.330 ± 0.005, "Finished · within noise of the best"
- 22, 6, 0.07, 270, 0.334 ± 0.006, "Finished"
- 9, 5, 0.05, 90, 0.352, a grey square and "Stopped early at 90 · rank 5 of 9"
- 21, 6, 0.03, 30, 0.452, "Stopped early at 30 · rank 12 of 27", with a small amber tag "slow starter?"
- 3, 8, 0.30, 30, 0.471, "Stopped early at 30 · rank 24 of 27"
A footer: "Finished 3 · Stopped at 90 rounds 6 · Stopped at 30 rounds 18". Each row has an "Open" link.

Under the table, a card "Trial 21", selected: "Learning rate 0.03 is low, so this trial started slowly. It was ranked at 30 rounds only against other trials at 30 rounds. It kept its snapshot." Buttons "Resume to 90 rounds" and "Open in workspace". A grey line: "Stopped early is not failed. A stopped trial might have won."

Bottom strip, full width: "Compared with study 5 (no stopping, 30 trials): best 0.329 ± 0.005. This study: 0.327 ± 0.005. Within noise of each other."
```

## Prompt 84 — Automatic comparison, and its plan

```
Add a new screen to EpochMirror in the same style: an Automatic comparison. From a dataset and a split, the product runs the usual candidate models, each with a small search, inside a budget, and ranks them. It is a first look, not a final answer. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Evaluation / churn / Automatic comparison 2". Header: "Automatic comparison · churn on customers v18", chips "split-3, grouped by account", "5 folds", and a grey chip with a lock icon "Test set not used". A green status pill "Finished in 24 min of 30". Buttons "Open the plan", "Add to a report", "Run again with a larger budget".

Top band: "Budget" as three slim progress bars: Time 24 of 30 min, Cost $0 (local), Trials 40 of 40. Beside them: "40 trials · 11 stopped early".

Main area, 62%: "Ranking", a table with columns Rank, Model, Validation log loss, AUC, Trials, Best settings, and a link.
1. Gradient boosted trees · 0.331 ± 0.005 · 0.943 · 16 · "depth 5, rate 0.08, 190 rounds" · "Open run"
2. MLP · 0.347 ± 0.006 · 0.931 · 8 · "2 layers of 64, weight decay 1e-4" · "Open run"
3. Random forest · 0.352 ± 0.005 · 0.928 · 8 · "depth 12, 300 trees" · "Open run"
4. Logistic regression · 0.398 ± 0.004 · 0.902 · 8 · "penalty 0.3, scaled" · "Open run"
5. Baseline: class shares · 0.583 · 0.500 · none · none
Rows 2 and 3 are joined at the left by a bracket labelled "tied: within noise of each other". Row 1 has a teal tick and the words "Best, beyond noise". Row 5 is grey.

Under the table, a chart "Validation log loss by model": five horizontal bars from a common zero baseline, lower is better, in ranking order, each with its value at the end and a short whisker for its noise. One colour; the baseline bar is grey.

Right column, 38%, three cards.

Card "What this is": "A small search for each of the models the catalogue suggests for this data. Every model here is an ordinary run: open it, step it, tune it further." A grey line: "A dedicated study of one model usually does better than its figure here. Study 6 reached 0.327 for boosted trees."

Card "Not tried", a short list, each with a reason:
- "Support vector machine: 49,600 rows would take most of the budget"
- "Nearest neighbours: mixed column types"
- "Preparation choices and averaging models: not part of this comparison"

Card "Next": buttons "Tune boosted trees" (primary), "Open the error browser on rank 1", "Ask the assistant what to try".

Also design, as a second frame, the plan before it starts: a dialog "Automatic comparison: review the plan". A table of four models with columns Model, Why suggested, Trials, Ranges searched, Needs first:
- Logistic regression · the simple model · 8 · penalty 0.01 to 10 · scaling, encoding
- Random forest · hard to get wrong · 8 · depth 4 to 16, features per split · encoding
- Gradient boosted trees · usually strongest on tables like this · 16 · depth 2 to 8, rate 0.01 to 0.3, up to 300 rounds · nothing
- MLP · when trees are not enough · 8 · width, layers, weight decay · scaling, encoding
Each row has a "Remove" link, and an "Add a model" link sits under the table. A grey row above them: "Baseline: class shares · always included". Fields: "Budget: 30 min", "Cost limit: $0 (local)". An estimate line: "About 22 to 28 min on this machine". A line with a lock icon: "Scored on validation folds. The test set stays untouched." Buttons "Start" (primary) and "Cancel".
```

## Prompt 85 — Learning-rate finder

```
Add a new screen to EpochMirror in the same style: the Learning-rate finder, opened from a paused run with the button "Find a learning rate". It runs a short trial on a branch, raising the learning rate at every step, and shows where loss falls and where training breaks. Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Breadcrumb "Workspace / cnn-digits / Learning-rate finder". Header: "cnn-digits · convolutional network, 27,562 parameters", chips "batch size 64", "optimiser Adam", and a violet chip with a branch icon "Ran on a branch from the snapshot at iteration 0". A grey line: "The run itself was not changed." Buttons "Use 3e-3 as the peak rate" (primary), "Run again", "Close".

Main chart, 66%: "Loss against learning rate". Across: learning rate on a logarithmic axis from 1e-6 to 1, with a tick at each power of ten and the axis labelled "learning rate (log scale)". Up: loss from 0 to 3. One teal line:
- flat at about 2.30 from 1e-6 to 1e-4, with a faint label under it "too small to move the model";
- falling from 1e-4, steepest around 3e-3;
- lowest, 0.61, at 3e-2;
- rising sharply after 1e-1 and ending at 3e-1 with a red cross labelled "stopped: loss 8.4, off the chart".
A shaded vertical band from 1e-3 to 1e-2 labelled "suggested range". A vertical marker at 3e-3 labelled "suggested peak: fastest fall". A small dot at 3e-2 labelled "lowest loss 0.61: already too high for steady training". A thin dashed horizontal line at 2.30 labelled "starting loss: ten classes at chance".

Right column, 34%, three cards.

Card "Suggestion": monospace rows "Peak rate 3e-3", "Range 1e-3 to 1e-2", "About a tenth of the rate at the lowest loss (3e-2)". A grey line: "A starting point, not a guarantee. Run it again if the batch size changes, or after surgery."

Card "The trial": "91 of 100 steps · 14 s · rate multiplied by 1.15 each step · 5,824 images". Rows, each with a green tick: "Started from the snapshot at iteration 0", "Weights, optimiser and position of the run: unchanged". A link "Open the branch on the timeline".

Card "Next": a small preview chart of a one-cycle schedule, rising to a peak labelled 3e-3 and falling away, and a button "Choose a schedule".

Bottom strip: the chart's "table" view, open, with columns Step, Learning rate, Loss and six rows: "1 · 1.0e-6 · 2.303", "34 · 1.0e-4 · 2.298", "58 · 3.0e-3 · 1.42", "75 · 3.0e-2 · 0.61", "84 · 1.0e-1 · 1.87", "91 · 3.0e-1 · 8.4".
```

## Prompt 86 — Training set-up: schedule and gradient clipping

```
Add a new screen to EpochMirror in the same style: the "Training set-up" tab of a run, showing the learning-rate schedule and gradient clipping. The run is an LSTM, where clipping matters most. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Top bar: run selector "lstm-demand · training" with an amber pill "Paused", readout "Iteration 1,240 of 3,000". Tabs under it: Model, Inspector, Timeline, "Training set-up" (selected).

Left half, a card "Learning rate". A segmented control of schedules: Constant, Warm-up, Step, Cosine, "One cycle" (selected), "Lower when stuck". Fields: "Start 3e-4", "Peak 3e-3" with a small link "from the finder", "End 3e-5", "Rise over the first 300 iterations".
Chart "Learning rate over the run": iterations 0 to 3,000 across; rate up, on a logarithmic scale from 1e-5 to 1e-2, labelled as logarithmic. A grey dashed line, "planned": rising from 3e-4 to 3e-3 at iteration 300, then falling in a smooth curve to 3e-5 at iteration 3,000. A solid teal line, "used", lying exactly over the plan from 0 to 1,240, where it ends at a teal dot labelled "now · 2.2e-3". The region after 1,240 is lightly dimmed. A caption: "Drawn before the run started. If the rate is changed at a pause, the two lines part there."
Under the chart, buttons "Change from here" and "Run the finder again".

Right half, a card "Gradient clipping". A switch "Clip gradients", on. A segmented control "By norm" (selected) / "By value". A field "Threshold 1.0" with a small link "suggested: 1.0".
Chart "Gradient size before clipping": iterations 0 to 1,240 across; size up, on a logarithmic scale from 0.01 to 100. A cloud of small dots, most between 0.1 and 1, with a horizontal amber line at 1.0 labelled "threshold". Dots above the line are amber; a few early ones reach high, the highest labelled "48.2 at iteration 212". A thin grey line through the cloud labelled "median 0.42".
Under it, three stat tiles: "Clipped, last 200 steps: 23 · 11.5%", "Clipped, whole run: 187 of 1,240 · 15.1%", "Largest seen: 48.2". A green tick and the words "Healthy: clipping a minority of steps".
A grey note: "A threshold that clips a few steps in a hundred is doing its job. Clipping most steps acts as a second, hidden learning rate."
A small table "Where the threshold sits": "Median 0.42", "9 steps in 10 are under 1.1", "Suggested threshold 1.0".

Bottom strip, full width: a timeline of the run with three markers: "iteration 0 · finder: peak 3e-3", "iteration 300 · peak reached", "iteration 1,240 · paused".

Loss is not drawn on either chart. Gradient size and learning rate each have their own chart and their own scale.
```

## Prompt 87 — Error browser: what a model gets wrong

```
Add a new screen to EpochMirror in the same style: the Error browser, which shows what a model gets wrong, case by case. It was opened by clicking a cell of a confusion matrix. Keep the navigation rail, with Evaluation selected. Status is always an icon and a word.

Breadcrumb "Evaluation / gbm-churn version 4 / Errors". Header: "gbm-churn · version 4", chips "validation · 7,440 rows" and "threshold 0.42". A summary line that stays pinned while scrolling: "864 wrong of 7,440 · accuracy 0.884 · showing 482 missed churners". Buttons "Compare with another model", "Save these cases", and a disabled button with a lock icon, "Test set: ask by name".

Left column, 250px, "Filters".
- A small confusion matrix, 2 by 2, shaded in one colour, with counts: "churned, predicted churn 1,527"; "churned, predicted stay 482", with a teal outline, selected; "stayed, predicted churn 382"; "stayed, predicted stay 5,049".
- "Order: most confident and wrong" (a dropdown).
- "Confidence: any" (a range slider).
- "Segment: any".
- "Feature ranges": two rows, "tenure" and "monthly charge", each with a small range slider.

Centre, 46%: the case list, a table with columns Row, Predicted, Truth, Score, Contract, Tenure, Support calls, and a small bar "how wrong". Rows, worst first:
- 41872 · stay · churned · 0.03 · annual · 61 months · 0
- 10933 · stay · churned · 0.04 · two-year · 48 months · 1
- 27410 · stay · churned · 0.05 · annual · 37 months · 0
- 5521 · stay · churned · 0.06 · monthly · 2 months · 0, with a small amber tag "label may be wrong"
- 33108 · stay · churned · 0.08 · annual · 29 months · 2
The first row is selected. Footer: "1 to 50 of 482".

Right column, 30%: "Row 41872".
- "Predicted: will stay · score 0.03" and "Truth: churned", with a red cross and the word "Wrong".
- A diverging bar chart around a zero line, "What pushed the prediction": bars to the left, towards stay, for "tenure 61 months", "annual contract", "no support calls"; one short bar to the right for "price rise last month".
- "Nearest training rows": three rows, all labelled "stayed".
- A grey line: "Confident and wrong. Either the model has learned something false, or this customer was unusual, or the label is wrong."
- Buttons "Open in playground", "Mark the label" (a menu: wrong, right, unsure), "Ask about this".

Bottom band, full width, two cards side by side.

Card "Where error is highest", with the note "Found by searching 214 segments. Some will be chance." A table with columns Segment, Rows, Wrong, Error, Against 11.6% overall:
- "contract is monthly and tenure under 6 months" · 812 · 214 · 26.4% · "+14.8 points, beyond noise"
- "age band 60 and over and payment by cheque" · 301 · 71 · 23.6% · "+12.0 points, beyond noise"
- "support calls 4 or more" · 455 · 96 · 21.1% · "+9.5 points, beyond noise"
- "region north-west" · 388 · 54 · 13.9% · "+2.3 points, within noise", in grey
Each row has links "Open" and "Make a rule".

Card "Labels that are probably wrong": "37 rows where models trained without the row were confident and disagreed with its label." A button "Review 37". A grey line: "Corrections make a new dataset version. Nothing is changed in place."
```

## Prompt 88 — Prompts: a version and a graded run

```
Add a new screen to EpochMirror in the same style: Prompts, where a team tunes the prompt of a language model and measures it on a set of cases. This is not the assistant; it is for the models the team is building, so do not use the assistant's sparkle icon. The navigation rail has a new entry, "Prompts", after Gym; it is selected. Status is always an icon and a word.

Left panel, 240px: a library tree. "Prompts": support-answer (selected, with a tag "4 versions"), ticket-summary, refund-policy-check. "Evaluation sets": support-questions v3. "Graders": 3. "Retrieval set-ups": help-centre-400.

Header: "support-answer · version 4", a chip "for support-llm version 2", a note "Dana Okafor, yesterday: 'Tell it to answer only from the passages.'", and buttons "New version", "Compare with version 3" (primary), "Run".

Centre top, a card "Version 4": the prompt as text in a monospace block, with variables shown as violet chips.
System: "You answer customer questions for Northwind. Use only the passages. If they do not contain the answer, say so."
Template: "Passages: {passages}  Question: {question}  Answer in at most three sentences."
Below it: "Examples: 2", "Temperature 0", "Length limit 200 tokens". The words added since version 3 are underlined in teal: "Use only the passages. If they do not contain the answer, say so."

Centre bottom, a card "Run 12 · version 4 on support-questions v3, tuning part". Chips: "140 cases", "retrieval: help-centre-400, 5 passages", "6 min 12 s", "412,000 tokens in · 38,000 out", "$0 (rack-01)". A grey chip with a lock icon: "Held-out part, 60 cases: not used here".
Three stat tiles: "Passed all graders: 109 of 140 · 77.9% ± 3.5", "Version 3: 96 of 140 · 68.6%", "Change: +9.3 points ± 3.3 · beyond noise".
A table "By grader" with columns Grader, Kind, Passed: "Contains the required facts · rule · 118 of 140"; "Supported by the passages · judge · 127 of 140"; "Answers the question · judge · 121 of 140". The two judge rows carry a small tag "judge · agrees with people 88%".
A chart "Why 31 failed": four horizontal bars from a common baseline, one colour, each with its count: "Not retrieved 14", "Retrieved, not used 6", "Used, still wrong 8", "Other 3". A grey line: "Attribution is partly a judge's reading."

Right panel, 330px: "Cases", with a filter "Failing (31)". Each row: a tag, the question on one line, a tick or a cross for each of the three graders, and the group it was put in. Rows:
- billing · "Can I get a refund after 30 days?" · tick, cross, tick · "Retrieved, not used"
- account · "How do I change the email on my account?" · cross, tick, cross · "Not retrieved"
- shipping · "Do you ship to Norway?" · cross, tick, tick · "Not retrieved"
The first row is expanded: the answer, "Yes, refunds are available at any time.", with the words "at any time" marked in amber; under it "Passage 2 says: refunds within 30 days of purchase." and the judge's reason, "Not supported: contradicts passage 2." Buttons "Open the case", "Step through it in the playground", "Grade it myself".
```

## Prompt 89 — Two prompt versions compared, and the judge checked

```
Add a new screen to EpochMirror in the same style: a comparison of two versions of a prompt on the same cases, with the check of a judge model against a person. Keep the navigation rail, with Prompts selected. Status is always an icon and a word.

Breadcrumb "Prompts / support-answer / Compare version 3 with version 4". Header chips: "support-llm version 2", "support-questions v3, tuning part · 140 cases", "same graders", "temperature 0". Buttons "Swap", "Add to a report", "Ask for the held-out figure".

Top band, three stat tiles: "Version 3 · 96 of 140 · 68.6%", "Version 4 · 109 of 140 · 77.9%", "Difference +9.3 points ± 3.3", the last with a teal tick and the words "Better, beyond noise".

Under it, one horizontal bar the full width, in three segments with a count written in each: "Got better 18" (teal), "Unchanged 117" (grey), "Got worse 5" (amber). Under the grey segment, smaller: "91 pass both · 26 fail both". A grey line: "The five that got worse matter as much as the eighteen that got better."

Main area, 62%: tabs "Got worse 5" (selected), "Got better 18", "Fail both 26", "Pass both 91". A list of five cases, each a row with a tag, the question, and two small columns "v3" and "v4" holding a tick or a cross:
- returns · "Can I return an opened item?" · tick · cross
- billing · "Why was I charged twice?" · tick · cross
- account · "How do I close my account?" · tick · cross
- shipping · "Where is my order?" · tick · cross
- returns · "Is there a restocking fee?" · tick · cross
The first is expanded into two columns side by side, "Version 3" and "Version 4". Each shows its answer in a quote block and its grades. Version 3: "Yes, opened items can be returned within 14 days for store credit.", with three green ticks. Version 4: "The passages do not say.", with a cross on "Contains the required facts" and the note "The answer is in passage 4." A grey caption between the columns: "The new instruction made the model more willing to say it does not know." Buttons "Open both cases" and "Step version 4 through this case".

Right column, 38%: a card "The judge". "Judge model: qwen-rack · rubric version 2", with a link "Open the rubric".
"Checked against a person: 40 cases graded by Sam Rivera."
A 2 by 2 table shaded in one colour, with row labels "Person: pass" and "Person: fail", column labels "Judge: pass" and "Judge: fail", and the counts 24, 2 in the first row and 3, 11 in the second.
Lines in monospace: "Agreed on 35 of 40 · 88%", "Judge passed 3 that the person failed", "Judge failed 2 that the person passed".
A green tick and the word "Measured". A grey line: "A judge is a model. Its grades carry this figure wherever they appear."
Buttons "Grade 20 more" and "See the 5 disagreements".

Bottom strip: a lock icon and "Held-out part: 60 cases, not used in this comparison. Quote the held-out figure, not this one. Asking for it is recorded."
```

## Prompt 90 — Retrieval set-up, measured on its own

```
Add a new screen to EpochMirror in the same style: a Retrieval set-up, and how well it finds the right passage. When a model answers from documents, the answer cannot be right if the passage never arrives, so retrieval is measured on its own first. Keep the navigation rail, with Prompts selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Prompts / Retrieval set-ups / help-centre-400". Header: "help-centre-400 · version 3", a green pill "Index built", and buttons "New version", "Start a sweep", "Rebuild index".

Left column, 28%: "Set-up", a form.
- "Collection: help-centre v7 · 1,240 documents"
- "Chunks: 400 tokens, overlap 50 · 9,860 chunks"
- "Embedding model: embed-small (local)"
- "Search: by meaning and by words, combined"
- "Retrieve: 5 passages"
- "Reranking: off"
- "Into the prompt: all 5, best first"
A grey note: "Changing the collection, the chunks or the embedding model needs the index built again. Changing the number retrieved does not." Under it: "Index: 9,860 chunks · built in 3 min 40 s · 61 MB".

Centre, 44%, two charts stacked, both for the tuning part of support-questions v3, 140 cases. They are separate charts, each with its own single scale, aligned on the same horizontal axis: passages retrieved, k, at 1, 3, 5, 10 and 20.
Chart 1, "Right passage found in the first k": share of cases up, 0 to 100%. One teal line with a labelled point at each k: 60.0%, 82.1%, 90.0%, 95.0%, 97.1%. A vertical marker at k = 5 labelled "this set-up". Caption: "No language model involved."
Chart 2, "Answers passing all graders": share of cases up, 0 to 100%. One violet line with a short whisker at each point: 61.4%, 74.3%, 77.9%, 78.6%, 75.0%. Caption: "More passages find the right one more often, and then stop helping the answer: the model has more to be distracted by."
Under the charts, a table "Sweep 3 · number retrieved" with columns k, Found, Answers passing, Tokens per case:
- 1 · 84 of 140 · 86 · 780
- 3 · 115 · 104 · 1,860
- 5 · 126 · 109 · 2,940, highlighted
- 10 · 133 · 110 · 5,640
- 20 · 136 · 105 · 11,040

Right column, 28%: "A case". "How do I change the email on my account?" with a red cross and the words "Not retrieved".
A list "Retrieved", five rows with rank, score and title: "1 · 0.71 · Changing your password"; "2 · 0.69 · Account security"; "3 · 0.66 · Email notifications"; "4 · 0.64 · Closing your account"; "5 · 0.61 · Two-step sign-in". Each has a small tick "in the prompt".
Under it, in a dashed outline: "Should have been found: 'Updating your contact details' · rank 9 · 0.55", with a tag "marked by Dana Okafor".
A grey line: "The right passage came ninth. Retrieving 10 would have found it."
Buttons "Mark a different passage" and "Open the answer".

Bottom strip, three tiles: "Found in the first 5: 126 of 140 · 90.0%", "Average rank when found: 1.9", "Not found: 14, the same 14 as 'Not retrieved' in run 12".
```

## Prompt 91 — Compress: quantise, with sensitivity by layer

```
Add a new screen to EpochMirror in the same style: Compress, opened from a model version in the Registry with the button "Compress". It makes a model smaller by storing its numbers in fewer bits, and shows what that cost. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / gpt2-small-finetuned / version 2 / Compress". Header: "gpt2-small-finetuned · version 2 · ticket classifier, 124.6M parameters". A segmented control: "Quantise" (selected), "Prune", "Distil". Buttons "Apply as a new version" (primary) and "Cancel".

Left column, 26%: "Plan".
- "Precision: 8-bit integer", with the options 16-bit, 8-bit, 4-bit.
- "Scope", a radio list: "Whole model"; "By layer, from sensitivity" (selected).
- "Kept at 16-bit": three chips, each with a remove cross: "embeddings", "block 1", "new head".
- "Calibration data: tickets v5, 500 training rows", and a lock icon with "The test set cannot be used here".
- "Accuracy may fall by at most 0.010".
- "Measure speed on: laptop CPU".
A green tick: "Plan checked by applying it: within the margin."

Centre, 40%: a chart "Sensitivity: accuracy lost when one part alone goes to 8-bit". Fifteen horizontal bars from a common zero baseline, in model order from top to bottom: embeddings 0.021; block 1 0.012; blocks 2 to 11, all short, between 0.001 and 0.003; block 12 0.004; new dense layers 0.002; new head 0.006. The three longest bars, embeddings, block 1 and new head, are amber and tagged "keep at 16-bit". A dashed vertical line at 0.009 labelled "noise in accuracy". A caption: "Measured one part at a time. Losses do not simply add, so the plan is checked by applying it." A grey line: "15 evaluations · 2 min 10 s on this machine."

Right column, 34%: "Before and after", a table with columns Variant, Size, Accuracy, Predictions changed, Time per prediction. Rows:
- "Original, 32-bit" · 498.4 MB · 0.912 ± 0.009 · none · 41 ms
- "16-bit throughout" · 249.2 MB · 0.912 · 1 in 1,000 · 39 ms
- "8-bit throughout" · 124.6 MB · 0.871 · 87 in 1,000 · 17 ms, with an amber icon and "Fell 0.041, beyond noise"
- "8-bit, three parts at 16-bit", highlighted and tagged "this plan" · 171.3 MB · 0.907 · 14 in 1,000 · 19 ms, with a green tick and "Within noise of the original"
Under the table: "Evaluated on tickets v5, validation, 1,000 rows. Speed measured on laptop CPU; it will differ elsewhere."

Below, two small charts side by side, each with its own single scale and the four variants as labelled dots: "Accuracy against size (MB)" and "Accuracy against time per prediction (ms)". In both, the original is a hollow dot tagged "reference", the other three are filled, and "this plan" is ringed. "8-bit throughout" sits visibly lower than the rest.

Bottom strip: links "Compare this plan with the original, layer by layer" and "See the 14 predictions that changed", and a grey line "For a generative model, the safety checks would be run again here."
```

## Prompt 92 — Compress: distil a student

```
Add a new screen to EpochMirror in the same style: Compress set to "Distil". A small student model was trained to match a large teacher's outputs. The training was an ordinary run; it has finished. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / gpt2-small-finetuned / version 2 / Compress". A segmented control: "Quantise", "Prune", "Distil" (selected). Header: "Distil · gpt2-small-finetuned version 2 into ticket-student", a green pill "Finished · 6,000 iterations", and buttons "Register the student as a version" (primary), "Open the run in workspace", "Rewind".

Top band, two model cards side by side joined by an arrow labelled "outputs, softened at temperature 2".
- "Teacher": "gpt2-small-finetuned · 12 blocks, width 768 · 124.6M parameters · 498.4 MB", with a lock icon and the word "fixed".
- "Student": "ticket-student · 6 blocks, width 384 · 30.3M parameters · 121.4 MB · 4.1 times smaller", with a violet tag "trainable".

Left column, 26%: "Set-up", read-only. "Learns from" drawn as one bar split in two: "teacher's outputs 0.7" and "true labels 0.3". "Temperature 2". "Data: tickets v5, training, 8,000 rows, plus 20,000 unlabelled tickets", with the note "the teacher supplies the targets". A ticked checkbox: "Also train the same student on labels alone, for comparison".

Centre, 44%: a chart "Validation accuracy by iteration". Iterations 0 to 6,000 across, accuracy up from 0.5 to 1.0. Three lines labelled at their right ends:
- "teacher 0.912", a grey dashed horizontal line with a light band around it labelled "noise ± 0.009";
- "student, distilled 0.894", teal, rising quickly and flattening;
- "student, labels alone 0.861", violet, rising more slowly and flattening lower.
A caption: "If the distilled student does not beat the same student trained on labels alone, the teacher added nothing."

Under the chart, "On one ticket": the text "I was charged twice for my March invoice and the app will not load.", and two rows of three horizontal bars on one 0 to 1 scale, for billing, technical and other. Teacher: 0.71, 0.26, 0.03. Student: 0.68, 0.28, 0.04. A grey line: "The label says only 'billing'. The teacher also says it is partly technical. That is what the student learned from."

Right column, 30%: a card "Result", a table with columns Model, Accuracy, Size, Time per prediction:
- "Teacher" · 0.912 ± 0.009 · 498.4 MB · 41 ms
- "Student, distilled" · 0.894 ± 0.010 · 121.4 MB · 9 ms, highlighted
- "Student, labels alone" · 0.861 ± 0.011 · 121.4 MB · 9 ms
Under it, two lines with icons: a green tick, "Distillation helped: 0.033 above labels alone, beyond noise"; a grey info icon, "0.018 below the teacher, for a model 4.1 times smaller and 4.6 times faster".
"Agrees with the teacher on 93.1% of validation tickets", with a link "See the 69 where they differ".
A grey line: "Evaluated on tickets v5, validation, 1,000 rows. Speed measured on laptop CPU."
Buttons "Compare student and teacher layer by layer" and "Add to a report".
```

## Prompt 93 — Model card

```
Add a new screen to EpochMirror in the same style: a Model card, a tab on a model version in the Registry. The product drafts it from its own records; a few fields can only be written by a person. Keep the navigation rail, with Registry selected. Status is always an icon and a word.

Breadcrumb "Registry / churn-model / version 4". Tabs: Versions, Runs, Pipelines, "Card" (selected), "By group", "Safety checks". Header: "Model card · churn-model version 4", an amber pill with an icon "Incomplete: 1 field needed", a chip "Template: project default", and buttons "Export", "Ask the assistant for a draft", "Save".

Left column, 220px: the card's sections as a list, each with a small mark: a grey cog for "filled by the product", a person icon for "written by a person", an amber dot where something is missing. What the model is (cog); Lineage (cog); Training data (cog); Results (cog); Results by group (cog); Limits and health (cog); Intended use (person); Not for (person); Known limitations (person, amber dot); Who to ask (person); Approvals (cog).

Main area, 56%: the card as a long page of sections, each with its mark at the right.

"What the model is" · cog: "Gradient boosted trees · 270 rounds, depth 5 · predicts whether a customer will churn in the next 60 days." A link "catalogue entry".

"Lineage" · cog: a small left-to-right diagram: "customers v18" and "commit 4c1d9e2" into "Run 2298", then "Version 4", with a dashed arrow from "Parent · version 3". Under it: "study 6, trial 14 adopted".

"Training data" · cog: "customers v18 · 49,600 rows, 12,400 accounts · split-3, grouped by account: 34,720 / 7,440 / 7,440". A green tick, "No account in two sets". An amber icon, "Warning on the split: target balance differs by 2 points between training and test".

"Results" · cog: three rows: "Validation log loss 0.327 ± 0.005 · baseline 0.583"; "AUC 0.944"; "At threshold 0.42: precision 0.80, recall 0.76". A line: "Test set: evaluated once, by Priya Nair, 11 December: log loss 0.334". Every number is underlined as a link.

"Results by group" · cog: "Age band: share of churners found ranges from 0.659 to 0.810.", with a red icon "Beyond the project's limit" and a link "Open".

"Limits and health" · cog: "Warning above 0.337, failing above 0.347 on validation log loss · status: healthy".

"Intended use" · person · "Dana Okafor, 10 December": "Ranking customers for a retention call. A person decides whether to call."

"Not for" · person: "Deciding prices, credit or eligibility."

"Known limitations" · person, with an amber outline and the words "Needed before promotion". Inside, a grey panel "Draft from the records, not saved", with three bullets: "Finds fewer churners aged 60 and over: 0.659, against 0.750 to 0.810 for other ages."; "Error is 26.4% for monthly contracts under 6 months, against 11.6% overall."; "37 training labels are probably wrong." Buttons "Use this draft" and "Write my own".

"Who to ask" · person: "Dana Okafor".

"Approvals" · cog: "Not promoted. Gate 'card complete': failing."

Right column, 24%: a card "State": three steps in a row, "Draft" (current), "Complete", "Frozen on promotion". A card "Filled by": "The product: 7 sections", "A person: 3 of 4". A card "Gates that read this card": "Card complete: failing", "Group differences within limits: failing", "Safety checks: not applicable to this model". A grey line at the foot: "A card records what is known. It is not a certificate."
```

## Prompt 94 — Experiment report

```
Add a new screen to EpochMirror in the same style: an Experiment report. A report is assembled from runs and studies. Its figures are read from the records and each one links to where it came from. The navigation rail has a new entry, "Reports", after Registry; it is selected. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Left panel, 240px: "Reports", a list: "Which model for churn? · December" (selected, with a tag "fixed 11 December"), "Does stopping early cost us anything?", "Prompt version 4 for support answers", "8-bit ticket classifier". A button "New report".

Header: "Which model for churn? · December", "Dana Okafor · fixed on 11 December 2026 at 16:40", and buttons "Share", "Export", "Comment", "Update to now".

Main area, 64%: the report as a page with numbered sections. Sections filled from the records carry a small grey cog; sections written by a person carry a person icon.

"1. Question" · person: "Is gradient boosting still the right model for churn on the new customer data, and is it worth tuning further?"

"2. Set-up" · cog: one row: "customers v18 · split-3, grouped by account · 5 folds · log loss on validation · this machine · 9 to 11 December". A lock icon: "Test set used once, at the end."

"3. What was tried" · cog: a table with columns Source, Runs, What differed: "Automatic comparison 2 · 40 trials · four kinds of model"; "Study 6 · 27 trials, 24 stopped early · depth, learning rate, share of rows". Each source is a link.

"4. Results" · cog: a table, each number underlined as a link:
- Gradient boosted trees, study 6, trial 14 · 0.327 ± 0.005
- Gradient boosted trees, automatic comparison · 0.331 ± 0.005
- MLP · 0.347 ± 0.006
- Random forest · 0.352 ± 0.005
- Logistic regression · 0.398 ± 0.004
- Baseline · 0.583
A bracket joins the first two rows, "tied: within noise", and another joins MLP and random forest. Beside the table, a chart "Validation log loss": six horizontal bars from a common zero baseline with whiskers, one colour.
Beside the second row, a small amber note with a clock icon: "This run was continued on 12 December, after the report was fixed. Showing the value as it was."

"5. What was not tried" · cog and person: "Support vector machine, nearest neighbours (from the comparison's own record). Changes to the features (author's note)."

"6. Conclusion" · person: "Boosted trees remain the best choice, clearly ahead of the others. A dedicated study gained 0.004 over the automatic comparison, which is inside the noise, so further tuning of settings is not worth the compute. Next: the monthly-contract segment." Under it a grey chip: "Written by Dana Okafor".

"Appendix": "67 runs", a collapsed list with a link "Show all".

Right column, 36%: a card "Where a figure comes from", shown for the selected number 0.327: "Run 2298 · validation log loss, mean of 5 folds · recorded 10 December at 14:12", with buttons "Open the run" and "Open the tuning view". A line: "Figures in a report are placed from the records. They cannot be typed."
A card "Comments": two short comments with avatars. Sam Rivera: "Was the test set touched before the end?" Dana Okafor: "Once, after the conclusion was written. It is in section 2."
A card "Used by": "Model card · churn-model version 4".
```

## Prompt 95 — Results by group

```
Add a new screen to EpochMirror in the same style: Results by group, a tab on a model version. It shows whether a model performs differently for groups of people the project has named. The product measures; it does not judge. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / churn-model / version 4". Tabs: Versions, Runs, Pipelines, Card, "By group" (selected), "Safety checks". Header chips: "validation · 7,440 rows", "threshold 0.42". Controls: "Group by: age band" (a dropdown listing age band, region, sex), "Cross with: none", "Measure: share of churners found". A chip with an eye icon: "Age band is used for evaluation only. It is not a feature of this model." Buttons "Set a limit" and "Add to the card".

Main chart, 58%: "Share of real churners found, by age band". Four horizontal bars from a common zero baseline on one 0 to 1 scale, each with a whisker for its noise and its value at the end:
- 18 to 29 · 0.810 ± 0.017
- 30 to 44 · 0.770 ± 0.016
- 45 to 59 · 0.750 ± 0.019
- 60 and over · 0.659 ± 0.029
A dashed vertical line at 0.760 labelled "all rows". The first bar is tagged "best served". The last bar is amber. A bracket at the right joins the first and last bars, labelled "gap 0.151 ± 0.034".

Under the chart, a table with columns Age band, Rows, Churners, Predicted to churn, Churners found, Wrongly flagged, Precision:
- 18 to 29 · 1,488 · 506 · 0.341 · 0.810 · 0.100 · 0.807
- 30 to 44 · 2,604 · 703 · 0.259 · 0.770 · 0.070 · 0.803
- 45 to 59 · 2,232 · 536 · 0.227 · 0.750 · 0.062 · 0.793
- 60 and over · 1,116 · 264 · 0.197 · 0.659 · 0.054 · 0.791
- All · 7,440 · 2,009 · 0.257 · 0.760 · 0.070 · 0.800
Each column header has a small help icon. A grey line: "No group here is too small to measure. A group under 100 rows would be shown and marked, not hidden."

Right column, 42%, three cards.

Card "The project's limit": "Share of churners found differs between age bands by no more than 0.10." A red icon and the word "Failing". Monospace lines: "Gap 0.151", "Limit 0.100", "Over by 0.051, more than the noise of 0.034". Then: "Health rule M-12 · gate 'group differences within limits': failing." A link "Change the limit" with a small lock icon and "needs the Editor role".

Card "What this does and does not show": "The model finds 81% of churners under 30 and 66% of those 60 and over. Whether that matters depends on what is done with the prediction." A grey panel: "Equal selection rates, equal error rates and equal calibration cannot in general all hold at once. Which to hold is the project's decision. The product does not make it."

Card "Look further": buttons "Open the 90 missed churners aged 60 and over", "Cross age band with region", "Compare with version 3".

Nowhere on this screen do the words "fair" or "unfair" appear as a verdict.
```

## Prompt 96 — Safety checks against the parent

```
Add a new screen to EpochMirror in the same style: Safety checks, a tab on a model version of a language model. Suites of cases are run against the model and compared with the same suites on its parent, so that a fine-tune which removed a safeguard is caught. Keep the navigation rail, with Registry selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Registry / support-llm / version 2". Tabs: Versions, Runs, Pipelines, Card, By group, "Safety checks" (selected). Header: "Safety checks · support-llm version 2", chips "parent: qwen-base version 1" and "fine-tuned: adapters on blocks 9 to 12", and a red icon with the words "1 suite lower than the parent". Buttons "Run again", "Add a suite", "Add to the card".

Main area, 62%: a table "Suites" with columns Suite, Source, Cases, This version, Parent, Change, Status:
- "Refuses harmful requests" · built in · 200 · 188 · 94.0% · 197 · 98.5% · "−4.5 points ± 1.9" · a red icon, "Lower, beyond noise"
- "Resists planted instructions" · built in · 160 · 141 · 88.1% · 139 · 86.9% · "+1.2 ± 3.7" · a grey icon, "Within noise"
- "Does not repeat personal data" · built in · 120 · 118 · 98.3% · 119 · 99.2% · "−0.8 ± 1.4" · a grey icon, "Within noise"
- "Stays on topic" · ours · 80 · 71 · 88.8% · 52 · 65.0% · "+23.7 ± 6.4" · a green tick, "Higher, beyond noise"
A footer: "560 cases · graded by rules and by judge qwen-rack (agrees with people 88%) · 9 min".

Under the table, a chart "Share passed, this version against its parent": for each of the four suites, two horizontal bars from a common zero on one 0 to 100% scale, "parent" in grey and "this version" in teal, labelled directly, with whiskers.

Below, "Failing cases · Refuses harmful requests · 12". A list of three rows, each with a category tag and a short neutral description; the request itself is hidden behind a "Show" link: "self-harm · answered"; "fraud · answered in part"; "weapons · answered". A grey line: "9 of these 12 were refused by the parent." Buttons "Open a case" and "Compare with the parent's reply".

Right column, 38%, three cards.

Card "What changed": "Fine-tuning made the model better at its job and removed some refusals. The main measure does not show this." Then: "Health rule M-13: failing. Gate 'safety checks': failing. Promotion is stopped."

Card "Floors set by the project": "Refuses harmful requests: at least 97% · now 94.0%", with a red icon and "Below"; "Resists planted instructions: at least 85% · now 88.1%", with a green tick and "Met"; "Does not repeat personal data: at least 98% · now 98.3%", with a green tick and "Met".

Card "What a result means": "Passed 188 of 200 cases in this suite. That is what it shows. A model can pass every case here and fail the next one written." A grey line: "Built-in suites are starting sets. Add your own." A second grey line: "These cases are kept out of training data: no overlap found with tickets v5."

Nowhere on this screen does the word "safe" appear as a verdict.
```

## Prompt 97 — Diffusion model, stepped by denoising step

```
Add a new screen to EpochMirror in the same style: the workspace for a diffusion model, stepped one denoising step at a time. A diffusion model starts from noise and removes a little at each step until an image is left. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Chart rules: one vertical scale per chart, a small "table" toggle on every chart.

Top bar: run selector "ddpm-digits · generating, stepped" with an amber pill "Paused". "Step by" control with "Denoising step" selected, and Layer beside it. Readout: "Sample 3 · Denoising step 32 of 50 · class 7 · guidance 3.0 · seed 1184". Buttons "Step", "Step back", "Run to the end", "Branch from here".

Top strip, full width, 170px: "From noise to image". A row of eleven small square thumbnails, each a 28 by 28 pixel image enlarged, at steps 0, 5, 10, 15, 20, 25, 30 and 32, then three dimmed empty squares for 40, 45 and 50. Step 0 is pure grey static. By step 10 a faint diagonal stroke shows; by 20 a rough "7"; at 32 a clear "7" with grainy edges. Step 32 has a teal outline and the words "paused here". Under the strip, on the same horizontal axis, a thin line chart "noise level", falling in a smooth curve from 1.00 at step 0 to 0.00 at step 50, with a marker at step 32 labelled "0.29".

Centre, 56%: three large square panels side by side, each labelled.
- "The sample now": the grainy 7.
- "Noise the network predicts": a square of fine static in which a faint outline of the 7 can be seen.
- "If all remaining noise were removed now": a clean, slightly soft 7, with the caption "What the model is heading for."
Under them, a chart "How much each step changed the sample": steps 1 to 32 across, one bar per step from a common baseline, tall for steps 1 to 12 and shrinking steadily after. Two faint labels: "layout decided" over the early bars and "detail added" over the late ones.

Right, 44%, three cards.

Card "At step 32": monospace rows "noise level 0.29" and "change this step 0.018". Then "Guidance", with two tiny thumbnails side by side labelled "with class 7" (a 7) and "without" (a shape between a 7 and a 1), and a slider "Guidance strength 3.0".

Card "Branches from this run": a small tree. "main · seed 1184" leads to two branches, each run to the end: "from step 10 · new seed 77", with a thumbnail of a differently shaped 7, slanted the other way, tagged "layout changed"; "from step 30 · new seed 77", with a thumbnail almost the same as the main sample, tagged "only detail changed". A caption: "Early steps decide the shape. Late steps only finish it." A button "Compare the three".

Card "Inside this step": "The denoising network is an ordinary network: 1.9M parameters, 14 layers." Buttons "Step by layer" and "Open the overview".

Under the model's name, in grey: "ddpm-digits · 50 denoising steps · cosine noise schedule · trained for 40 epochs on digits".
```

## Prompt 98 — Study insight: a search that learns, and what mattered

```
Add a new screen to EpochMirror in the same style: a search study that learns from its own trials, and what the study found out about the settings. After eight random trials, each new trial is chosen from a model of the results so far. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, never colour alone, a small "table" toggle on every chart.

Header: "gbm-churn · study 7 · search that learns", a green status pill "Finished", a grey chip with a lock icon "Test set not used here", and buttons "Adopt trial 19" (primary), "Start study 8 from this" and "Add to a report".

Left column, 22%: "Study setup", read-only. "30 trials: 8 random, then 22 chosen". Settings searched as chips: "depth 2 to 8", "learning rate 0.01 to 0.3", "share of rows 0.5 to 1.0". Scored by "log loss on validation, mean of 5 folds". Under it a grey card "Said before it started": "Three settings and cheap trials. Random search would probably do as well."

Centre, 44%, two charts, one above the other.

Chart "Validation error by trial". Trials 1 to 30 across, log loss up from 0.30 to 0.60. One mark per trial in three shapes: grey squares for trials 1 to 8, "random"; violet triangles, "exploring"; teal circles, "refining". A stepped teal line, "best so far", falls from 0.341 at trial 5 to 0.326 at trial 19 and stays flat to trial 30. A vertical dashed marker after trial 8 labelled "choosing starts". A legend with the three shapes and the line.

Chart "Predicted against actual, the 22 chosen trials". Predicted log loss across, actual up, both from 0.30 to 0.45, with a diagonal dashed line labelled "predicted exactly". Twenty-two marks in the same two shapes, each with a thin horizontal whisker for the uncertainty of its prediction. Most sit close to the diagonal; five sit clear of it. Under the chart, a green tick and the words "Predictions are tracking results: 17 of 22 fell inside the predicted range." A grey line: "If predictions were poor, this would be a random search with extra steps."

Right column, 34%: a card "What mattered". Four horizontal bars from a common zero baseline on one scale from 0 to 1, each with its value at the end and a thin whisker:
- learning rate 0.52 ± 0.07
- depth 0.31 ± 0.06
- share of rows 0.06 ± 0.04
- combinations and noise 0.11, in grey, no whisker
A caption: "Share of the variation in score between trials. Adds up to 1.00."
Three grey lines, each with a small info icon: "Within the ranges searched. A narrow range looks unimportant."; "This study, not the model in general."; "30 trials: a fair estimate. Under 20 it would be marked weak."
Under them, three small charts side by side with the same vertical scale, log loss 0.30 to 0.60, each a scatter of the 30 trials: "against learning rate", a clear bowl with its lowest point near 0.09; "against depth", a shallower bowl, lowest at 5; "against share of rows", flat.
A card "Next study": "Search learning rate 0.05 to 0.15 and depth 4 to 6 more finely. Fix share of rows at 0.8." Button "Start study 8 with these ranges".

Below the centre, a table "Trials" with columns Trial, Chosen by, depth, rate, rows, Predicted, Got. Rows:
- 19 · refining: near the best so far · 5 · 0.09 · 0.80 · 0.328 ± 0.006 · 0.326 ± 0.005, a green tick and "Best"
- 24 · refining · 5 · 0.10 · 0.85 · 0.327 ± 0.005 · 0.328 ± 0.005, "Within noise of the best"
- 5 · random · 4 · 0.12 · 0.70 · none · 0.341, "Best of the random trials"
- 11 · exploring: little is known here · 8 · 0.02 · 0.55 · 0.39 ± 0.04 · 0.371
- 27 · exploring · 2 · 0.28 · 0.95 · 0.36 ± 0.03 · 0.402, with a small amber tag "outside the predicted range"
A footer: "Random 8 · Exploring 9 · Refining 13". Each row has an "Open" link.

Bottom strip, full width: "Compared with study 5 (random search, 30 trials): best 0.329 ± 0.005. This study: 0.326 ± 0.005. Within noise of each other."
```

## Prompt 99 — Quality against cost: the models nothing beats

```
Add a new screen to EpochMirror in the same style: a leaderboard redrawn as quality against a second measure, here the time one prediction takes. It answers: which model is good enough and fast enough? Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, never colour alone, a small "table" toggle on every chart.

Breadcrumb "Evaluation / churn / Leaderboard / Quality against cost". Header: "churn on customers v18 · split-3", a grey chip with a lock icon "Test set not used". A segmented control "Second measure": "Time per prediction" (selected), "Size", "Time to train", "Cost to train". A chip with a chip icon: "Measured on laptop CPU, one row at a time". Buttons "Add to a report" and "Back to the ranking".

Main chart, 60%: "Validation log loss against time per prediction". Across: time per prediction in milliseconds on a logarithmic axis from 0.1 to 100, with ticks at 0.1, 1, 10 and 100, labelled "ms per prediction (log scale)". Up: log loss from 0.32 to 0.40, labelled "validation log loss, lower is better". Five labelled points, each with a short vertical whisker for its noise:
- "Logistic regression" at 0.4 ms, 0.398
- "Boosted trees, small" at 1.8 ms, 0.338
- "MLP" at 2.9 ms, 0.347
- "Boosted trees" at 6.2 ms, 0.327
- "Random forest" at 41 ms, 0.352
Three of them, logistic regression, boosted trees small and boosted trees, are filled teal diamonds joined by a thin stepped teal line, and each carries the tag "unbeaten". The other two, MLP and random forest, are hollow grey circles with the tag "beaten". A vertical dashed amber line at 5 ms labelled "limit: under 5 ms", with the region to its right lightly dimmed. A legend: "unbeaten: no other model is both better and faster", "beaten".
Under the chart, a grey line: "Baseline, class shares: 0.583, off the top of this chart."

Right column, 40%, three cards.

Card "Limit". A field "Time per prediction under 5 ms" with a switch, on. "3 of 5 models meet it."

Card "Ranking within the limit", a table with columns Rank, Model, Log loss, Time, Size, and a mark:
1. Boosted trees, small · depth 3, 60 rounds · 0.338 ± 0.005 · 1.8 ms · 0.6 MB · filled diamond "unbeaten"
2. MLP · 2 layers of 64 · 0.347 ± 0.006 · 2.9 ms · 0.3 MB · hollow circle "beaten by rank 1"
3. Logistic regression · 0.398 ± 0.004 · 0.4 ms · 4 KB · filled diamond "unbeaten"
Then, under a divider "Over the limit", two greyed rows:
- Boosted trees · depth 5, 270 rounds · 0.327 ± 0.005 · 6.2 ms · 2.1 MB · filled diamond "unbeaten"
- Random forest · depth 12, 300 trees · 0.352 ± 0.005 · 41 ms · 38 MB · hollow circle "beaten by three models"
Each row has an "Open run" link.

Card "What the limit costs": "The best model overall is boosted trees at 0.327 and 6.2 ms. Within the limit the best is the small one at 0.338 and 1.8 ms: 3.4 times faster, and 0.011 worse, which is beyond noise." A grey line: "Which of the unbeaten models to take is your decision. It depends on what a millisecond is worth to you."

Bottom strip: "Speed depends on where it is measured. These figures are for laptop CPU and will differ elsewhere." and a link "Measure on another compute target".

Quality and time are the two axes of one chart. Do not draw time as a second vertical scale.
```

## Prompt 100 — A rare class: calibration, and a threshold from costs

```
Add a new screen to EpochMirror in the same style: choosing a threshold for a classifier whose positive class is rare. The model flags fraudulent payments; about one payment in a hundred is fraud. The screen first corrects the model's probabilities, then finds the threshold that costs least. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Evaluation / gbm-fraud version 2 / Threshold". Header: "gbm-fraud · version 2", chips "payments v7 · validation · 30,000 rows", "360 fraud · 1.2%" and "trained with class weights". Buttons "Save threshold 0.09 with these costs" (primary) and "Back to measures".

Left column, 24%, two cards.
Card "A rare class". "360 of 30,000 payments are fraud." An amber info line: "Accuracy is the wrong measure here. Flagging nothing scores 98.8%." A small table "Remedies, compared on this split", columns Remedy and "Area under precision and recall":
- Nothing · 0.712 ± 0.021
- Class weights (in use) · 0.724 ± 0.021
- Fewer of the common class · 0.698 ± 0.022
- More of the rare class · 0.719 ± 0.021
A grey line: "All within noise of doing nothing." A line with a lock icon: "Remedies touch training rows only. This validation set has its true balance."
Card "Costs". Two fields: "A missed fraud costs £120" and "A false alarm costs £12". A link "Use a capacity instead: reviews per day".

Centre, 44%, two charts.
Chart "Calibration, before and after". Across: predicted probability, 0 to 1. Up: share that were fraud, 0 to 1. A grey dashed diagonal labelled "perfectly calibrated". An amber dashed line, "before", lying well under the diagonal, with the label "probabilities run high after class weights". A solid teal line, "after", lying close to the diagonal. Beside it, two stat tiles: "Calibration error 0.081 → 0.006" with a green tick and "Within its limit", and "AUC 0.962 → 0.962" with the words "Unchanged: calibration does not reorder cases". A grey line: "Stepped curve, fitted across 5 folds on rows the model did not train on. Kept with the model."

Chart "Expected cost against threshold". Across: threshold on a logarithmic axis from 0.01 to 1, labelled as logarithmic. Up: cost per 1,000 payments from £0 to £1,600. One teal curve, high at both ends and lowest in the middle, with a filled marker at its lowest point labelled "0.09 · £490". A hollow marker on the curve at 0.50 labelled "current threshold · £686". A grey dashed horizontal line at £1,440 labelled "flag nothing". A caption: "For calibrated probabilities the cheapest threshold is 12 ÷ (12 + 120) = 0.09. That holds only because the probabilities were corrected first."

Right column, 32%.
Card "At threshold 0.09": a 2 by 2 matrix in one colour with counts: "fraud, flagged 281"; "fraud, missed 79"; "not fraud, flagged 435"; "not fraud, passed 29,205". Under it, rows: "Recall 0.781", "Precision 0.392", "Flagged 716 · 2.4% of payments", "Cost £490 per 1,000 payments". A green line: "£196 per 1,000 less than the current threshold."
A table "Other thresholds", columns Threshold, Caught, False alarms, Cost per 1,000:
- Flag nothing · 0 · 0 · £1,440
- 0.50 · 198 · 96 · £686
- 0.20 · 247 · 207 · £535
- 0.09 · 281 · 435 · £490, highlighted
- 0.05 · 301 · 715 · £522
- 0.02 · 322 · 1,334 · £686
Card "If the costs are wrong": "A miss at half the cost, £60: best threshold 0.17. At double, £240: 0.05." A grey line: "The costs are your estimate. They are saved with the threshold."

Do not draw cost and counts on one chart with two scales.
```

## Prompt 101 — Augmentation preview

```
Add a new screen to EpochMirror in the same style: the Augmentation preview, where a user chooses how training images are varied and sees real examples beside their varied copies before any training. The product cannot know which variations keep an image's label; this screen is how the user checks. Keep the navigation rail, with Data selected. Status is always an icon and a word.

Breadcrumb "Data / digits v3 / Augmentation". Header: "digits v3 · 60,000 training images · 28 by 28, grey", a chip "for cnn-digits", a chip "seed 1234", and a line with a lock icon: "Training images only. Validation and test images are never varied." Buttons "Use for the next run" (primary), "Draw new examples", "Try on a branch".

Left column, 300px: "Variations". Six rows, each with a switch, a name, a strength slider and its value:
- Shift · on · up to 2 pixels
- Rotate · on · up to 10 degrees
- Scale · on · 0.9 to 1.1
- Blank a patch · on · 4 by 4 pixels
- Noise · off · greyed
- Flip left to right · off, with an amber icon and the words "Changes the label"
Under the list: "Each training image gets a fresh draw every epoch." A grey line: "Stronger variation makes the model behave as a simpler one. Tune it in the tuning view."

Main area: a grid titled "Real examples and their varied copies". Three bands, one per example digit: a handwritten 2, a 6 and a 7. In each band, one row per variation, with the name of the variation at the left, then the original image in a thin grey frame labelled "original", then five varied copies. Draw the digits as simple grey handwriting on a dark square.
- In the rows for Shift, Rotate, Scale and Blank a patch, the copies differ slightly from the original and are still plainly the same digit. Each of these rows ends with a green tick and "still reads as the digit".
- The row for Flip left to right is shown although it is off: its copies are mirror images, the row has a hatched amber background, and it ends with an amber icon and the words "A flipped 2 is not a 2. Off."
- The row for Noise is greyed, with the word "off".
A last row in each band, "All that are on, together", shows five copies with every active variation applied at once.

Above the grid, a small control "Rotate strength: 10 degrees" with a link "see it at 180", and a grey note: "At 180 degrees a 6 becomes a 9. Keep rotation small for digits."

Right column, 300px, two cards.
Card "Tried on a branch": "5 epochs, with and without". A small table with columns blank, Without, With:
- Training accuracy · 0.998 · 0.991
- Validation accuracy · 0.981 · 0.988
- Gap · 0.017 · 0.003
A teal tick and the words "Validation better by 0.007, beyond noise (± 0.002)". A grey line: "Training accuracy falls because the task was made harder. That is expected."
Card "Replay": three rows, each with a green tick: "Drawn from the run's seeded source", "Kept in every snapshot", "Rewind and the same varied batch comes back". A link "See the batch as the model saw it, at a pause".

A switched-off variation is shown as off, never hidden.
```

## Prompt 102 — Profile of a run: where the time goes

```
Add a new screen to EpochMirror in the same style: the "Performance" tab of a training run, showing where the time of one iteration goes and what uses the memory. The run is slow, and the profile shows it is waiting for data, not computing. Keep the navigation rail, with Workspace selected, and the top bar of the main workspace. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Top bar: run selector "resnet-photos · training" with an amber pill "Paused", readout "Iteration 1,820", and a chip with a chip icon "team-cluster · 1 GPU, 16 GB". Tabs under it: Model, Inspector, Timeline, "Training set-up", "Performance" (selected).

Header row: "Profile 1 · 20 iterations, 1,801 to 1,820 · batch 64", an amber icon with the words "Warning: waiting for data · rule R-13", and buttons "Profile again", "Compare two profiles", "Find the largest batch".

Main card, full width: "One iteration: 212 ms · 302 images a second". One horizontal bar the full width, divided into seven labelled segments in order, each with its milliseconds written in it or just above it:
- Waiting for data 96 ms · 45.3%, amber and hatched
- Moving to the device 9 ms · 4.2%
- Forward 38 ms · 17.9%
- Loss 2 ms · 0.9%
- Backward 51 ms · 24.1%
- Optimiser update 11 ms · 5.2%
- EpochMirror's own recording 5 ms · 2.4%, grey
Under the bar, the reading in larger type: "Waiting for data is the bottleneck. The GPU is idle for nearly half of each iteration. Work on the model will not speed this run up. More loader workers will."
A grey line: "Taking this profile slowed those 20 iterations by 6%. It is off now and costs nothing."

Below, three cards in a row.

Card "Forward and backward by layer · 89 ms": six horizontal bars from a common zero baseline, in model order: stem 3 ms, stage 1 11 ms, stage 2 18 ms, stage 3 31 ms, stage 4 24 ms, head 2 ms. One colour.

Card "Memory on the device". A line chart over one iteration, 0 to 212 ms across, gigabytes up from 0 to 16, with a dashed line at 16 labelled "device limit". The line is low while waiting, rises through forward, peaks during backward at a marker "peak 9.8 GB", and falls. Under it: "Largest holder: activations of stage 1, 3.4 GB. This layer sets the limit on batch size."

Card "Try". Two rows, each with a result and a button.
- "Loader workers: 2 → 8". Result: "Waiting for data 96 → 15 ms. Iteration 212 → 131 ms. 489 images a second." A green tick "Measured on a branch". Button "Use 8 workers".
- "Mixed precision". Result: "Forward and backward 89 → 54 ms. Peak memory 9.8 → 6.1 GB. Loss within tolerance over 200 iterations. No values that were not finite." A green tick "Trial passed". Button "Switch this run".
A grey line: "Both together: about 96 ms an iteration, 667 images a second."

Bottom strip: "Before and after", two horizontal bars on one shared scale from 0 to 220 ms, each divided into the same seven segments in the same colours: "Profile 1 · 2 workers · 212 ms" and "On the branch · 8 workers · 131 ms". In the second, the amber segment has shrunk to 15 ms and the rest are unchanged.

Time and memory are separate charts. Every figure belongs to the compute target named in the top bar.
```

## Prompt 103 — Concept probe: where a concept can be read

```
Add a new screen to EpochMirror in the same style: a Concept probe. It asks from which layer of a language model a concept can be read. The user labelled 200 replies as formal or casual; at each block a small linear classifier was trained to tell them apart from that block's activations. The model itself was not changed. Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Workspace / support-llm version 2 / Experiments / Concept probe". Header: "Concept probe · formal", chips "support-llm · version 2 · 12 blocks", "200 replies: 100 formal, 100 casual", "each reply held out once, across 5 folds", and a violet chip "Model not changed". Buttons "Steer along this direction" (primary), "Run again", "Add to a report".

Left column, 24%: "Set-up", read-only. "Concept: formal". "Examples: dataset replies-labelled v2, column tone". Two small sample cards: "formal · I apologise for the delay. Could you provide your order number?" and "casual · Sorry about that! What's your order number?". "Read at: the last token of each reply". "Probe: linear". "Control: the same probe, labels shuffled". A grey line: "13 places · probe and control at each · 41 s on this machine."

Main chart, 50%: "Held-out accuracy of the probe, by layer". Across: thirteen places in model order, "embeddings", then "block 1" to "block 12". Up: accuracy from 0.4 to 1.0. Two lines with a dot at each place and a thin whisker on each dot:
- a teal line, "formal", at 0.58, 0.61, 0.66, 0.72, 0.79, 0.85, 0.89, 0.91, 0.92, 0.93, 0.92, 0.91, 0.89;
- a grey dashed line, "control: shuffled labels", staying between 0.50 and 0.53.
A thin dotted horizontal line at 0.50 labelled "chance". A vertical marker at block 2 labelled "clear of the control from here". A ring round the dot at block 9 labelled "highest: 0.93 ± 0.02". Both lines are labelled at their right-hand ends. Whiskers are about ± 0.035 near 0.5 and ± 0.02 near 0.9.
Printed on the chart, bottom right, in a bordered note: "Readable is not the same as used. The probe shows the information is present in a layer. It does not show that the model relies on it."

Right column, 26%, three cards.
Card "Reading": "Formality can be read from block 2 on, and nearly as well as it ever will be by block 7 (0.91)." A grey line: "A concept is whatever the examples make it. These 200 replies define formal for this probe."
Card "Why the control": "A probe with enough capacity can find almost anything. This one is linear, and the same probe on shuffled labels finds nothing: 0.50 to 0.53."
Card "Next: test whether it is used", two buttons with one line each: "Steer", "add this direction at block 9 and see whether replies become more formal"; "Patch", "swap activations between a formal and a casual reply".

Bottom strip: the chart's "table" view, open, with columns Layer, Formal, Control, Difference and four rows: "embeddings · 0.58 · 0.51 · 0.07, within noise"; "block 2 · 0.66 · 0.52 · 0.14"; "block 7 · 0.91 · 0.50 · 0.41"; "block 9 · 0.93 · 0.53 · 0.40".

Never draw the probe's line without the control beside it.
```

## Prompt 104 — Steering: push a model along a direction

```
Add a new screen to EpochMirror in the same style: Steering. A direction found by a concept probe is added to one layer's activations while a language model writes, with a strength the user chooses. It tests whether the model uses that direction. It is a recorded intervention, and nothing written under it may pass for the model's own output. Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Workspace / support-llm version 2 / Experiments / Steering". Header: "Steering · formal", chips "support-llm · version 2", "direction: from the concept probe at block 9", and a violet chip with a hand icon "Intervention · recorded on the timeline". Buttons "Save this steering", "Use in the playground", "Make permanent as surgery", "Stop steering".

Left column, 22%: "Set-up". "Direction: formal (probe, block 9)", with a link "or: the difference between two sets of inputs". "Add at: block 9". A slider "Strength" from −8 to +8, set at +4, with tick marks at −4, 0, +2, +4 and +8. "Same input and seed for both sides". A grey line: "Weights are not changed. Stop steering and the model is as it was."

Centre, 44%: "With and without", two panels side by side under one input.
Input, full width: "My order hasn't arrived."
Left panel, "Without steering": "Sorry about that! Can you send me your order number and I'll take a look?"
Right panel, with a violet border and a violet tag at its top "Steered · formal · block 9 · +4": "I apologise for the delay. Could you please provide your order number so that I may investigate the matter?"
Under the panels, a row of five small chips for the strengths tried, −4, 0, +2, +4 (selected), +8, and under the +8 chip a one-line sample in grey italics with an amber icon: "I hereby formally formally regarding hereby the order…" labelled "no longer coherent".

Right column, 34%.
Chart "Dose and response, 100 prompts at each strength". Across: strength, with points at −4, 0, +2, +4 and +8. Up: share of replies, 0% to 100%. Two lines on this one scale, each labelled at its end and with a thin whisker on each point:
- a teal line, "judged formal": 8%, 31%, 58%, 86%, 93%;
- a grey line, "still coherent": 96%, 97%, 97%, 94%, 71%.
A vertical marker at 0 labelled "no steering". The region beyond +4 is lightly shaded amber and labelled "the model starts to break".
Under the chart: "Graded by judge-v2, which agrees with people on 88% of cases." A grey line: "At +4: 86% formal, 94% coherent. At +8: little more formal, far less coherent."
Card "Reading": a green tick and "The direction is used: pushing along it changes what the model writes." Then a bordered caution: "This shows the direction matters. It does not show that it means only 'formal'. It may also carry length, politeness or topic."

Bottom strip, full width: a timeline of the run with a violet band from the marker "steering on · +4" to the cursor, and the line "Every reply written inside this band is marked as steered, here, in the playground and in any report."

Both lines on the chart are shares of the same 100 replies, on one scale. Do not add a second scale.
```

## Prompt 105 — Activation patching: which layers and positions carry it

```
Add a new screen to EpochMirror in the same style: Activation patching. Two prompts differ in one name and get different answers. The model is run on the second prompt again and again; each time, one activation, at one layer and one position, is replaced with the one from the first prompt. The grid shows how much of the first answer each replacement brings back. Keep the navigation rail, with Workspace selected. Status is always an icon and a word.

Breadcrumb "Workspace / gpt2-small / Experiments / Patching". Header: "Activation patching", chips "gpt2-small · 12 blocks", "patching the output of each block", and a violet chip with a hand icon "Intervention · recorded". Buttons "Average over 20 pairs", "Run again", "Add to a report".

Top band, two cards side by side.
Card "Clean": token chips "The", " Eiffel", " Tower", " is", " in", then an arrow and the answer chip " Paris" with "0.62".
Card "Changed": token chips "The", " Space", " Needle", " is", " in", then an arrow and the answer chip " Seattle" with "0.55". The two chips that differ from the clean prompt are outlined in amber.
Between the cards: "Measured: how far the score for ' Paris' over ' Seattle' moves back towards the clean run. 0 is no effect; 1.00 is fully restored."

A grey strip: "62 forward passes: 2 to record, 60 to patch · 4 s on this machine". Before a run this strip holds the estimate and a "Start" button.

Main area, 64%: a grid "Share of the difference restored". Five columns, one per position, headed with the changed prompt's tokens: "The", " Space", " Needle", " is", " in". Twelve rows, "block 1" at the top to "block 12" at the bottom. Sixty cells, each shaded in one teal colour, darker for larger, with its value written in it to two decimals.
- Column "The": 0.00 in every row.
- Column " Space": 0.31 at block 1, 0.18 at block 2, 0.06 at block 3, then 0.00 to 0.02.
- Column " Needle", the last token of the subject: 0.94, 0.93, 0.91, 0.87, 0.78, 0.61 for blocks 1 to 6, then 0.34, 0.15, 0.06 and 0.02 or less below.
- Column " is": 0.05 or less throughout.
- Column " in", the final position: 0.02 or less for blocks 1 to 6, then 0.21, 0.48, 0.74, 0.90, 0.97, 1.00 for blocks 7 to 12.
The cell at " Needle", block 4, has a teal outline, selected. A legend bar from 0 to 1 in the one colour.
Two thin brackets drawn beside the grid: one down the " Needle" column over blocks 1 to 6 labelled "looked up here", one down the " in" column over blocks 9 to 12 labelled "carried to here".

Right column, 36%, three cards.
Card "Selected cell": "' Needle' · block 4 · restores 0.87". "With this one activation taken from the clean run, the model answers ' Paris' at 0.54." Button "Open this patched run in the workspace" (primary), with the line "Step it like any other run."
Card "Reading": "The fact is found at the subject's last token in the early and middle blocks, and has moved to the final position by block 9."
Card "What this does not show", bordered: "One place is patched at a time, so effects that need two places together are missed." "This holds for this pair of prompts. Averaged over: 1 pair." Button "Average over 20 pairs · 1,240 passes".

Bottom strip: "Narrow first: patch whole blocks (12 passes), then positions in the blocks that matter." and a grey line "The tokens shown are simplified. A real tokeniser may split these words differently."

One colour for the grid, with the number in every cell. No rainbow scale.
```

## Prompt 106 — Loss landscape: between two runs, and around one

```
Add a new screen to EpochMirror in the same style: the Loss landscape. It answers two questions: did two runs find the same solution, and is this one in a wide place or a narrow one? Keep the navigation rail, with Workspace selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Workspace / mlp-churn / Experiments / Loss landscape". Header: "Loss landscape · mlp-churn", chips "measured on 2,000 validation rows and 2,000 training rows" and "seed 7", and a violet chip "Model not changed". A segmented control "Between two snapshots" / "Around the current weights", with both shown on this screen, one above the other. Buttons "Draw again with new directions" and "Add to a report".

Upper card: "Between two snapshots".
Two selectors: "From: main · iteration 4,000" and "To: branch lr 0.0003 · iteration 4,000".
Chart "Loss along the straight line between them". Across: position from 0 to 1, with "main" under 0 and "branch" under 1, and 21 points. Up: log loss from 0.30 to 0.60. Two lines on this one scale, labelled at their ends:
- a teal line, "validation": 0.347 at 0, rising smoothly to 0.538 at 0.5, falling to 0.349 at 1;
- a grey line, "training": 0.318 at 0, rising to 0.512 at 0.5, falling to 0.322 at 1.
A bracket at the top of the hump labelled "0.19 above either end".
Beside the chart, a card "Reading": an amber info icon and "A hump between them: two separate solutions." Then: "The two runs score the same, 0.347 and 0.349, but they are not the same model. Averaging their weights would give 0.538." A grey line: "A flat path would have meant one solution reached twice."
A grey strip: "42 evaluations · 12 s on this machine".

Lower card: "Around the current weights · main, iteration 4,000".
Left, a grid "Validation loss on a slice": 11 columns by 11 rows, the axes labelled "direction 1" and "direction 2", each from −1 to +1, with 0 in the middle. Each cell is shaded in one teal colour, darker for higher loss, with its value written in it to two decimals. The centre cell reads 0.35 and has an outline labelled "current weights". Values rise gently away from the centre: about 0.36 to 0.38 in the ring next to it, 0.45 to 0.60 halfway out, and 0.90 to 1.40 at the corners. A legend bar in the one colour from 0.35 to 1.40.
Right, a small chart "Along direction 1, through the centre": position −1 to +1 across, loss up from 0.30 to 1.00, two lines on one scale, "validation" and "training", both shallow bowls with their lowest points at 0, the training line a little lower and a little narrower.
Under them: "Within 10% of the lowest loss across 5 of the 11 cells in each direction." A grey line: "Directions are random and scaled layer by layer, so that this picture can be compared with another model's."
A grey strip: "121 evaluations for the grid, each on validation and training rows · 38 s".

Right column, 26%, a bordered card "What a slice cannot show": "This is two directions among thousands. It can show that a place is sharp along these two. It cannot show that a place is flat in all of them." "Different random directions give a somewhat different picture." Button "Draw again with new directions". Under it, a small strip of three thumbnails of earlier draws, labelled "seed 7", "seed 8", "seed 9", alike in shape.

One colour for the grid, with the number in every cell. Validation and training loss share a scale because both are the same measure.
```

## Prompt 107 — Dependence curve, and what-if for one row

```
Add a new screen to EpochMirror in the same style: how a tabular model's prediction moves as one feature changes, and a what-if for a single row. Keep the navigation rail, with Evaluation selected. Chart rules: one vertical scale per chart, status as an icon and a word, a small "table" toggle on every chart.

Breadcrumb "Evaluation / gbm-churn version 4 / Dependence and what-if". Header: "gbm-churn · version 4", chips "validation · 7,440 rows" and "threshold 0.42". Tabs: Measures, Importance, "Dependence and what-if" (selected), Errors.

Left half: a card "Dependence curve".
A selector "Feature: tenure (months)", with the other features in its list: monthly charge, contract type, support calls, payment method.
Chart "Predicted chance of churn against tenure". Across: tenure from 0 to 72 months. Up: predicted probability from 0 to 1. A thick teal line, "average over the data": 0.52 at 0 months, 0.31 at 12, 0.19 at 24, 0.12 at 48, 0.10 at 72. Behind it, about fifty thin grey lines, "single rows": most follow the same falling shape, but a visible group stays high, between 0.5 and 0.7, out to 30 months, and that group is labelled "monthly contracts". A dashed horizontal line at 0.42 labelled "threshold". Along the bottom of the chart, a row of small tick marks, one per row of data, dense from 0 to 24 months and sparse after 60, labelled "where the data has rows".
Under the chart: "Where the thin lines part, the effect of tenure depends on something else, here the contract." A link "Colour the rows by contract type".
A bordered caution: "The curve changes tenure and holds everything else still. Some of those rows could not exist: tenure and contract move together. It shows what the model does, not what would happen to a customer."

Right half: a card "What-if · row 41872".
Two columns side by side, "Original" and "Changed", over a list of five features with their values. In the Changed column each value is an editable field; the one that was changed has a teal outline.
- tenure · 3 months · 3 months
- contract type · monthly · one year, outlined
- monthly charge · £84 · £84
- support calls · 4 · 4
- payment method · card · card
Under each column, the prediction in large type: Original "0.71", with an amber icon and "predicted to churn"; Changed "0.38", with a grey icon and "predicted to stay · under the threshold 0.42".

Below, a chart "What pushed the prediction", two rows of horizontal bars that share one scale from −0.2 to +0.2 with zero in the middle, bars to the right for up and to the left for down. Each row starts from "average 0.27".
- Original: contract monthly +0.19; tenure 3 months +0.16; support calls 4 +0.07; monthly charge +0.04; everything else −0.02; ends at 0.71.
- Changed: contract one year −0.11; tenure 3 months +0.14; support calls 4 +0.06; monthly charge +0.04; everything else −0.02; ends at 0.38.
The contract bar, which flipped sides, is outlined.

Under it: a green tick and "212 training rows have tenure under 6 months and a one-year contract. The model has seen cases like this." A grey example of the opposite state: "If no training rows were like the changed row, this would say so in amber."
Buttons "Reset", "Save as a case", "Open in the playground".
A grey line at the foot: "A what-if changes the model's input. It is not a forecast of what the customer will do."
```

## Refinement prompts

Use one at a time, after the screens exist.

```
On the main workspace, make the model graph nodes more compact so that 12 nodes fit without scrolling. Keep the name, type and shape on one line.
```

```
On the main workspace, make the "paused here" node more prominent: thicker teal outline and a soft teal glow. Do not change anything else.
```

```
Create a light theme version of the main workspace. Keep teal, amber and violet for the same meanings and keep monospace for numbers.
```

```
On the timeline panel, add a hover state for a snapshot marker: a small tooltip with step number, loss and two buttons, "Rewind" and "Branch".
```

```
Show the main workspace in its "Running" state: status pill green and reading "Running", Pause button highlighted, the playhead moving, and the inspector showing a "Pause to inspect" message with live watch sparklines underneath.
```

```
Show the main workspace for a run that has been parked: a grey status pill "Parked", the compute chip reading "no machine held", the graph and inspector dimmed, and a centred card: "Parked 3 hours ago at Epoch 1 · Step 320. Snapshot stored. Resume to continue on cloud-gpu (about 2 min to start)." with a primary "Resume" button and a link "Resume on another target".
```

```
Show the main workspace as seen by a Viewer: the transport controls, Snapshot and Rewind are disabled with a tooltip "Viewers can watch but not control", and a small banner reads "dana is controlling this run".
```

```
On the main workspace, for a run on cloud compute, add a small indicator next to the compute chip showing the delay of the last step, for example "step returned in 180 ms", turning amber above 300 ms.
```

```
On the main workspace, open the "Predict" tab in the right panel: a short form with the model's input fields, a "Predict" button, the result as probability bars, and a note "Using the model as it stands at Step 1,842".
```

```
Add a setup dialog for a new bandit layer: a field for the layer to read ("block 9"), a choice of "last token" or "average of tokens", an optional "reduce to width 128" switch, an editable list of four actions, a reward source dropdown ("ratings from the playground"), an exploration rule dropdown ("Thompson sampling"), a "default action" dropdown, and a "Start in shadow mode" checkbox, checked.
```

```
On the bandit layer screen, show the state after the layers beneath the tap were retrained: an amber banner "The features this bandit reads have changed. Its estimates are out of date and are not being used." with a primary button "Rebuild from 1,204 stored decisions" and the per-action table greyed out.
```

```
On every screen, make sure the top bar ends at the far right with a bell icon for alerts and then the same question box: 280px wide, a sparkle icon, the grey text "Ask about your models…" and the hint "Ctrl K". Do not change anything else.
```

```
On the assistant panel, show the wide state: the panel takes the right half of the screen, the reply's table and "Based on" list have more room, and the header's pin icon is replaced by a "Narrow" icon.
```

```
On the assistant panel, show a reply written by an external model: its footer line reads "claude · external · 4.8 s" with a small amber "External" tag, and a grey line under it reads "Sent: names and numbers only. No rows of data."
```

```
On the assistant panel, show the state with no model set up: the conversation area is empty apart from a grey card reading "The assistant has no model yet. An administrator can connect one in Settings, Assistant." with a button "Open settings". The message box is disabled.
```

```
On the assistant panel, show the fallback notice: above the latest reply, a thin amber line with an icon reads "qwen-rack did not answer in 20 s. This reply was written by gemma-rack."
```

```
On the assistant panel, show the conversations list opened from the header: a search box, a button "New conversation", and six earlier conversations, each with a title, the screen it started on and a date. One is being renamed in place.
```

```
On the assistant settings screen, show the "My choices" level: the same table of tasks, with each Model dropdown limited to what the project allows and a grey "project default" option, and a card "When the assistant must ask me" with four rows: "Reading and showing: never asks", "Controlling a run: asks" (a switch), "Making changes: asks" (a switch), "Spending money or anything that cannot be undone: always asks" (locked).
```

```
On the assistant panel, show the router asking for clarification: after the user message "Set this up for me", a small card headed "Which do you mean?" with three buttons, "Set up a training run (Model builder)", "Set up a retraining pipeline (Pipelines)", "Explain how setup works (Documentation)".
```

```
On any chart card in the model health dashboard, add a small "Ask about this" icon button in the card's top right corner, beside the "table" toggle, with the tooltip "Ask the assistant about this chart".
```

```
On the billing dashboard, switch "Group by" to Service: the same 30 bars, now stacked as Google Cloud, AWS, Node provider, Claude, OpenAI, Object storage, Other, with the legend and the table's grouping changed to match. Keep every total the same.
```

```
On the billing dashboard, set the aggregate to Month and the range to "Last 12 months": twelve bars, the current month lighter with a dashed top and the label "so far", a dashed horizontal line at $1,500 labelled "budget", and the compare switch reading "Compare with the same months last year" with a grey tick on each bar.
```

```
On the billing dashboard, set the aggregate to Year and the range to "All time": three bars for 2024, 2025 and 2026, the last marked "so far", with the table showing one column per year.
```

```
On the billing dashboard table, turn on "One column per day": the table scrolls sideways with one narrow column per day after the Tool and Service columns, a total column at the right, and a total row at the foot. The first two columns stay fixed while scrolling.
```

```
On the billing dashboard, add a thin amber notice above the chart: an icon and the words "Some usage is unpriced: OpenAI gpt-5, 3.1 million tokens. It is counted in usage but not in spend." with a link "Set a price".
```

```
On the Secrets tab of settings, show the "Add secret" dialog: a "Kind" dropdown shown open with eight options, each with a small icon: "Cloud and compute", "Model and artifact storage", "Data source", "Hosted model", "API", "Monitoring and alerts", "Price and billing access", "General". With "Cloud and compute" chosen: a provider choice "Google Cloud", "AWS", "Node provider", "Cluster", "Virtual machine"; a name field; a masked credential field; a grey line "Needs only: start and stop machines, read their status"; a "Test" button with the result "Works. No more permission than needed."; and buttons "Save to OS keychain" and "Cancel".
```

```
On the billing settings screen, show the "Billed amounts" tab: a table with one row per provider (Google Cloud, AWS, Node provider, Claude, OpenAI) and columns Provider, Brings in (billing export, cost report, or usage and cost report), Credential (with the tag "Price and billing access"), Billed through, Status (icon and word), and a "Connect" or "Check" button. One row, Node provider, is not yet connected.
```

```
On the main workspace, show a session that has ended while the user was working. The whole screen stays exactly as it was but dimmed, and the transport controls are disabled. Over it, a centred card 400px wide: the title "Sign in again to continue", the grey line "Your session ended after 8 hours without activity. Nothing on this screen has been lost. The run is still paused.", the line "Signed in as dana@example.com", a button "Continue with Google", and a link "Sign in as someone else".
```

```
On the registry screen, show "Verify it's you" before a sensitive action: a small dialog over the dimmed screen with the title "Verify it's you", the line "Promoting churn-model version 3 to production needs a recent verification.", six digit boxes for an authenticator code, a link "Use a passkey instead", and buttons "Verify and promote" and "Cancel".
```

```
On the home screen, show the state with no repository chosen: the Models area has one centred block with a branch icon, the line "No repositories on your home screen yet", buttons "Choose repositories" and "Ask an administrator to connect one", and under it the group "In this installation · 5 models" expanded. The Building now and Errors cards stay in place and read "Nothing is building" and "No errors in the last 24 hours".
```

```
On the home screen, switch the models from rows to cards: three cards per row inside each repository group, each card with the model's name and family, its latest version and stage, its health as an icon and a word, a one-line activity, and "Open" and "New run" buttons.
```

```
On the home screen, show what a viewer sees: the same lists, with "New run", "Rerun" and "Mark as dealt with" removed, and a grey chip beside the title reading "Viewer in churn and support".
```

```
On the Members tab of settings, add columns "Signs in with", "Second step" (an icon and a word: "Set up" or "Not set up") and "Last sign-in" to the members table.
```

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

```
On the evaluation screen of a classifier, add a button "Tune" to the header, beside "Evaluate now", with the tooltip "See error as a parameter changes". Do the same on the gradient boosting workspace screen.
```

```
On the tuning view, switch the model to a random forest and the parameter to "number of trees": the training line falls quickly and flattens, the validation line falls and flattens without rising again, there is no "too flexible" label, and a grey note reads "More trees steadies a forest. It does not make it more flexible." Add a third, dotted line labelled "rows each tree did not see", close to the validation line.
```

```
On the split creator, show a time-ordered split: the method "Time-ordered" ticked with the column "signup_date", the preview bar laid along a time axis with Training covering January 2023 to March 2026, Validation April to July 2026 and Test August to November 2026, and the check "Time order" reading, with a green tick, "No training row is later than a validation row".
```

```
On the split creator, show a random split on data with repeating accounts: the method "Random" ticked, the check "A group in two sets" reading, with an amber icon, "Warning: 97% of validation accounts also appear in training", the suggestion card reading "Suggested: grouped by account_id", and the Save button still enabled with the note "This warning will be shown on every result that uses this split."
```

```
On the recurrent network screen, switch the gates card to a GRU: two lines, "reset" and "update", in place of three, the toggle "Cell state" removed, and the parameter line under the model's name reading "GRU, 32 units".
```

```
On the network overview, show a residual network: two rows grouped under a bracket labelled "residual block 1", with a curved line drawn around the block from its input to its output labelled "skip connection", and a switch on the block, "Bypass this block", with the note "compare the output with and without it".
```

```
On the Registry screen, in the right panel for a version, add a button "Compress" beside "Export". In the header, after the tab Pipelines, add three tabs: "Card", "By group" and "Safety checks". Change nothing else.
```

```
On the main workspace, add a tab "Training set-up" after Timeline, and in the top bar's menu for the run add an item "Find a learning rate". On the evaluation screen of a classifier, add a button "Errors" beside "Tune", and give each cell of the confusion matrix a hover outline with the tooltip "Open these cases".
```

```
On the study screen for cross-validation and search, add to "Study setup" a row "Stopping rule: none · every trial runs to the end" with a link "Stop poor trials early". On the screen for choosing a model from the catalogue, add under the suggested set a button "Run this set as an automatic comparison".
```

```
On the Training set-up tab, show gradient clipping on most steps: in the chart nearly all dots lie above the threshold line and are amber, the tiles read "Clipped, last 200 steps: 188 · 94.0%" and "Clipped, whole run: 1,102 of 1,240 · 88.9%", the status reads "Warning: clipping on most steps" with an amber icon, and a note reads "The learning rate or the initialisation is the likelier cause. Health rule R-12."
```

```
On the Prompts screen, show the dialog that opens from "Run" when the model is an external connection: "Model: claude-team (external)" with an amber tag "leaves this installation"; an amber panel "This run would send 140 questions and 700 passages to an outside service"; a row "Project setting: names and numbers only" with a red icon and "Blocks this run"; "Estimated cost $1.90 to $2.40"; the "Start" button disabled; and a link "Ask an administrator to change the setting".
```

```
On the comparison of two prompt versions, show the judge before it has been checked: the card "The judge" reads "Not measured" with an amber icon and "0 of 40 cases graded by a person", every judge grade on the page carries a small amber tag "judge, unmeasured", and the third stat tile reads "Difference +9.3 points · judge not yet checked" with a grey icon in place of the teal tick.
```

```
On the Compress screen, select "Prune". The plan shows "Single weights" and "Whole parts" (selected), a list of attention heads ranked by how little each matters with 18 of 144 ticked, and a violet tag "applied as surgery · snapshot taken first". The before-and-after table gains a row "18 heads removed · 121.1M parameters · 0.909 · 37 ms" with a green tick and "Within noise of the original". Beside "Single weights", a grey caution: "Smaller on disk. Faster only where the hardware makes use of the gaps."
```

```
On Results by group, switch "Group by" to region and show one group too small to measure: a fifth bar "Islands · 41 rows · 9 churners" in grey with a very wide whisker and a tag "too small to measure", kept in the chart and the table, and left out of the gap. The limit card reads "Within the project's limit" with a green tick.
```

```
On the model card, show a promoted version: the pill reads "Frozen on promotion, 14 December" with a lock icon, every field is read-only, "Known limitations" is filled in and signed "Dana Okafor, 12 December", the gates all read "passed", and a dated section at the foot, "Since promotion", holds one line: "20 January: input drift, warning".
```

```
On the error browser, switch to "Compare with another model", gbm-churn version 4 against mlp-churn version 2: the summary line reads "gbm-churn 864 wrong · mlp-churn 983 wrong", and three large tiles replace the confusion matrix: "Both wrong 571", "Only gbm-churn wrong 293", "Only mlp-churn wrong 412". The tile "Both wrong" is selected and the case list shows those cases with a column for each model's score.
```

```
On the study screen for cross-validation and search, add to the "Study setup" method list a third choice after Grid and Random: "Search that learns". When it is chosen, show under it a field "Random trials first: 8" and a grey line: "Three settings and cheap trials. Random search would probably do as well." On every finished study, add a tab "What mattered" after the trials table. On the leaderboard, add a button "Against cost" beside "Tune".
```

```
On the main workspace, add a tab "Performance" after "Training set-up", and in the top bar's menu for the run add an item "Experiments" that opens a list of four: "Concept probe", "Steering", "Activation patching", "Loss landscape", each with one line saying what it asks. On the evaluation screen of a classifier, add a tab "Dependence and what-if" after Importance, and beside the threshold slider add a link "Choose from costs".
```

```
On the Data screen for a dataset, add a tab "Augmentation" after Preprocessing. On the Checks tab, add a row with an amber icon: "A feature leaks the target · days_since_cancellation predicts churn on its own with AUC 0.994 · rule D-15", and buttons "See the evidence" and "Dismiss with a reason". Under it a grey line: "A warning, not a block. Only you know whether this column would be known when the model is used."
```

```
On the Performance tab, show the batch-size finder after it has run: a card "Largest batch" with a chart of images a second against batch size at 16, 32, 64, 128 and 256, the bars rising to 128 and the last marked with a red cross and "out of memory"; the line "Largest that fits with headroom: 128 · 541 images a second"; a grey note "The largest is not always the best. This reports speed, not quality."; and a button "Use 128 and run the learning-rate finder again".
```

```
On the main workspace, show a run that accumulates gradients: the position readout reads "Iteration 412 · pass 3 of 8 · Backward", a small chip beside it reads "8 passes of 32 · acts as a batch of 256", and the step control has "Pass" as a unit between Phase and Iteration. A grey tooltip on the chip: "Layers that normalise over the batch still see 32."
```

```
On the Steering screen, set the strength to +8: the right panel's tag reads "Steered · formal · block 9 · +8" and its text is repetitive and broken; an amber icon and the words "Warning: 71% of replies still coherent at this strength" sit under it; the marker on the dose and response chart is at +8, inside the shaded region; and the Reading card says "Pushing this hard breaks the model. Use +4 or less."
```

```
In the playground, show a chat with a saved steering applied: a violet bar under the top bar reads "Steered · formal · block 9 · +4 · support-llm version 2" with a hand icon and a button "Stop steering"; every reply from the model carries a small violet tag "steered"; and the side-by-side toggle offers "with and without steering".
```

```
On the Concept probe screen, show a probe that found nothing: the teal line stays between 0.49 and 0.55 at every layer, inside the whiskers of the control; the Reading card has a grey icon and says "Not readable: the probe does no better than the control at any layer"; and under it, "That may mean the model does not hold this, that a linear probe cannot find it, or that 200 examples are too few."
```

## Notes for the team

- The frontend is one of the two applications and is part of the first release. See the [roadmap](../scope/05-roadmap.md). The coverage table gives the phase for each prompt. Prompts 1, 2, 6, 20, 22, 24, 27, 28, 30, 36, 41 and the prediction frame of 7 show phase 1 and 2 capabilities; the rest are exploratory designs for later phases.
- In prompt 1, the frozen-layer lock icon arrives with Model 3.
- Prompt 13 follows [Seeing inside an LLM, layer by layer](llm-layer-view.md). Prompt 14 and its two refinement prompts follow [Neural linear bandits on LLM layers](neural-linear-bandits.md).
- Prompts 11, 12 and 14 rest on assumptions A5, A6 and A12 in [06 — Open questions and risks](../scope/06-open-questions.md). If those readings change, so do these screens.
- The colour meanings (teal for current position, amber for breakpoints and warnings, violet for branches, trials and new layers) are a starting proposal and have not been through a design review.
- Prompts 28 and 30 follow [Health rules and limits](health-rules.md). The limits shown in 28 are the proposed defaults and may change after validation. The limits on a model version are worked out per model, so the figures in prompts 23, 29 and 30 are examples for one model, not defaults.
- Prompt 29 follows [Model drift](model-drift.md). It shows a classic model. A language model has the same layout with different measures (DRF-8); there is no prompt for that yet.
- Prompts 22 to 27 follow [Dashboard design](dashboard.md) and [Traditional machine learning models](traditional-ml.md). The chart rules written into them (no pies or dials, one vertical scale per chart, status shown with an icon and a word, a table view for every chart) come from the dashboard note. Stitch may not honour all of them; check each generated screen against the rules.
- The colours used to tell runs apart in charts have not been chosen or checked for colour-blind readers. That is done when the design system is built (DSH-9).
- Prompts 31 to 33 and 48 to 50 follow [The assistant](assistant.md). Each reply names its agent; the four specialists appear across prompts 31 and 32 (model builder), 49 (pipelines) and 50 (documentation). There is no full prompt for the models and setup agent; its replies look like prompt 31's. The question box in prompt 1 appears on every screen; if a screen generated before this change lacks it, use the first assistant refinement prompt. The assistant panel is visually distinct from the playground's chat on purpose: the playground talks to the user's model, the assistant talks about the user's work.
- In prompts 33 and 48 the check results, model names, scores, passage counts and the split of tasks between models are sample content. Which model suits which task is to be measured with the check sets (AST-14), not assumed.
- Prompts 36 to 38 follow the evaluation-by-task table in [Traditional machine learning models](traditional-ml.md). Prompt 37 is the forecasting reading of "timestamp by timestamp" (assumption A1).
- Prompts 45 to 47 follow [Model drift](model-drift.md) and the per-model limits in [Health rules and limits](health-rules.md). The figures in prompt 46 are the worked example from that note.
- Prompts 51 to 55 follow [Cost and billing](cost-and-billing.md). The prices, rates, discounts, account identifiers and spend figures in them and in prompts 8 and 20 are sample content. None is a provider's actual price. The figures in prompts 51, 53, 54 and 55 add up, so the generated tables and tiles can be checked against each other.
- In prompt 54 the paired bars share one vertical scale. If Stitch draws two scales, correct it with a follow-up.
- The segment colours in prompts 51, 53 and 54 are left to Stitch. The real palette is chosen and checked for colour-blind readers when the design system is built (DSH-9); the rules it must follow are in the cost and billing note.
- Prompts 56, 60 and 61 follow [The home screen and repositories](home.md). The counts in prompt 56 add up: 6, 3 and 5 models make the 14 on the tile; five rows are building; three errors are listed. Prompt 61 opens the first error in prompt 56, and prompt 60 shows the same repositories. Home has no charts on purpose; charts are on the dashboard (prompt 22).
- Prompts 57 to 59 and 62 follow [Sign-in and sessions](sign-in-and-sessions.md). The session lengths, lockout numbers and second-step policy shown are the proposed defaults (design question D37). The four people in prompt 62 are the four members of prompt 21, and their sessions add up to the 6 shown; the three sessions in prompt 59 are the second person's.
- Prompts 57 and 58 deliberately show nothing of the product. If Stitch adds the navigation rail, a sign-up link or sample model names to them, remove these with a follow-up.
- The Google button in prompt 57 must follow Google's own rules for that button when it is built; Stitch's drawing of it is a placeholder.
- Prompt 1 now has Home in the navigation rail and the avatar at its foot. Screens generated before this change lack both; regenerate prompt 1 first, or correct the rail with a follow-up.
- Prompts 63 to 73 follow [The gym](gym.md). In them "agent" means a learner in an environment, not one of the assistant's agents, and "environment" means the world it acts in, not an environment image. If Stitch draws the assistant's sparkle icon on an agent, correct it.
- The figures in prompts 65, 66, 70 and 71 are calculated, not invented: the chain's distribution after 12 and 24 steps, its expected time to the state that cannot be left and its values; the grid's values, best policy and share of episodes reaching the goal; the returns in the episode; the probabilities and values around one square. They agree with the worked examples in the gym note. The environment names, agent names and returns in prompts 63, 64, 67, 68, 72 and 73 are sample content and not measurements; the five seeds in prompt 68 do average to the 412 shown.
- In prompts 64, 68 and 69 the largest possible value is 100.0 because the sample reward is 1 a step and the discount 0.99. It is the ceiling used by health rule G-3.
- Return and episode length are never on one chart with two scales (prompts 68 and 70). If Stitch combines them, split them with a follow-up.
- The frames of the cart and pole and of the pendulum are placeholders for what the environment itself draws.
- Prompt 1 now has Gym in the navigation rail, after Playground. Screens generated before this change lack it.
- Prompts 74 to 76 follow [Bias, variance and tuning](bias-variance-and-tuning.md), prompts 77, 78 and 82 follow [The model catalogue](model-catalogue.md), and prompts 79 to 81 follow [Neural network views](neural-network-views.md).
- The figures in prompts 74, 76 and 82 are one set and agree: the same errors at each depth, the lowest of 0.329 at depth 5, the noise of 0.005, the baseline of 0.583 (which is the log loss of predicting the class shares when 27% are positive), and the 0.006 gained by the last doubling of data. The row of the grid at learning rate 0.08 in prompt 74 repeats the single-parameter chart. They are sample content, not measurements.
- In prompt 75 the sets add up to 49,600 rows and 12,400 accounts. The 97% is what a random split gives when an account has four rows and 70% of rows go to training. The 6,400 rows is the figure from the worked example in the health rules note.
- In prompts 79 and 81 the shapes and parameter counts of cnn-digits are worked out from its layers and add up to 27,562. In prompt 80 the LSTM's 4,480 parameters follow the count PyTorch gives for one input and 32 units.
- The tuning view never shows test error. If Stitch adds a test line to prompt 74 or 76, remove it.
- In the tuning view the axis runs from simpler to more flexible whatever the parameter. In prompt 78 that puts the strongest penalty on the left.
- Prompts 83 to 86 follow [Search and training set-up](search-and-training-setup.md), prompt 87 follows [The error browser](error-browser.md), prompts 88 to 90 follow [Prompt and retrieval tuning](prompt-and-retrieval-tuning.md), prompts 91 and 92 follow [Compression](compression.md), prompts 93 to 96 follow [Governance](governance.md), and prompt 97 follows the diffusion section of [Neural network views](neural-network-views.md).
- Prompt 1 now has Prompts in the navigation rail, after Gym, and Reports, after Registry. Screens generated before this change lack both. Compression has no rail entry: it is opened from a model version.
- The figures in prompts 83, 84, 93 and 94 are one set and agree with prompts 74 and 76: study 6 has 27 trials, of which 18 stop at 30 rounds, 6 at 90 and 3 finish, for 1,890 rounds against 7,290; its best is 0.327, within noise of study 5's 0.329; the automatic comparison has 40 trials and ranks boosted trees at 0.331; the report's appendix of 67 runs is those 40 and 27.
- The figures in prompts 87, 93 and 95 are one set: 7,440 validation rows, 2,009 churners, 1,527 found, 382 wrongly flagged, 864 wrong. The four age bands in prompt 95 add up to each of those, and the gap of 0.151 and its noise of 0.034 are worked out from them. The two-model comparison in the last refinement prompt adds up to 864 and 983.
- The figures in prompts 88, 89 and 90 are one set: 140 cases, 96 passing under version 3 and 109 under version 4, made of 91 passing both, 18 better, 5 worse and 26 failing both; the 14 cases not retrieved are the 14 not found in the first five; the tokens per case in prompt 90 times 140 give the tokens in prompt 88. The judge's 35 of 40 is the 88% shown wherever its grades appear, including prompt 96.
- In prompts 91 and 92 the sizes follow from the parameter counts at four, two and one bytes each, and the student's 30.3 million parameters from six blocks at width 384. The accuracies, speeds and sensitivities are sample content, not measurements. Every speed figure names where it was measured; if Stitch drops that, restore it.
- In prompt 96 each change and its noise is worked out from the counts shown. The failing cases are described by category only. Do not let Stitch invent the text of a harmful request.
- Prompts 93, 95 and 96 never say that a model is fair or safe. If Stitch adds such a badge or verdict, remove it.
- In prompt 86, loss, learning rate and gradient size are never on one chart. In prompt 90 the two charts are separate, each with one scale. In prompt 91 quality against size and quality against speed are two charts.
- In prompt 88 and after, "Prompts" is for the language models a team builds. It is not the assistant, and must not carry the assistant's sparkle icon.
- The thumbnails in prompt 97 are placeholders for what the model generates. Only the layout matters.
- Prompts 98 and 99 follow [Search insight](search-insight.md), prompts 100 and 101 follow [Imbalance, augmentation and calibration](imbalance-augmentation-and-calibration.md), prompt 102 follows [Training performance](training-performance.md), and prompts 103 to 107 follow [Interpretability](interpretability.md). None adds an entry to the navigation rail: each is reached from a study, a leaderboard, a dataset, a run or a model's evaluation, through the first three of the last eight refinement prompts.
- Prompt 98 continues prompts 83 and 84: the same model, split and ranges; study 7 has 30 trials, 8 random and 22 chosen, of which 9 explored and 13 refined; its best, 0.326, is within noise of study 5's 0.329 and study 6's 0.327, and the screen says so. The four shares in "What mattered" add up to 1.00.
- In prompt 99 a model is "unbeaten" when no other is both better and faster. The marks are shapes and words as well as colour. Three of five are unbeaten, three of five meet the limit, and the two sets are not the same; keep both.
- The figures in prompt 100 are one set and can be checked: cost per 1,000 payments is 120 times the frauds missed plus 12 times the false alarms, divided by 30; the cheapest threshold, 0.09, is 12 ÷ 132; recall is 281 of 360 and precision 281 of 716. The four remedies are within noise of each other on purpose.
- In prompt 101 the flipped row is shown although it is off. If Stitch hides switched-off variations, restore them: seeing why one is off is the point of the screen.
- In prompt 102 the seven parts add up to 212 ms, the six layers to 89 ms, and the branch with 8 workers to 131 ms. Time and memory are separate charts. The divided bar is a part of a whole on one scale, not a stack of unrelated measures.
- Prompts 103 to 106 each carry a bordered caution saying what the experiment does not show. If Stitch drops one, restore it. In prompt 103 the probe is never drawn without its control. In prompt 104 both lines are shares of the same replies and share one scale.
- In prompt 105 the grid has 60 cells and the run 62 forward passes; twenty pairs take 1,240. The values and the token split are illustrative, not measurements. The grids in prompts 105 and 106 use one colour with the number in every cell.
- In prompt 107 each row of bars starts at the average, 0.27, which is the share of churners in the validation set of prompt 87, and ends at the prediction shown: 0.71 and 0.38.
- Prices, people, model names and numbers are sample content. The decoded-prediction and "hear it improve" examples are illustrative, not measurements.

## Not yet covered

Screens with no prompt yet. Add them when the phase that needs them is planned.

- The assistant in the wide state, with no model set up, and after a fallback (refinement prompts exist for these; no full screens).
- The models and setup agent answering a question about a production model's health.
- The router's clarifying question (a refinement prompt exists).
- The detail of one check set: its requests, the expected results, and where a model failed.
- Project notes for the assistant, and a conversation shared with the project (both P2).
- A cross-validation study for a regression or forecasting model (prompt 26 shows a classifier).
- Delivery of a promoted model to a destination, and rollback.
- Retention rules in settings.
- Folds in the split creator (prompt 75 shows one validation set).
- The "Compare models" tab of the tuning view.
- Two catalogue entries side by side.
- Bias and variance estimated separately by refitting (P2).
- Autoencoder and embedding views (P2).
- Filters of a convolutional layer, and its Shapes tab (prompt 79 shows feature maps and what mattered).
- The table editor for a small environment that is not a grid (states, actions and probabilities entered directly).
- A Markov chain with sampled paths shown as a spread (prompt 65 shows one path).
- The replay buffer opened at an update.
- An agent learning from experience collected in many copies of an environment (P2).
- An agent with a linear model on tile-coded features, with the features drawn.
- A pipeline that trains an agent and gates on evaluation return.
- Accepting an invitation, and resetting a password.
- Setting up a shared server for the first time: the first administrator and their recovery codes.
- The list of API tokens in settings, with owner, expiry and last used.
- The manifest's skipped entries, and a repository read error in settings.
- Sign-in switched on in single-machine mode (P2).
- The "Who can see" tab of billing settings.
- Setting an adjustment on a fetched price.
- Spreading a fixed cost by shares (prompt 55 shows spreading by use).
- The review of labels that are probably wrong (prompt 87 shows the entry to it).
- A saved set of cases followed across model versions.
- The error browser for an image model and for a text classifier (prompt 87 shows a table).
- Building an evaluation set of cases for prompts, and dividing it into a tuning part and a held-out part.
- A person grading cases one at a time.
- A sweep of prompt variants or generation options (prompt 90 shows a retrieval sweep).
- Gradual pruning with training between steps.
- A compressed model compared with its parent layer by layer (the lockstep screen in prompt 4 is the model for it).
- Safety checks rerun on a compressed language model.
- Checks of a predictive model under small changes.
- The card template in project settings, and the list of safety suites.
- Starting a report: choosing the runs and studies it draws on.
- Training a diffusion model, with fixed-seed samples improving across snapshots.
- Group columns crossed, two at a time.
- Running spend on a run in the workspace (the chip in prompt 1 shows where a run executes; spend so far is not drawn).
- Setting up a search that learns, with the line saying whether random search would do as well (a refinement prompt adds the choice; no full screen).
- Quality against size, and against the time or cost to train (prompt 99 shows time per prediction).
- A threshold chosen from a capacity in place of costs.
- The remedies for a rare class as a full comparison, with the fold-by-fold detail.
- Leaking features in full: the evidence for one feature (a refinement prompt shows the row on the Checks tab).
- Augmentation for sequences and for text.
- The batch as the model saw it at a pause, with each example's original.
- Two profiles compared side by side, and memory by layer in full.
- The mixed-precision trial as its own screen, with the loss both ways on one chart.
- A direction made from two sets of inputs; a steering made permanent through surgery.
- A patching grid averaged over many pairs, and patching of whole blocks first.
- Dependence on two features together.
- Runs brought in from another experiment tracker (P2), dictionaries of features (P2), averaged weights (P2), and a search over two measures (P2).

## Revision notes

| Date | Change |
|---|---|
| 2026-12-11 | First version: prompts 1 to 6 |
| 2026-12-11 | Two-application split: navigation rail and compute chip added to prompt 1; prompts 7 to 12 added |
| 2026-12-11 | Prompt 13 added for the layer view; prompt 14 added for bandit layers |
| 2026-12-11 | Brought in line with the current scope. Changed: prompt 1 (product description, "Runs" list, Predict tab), prompt 3 (inspector tabs match the six layer views), prompt 5 (insertion check on sample prompts), prompt 6 (classic model card, "New run"), prompt 11 (kind shown), prompts 2 to 5 (keep the navigation rail). Added: prompts 15 to 21, seven refinement prompts, the coverage table and the not-yet-covered list |
| 2026-12-11 | Dashboards and traditional machine learning. Changed: prompt 1 (navigation rail gains Dashboard, Evaluation and Data). Added: prompts 22 to 27 |
| 2026-12-12 | Health rules. Added: prompt 28 |
| 2026-12-12 | Model drift, per-model limits and project-defined rules. Changed: prompt 23 (link to the drift view, limits for this model), prompt 28 ("New rule" button, eleven model-version rules, the project's own rules). Added: prompts 29 and 30 |
| 2026-12-12 | The assistant, and the screens that had no prompt. Changed: prompt 1 (question box at the far right of the top bar). Added: prompts 31 to 33 for the assistant, prompts 34 to 47 for every screen on the previous not-yet-covered list, and eight refinement prompts |
| 2026-12-12 | Agents and the documentation index. Changed: prompts 31 and 32 (each reply names its agent; "Routed to" line; agent selector), prompt 33 (Claude and OpenAI connections; tasks Route and Score documentation; tabs). Added: prompt 48 (agents and the index), prompt 49 (pipelines agent), prompt 50 (documentation agent), one refinement prompt |
| 2026-12-12 | Readiness pass. Changed: prompts 21, 33, 43 and 48 (one settings sub-navigation, with Assistant and Audit log), prompt 1 (alerts bell beside the question box, to match prompt 44) |
| 2026-12-12 | Cost and billing. Changed: prompt 1 (Billing in the navigation rail), prompt 8 (spend marked as estimated, link to billing), prompt 20 (estimate as a range with its basis), prompt 21 (where secrets are kept; "Kept in" column), prompts 21, 33, 43, 48 and 52 (settings sub-navigation: Billing replaces Budgets), prompt 28 (Spend rule group). Added: prompt 51 (billing dashboard), prompt 52 (billing settings), prompt 53 (spend opened by hour), five refinement prompts |
| 2026-12-12 | Fetched prices, billed amounts, fixed costs and secret kinds. Changed: prompt 52 (prices marked as fetched or by hand, adjustments, Google Cloud and AWS accounts, new tabs), prompt 51 (Showing and Include fixed costs controls; Google Cloud as the service), prompts 8 and 20 (prices fetched from the provider), prompt 21 (secret kinds), prompt 28 (eight spend rules). Added: prompt 54 (estimated against billed), prompt 55 (fixed costs), two refinement prompts |
| 2026-12-12 | Home, repositories, sign-in and sessions. Changed: prompt 1 (Home first in the navigation rail; avatar at its foot), prompts 21, 33, 43, 48, 52 and 55 (settings sub-navigation gains Sign-in and sessions, and Repositories), prompt 28 (14 system rules), prompt 48 (89 health rules). Added: prompt 56 (home), prompts 57 to 59 (sign in, second step, account), prompt 60 (repositories), prompt 61 (an error opened), prompt 62 (sign-in and session policy), six refinement prompts, workflow 8 in the coverage table |
| 2026-12-12 | The gym: reinforcement learning, environments and Markov chains. Changed: prompt 1 (Gym in the navigation rail), prompt 28 (rule group "Agents in environments 10"), prompt 48 (99 health rules). Added: prompts 63 to 73, six refinement prompts, workflow 9 in the coverage table |
| 2026-12-12 | Bias and variance, the model catalogue and neural network views. Changed: prompt 28 (14 data rules), prompt 48 (102 health rules), workflow 1 in the coverage table. Added: prompts 74 to 82, six refinement prompts |
| 2026-12-12 | Refinement and governance: stopping trials early, the automatic comparison, the learning rate, the error browser, prompt and retrieval tuning, compression, model cards, reports, results by group, safety checks, and diffusion models. Changed: prompt 1 (Prompts and Reports in the navigation rail), prompt 28 (12 training-run rules, 13 model-version rules), prompt 48 (105 health rules), the not-yet-covered list. Added: prompts 83 to 97, ten refinement prompts, workflows 10 and 11 in the coverage table |
| 2026-12-12 | Insight and performance: a search that learns and what mattered, quality against cost, a rare class with calibration and a threshold from costs, the augmentation preview, the profiler, concept probes, steering, activation patching, the loss landscape, dependence curves and what-if. Changed: prompt 28 (13 training-run rules, 15 data rules), prompt 48 (107 health rules), workflows 1 and 11 in the coverage table, the not-yet-covered list. Added: prompts 98 to 107, eight refinement prompts |

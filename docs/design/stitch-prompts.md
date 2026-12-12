# Stitch prompts for the EpochMirror frontend

Status: Draft
Last updated: 2026-12-12

Prompts for generating the first visual designs of the React frontend in Google Stitch. The screens follow the features in [frontend/README.md](../../frontend/README.md) and the terms in [04 — Glossary](../scope/04-glossary.md).

## How to use

1. Start a new Stitch project in web (desktop) mode.
2. Paste prompt 1 on its own. It sets the product, the visual style and the main screen.
3. Paste prompts 2 to 50 one at a time, in the same project, so each new screen inherits the style. The order does not matter after prompt 1. The coverage table below says which screen each prompt produces.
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

| Primary workflow | Prompts |
|---|---|
| 1. Train a machine learning model | 6, 25, 20, 1, 18, 27, 24, 26, 2, 7 |
| 2. Fine-tune an LLM by replacing its head | 15, 13, 7 |
| 3. Build an LLM from the ground up | 16, 17, 3, 7 |
| 4. Add an online learning layer | 11, 14 |
| 5. Chain models | 10, 7 |
| 6. Rescue a failing layer | 13, 12 |
| 7. Automate with a pipeline | 9, 19, 22, 23 |

## Prompt 1 — Main workspace

```
Design a desktop web app called EpochMirror. It is a workbench for building, training and inspecting machine learning models, from linear regression to large language models. Its core idea: any model run can be paused, stepped through, inspected and rewound, like code in a debugger. An ML engineer uses it to pause a model while it trains, step through it one layer at a time, look at the numbers inside, and go back to an earlier point. Think of a code debugger combined with a video editing timeline, applied to a model.

Design the main workspace screen at 1440px wide. The run shown is paused partway through a training step.

Style: dark theme, dense, calm, professional developer tool. Near-black slate background with slightly lighter panels and thin 1px borders. Teal accent for the current position. Amber for breakpoints and warnings. Violet for branches. Sans-serif for labels at 13px. Monospace for all numbers, tensor shapes and layer names. Small radius corners. No gradients, no illustrations.

Far left, a slim 56px navigation rail of icons with tooltips: Dashboard, Runs, Workspace (selected), Playground, Evaluation, Data, Registry, Compute, Pipelines, Settings.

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

Top: four summary tiles in a row: "Running 3", "Queued 2", "Parked 1", "This month $412 of $1,000 budget" with a thin progress bar.

Section "Compute targets": a table with columns Name, Kind, Status, Resources, Running now, Cost per hour. Five rows:
- this-machine, Local, Ready, 10 CPU · 32 GB, 1 run, none
- docker-local, Container, Ready, 10 CPU · 32 GB, 1 run, none
- team-cluster, Container cluster, Ready, 4 GPU free of 8, 1 run, none
- gpu-box-2, Virtual machine, Unreachable (amber), 1 GPU · 64 GB, 0 runs, none
- cloud-gpu, Cloud, Ready, provisions on demand, 0 runs, $1.20
Each row has "Check" and "Edit" buttons. A primary button "Add compute target" above the table.

Section "Queue and activity": a list of five jobs, each with run name, compute target, requested resources, a status pill and a timing. Include these states: Running, Paused (with an amber note "paused 14 min, parks in 16 min, $0.28 so far"), Queued ("waiting for 1 GPU"), Parked ("snapshot stored, no compute held", with a "Resume" button), and Lost ("machine reclaimed, 40 iterations since last snapshot", with a "Restore" button).

Right panel, 320px: "Settings for paid compute": a field "Park paused runs after 30 minutes", a field "Project budget $1,000 per month", and a choice "When the budget is reached: Pause jobs / Stop jobs".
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

A summary line above the buttons: "About 25 minutes. About $0.50."

Buttons: "Start" (primary) and "Cancel". Small footer text: "You can move this run to another target later."
```

## Prompt 21 — Settings: members and secrets

```
Add a new screen to EpochMirror in the same style: Settings, for a team sharing one server. Keep the navigation rail, with Settings selected.

Left sub-navigation, 200px: Members, API tokens, Secrets, Retention, Budgets, Assistant, Audit log. Members is selected.

Main area: "Members of project churn". A table with columns Name, Email, Role, Last active. Four rows with sample people and example.com addresses. The Role column is a dropdown pill: one Administrator, two Editors, one Viewer. An "Invite" primary button sits above the table.

Under the table, a three-column legend titled "What each role can do":
- Viewer: watch runs, read values, use the playground.
- Editor: start, step, pause and edit runs; take and restore snapshots; run pipelines.
- Administrator: manage members, secrets, compute targets and budgets.

Also design, as a second frame, the Secrets tab. A table with columns Name, Used by, Last changed. Three rows: "cloud-gpu credentials", used by compute target cloud-gpu; "customers bucket read key", used by dataset customers; "model-drop webhook", used by delivery. Values are never shown: each row has a masked field of dots with no reveal button. Each row has "Replace" and "Delete" buttons. An "Add secret" button sits above the table, and a grey note reads "Secret values cannot be viewed after saving."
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

Left sub-navigation, 220px, a list of rule groups with a count of rules in each: Training runs 11 (selected), LLM training 3, Added layers 5, Classic models 7, Online layers 4, Bandit layers 7, Pipelines 8, Model versions 11, Data 11, System 12, and under a divider "Our own rules 2".

Main area: a table of the eleven training-run rules. Columns: Rule, Warning when, Failing when, Window, Action, Mode, and "Tripped, last 30 days". Show these rows:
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

Left sub-navigation, 200px: Members, API tokens, Secrets, Retention, Budgets, Assistant, Audit log. Assistant is selected.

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
Add a new screen to EpochMirror in the same style: the Audit log, every action that changed something. Keep the navigation rail, with Settings selected, and the settings sub-navigation (Members, API tokens, Secrets, Retention, Budgets, Assistant, Audit log) with Audit log selected.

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
Add a new screen to EpochMirror in the same style: Settings, Assistant, the tab "Agents and documentation". Keep the navigation rail, with Settings selected, the settings sub-navigation (Members, API tokens, Secrets, Retention, Budgets, Assistant, Audit log) with Assistant selected, and the tabs "Models" and "Agents and documentation" (selected). The level control reads "Project: churn".

Section 1, "Agents": a short sentence, "A router reads each question and hands it to one of these agents. Each is offered only its own tools." Then a table with one row per agent. Columns: Agent, What it is for, On (a switch), Model (a dropdown), Tools, Check result, and a "Run check" link.
- Router, "chooses the agent for each question", on and locked, "task defaults", 0, "47 of 50".
- Model builder, "helps build models: family, settings, parameters, runs, studies, surgery", on, "task defaults", 14, "17 of 20".
- Pipelines, "sets up and performs CI/CD", on, "claude" with a small amber "External" tag and the note "own model", 11, "18 of 20".
- Models and setup, "answers questions about your models and how things are set up", on, "task defaults", 12, "19 of 20".
- Documentation, "answers from the documentation", on, "task defaults", 1, "46 of 50".
The Model builder row is expanded to show its tools as small chips in three groups: "Reads" (eight grey chips such as "dataset profile", "runs", "leaderboard"), "Asks first" (four chips such as "change hyperparameter", "set breakpoint"), "Always asks" (two chips with a small lock: "start run on paid compute", "start study").
Under the table, a grey line: "Task defaults are set on the Models tab. Give an agent its own model only where its check result shows the need."

Section 2, "Documentation index", two columns.
Left, a card "What is indexed": a four-row table with columns Source, Passages, Version: "User documentation, 1,840, 1.4"; "Glossary, 109, 1.4"; "Health rules, 79, 1.4"; "API reference, 612, 1.4". Under it: "Last built 2 days ago, at upgrade to 1.4", a green tick with the words "Matches the installed version", and a button "Rebuild".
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
- Prices, people, model names and numbers are sample content. The decoded-prediction and "hear it improve" examples are illustrative, not measurements.

## Not yet covered

Screens with no prompt yet. Add them when the phase that needs them is planned.

- The assistant in the wide state, with no model set up, and after a fallback (refinement prompts exist for these; no full screens).
- The models and setup agent answering a question about a production model's health.
- The router's clarifying question (a refinement prompt exists).
- The detail of one check set: its requests, the expected results, and where a model failed.
- Project notes for the assistant, and a conversation shared with the project (both P2).
- Evaluation of a language model on an evaluation set of prompts.
- A cross-validation study for a regression or forecasting model (prompt 26 shows a classifier).
- Delivery of a promoted model to a destination, and rollback.
- Retention rules and budgets in settings.
- Sign-in.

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

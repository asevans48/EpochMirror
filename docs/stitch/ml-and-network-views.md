# Stitch prompts to add: machine learning views

Status: Draft
Last updated: 2026-12-12

The prompts added for the bias and variance trade-off, the split creator, the model catalogue and the neural network views, on their own, for pasting into a Stitch project that already holds the earlier screens.

Nothing has been taken out of [the main Stitch prompts](../design/stitch-prompts.md). That file holds every prompt, including these. The new screens and the refinement prompts below are exact copies; if one is edited, edit it there and copy it here again. The two updates in part 1 exist only in this file, because only a project made before the change needs them.

Each prompt is under 5,000 characters. Paste one at a time.

## Order

These screens add nothing to the navigation rail, so they do not depend on the other files in this folder. If [home and sign-in](home-and-sign-in.md) and [the gym](gym.md) are also still to be pasted, do those first so that the rail is right when these screens are made.

| Step | What to paste | Why |
|---|---|---|
| 1 | Prompts 74 to 82 | The nine new screens. Any order works; the order in the table below follows the workflow. |
| 2 | The first refinement prompt | It adds the "Tune" button to the model screens already in the project, which is how the tuning view is reached. |
| 3 | Updates A and B | Two counts on existing screens. Small; can be left until last or skipped. |
| 4 | The other refinement prompts, as wanted | Other states of the new screens |

## Part 1 — Updates to screens already in the project

### Update A — Health rules: three more data rules

```
On the Health rules and limits screen, in the left list of rule groups, change "Data 11" to "Data 14". Change nothing else.
```

### Update B — Assistant settings: the count of health rules indexed

```
On Settings, Assistant, the tab "Agents and documentation", in the card "What is indexed", change the Health rules row so that it reads "Health rules, 102, 1.4". Change nothing else.
```

## Part 2 — New screens

| Prompt | Screen | Follows |
|---|---|---|
| 75 | Split creator: training, validation and test sets | [Bias, variance and tuning](../design/bias-variance-and-tuning.md) |
| 77 | Choosing a model from the catalogue | [The model catalogue](../design/model-catalogue.md) |
| 74 | Tuning view: error against a parameter | Bias, variance and tuning |
| 76 | Learning curve, and the bias and variance reading | Bias, variance and tuning |
| 82 | Assistant: too flexible, and what to try next | The model catalogue |
| 78 | Ridge and lasso: coefficients against the penalty | The model catalogue |
| 79 | Convolutional network: feature maps and filters | [Neural network views](../design/neural-network-views.md) |
| 80 | Recurrent network: unrolled through time | Neural network views |
| 81 | Network overview: health strip per layer | Neural network views |

The numbers are the same as in the main file. The prompts follow in number order.

### Prompt 74 — Tuning view: error against a parameter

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

### Prompt 75 — Split creator: training, validation and test sets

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

### Prompt 76 — Learning curve, and the bias and variance reading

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

### Prompt 77 — Choosing a model from the catalogue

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

### Prompt 78 — Ridge and lasso: coefficients against the penalty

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

### Prompt 79 — Convolutional network: feature maps and filters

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

### Prompt 80 — Recurrent network: unrolled through time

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

### Prompt 81 — Network overview: health strip per layer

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

### Prompt 82 — Assistant: too flexible, and what to try next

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

## Part 3 — Refinement prompts

Use one at a time, after the screens in part 2 exist. The first is the one that makes the tuning view reachable from the model screens.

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

## What to check in the results

- **No test error on the tuning screens.** Prompts 74 and 76 show training and validation only, with the chip "Test set not used here". If Stitch adds a test line, remove it.
- **The axis runs from simpler to more flexible**, with the arrow under it. In prompt 78 that puts the strongest penalty on the left.
- **Training and validation share one vertical scale.** Coefficients and error in prompt 78 are two charts, not one chart with two scales.
- **Status is an icon and a word.** Grids of numbers (prompt 74's second frame, the state grid in prompt 80) use one colour from light to dark, and the two-parameter grid has the number written in every cell.
- **The figures agree across screens.** Prompts 74, 76 and 82 share one set: lowest validation error 0.329 at depth 5, 0.332 at depth 4, 0.349 at depth 8, baseline 0.583, and 0.006 gained by the last doubling of data. Prompt 75's sets add up to 49,600 rows and 12,400 accounts. The layer shapes and the 27,562 parameters of cnn-digits are the same in prompts 79 and 81.
- **The assistant panel in prompt 82 is the assistant**, with its sparkle icon and agent tag, not the playground's chat with the user's own model.
- The feature maps, the state grid and the picture of what mattered are placeholders for real data. Stitch will draw something plausible; only the layout matters.

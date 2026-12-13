# Stitch prompts to add: insight and performance

Status: Draft
Last updated: 2026-12-12

The prompts added for a search that learns and what a study found, quality against cost, a rare class with calibration and a threshold from costs, the augmentation preview, the profiler, concept probes, steering, activation patching, the loss landscape, and dependence curves with what-if, on their own, for pasting into a Stitch project that already holds the earlier screens.

Nothing has been taken out of [the main Stitch prompts](../design/stitch-prompts.md). That file holds every prompt, including these. The new screens and the refinement prompts below are exact copies; if one is edited, edit it there and copy it here again. The two updates in part 1 exist only in this file, because only a project made before the change needs them.

Each prompt is under 5,000 characters. Paste one at a time.

## Order

These screens add nothing to the navigation rail. They are reached from screens in the earlier files, so paste [home and sign-in](home-and-sign-in.md), [the gym](gym.md), [machine learning views](ml-and-network-views.md) and [tuning and governance](tuning-and-governance.md) first if any is still to do. Prompt 98 continues the studies in prompts 83 and 84, prompt 102 sits beside the "Training set-up" tab of prompt 86, and prompt 107 shares its model with prompt 87.

| Step | What to paste | Why |
|---|---|---|
| 1 | Prompts 98 to 107 | The ten new screens. Any order works; the order in the table below runs from a search, through data and evaluation, to the experiments on a model. |
| 2 | The first three refinement prompts | They add the tabs, buttons and menu items through which the new screens are reached from screens already in the project |
| 3 | Updates A and B | Counts on two existing screens. Small; can be left until last or skipped. |
| 4 | The other refinement prompts, as wanted | Other states of the new screens |

## Part 1 — Updates to screens already in the project

### Update A — Health rules: one more training rule, one more data rule

```
On the Health rules and limits screen, in the left list of rule groups, change "Training runs 12" to "Training runs 13" and "Data 14" to "Data 15". In the main area, change the table's caption so that it reads thirteen training-run rules, and add one row at the end: "Waiting for data", "over 30% of iteration time spent waiting for the next batch", "over 60%", "5 minutes", Notify, Active, 3. Change nothing else.
```

### Update B — Assistant settings: the count of health rules indexed

```
On Settings, Assistant, the tab "Agents and documentation", in the card "What is indexed", change the Health rules row so that it reads "Health rules, 107, 1.4". Change nothing else.
```

## Part 2 — New screens

| Prompt | Screen | Follows |
|---|---|---|
| 98 | Study insight: a search that learns, and what mattered | [Search insight](../design/search-insight.md) |
| 99 | Quality against cost: the models nothing beats | Search insight |
| 101 | Augmentation preview | Imbalance, augmentation and calibration |
| 100 | A rare class: calibration, and a threshold from costs | [Imbalance, augmentation and calibration](../design/imbalance-augmentation-and-calibration.md) |
| 107 | Dependence curve, and what-if for one row | Interpretability |
| 102 | Profile of a run: where the time goes | [Training performance](../design/training-performance.md) |
| 103 | Concept probe: where a concept can be read | [Interpretability](../design/interpretability.md) |
| 104 | Steering: push a model along a direction | Interpretability |
| 105 | Activation patching: which layers and positions carry it | Interpretability |
| 106 | Loss landscape: between two runs, and around one | Interpretability |

The numbers are the same as in the main file. The prompts follow in number order.

### Prompt 98 — Study insight: a search that learns, and what mattered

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

### Prompt 99 — Quality against cost: the models nothing beats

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

### Prompt 100 — A rare class: calibration, and a threshold from costs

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

### Prompt 101 — Augmentation preview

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

### Prompt 102 — Profile of a run: where the time goes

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

### Prompt 103 — Concept probe: where a concept can be read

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

### Prompt 104 — Steering: push a model along a direction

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

### Prompt 105 — Activation patching: which layers and positions carry it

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

### Prompt 106 — Loss landscape: between two runs, and around one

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

### Prompt 107 — Dependence curve, and what-if for one row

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

## Part 3 — Refinement prompts

Use one at a time, after the screens in part 2 exist. The first three make the new screens reachable from screens already in the project: the choice of a search that learns, the "What mattered" tab and the "Against cost" button; the Performance tab, the Experiments menu, the "Dependence and what-if" tab and the link "Choose from costs"; and the Augmentation tab with the row for a leaking feature. The other five show other states: the batch-size finder, a run that accumulates gradients, steering pushed too far, a steering in the playground, and a probe that found nothing.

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

## What to check in the results

- **Cautions stay on the screen.** Prompts 103 to 107 each have a bordered note saying what the view does not show: readable is not used (103); the direction may carry more than its name (104); one place at a time, one pair of prompts (105); two directions among thousands (106); what the model does, not what would happen to a customer (107). If Stitch drops one, restore it.
- **A probe always has its control** (prompt 103). Two lines, never one.
- **Steered output is marked.** In prompt 104, and in the playground refinement, every reply written under steering carries its violet tag.
- **Nothing says a model is understood, safe or correct.** The Reading cards say what was observed.
- **One vertical scale per chart.** Quality and time are the two axes of one scatter in prompt 99, not two scales. Cost and counts are separate in prompt 100. Time and memory are separate in prompt 102. The two lines in prompt 104 are both shares of the same replies.
- **Logarithmic axes say so** (prompts 99 and 100).
- **Not colour alone.** In prompt 98 the three kinds of trial are three shapes. In prompt 99 unbeaten and beaten are a filled diamond and a hollow circle, each with its word.
- **Grids are one colour with numbers** (prompts 105 and 106). No rainbow scale.
- **Off is shown, not hidden.** In prompt 101 the flipped row stays on screen with its reason.
- **Speed names where it was measured** (prompts 99 and 102).
- **The honest lines survive.** Prompt 98: the learning search is within noise of random search. Prompt 100: every remedy is within noise of doing nothing. Prompt 102: the profile says what it cost.
- **The figures add up.** Prompt 98: 8 + 9 + 13 = 30 trials; shares 0.52, 0.31, 0.06 and 0.11. Prompt 100: 281 + 79 = 360 frauds; 281 + 435 = 716 flagged; £490 against £686 and £1,440. Prompt 102: seven parts make 212 ms; 131 ms with 8 workers. Prompt 105: 60 cells, 62 passes. Prompt 107: bars from 0.27 to 0.71 and to 0.38.
- The digits in prompt 101, the thin lines in prompt 107 and the cell values in prompts 105 and 106 are placeholders for real data. Only the layout matters.
